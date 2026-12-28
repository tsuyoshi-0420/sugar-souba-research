# sugar-souba-research — エリア別の不動産相場リサーチ（Web アプリ）

最終更新: 2026-12-28 ／ 点検: 2026-12-28 ／ 棚卸し: 90日 ／ 状態: 本番稼働中（最後の変更は 2026-07-23 の v4.3） ／ 担当: 高橋 健

## 何の置き場か

国土交通省「不動産情報ライブラリ」の API から取引事例を取り、駅・市区町村・地区ごとの相場を、要約・グラフ・事例の表で出す Web アプリのコード。

- Next.js（App Router）＋ Vercel。DB なし。LLM は使わない。
- 共通パスコードで入る（未ログインは `/login` へ送る）。検索エンジンには載せない設定（noindex）。
- このリポは公開。**API キー・パスコード・利用者の情報は、コード・README・コミットに書かない。**

本番：

https://sugar-souba-research.vercel.app

## 主なファイル

| パス | 役割 |
|---|---|
| `src/app/page.tsx`・`src/components/` | 画面（検索フォーム・要約カード・グラフ・事例の表） |
| `src/app/login/`・`src/app/api/auth/`・`src/middleware.ts`・`src/lib/auth/session.ts` | パスコード認証とセッション（試行回数の制限つき） |
| `src/app/api/search/` | 検索の API |
| `src/app/api/cities/`・`districts/`・`stations/` | 市区町村・地区・駅の候補を返す API |
| `src/lib/reinfolib/` | 不動産情報ライブラリの API の呼び出し（連続して叩かないよう間隔を空ける） |
| `src/lib/aggregate/` | 事例の正規化・集計・傾向の文 |
| `data/*.json` | 市区町村・地区・駅のコード表（生成物。直接は直さない） |
| `scripts/build-*.mjs` | 上のコード表を作り直すスクリプト |
| `tests/` | 集計と位置データの試験（vitest） |
| `AGENTS.md`・`CLAUDE.md` | AI エージェント向けの注意（この版の Next.js は書き方が変わっている） |

## 動かし方

```bash
npm install
npm run dev     # http://localhost:3000
npm test        # vitest
npm run lint
npm run build
```

環境変数（名前だけ。値は Vercel の環境変数で持つ。見本は `.env.example`）：

| 名前 | 使う所 |
|---|---|
| `REINFOLIB_API_KEY` | 不動産情報ライブラリの API キー |
| `APP_PASSCODE` | ログインの共通パスコード |
| `SESSION_SECRET` | セッションの署名 |

## 現在地（2026-12-28 の実測）

- 手元の `main` は `origin/main` と同じ（最後のコミットは 2026-07-23・v4.3）。未コミットの変更は無い。
- 本番の入口は応答する（`/` は `/login` へ送られ、`/login` は 200）。ログイン後の検索は今回確かめていない。
- 手元に `node_modules` が無く、`npm test`・`npm run build` は今回動かしていない（未確認）。

## 関連の入口

- 仕様・進め方・守る制約の正は、非公開の案件フォルダにある（要件 → 設計 → 計画の順）。このリポには写さない。
- データの出どころ：

https://www.reinfolib.mlit.go.jp/
