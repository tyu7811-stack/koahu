# COIFF

AIパーソナルヘアスタイル診断アプリ（Next.js）。

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Production Build

```bash
npm run build
npm run start
```

## Deploy to Vercel

1. GitHub にこのプロジェクトを push
2. [Vercel](https://vercel.com/) で `Add New Project`
3. 対象リポジトリを選択（Framework: Next.js）
4. Environment Variables を設定（必要な場合）
5. `Deploy`

デプロイ後、`Settings > Domains` で独自ドメインを追加できます。

## Environment Variables

`.env.example` をコピーして `.env.local` を作成してください。

```bash
cp .env.example .env.local
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

## Notes

- 本番環境では、機密情報は Vercel の Environment Variables で管理してください。
- `NEXT_PUBLIC_` で始まる変数はブラウザに公開されます。
