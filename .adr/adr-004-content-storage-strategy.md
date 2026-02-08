# ADR-004: コンテンツ保存戦略 - GitHub ベース（推奨）

**ステータス**: ✅ 承認済み
**決定日**: 2026-02-08
**関連**: ADR-002（Supabase）、ADR-003（デプロイ戦略）

---

## 背景

コンテンツ（Markdown 記事）の保存方式として、以下を検討：

1. **DB ベース（Supabase）**: リアルタイム性、シンプルだが履歴管理・diff を自作
2. **GitHub ベース**: Git の履歴・diff が無料、OSS 化に向く、検索はWebhook + ISR で対応可能

**主な関心事**：
- 記事追加のたびにビルドが走るか
- 新記事が検索に含まれるまでのラグ
- リポジトリ分離の必要性
- 将来の OSS 化対応

---

## 決定

**GitHub ベース + On-Demand ISR Webhook（推奨）を採用**

```
Sadamune リポジトリ（統一）:
├── /app（Next.js コード）
├── /contents（Markdown ファイル）
├── /scripts（GitHub 連携）
└── .github/workflows（Webhook 処理）

記事更新フロー:
1. 編集者が Web UI で記事編集
2. バックエンド: ブランチ自動作成 → commit → PR 自動作成
3. 専門家が GitHub で承認 → main に merge
4. Webhook 発火 → On-Demand ISR で該当ページ再生成
5. Elasticlunr インデックス更新（ISR 時）
6. ユーザーが検索 → 新記事が見つかる
```

---

## メリット・デメリット比較

### GitHub ベース（採用）

**✅ メリット**:
- 履歴管理・diff が無料（Git が自動）
- Blame・バージョン管理が組み込み
- 編集フロー：Web UI で完全に Git 概念を隠蔽可能
- Main への直 push 防止（PR 必須）
- 将来の OSS 化に対応（ユーザーがフォークで独自コンテンツ管理可能）
- バックアップが自動（GitHub が管理）
- **On-Demand ISR で全体ビルド不要**（ビルド時間短縮）

**❌ デメリット**:
- 検索：GitHub API は全文検索非対応
  - 対策：Elasticlunr.js（MVP）→ Elasticsearch（Post-MVP）
- リアルタイム性：ISR のラグ（数秒）
  - 対策：Post-MVP で DB キャッシュ同期

**コスト**: **$0**（GitHub、Vercel ISR 無料）

---

### DB ベース（非採用）

**✅ メリット**:
- リアルタイム性高い（即座に検索に反映）
- シンプル（1 つのデータソース）

**❌ デメリット**:
- 履歴管理・diff を完全に自作（数週間の開発）
- バージョン管理・Blame のない単純なテーブル
- Main への直 push 防止を自作
- 将来の OSS 化に向かない（コンテンツが DB に閉じ込められる）

**コスト**: Supabase に含まれるが、実装コスト高い

---

## 実装パターン

### パターン A: Web UI + 自動ブランチ・PR 管理

**ユーザーは Git 概念を見ない**

```
編集画面（Web UI）:
┌────────────────────────────────┐
│ [記事タイトル]                  │
│ [Markdown エディタ]             │
│ ┌──────────────────────────┐   │
│ │ レイリー散乱について...    │   │
│ │（テキスト編集）          │   │
│ └──────────────────────────┘   │
│ [草稿保存] [校閲に出す] [公開] │
└────────────────────────────────┘
```

バックエンド（ユーザーには見えない）:

```typescript
// /app/api/contents/[id]/edit/route.ts
export async function POST(request: Request, { params }) {
  const { id } = params
  const { title, body, action } = await request.json()
  const editor = await getEditorName() // 認証ユーザー

  const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN })
  const branchName = `feature/edit-${id}-by-${editor}`

  try {
    // 1️⃣ ブランチ作成（main から派生）
    const mainRef = await octokit.git.getRef({
      owner: 'sadamune-project',
      repo: 'sadamune',
      ref: 'heads/main'
    })

    await octokit.git.createRef({
      owner: 'sadamune-project',
      repo: 'sadamune',
      ref: `refs/heads/${branchName}`,
      sha: mainRef.data.object.sha
    })

    // 2️⃣ ファイル更新・commit
    const fileContent = Buffer.from(`# ${title}\n\n${body}`).toString('base64')
    await octokit.repos.createOrUpdateFileContents({
      owner: 'sadamune-project',
      repo: 'sadamune',
      path: `contents/${id}.md`,
      message: `Edit: ${title} by ${editor}`,
      content: fileContent,
      branch: branchName
    })

    // 3️⃣ PR 作成（自動で専門家をアサイン）
    const pr = await octokit.pulls.create({
      owner: 'sadamune-project',
      repo: 'sadamune',
      title: `Edit: ${title}`,
      head: branchName,
      base: 'main',
      body: `編集者: ${editor}\n変更内容: ${action}`,
      reviewers: ['expert-user'] // 専門家を自動アサイン
    })

    // 4️⃣ DB に編集ステータスを記録
    await db.content.update({
      where: { id },
      data: {
        status: 'in_review',
        pr_number: pr.data.number,
        editor_name: editor
      }
    })

    return Response.json({
      success: true,
      message: '校閲に出されました'
    })
  } catch (error) {
    return Response.json({ error: error.message }, { status: 500 })
  }
}
```

**メリット**:
- ユーザーは Git 概念不要
- 履歴・diff は GitHub（無料）
- Main への直 push なし

**実装コスト**: 中程度（GitHub API 操作）

---

## 記事追加時のビルド・検索戦略

### MVP（Week 1-12）: On-Demand ISR + Elasticlunr.js

**全体ビルドは走らない、検索は数秒ラグ**

```
記事を GitHub に push（PR → Merge）
         ↓
GitHub Webhook 発火
         ↓
Vercel Webhook API: revalidatePath('/search')
         ↓
⚡ 検索ページのキャッシュだけクリア（全体ビルド不要）
         ↓
次回アクセス: 新しい Elasticlunr インデックス読み込み
         ↓
✅ 新記事が検索に含まれる
```

実装（`.github/workflows` または `next.config.js`）:

```typescript
// /app/api/revalidate/route.ts
import { revalidatePath } from 'next/cache'

export async function POST(request: Request) {
  // GitHub Webhook 検証
  const signature = request.headers.get('x-hub-signature-256')
  if (!verifySignature(signature)) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 })
  }

  const payload = await request.json()

  // contents ディレクトリが更新された？
  if (payload.commits?.some(c =>
    c.modified?.some(f => f.startsWith('contents/'))
  )) {
    // 検索ページのキャッシュをクリア
    await revalidatePath('/search')
    await revalidatePath('/')

    return Response.json({ revalidated: true })
  }

  return Response.json({ revalidated: false })
}
```

GitHub 設定:
```
Settings → Webhooks → Add webhook
  Payload URL: https://sadamune.vercel.app/api/revalidate
  Events: Push events
  Secret: [環境変数に設定]
```

**コスト**: **$0**（Vercel ISR 無料、On-Demand revalidate 無料）

**検索ラグ**: **数秒**（次回アクセス時に自動更新）

---

### Post-MVP Phase 1: DB キャッシュ同期（リアルタイム検索）

**GitHub → Supabase に同期 → API で検索**

```typescript
// Webhook で Supabase に同期
export async function syncGitHubToDB(payload: any) {
  const articles = await octokit.repos.getContent({
    owner: 'sadamune-project',
    repo: 'sadamune',
    path: 'contents'
  })

  for (const article of articles) {
    const content = Buffer.from(article.content, 'base64').toString()

    // Supabase に保存（検索用キャッシュ）
    await supabase.from('articles_search_index').upsert({
      id: article.name,
      title: extractTitle(content),
      body: content,
      updated_at: new Date()
    })
  }
}

// 検索は DB から（高速・リアルタイム）
export async function GET(request: Request) {
  const { q } = request.query
  const results = await supabase
    .from('articles_search_index')
    .select('*')
    .textSearch('body', `${q}:*`)

  return Response.json(results)
}
```

**メリット**:
- ✅ リアルタイム検索（新記事が即座に反映）
- ✅ 検索が高速（DB）
- ✅ 追加費用 $0（Supabase に含まれる）

**コスト**: **$0**

---

### Post-MVP Phase 2: Elasticsearch（大規模対応）

**記事 100+ 件で Elasticsearch に移行**

**コスト**: $30-100/月

---

## リポジトリ構成

### 単一リポジトリ（推奨・採用）

```
sadamune/
├── /app
│   ├── /api
│   ├── /contents（記事ページ）
│   └── ...（Next.js）
├── /contents（Markdown ファイル）
│   ├── /physics
│   │   ├── rayleigh-scattering.md
│   │   └── light-refraction.md
│   └── /biology
│       └── photosynthesis.md
├── /scripts
│   ├── build-search-index.ts
│   └── github-sync.ts
├── .github/workflows
│   └── revalidate.yml
└── ...
```

**メリット**:
- ✅ リポジトリ管理シンプル
- ✅ CI/CD パイプライン一元化
- ✅ コードとコンテンツが同じ履歴

**デメリット**:
- ❌ コード変更と記事追加が混在（軽微）

---

## 検索実装の段階

| MVP 段階 | 方法 | 検索速度 | セットアップ | コスト |
|----------|------|---------|----------|--------|
| **MVP（記事 10-20 件）** | Elasticlunr.js | 高速 | 簡単 | **$0** |
| **Post-MVP 1（50+ 件）** | Elasticlunr.js + ISR | 高速 | シンプル | **$0** |
| **Post-MVP 2（100+ 件）** | Elasticsearch | 超高速 | 中程度 | $30-100/月 |

**推奨**: MVP → Post-MVP 1 は **Elasticlunr.js のまま**、Post-MVP 2 で Elasticsearch に切り替え

---

## チェックリスト（実装時）

### GitHub リポ セットアップ
- [ ] `/contents` ディレクトリ作成
- [ ] Webhook 設定（Settings → Webhooks）
- [ ] GITHUB_TOKEN を環境変数に設定

### Next.js セットアップ
- [ ] `/app/api/revalidate/route.ts` 実装
- [ ] Elasticlunr.js npm インストール
- [ ] `/scripts/build-search-index.ts` 実装
- [ ] `next.config.js` で ISR 設定

### 編集フロー セットアップ
- [ ] `/app/api/contents/[id]/edit/route.ts` 実装（Octokit）
- [ ] 認証確認
- [ ] ブランチ命名規則確定

---

## 将来の OSS 化対応

GitHub ベースのメリット：

```
Sadamune OSS ユーザーの場合:

1. リポをフォーク
2. /contents に独自記事を追加
3. デプロイ
4. 自動的に「自分たちのコンテンツ」が表示される
5. 編集フロー（PR）も同じ仕組みで動作
```

DB ベースではこれが難しい（データがロックインされる）

---

## 参考

- [Next.js On-Demand ISR](https://on-demand-isr.vercel.app/)
- [GitHub Webhooks](https://docs.github.com/en/developers/webhooks-and-events/webhooks)
- [Octokit.js](https://octokit.github.io/rest.js/)
- [Elasticlunr.js](https://elasticlunr.com/)
