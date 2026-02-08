# ADR-002: データベース・認証基盤として Supabase を採用

**ステータス**: ✅ 承認済み
**決定日**: 2026-02-07
**関連**: ADR-001

---

## 背景

MVP のデータベース・認証基盤として、以下を検討：

1. **Neon** - PostgreSQL のみ（最小化）
2. **Supabase** - PostgreSQL + Auth + Storage + その他（統合型）

**制約**:
- MVP：セットアップコスト最小化
- チーム：1-2 人（管理負担は少なく）
- 開発期間：3 ヶ月

---

## 決定

**Supabase を採用する**

```
Supabase（統合プラットフォーム）
├── PostgreSQL
├── Supabase Auth（メール認証、OAuth）
├── Real-time データベースリスナー
├── Storage（ファイルアップロード）
└── 月額 $5-25（小規模なら Free）
```

---

## 根拠

### ✅ セットアップコスト最小化

| タスク | Neon | Supabase |
|--------|------|---------|
| DB 作成 | 5分 | 5分 |
| Auth セットアップ | 1-2時間 | 15分 |
| メール設定 | 別途実装 | 組み込み |
| 管理画面 | なし | あり |
| **合計時間** | **2時間+** | **30分** |

### ✅ 統合度が高い

```
Supabase Dashboard で以下が一元管理:
├── Users（認証）
├── Policies（RLS: Row Level Security）
├── Logs
├── Backups
└── Analytics
```

### ✅ 初期段階に十分な機能

- **Auth**: メール認証（サインアップ・パスワードリセット・メール確認）は組み込み
  - 注：任意のメール配信には SendGrid などを別途利用（Post-MVP Phase 1）
- **RLS**: PostgreSQL の Row Level Security で権限管理
- **Real-time**: 後々メール配信キューに活用可能（Supabase Functions + SendGrid）
- **Storage**: 今後の画像・ファイル管理に対応
- **Functions**: Post-MVP でメール配信オーケストレーション実装に利用可能

### ✅ コスト効率

```
Supabase Free Plan:
- PostgreSQL 500MB
- Auth unlimited users
- 50,000 月額リクエスト
→ MVP には十分

有料化時: $25/月 from
```

---

## 比較検討

### オプション A: Neon + next-auth（選択しない）

```
✅ 長所:
- 完全な独立性
- 将来の DB 移行が容易
- ロックインなし

❌ 短所:
- Auth セットアップに 1-2 時間
- メール送信を自分たちで実装
- 管理画面なし
- 結果的に開発期間延長
```

### オプション B: Supabase（選択）

```
✅ 長所:
- セットアップが早い（30分）
- Auth が組み込まれている
- メール送信も統合
- RLS で権限管理が簡単
- 管理画面が優れている

❌ 短所:
- Supabase にロックイン
- 将来的に他 DB 移行は難しい
- → ただし Post-MVP で必要になったら検討
```

## 後続決定への影響

### デプロイ戦略（ADR-003）への影響
```
変更あり：
- Supabase 使用時は、スケジューリング（cron）を
  Supabase Database Functions で実装可能
- Postgres cron を Supabase で直接利用
```

---

## 将来の柔軟性

### Post-MVP で検討すること

**18 ヶ月以上運用時**:
```
IF Supabase の制限に達した or コストが高くなった:
  → PostgreSQL を自前ホスト（VPS）に移行
  → RLS ポリシーはそのまま（PostgreSQL 機能）
  → データエクスポート可能

移行時間: 2-3 週間
```

---

## メール機能の制約・段階的実装

### MVP: Supabase Auth メールのみ

```
✅ 利用可能（Supabase Auth 内蔵）:
├── メール確認（Verify Email）
├── パスワードリセット（Reset Password）
└── メール変更確認（Change Email）

❌ 利用不可（別途実装必須）:
└── 任意のメール配信（例: 毎日の問い、ニュースレター）
```

### Post-MVP Phase 1: 任意のメール配信システム

```
Post-MVP で実装予定:
├── Supabase Functions（スケジューラー）
├── SendGrid API（メール送信）
└── DB ログ記録（配信履歴・リトライ管理）

実装例:
  1. PostgreSQL Cron で毎日 08:00 JST にトリガー
  2. Supabase Function で SendGrid API を呼び出し
  3. 配信結果を DB に記録
```

---

## 実装で気をつけること

### RLS（Row Level Security）の設定

```sql
-- users テーブルは自分のレコードのみ見える
CREATE POLICY "Users can view own data"
  ON users
  FOR SELECT
  USING (auth.uid() = id);

-- contents は全員が見える
-- ただし編集は管理者のみ
CREATE POLICY "Only admins can update contents"
  ON contents
  FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM users
      WHERE users.id = auth.uid()
      AND users.role = 'admin'
    )
  );
```

### Local Development

```bash
# Supabase CLI でローカル開発環境を構築
supabase start
supabase db push  # スキーマをローカルに反映
```

---

## チェックリスト（フェーズ 0）

- [ ] Supabase アカウント作成
- [ ] プロジェクト作成
- [ ] PostgreSQL スキーマ設計（users, contents, tags など）
- [ ] Supabase Auth メール provider 設定
- [ ] RLS ポリシー定義
- [ ] Supabase CLI インストール & ローカル環境セットアップ
- [ ] Next.js に Supabase SDK インストール
- [ ] 環境変数設定（NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY）

---

## 参考

- Supabase: https://supabase.com/
- Supabase Auth: https://supabase.com/docs/guides/auth
- Supabase RLS: https://supabase.com/docs/guides/auth/row-level-security
- Supabase CLI: https://supabase.com/docs/guides/cli
- Supabase + Next.js: https://supabase.com/docs/guides/getting-started/quickstarts/nextjs
