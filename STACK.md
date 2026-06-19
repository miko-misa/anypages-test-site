# 技術スタック（固定）

このディレクトリは anypages が用意した **EmDash（Astro ベース CMS）のまっさらな（blank）
テンプレート（Cloudflare 版）** です。出自は公式
[`emdash-cms/templates`](https://github.com/emdash-cms/templates) の `blog-cloudflare`
（取り込み元の commit は `./SOURCE.json` を参照）を vendoring し、**ブログ固有の要素を全て削除して
まっさらな状態にした**もの。EmDash + Cloudflare（D1 + R2）の配線と単一のウェルカムページだけが残る。

スタックは固定です。別のフレームワークやパッケージマネージャに置き換えないでください。

- パッケージマネージャ: **bun**（`npm`/`pnpm`/`yarn` は使わない）
- フレームワーク: **Astro + EmDash**
- Lint: **eslint**（`bun x eslint .`）
- フォーマット: **prettier**（`bun x prettier --check .` / 整形は `--write`）
- デプロイ: Cloudflare Workers（`wrangler deploy`、D1 + R2 バインディング）

## anypages が公式テンプレに加えた変更

### 固定スタック注入

- `eslint.config.js` / `.prettierrc.json` を追加（公式テンプレは eslint/prettier 非同梱）。
  `eslint-plugin-astro` / `prettier-plugin-astro` も入れて `.astro` も lint/format 対象にしている。
- `package.json`: `lint`/`format` スクリプト追加、eslint/prettier 系を devDependencies に追加、
  `packageManager`（pnpm）を削除、bun 用 `trustedDependencies` を追加（postinstall ビルド許可）。
- `pnpm-workspace.yaml` を削除（bun では不使用）。
- この `STACK.md` を追加。`AGENTS.md` を blank 向けに書き換え（`CLAUDE.md` はそのシンボリックリンク）。

### blank 化（ブログ要素の削除）

- 削除: `seed/`、`src/components/`・`src/layouts/`・`src/utils/`・`src/styles/`、
  `src/pages/` のブログ用ルート（posts / category / tag / pages / search / rss / 404）。
- `src/pages/index.astro` を単一のウェルカムページに置換。
- `astro.config.mjs`: プラグイン（forms / webhook-notifier）・sandbox・fonts・image・marketplace を除去し、
  D1 + R2 + react のみの最小構成に。`package.json` から該当プラグイン依存と `emdash.seed` を削除。
- `wrangler.jsonc` から `worker_loaders`（`LOADER`）を削除、`src/worker.ts` から `PluginBridge` を除去
  （プラグインサンドボックスを使わないため。これにより Dynamic Workers 依存も外れる）。
- **温存**: `.agents/skills/`・`.claude/skills/`・`.mcp.json`（EmDash 共通の作業ガイドと docs MCP 導線）。

> 注: バインディング名 `DB`（D1）/ `MEDIA`（R2）は `astro.config.mjs` が名前で参照しているため
> **変更しない**。サイトごとのリソース名（`database_name`/`bucket_name`）と Worker `name` は、
> サイト生成時に anypages 側で書き換えられる（テンプレ内は placeholder のまま）。

## 上流の再取り込み（re-vendor）手順

```bash
git clone --depth 1 https://github.com/emdash-cms/templates.git /tmp/emdash-templates
cp -R /tmp/emdash-templates/blog-cloudflare <repo>/packages/template
# node_modules / .git を除去し、上記「固定スタック注入」と「blank 化」を再適用、
# SOURCE.json の commit を更新する。
```

## 注意

- `.astro` ファイルは `eslint-plugin-astro` / `prettier-plugin-astro` により lint/format 対象。
  生成物（`worker-configuration.d.ts` / `emdash-env.d.ts` / `dist` / `.astro` 等）は対象外に設定済み。
- プラグインのサンドボックス実行（`worker_loaders`）は外したので、Dynamic Workers（有料プラン）は
  この blank 構成では不要。サンドボックス化プラグインを使う場合は `worker_loaders` と `PluginBridge`、
  `astro.config.mjs` の `sandboxRunner` を戻すこと。
