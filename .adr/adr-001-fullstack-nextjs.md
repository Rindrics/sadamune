# ADR-001: フルスタック React フレームワーク選定（Next.js）

**ステータス**: ✅ 承認済み
**決定日**: 2026-02-07
**関連ドキュメント**: `.issue/mvp-plan.md`, `.issue/implementation-tasks.md`

---

## 背景

MVP リリースまでの開発体制として、以下を検討していた：

1. **分離アーキテクチャ**（NestJS / FastAPI）- フロント・バック独立
2. **フルスタック Next.js** - シンプル一体化
3. **フルスタック Remix** - Server-First 最適化

**制約**：
- **チーム規模**: 1-2 人（初期段階）
- **開発速度**: 3 ヶ月で MVP リリース必須
- **機能複雑度**: 複雑な UI（無限キャンバス）、動的関連コンテンツ読み込み、認証・検索
- **将来の AI パイプライン**: 数ヶ月後に Python ベースの AI が必要になる可能性あり

---

## 決定

**Next.js 16（App Router）フルスタック** を採用する。

```
Next.js 16（React）
├── /app/page.tsx（UI）
├── /app/api/...（API Routes）
└── Supabase PostgreSQL
```

**第2候補**: Remix（Post-MVP で再評価可能）

---

## 根拠

### ✅ Next.js を Remix より優先する理由

#### 1. 開発速度（重要）
| 項目 | Next.js | Remix |
|------|---------|-------|
| コミュニティ | 68% 推奨（圧倒的） | 35% 成長中（小規模） |
| 学習リソース | 充実 | 限定的 |
| 切り替え時間 | 0 日 | +1-2 週間 |
| **MVP 達成予想** | **3 ヶ月** | **3.5 ヶ月** |

#### 2. Sadamune 要件への適合度

**複雑な無限キャンバス + 動的関連コンテンツ**：
```typescript
// Next.js Server Components（最適）
export default async function ContentPage({ params }) {
  // サーバーサイドで複雑なスコアリング計算
  const related = await calculateRelatedArticles(params.id)
  // クライアントに事前レンダリング済み HTML を送信
  return <Canvas related={related} />
}
```

vs Remix（ローダーで同等対応可能だが、複雑度が増す）

#### 3. チーム規模への最適性
- 1-2 人でも全機能を担当可能
- React エコシステムが圧倒的に充実
- TypeScript 一貫性で開発効率向上
- ホットリロード（next dev）で快速開発

#### 4. Supabase との連携
- Supabase 公式が Next.js 優先対応
- Auth の統合が最も簡潔
- 実装例が豊富

#### 5. デプロイの容易さ
- Vercel（Next.js の公式デプロイ先）で 1-クリック
- GitHub 連携で自動デプロイ
- 初期段階で管理負担が最小

### ✅ Post-MVP で Remix を再評価する基準

```
IF フォーム処理が煩雑 or ネストレイアウト複雑化 or Bundle サイズが問題:
  → Post-MVP Phase 2 で Remix への移行検討
```

### ✅ 将来の柔軟性
- **AI パイプライン分離は後でもできる**
  - 必要になったら FastAPI を別サービス化
  - Next.js API Routes から FastAPI を呼び出し
  - データベースは共有 PostgreSQL

---

## 選択肢と比較

### オプション A: 分離アーキテクチャ（NestJS / FastAPI）
```
✅ 長所:
- スケーリングの柔軟性
- バックエンド言語の自由度
- チーム分業が容易

❌ 短所:
- 開発期間延長（3 ヶ月 → 4-5 ヶ月）
- 環境管理の複雑化
- 当初は宝の持ち腐れ（チーム 1-2 人では不要）
```

### オプション B: フルスタック Next.js（選択）
```
✅ 長所:
- コミュニティ最大（68% の開発者推奨）
- docs・リソース充実
- 開発速度が速い（3 ヶ月で MVP 達成可能）
- Server Components で複雑ロジック実装可能
- 動的関連コンテンツ読み込み（アメーバ UI）に最適
- デプロイが簡単（Vercel 1-クリック）
- 環境変数一元管理
- 小チームに最適

❌ 短所:
- Node.js の CPU 制約（AI 重い計算には向かない）
  → 後で Python に分離する
- Bundle サイズ 566 kB（他フレームワークより大きい）
```

### オプション C: フルスタック Remix（第2候補）

```typescript
// loaders で事前にデータ取得（Server-First）
export async function loader({ params }) {
  const content = await db.content.findUnique({ where: { id: params.id } })
  const related = await calculateRelatedArticles(content.id)
  return { content, related }
}

// Actions でフォーム処理を自動化
export async function action({ request }) {
  if (request.method === 'POST') {
    const formData = await request.formData()
    await db.content.update({ /* ... */ })
  }
}
```

```
✅ 長所:
- Server-First アーキテクチャ（パフォーマンス重視）
- Bundle 35% 小さい（371 kB）
- ネストレイアウト標準対応（複雑 UI に最適）
- Actions で フォーム処理が自動化
- 動的関連コンテンツ読み込み対応可能

❌ 短所:
- コミュニティが小さい（採用リソース少ない）
- 学習リソース・docs が Next.js より少ない
- 切り替え時に 1-2 週間開発期間追加
- Supabase 公式対応は Next.js ほど充実していない
```

### オプション D: その他フレームワーク（非推奨）

| フレームワーク | 理由 |
|----------|------|
| **SvelteKit** | Svelte 言語の学習コスト大（3-4 ヶ月 → 4-5 ヶ月） |
| **Nuxt** | Vue ベース（React チーム向かず） |
| **Astro** | 静的サイト向け（動的コンテンツ読み込み向かず） |
| **Solid Start** | コミュニティが非常に小さい |

---

## 影響

### ポジティブ
1. **開発速度**: 3 ヶ月で MVP リリース可能
2. **運用コスト**: Vercel だけで OK（サーバー管理不要）
3. **学習曲線**: TypeScript だけで済む

### ネガティブ
1. **CPU 集約的な処理**: AI パイプラインは後々分離必須
   - Fine-tuning、推論は Python/GPU で別実装
   - でも MVP では不要（プロンプトエンジニアリングで対応）

2. **バックグラウンドタスク・スケジューリング**: Vercel（サーバーレス）では限定的
   - **MVP**: スケジューリング不要（メール配信は Post-MVP）
   - **Post-MVP**: 以下のいずれかを選択:
     - Vercel Cron API（有料、$10/月+）
     - AWS EventBridge + Lambda
     - Render / Railway に移行（VPS なので自由度高い）
   - Supabase の Postgres cron を活用する場合、スケジューラー機能を別途実装

3. **スケーリング限界**: 当初は Vercel の serverless で問題ないが、アクセス数 100 万 PV/月 を超えたら再検討

---

## 後続決定

- **ADR-002**: Supabase をデータベース・認証基盤として採用
- **ADR-003**: Post-MVP Phase 1 でのデプロイ・スケジューリング戦略（Vercel Cron API vs Render/Railway）

---

## 参考

- **Next.js**: https://nextjs.org/docs
- **Remix**: https://remix.run/docs
- **Next.js vs Remix 比較**: https://remix.run/blog/remix-vs-next
- **Vercel Deployment**: https://vercel.com/docs
- **Supabase + Next.js**: https://supabase.com/docs/guides/getting-started/quickstarts/nextjs
- **JavaScript Framework 2026**: https://www.nucamp.co/blog/top-10-full-stack-frameworks-in-2026-next.js-remix-nuxt-sveltekit-and-more
