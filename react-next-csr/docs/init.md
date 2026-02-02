# Init project

## Init project

### 1. プロジェクトの作成

まず、Next.js プロジェクトを作成します。

```bash
npx create-next-app@latest react-next-csr --typescript --tailwind --eslint
```

```text
√ Would you like to use React Compiler? ... Yes
√ Would you like your code inside a `src/` directory? ... No
√ Would you like to use App Router? (recommended) ... Yes
√ Would you like to customize the import alias (`@/*` by default)? ... No
```

### 2. shadcn/ui の初期化

次に、shadcn/ui を導入します。これにより Tailwind の設定や必要なユーティリティが自動構成されます。

```bash
npx shadcn@latest init
```

```text
Which color would you like to use as the base color?
Zinc
```

### 3. コンポーネントの追加と CSR での実装

shadcn/ui は必要な部品を「自分のプロジェクトにダウンロード」して使います。

```bash
npx shadcn@latest add button
```

```text
? Which components would you like to add? » Space to select. A to toggle all. Enter to submit.
A
```

### 4. Static Export の設定

Next.js を「静的ファイル書き出しモード」にします。`next.config.mjs` (または `.js`または `.ts`) を編集します。

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'export', // これが重要！
  trailingSlash: true, // URLの末尾にスラッシュを付ける（静的ホスティングで相性が良い）
  images: {
    unoptimized: true, // 静的書き出しでは画像の最適化サーバーが使えないため
  },
};

export default nextConfig;
```

### 5. ビルドと書き出し

静的ファイルを生成します。

```bash
npm run build
```

実行後、プロジェクト直下に **`out`** というフォルダが生成されます。
この `out` フォルダの中身が、HTML/CSS/JavaScript の純粋な静的ファイル群です。

### 6. 動作確認

`out` フォルダの中身をブラウザで確認するために、簡易サーバーを立ち上げます。

```bash
npx serve out
```

`http://localhost:3000`（または表示されたURL）にアクセスし、ボタンが動けば成功です！



