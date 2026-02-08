# ADR-003: デプロイ戦略 - Vercel vs Render/Railway

**ステータス**: ⏳ 検討中（Post-MVP Phase 1 で最終決定）
**検討開始日**: 2026-02-07
**最終決定日**: TBD（Post-MVP Phase 1 開始時）
**関連**: ADR-001, ADR-002

---

## 背景

MVP では スケジューリング（バックグラウンドタスク）が不要だが、Post-MVP Phase 1 でメール配信を実装する際、スケジューラーが必須になる。

**スケジューリング要件**（Post-MVP Phase 1）:
```
毎日 08:00 JST にメール配信
├── SQL で次の問いを決定
├── SendGrid で メール送信
├── DB に配信ログ記録
└── 失敗時はリトライ
```

**デプロイプラットフォーム候補**（スケジューリング対応）:

| プラットフォーム | スケジューリング | セットアップ | コスト | 推奨度 |
|----------|----------|--------|------|--------|
| **Vercel** | Vercel Cron API | 簡単 | $10-20/月 | ⭐⭐⭐⭐ MVP向け |
| Cloudflare Pages | Cloudflare Workers + Cron | 中程度 | $0-10/月 | ⭐⭐⭐⭐ |
| Firebase Hosting | Google Cloud Functions | 中程度 | Free-$5/月 | ⭐⭐⭐ |
| Netlify | Netlify Functions + Cron | 簡単 | Free-$20/月 | ⭐⭐⭐ |
| Render | Native Cron Jobs | 簡単 | $7-24/月 | ⭐⭐⭐ VPS向け |
| Railway | Background Jobs | 簡単 | $5-20/月 | ⭐⭐⭐ VPS向け |
| AWS (Lambda+EventBridge) | EventBridge | 複雑 | $0.40+/月 | ⭐⭐ 複雑 |
| Digital Ocean App Platform | Native Cron | 簡単 | $12+/月 | ⭐⭐ |
| 自前 VPS（EC2/Linode等） | 自由（crond等） | 複雑 | $5-30/月 | ⭐ 管理負担大 |

---

## 検討対象（カテゴリ別）

### 🟢 Serverless（サーバーレス）

#### オプション A: Vercel + Vercel Cron API

```typescript
// /app/api/cron/send-daily-email.ts
export const runtime = 'nodejs';

export async function GET(request: Request) {
  // Verify Vercel Cron Secret
  if (request.headers.get('authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
    return Response.json({ message: 'Unauthorized' }, { status: 401 });
  }

  try {
    // Get next question for each user
    // Send email via SendGrid
    // Log to database
    return Response.json({ message: 'Email sent' });
  } catch (error) {
    return Response.json({ message: 'Error' }, { status: 500 });
  }
}
```

**✅ 長所**:
- Vercel 内で完結
- 追加サービス不要
- 管理画面で cron スケジュール設定可能

**❌ 短所**:
- Vercel Cron API は有料（$10/月+）
- 15 分単位のスケジューリング（細かい制御不可）
- serverless function のコールドスタート（最初の数秒遅延）

**月額コスト**:
```
- Vercel: $20/月（Pro plan + Cron API）
- Neon PostgreSQL: $9/月
- SendGrid: $15/月
─────────────────────────
合計: $44/月
```

### オプション A-2: Vercel + GitHub Actions（推奨・最安）

Vercel はそのまま、スケジューリングを GitHub Actions で実装。

```yaml
# .github/workflows/send-daily-email.yml
name: Send Daily Email

on:
  schedule:
    - cron: '0 8 * * *'  # 毎日 08:00 UTC
  workflow_dispatch:    # 手動トリガー

jobs:
  send-email:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Send daily email
        env:
          SUPABASE_URL: ${{ secrets.SUPABASE_URL }}
          SUPABASE_SERVICE_KEY: ${{ secrets.SUPABASE_SERVICE_KEY }}
          SENDGRID_API_KEY: ${{ secrets.SENDGRID_API_KEY }}
        run: npm run send-email
```

```typescript
// /scripts/send-daily-email.ts
import { createClient } from '@supabase/supabase-js'

async function sendDailyEmails() {
  const supabase = createClient(
    process.env.SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_KEY!
  )

  // ユーザーを取得
  const { data: users } = await supabase
    .from('users')
    .select('email, level, next_question_id')
    .eq('is_active', true)

  // SendGrid で送信
  for (const user of users) {
    await fetch('https://api.sendgrid.com/v3/mail/send', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.SENDGRID_API_KEY}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        personalizations: [{ to: [{ email: user.email }] }],
        from: { email: 'noreply@sadamune.jp' },
        subject: `【今日の問い】${user.next_question_id}`,
        html: `<p>今日の問いです...</p>`
      })
    })
  }

  console.log(`Sent emails to ${users.length} users`)
}

sendDailyEmails().catch(console.error)
```

**✅ 長所**:
- **Vercel Pro 以外に追加費用ゼロ**（GitHub Actions は月 3000 分無料）
- スケジューリング細かく制御可能（秒単位）
- GitHub リポジトリと一体管理
- コード変更時に自動テスト・デプロイ可能
- 失敗時の自動リトライ簡単

**❌ 短所**:
- 実行時間 5-10 分のレイテンシ（時々ズレる）
- 信頼性 99.9%（Vercel Cron API とほぼ同等）
- GitHub の稼働状況に依存

**月額コスト**:
```
- Vercel: $20/月（Pro plan）
- Neon PostgreSQL: $9/月
- SendGrid: $15/月
─────────────────────────
合計: $44/月（Cron API より安い！）
```

---

### オプション B: Render / Railway + Next.js VPS

```
architecture:
Next.js Server
├── /app/api/* (API Routes)
├── /api/cron/send-daily-email.ts (バックグラウンドタスク)
└── Database: Supabase or Neon
```

**node-schedule で実装**:
```typescript
// /lib/scheduler.ts
import schedule from 'node-schedule';

export function startScheduler() {
  // 毎日 08:00 に実行
  schedule.scheduleJob('0 8 * * *', async () => {
    await sendDailyEmails();
  });
}

// /app.ts
import { startScheduler } from '@/lib/scheduler';
startScheduler();
```

**✅ 長所**:
- VPS だからバックグラウンドタスク自由
- Postgres cron も活用可能
- スケジューリングが細かく制御可能（秒単位）
- Render/Railway なら GitHub 連携で自動デプロイ

**❌ 短所**:
- VPS 管理が必要（簡単だが）
- Vercel より若干セットアップ複雑
- コールドスタートはない

**月額コスト**:
```
- Render (Web Service): $12/月（最小）
- Neon PostgreSQL: $9/月
- SendGrid: $15/月
─────────────────────────
合計: $36/月
```

---

### オプション C: Cloudflare Pages + Workers Cron

```typescript
// /functions/api/cron/send-daily-email.ts (Cloudflare Worker)
export default {
  async scheduled(event, env, ctx) {
    const response = await fetch('https://api.sendgrid.com/v3/mail/send', {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${env.SENDGRID_API_KEY}` },
      body: JSON.stringify({ /* メール本文 */ })
    });
    return new Response('Done');
  }
};
```

**✅ 長所**:
- Cloudflare の無料プランが手厚い
- グローバルエッジで実行（低レイテンシ）
- 月額 $0 で十分な機能

**❌ 短所**:
- Cloudflare Workers スクリプトの学習曲線
- Next.js 統合が複雑（Pages Functions）
- デバッグが難しい

**月額コスト**: $0-5/月（Free プラン推奨）

---

### オプション D: Firebase Hosting + Cloud Functions

```typescript
// functions/src/cron.ts
import * as functions from 'firebase-functions';

export const sendDailyEmail = functions.pubsub.schedule('0 8 * * *')
  .timeZone('Asia/Tokyo')
  .onRun(async (context) => {
    // SendGrid で送信
  });
```

**✅ 長所**:
- Google Cloud の無料プラン充実
- Cloud Scheduler で Cron 管理
- Next.js と別で独立可能

**❌ 短所**:
- Firebase Hosting + Next.js の統合が冗長
- Google Cloud の複雑さ
- コールドスタート発生

**月額コスト**: $0-10/月（Free プランで十分）

---

### オプション E: Netlify + Functions + Cron

```typescript
// netlify/functions/send-daily-email.ts
import { schedule } from '@netlify/functions';

export const handler = schedule('@daily', async () => {
  // SendGrid で送信
  return { statusCode: 200 };
});
```

**✅ 長所**:
- Netlify Functions が簡単
- Next.js 統合も良好
- 月額無料プランで十分

**❌ 短所**:
- Netlify Cron の信頼性が Vercel より劣る
- 国内での評判が少ない

**月額コスト**: Free-$15/月

---

### オプション F: Supabase Functions + Postgres Cron

```sql
-- Supabase Postgres で cron 実装
SELECT cron.schedule(
  'send_daily_emails',
  '0 8 * * *',  -- 毎日 08:00
  'SELECT send_daily_emails();'
);
```

**✅ 長所**:
- Supabase が統合管理
- DB cron と同じプロセス
- 追加サービス最小

**❌ 短所**:
- Supabase Postgres cron は内部実行（外部 API 呼び出し制限）
- Edge Function で補助必要
- 複雑な処理には向かない

**月額コスト**: Supabase に含まれる（$25/月+）

---

## MVP 段階での判断

**MVP では スケジューリング不要** → **Post-MVP Phase 1 で最終決定**

決定タイミング:
```
Week 1-12:   MVP 実装（Vercel + Neon）
Week 13:     ユーザーテスト
Week 14-18:  Post-MVP Phase 1 開始時に、以下で最終判断
             - メール送信の複雑度
             - ユーザー数
             - スケジューリング頻度
```

---

## 現時点での推奨

### MVP（Week 1-12）
```
✅ Vercel + Neon
└─ スケジューリング不要のため、最もシンプル
```

### Post-MVP Phase 1 開始時の判断基準

| 優先順位 | 条件 | 推奨 | 信頼性 | 月額 |
|----------|------|------|--------|------|
| ⭐ **最推奨** | Next.js + シンプル配信 | **Vercel + GitHub Actions** | 99.9% | **$44** |
| **最速開発** | Vercel API が好み | Vercel Cron API | 99.9% | $44 |
| **低コスト** | 予算制約あり | Cloudflare Workers | 99.9% | $24-29 |
| **管理シンプル** | Node.js で統一 | Render / Railway | 99.95% | $36 |
| **Google統合** | Cloud プロダクト利用 | Firebase + Cloud Functions | 99.99% | $24-34 |
| **フル制御** | スケーリング柔軟性重視 | 自前 VPS (Linode/EC2) | 99%+ | $24-54 |

### 最推奨フロー（Next.js + Vercel の場合）

```
✅ Vercel + GitHub Actions が最適な理由：
├── 追加費用ゼロ（GitHub Actions は月 3000 分無料）
├── Vercel Pro の $20/月 でホスティング完結
├── スケジューリング制御が柔軟（秒単位）
├── GitHub リポジトリと一体管理
└── 失敗時の自動リトライが簡単

判断フロー：
1. Next.js + Vercel を既に使っているか？
   ├─ YES → Vercel + GitHub Actions を推奨 ⭐
   └─ NO  → 下記へ

2. メール配信が複雑か？
   ├─ シンプル（毎日同じ内容）
   │  └─ Vercel + GitHub Actions or Vercel Cron API
   └─ 複雑（パーソナライズ、A/B テスト等）
      └─ Render / Railway（VPS で自由度確保）

3. 予算優先か？
   ├─ YES（$5/月以下に抑えたい）
   │  └─ Cloudflare Workers
   └─ NO（信頼性優先）
      └─ Vercel + GitHub Actions or Render/Railway
```

---

## 実装チェックリスト（Post-MVP Phase 1）

### デプロイ前に確認
- [ ] スケジューリング要件の詳細確認
- [ ] ユーザー数、メール送信数の予測
- [ ] 失敗時のリトライ戦略
- [ ] ロギング・モニタリング計画

### Vercel + GitHub Actions を選ぶ場合（推奨）
- [ ] Vercel Pro plan アップグレード（$20/月）
- [ ] GitHub リポジトリで `.github/workflows/send-daily-email.yml` 作成
- [ ] Supabase / SendGrid シークレットを GitHub Secrets に登録
- [ ] `/scripts/send-daily-email.ts` 実装
- [ ] 手動トリガー（workflow_dispatch）でテスト実行
- [ ] スケジュール動作確認（数日運用で確認）

### Vercel Cron API を選ぶ場合
- [ ] Vercel Pro plan アップグレード
- [ ] CRON_SECRET 環境変数設定
- [ ] /api/cron/send-daily-email.ts 実装
- [ ] Vercel ダッシュボードで Cron Jobs 設定
- [ ] テスト実装

### Render / Railway を選ぶ場合
- [ ] Render / Railway アカウント作成
- [ ] GitHub 連携設定
- [ ] node-schedule インストール・設定
- [ ] DB 接続確認
- [ ] テスト実装

---

## 後続決定

**Post-MVP Phase 1 で、以下を確定**:
- 最終的なデプロイ先＆スケジューリング実装方式
  - **推奨**: Vercel + GitHub Actions（追加費用ゼロ、管理シンプル）
  - **代替案**: Vercel Cron API / Render / Railway
- モニタリング・アラート戦略
- リトライ・失敗時の通知ルール

---

## 参考

- **GitHub Actions Schedule**: https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule
- Vercel Cron Jobs: https://vercel.com/docs/cron-jobs
- Render Deployment: https://render.com/docs
- Railway Deployment: https://docs.railway.app/
- node-schedule: https://github.com/node-schedule/node-schedule
- Supabase Functions: https://supabase.com/docs/guides/functions
