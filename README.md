# sadamune

知識が有機的につながる学習プラットフォーム

## 🚀 クイックスタート

### 前提条件
- Node.js 18+ (pnpm 推奨)
- Docker & Docker Compose (ローカル開発環境用)

### セットアップ手順

1. **リポジトリをクローン**
   ```bash
   git clone https://github.com/Rindrics/sadamune.git
   cd sadamune
   ```

2. **依存パッケージをインストール**
   ```bash
   pnpm install
   ```

3. **Supabase プロジェクトを作成** (Supabase Dashboard)
   - [Supabase](https://supabase.com) でプロジェクトを作成
   - `Project Settings` → `API` から以下を取得:
     - `Project URL` (NEXT_PUBLIC_SUPABASE_URL)
     - `anon public` キー (NEXT_PUBLIC_SUPABASE_ANON_KEY)
     - `service_role` キー (SUPABASE_SERVICE_ROLE_KEY)

4. **環境変数を設定**
   ```bash
   cp .env.local.example .env.local
   # .env.local を編集して Supabase の認証情報を入力
   ```

5. **ローカルデータベースを起動** (オプション)
   ```bash
   docker-compose up -d
   ```

6. **開発サーバーを起動**
   ```bash
   pnpm dev
   ```

   ブラウザで `http://localhost:3000` を開く

## 📁 プロジェクト構成

```
sadamune/
├── src/
│   ├── app/              # Next.js App Router
│   ├── components/       # UI コンポーネント
│   ├── lib/              # ユーティリティ、DB スキーマ
│   └── ...
├── public/               # 静的ファイル
├── docker-compose.yml    # ローカル開発環境
└── ...
```

## 🔧 開発ガイド

### コンポーネント開発
基本コンポーネント: `src/components/`
- `Button.tsx` - ボタンコンポーネント
- `Card.tsx` - カードコンポーネント
- `Input.tsx` - 入力フィールドコンポーネント

### Supabase との連携
```typescript
import { createClient } from '@/lib/supabase'

const supabase = createClient()
const { data, error } = await supabase.from('users').select()
```

## 🗂️ データベーススキーマ

初期スキーマ: `src/lib/db-schema.sql`

主要テーブル:
- `users` - ユーザー情報
- `contents` - コンテンツ（記事）
- `tags` - タグ
- `content_tags` - コンテンツとタグの関連付け
- `tag_cooccurrences` - タグ間の共起度

## 📚 詳細ドキュメント

- [完全設計書](.issue/project-setup.md)
- [技術的意思決定](adr)

## 技術的意思決定

See [ADRs](adr)
