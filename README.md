# 法規系統

臺北市數位實驗高級中等學校第五屆學生會的法規查閱網站（`law.tschoolsu.org`，生態系 id `law`）。
純前端 Vite + React 19 SPA，法規是 `regulations/**/*.md`，build 時 `import.meta.glob` 打包進 bundle。
**刻意不接 SSO**（公開網站；純前端也接不了 HttpOnly cookie 的驗章），不要幫它加登入。

> 如何新增／修訂法規、支援的 Markdown 語法、發布流程：**[使用說明書](使用說明書.md)**。這裡不重述。

## 本機跑

```bash
pnpm install
pnpm dev        # Vite dev server
pnpm build      # gen-og → tsc -b → vite build，產出 dist/
pnpm preview
```

檢查：`pnpm lint`（oxlint）+ `pnpm exec tsc --noEmit`。

## 環境變數

沒有。

## 部署

**GitHub Pages**，不歸主機 pm2 管（註冊表 `hosting:"external"`、`port:null`，`tpass deploy` / `tpass status` 不碰它）。
`.github/workflows/deploy.yml` 在 push `main` 時 lint + build + 發布 `dist/`；`public/CNAME` 帶自訂網域，
DNS 由 Cloudflare CNAME 指到 GitHub Pages。`base: './'` + hash 路由，退回 `<user>.github.io/<repo>/` 也不必改設定。

## 社群分享預覽

每頁自動帶 `og:*` / `twitter:*` / canonical。og 圖在 build 時由 `scripts/gen-og.mjs` 產生
（每份法規一張 1200×630 PNG 到 `public/og/`，字型快取在 `scripts/.fonts/`，兩者 gitignored）。

## 技術

- Vite + React 19 + TypeScript；unified / remark / rehype 管線（GFM、KaTeX、highlight.js、Mermaid）。
- Tailwind CSS v4 + [`tpass-ui`](https://github.com/tschoolsu/tpass-ui)；`src/index.css` 只留 markdown 渲染結果（`.prose-md` / `.callout`）與樹狀導覽這類 Tailwind 掃不到的樣式。

## 文件

agent 規則與安全紅線（`dangerouslySetInnerHTML` 未 sanitize，內容受版控才可控）：`AGENTS.md`。
design system：`tpass-portal/docs/design.md`。生態系地圖：上層 tpass-ops 的 `AGENTS.md` 與 `docs/handbook/`。
