# Supabase セットアップガイド

このガイドでは、Sadamune プロジェクトで Supabase を使用するための設定手順を説明します。

## 1. Supabase プロジェクトの作成

1. [Supabase](https://supabase.com) にアクセス
2. **Sign up** または **Sign in** してダッシュボードにアクセス
3. **New Project** をクリック
4. 以下を入力:
   - **Project Name**: `sadamune` (任意の名前)
   - **Database Password**: 強力なパスワードを設定
   - **Region**: 最も近いリージョンを選択 (例: Tokyo)
5. **Create new project** をクリック

プロジェクトが作成されるまで数分待ちます。

## 2. API キーの取得

1. Supabase ダッシュボードで **Settings** → **API** をクリック
2. 以下のキーをコピー:
   - **Project URL**: `NEXT_PUBLIC_SUPABASE_URL`
   - **anon public**: `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role secret**: `SUPABASE_SERVICE_ROLE_KEY`

## 3. 環境変数の設定

`.env.local` ファイルを作成して、取得したキーを設定します:

```bash
cp .env.local.example .env.local
```

`.env.local` を編集:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

## 4. データベーススキーマの初期化

### Option A: Supabase SQL エディタで手動実行

1. Supabase ダッシュボード → **SQL Editor**
2. **New Query** をクリック
3. `src/lib/db-schema.sql` の内容をコピーして貼り付け
4. **Run** をクリック

### Option B: Supabase CLI を使用（推奨）

1. Supabase CLI をインストール:
   ```bash
   brew install supabase/tap/supabase  # macOS
   # または
   npm install -g @supabase/cli
   ```

2. ログイン:
   ```bash
   supabase login
   ```

3. ローカルプロジェクトを初期化（初回のみ）:
   ```bash
   supabase init
   ```

4. スキーマをプッシュ:
   ```bash
   supabase db push
   ```

## 5. 認証（Auth）の設定

### メール認証の有効化

1. Supabase ダッシュボード → **Authentication** → **Providers**
2. **Email** が有効になっていることを確認
3. **Settings** → **Email Templates** で、以下をカスタマイズ（オプション）:
   - **Confirmation Email**
   - **Recovery Email**
   - **Magic Link Email**

### メール送信の設定

**開発環境:**
- Supabase はデフォルトで無制限のテスト用メール送信に対応
- `test-user@example.com` など、任意のテストメールアドレスを使用可能

**本番環境:**
1. **Authentication** → **Providers** → **Email**
2. **SMTP Settings** をカスタマイズ（オプション）:
   - SendGrid、AWS SES などのサードパーティサービスを連携可能

## 6. ローカルテスト

```bash
# 開発サーバーを起動
pnpm dev

# ブラウザで http://localhost:3000 にアクセス
```

## トラブルシューティング

### キーが無効な場合
1. Supabase ダッシュボードで URL とキーが正しいか確認
2. `.env.local` ファイルに正しく設定されているか確認
3. 開発サーバーを再起動

### データベース接続エラー
1. Supabase ダッシュボード → **Database** で接続状況を確認
2. ファイアウォール設定を確認（必要に応じて）

### 認証が機能しない
1. **Authentication** → **URL Configuration** で許可されたリダイレクト URL を確認
2. 開発環境では `http://localhost:3000/**` を追加

## 参考資料

- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Auth Docs](https://supabase.com/docs/guides/auth)
- [Supabase CLI](https://supabase.com/docs/guides/cli)
