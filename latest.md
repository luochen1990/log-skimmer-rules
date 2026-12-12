# log-skimmer 回测报告 (每周自动刷新)

- 时点: 2026-12-12 · verdict: **pass** · 引擎 `0efc7e7` · 规则 `6b02102` · 语料 `53d356a`
- 运行记录: https://github.com/luochen1990/log-skimmer-rules/actions/runs/48948769990 · 消费方: README 徽章 — 本文件即其数据源, 勿手工编辑
- 规则 bundle: rules-bundle.json (467 规则) — userscript 消费源 (README §5)

## 判定: ✅ PASS

- 对比模式: dual-run compare

语料集漂移 (非违例, 人工核对):
- github.com/ClickHouse/ClickHouse: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/Homebrew/brew: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/anomalyco/opencode: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/ant-design/ant-design: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/apache/kafka: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/astral-sh/ruff: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/curl/curl: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/detekt/detekt: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/dotnet/roslyn: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/dotnet/runtime: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/duckdb/duckdb: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/flutter/flutter: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/grafana/loki: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/grpc/grpc-go: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/laravel/framework: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/meta/buck2: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/microsoft/playwright: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/moby/moby: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/opencv/opencv: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/openssl/openssl: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/opentofu/opentofu: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/oven-sh/bun: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/pandas-dev/pandas: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/phpstan/phpstan: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/pnpm/pnpm: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/protocolbuffers/protobuf: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/puma/puma: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/qdrant/qdrant: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/redis/redis: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/scikit-learn/scikit-learn: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/spring-projects/spring-boot: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/symfony/symfony: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/uutils/coreutils: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/vercel/next.js: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/vitejs/vite: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/withastro/astro: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/yarnpkg/berry: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent

## gated 组 (断言面)

| 样本 | FN | FP率 | FP行 | 零块 | 边界违例 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1345 | 0 | 0.05% | 306 | 0 | 0 | 99.41% | 99.56% |

## exempt 组 (报告面, 不进断言 — 豁免余量 = 逐仓适配进度)

豁免样本 260 对 / 豁免仓 24 个 (sidecar gate_exempt: true)。

| 样本 | FN(镜像) | FP率(镜像) | 零块(镜像) | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- |
| 260 | 3 | 0.02% | 0 | 99.08% | 99.32% |

## 规则健康档案

- 诊断覆盖率: 1019/1153 = 88.38% (含 ≥1 非 restating/trivial 失败块的失败族样本 — FN 保证有块, 覆盖保证块由内容决定)
- 分级: trivial (原 restating) 1 (结论复述安全网) / diagnostic 214 (内容决定, 计覆盖) / boundary 4 (断裂带, 人工审)
- 完整健康表 (PPV/Wilson/lift/spec/intent 核对): [reports 分支 rules-health.md](https://github.com/luochen1990/log-skimmer-rules/blob/reports/rules-health.md)

<details>
<summary>逐仓分解 (150 仓) — 样本/豁免/FN/FP/零块/压缩率</summary>

| repo | 样本 | 豁免 | FN | FP率 | 零块 | 边界 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `github.com/Alamofire/Alamofire` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.8% |
| `github.com/AvaloniaUI/Avalonia` | 11 | 0 | 0 | 0.11% | 0 | 0 | 99.26% | 99.61% |
| `github.com/BurntSushi/ripgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.59% | 99.68% |
| `github.com/ClickHouse/ClickHouse` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.97% |
| `github.com/DavidAnson/markdownlint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.21% | 98.94% |
| `github.com/DeterminateSystems/magic-nix-cache` | 9 | 9 | 0 | 0% | 0 | 0 | 99.56% | 99.64% |
| `github.com/DeterminateSystems/nix-installer` | 11 | 11 | 0 | 0% | 0 | 0 | 99.87% | 99.84% |
| `github.com/Homebrew/brew` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.72% |
| `github.com/JamesNK/Newtonsoft.Json` | 3 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.92% |
| `github.com/JetBrains/Exposed` | 11 | 0 | 0 | 0% | 0 | 0 | 98.54% | 99.65% |
| `github.com/LnL7/nix-darwin` | 11 | 0 | 0 | 0% | 0 | 0 | 86.67% | 99.74% |
| `github.com/alacritty/alacritty` | 11 | 0 | 0 | 0% | 0 | 0 | 99.27% | 99.57% |
| `github.com/anomalyco/opencode` | 19 | 0 | 0 | 0.09% | 0 | 0 | 99.56% | 99.86% |
| `github.com/ant-design/ant-design` | 11 | 0 | 0 | 0% | 0 | 0 | 98.9% | 99.43% |
| `github.com/apache/kafka` | 11 | 0 | 0 | 0% | 0 | 0 | 99.79% | 99.79% |
| `github.com/aquasecurity/trivy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.64% | 99.8% |
| `github.com/astral-sh/ruff` | 11 | 0 | 0 | 0% | 0 | 0 | 99.75% | 99.85% |
| `github.com/bbernhard/signal-cli-rest-api` | 11 | 11 | 0 | 0% | 0 | 0 | 99.45% | 99.45% |
| `github.com/bitcoin/bitcoin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.95% |
| `github.com/bitnami/charts` | 11 | 11 | 0 | 0% | 0 | 0 | 98.97% | 98.97% |
| `github.com/cachix/devenv` | 11 | 11 | 0 | 0% | 0 | 0 | 98.02% | 99.87% |
| `github.com/caddyserver/caddy` | 7 | 0 | 0 | 0% | 0 | 0 | 99.81% | 99.89% |
| `github.com/catchorg/Catch2` | 11 | 0 | 0 | 0% | 0 | 0 | 98.51% | 98.77% |
| `github.com/chipsalliance/verible` | 11 | 11 | 0 | 0.04% | 0 | 0 | 99.84% | 99.88% |
| `github.com/cli/cli` | 11 | 0 | 0 | 0% | 0 | 0 | 97.02% | 99.18% |
| `github.com/commercialhaskell/stack` | 10 | 0 | 0 | 0.02% | 0 | 0 | 99.62% | 99.9% |
| `github.com/composer/composer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.05% | 99.28% |
| `github.com/containers/podman` | 11 | 11 | 0 | 0% | 0 | 0 | 99.77% | 99.8% |
| `github.com/coreos/rpm-ostree` | 11 | 11 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/curl/curl` | 11 | 0 | 0 | 0.73% | 0 | 0 | 99.36% | 99.65% |
| `github.com/dandavison/delta` | 11 | 0 | 0 | 0% | 0 | 0 | 99.15% | 99.38% |
| `github.com/denoland/deno` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.92% |
| `github.com/detekt/detekt` | 11 | 0 | 0 | 0% | 0 | 0 | 99.13% | 99.38% |
| `github.com/diffplug/spotless` | 11 | 0 | 0 | 0% | 0 | 0 | 99.12% | 99.76% |
| `github.com/django/django` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.92% |
| `github.com/doccano/doccano` | 11 | 11 | 0 | 0.04% | 0 | 0 | 99.22% | 99.9% |
| `github.com/dotnet/aspnetcore` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.68% |
| `github.com/dotnet/roslyn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.95% |
| `github.com/dotnet/runtime` | 11 | 0 | 0 | 0% | 0 | 0 | 94.93% | 94.93% |
| `github.com/dtolnay/cxx` | 11 | 11 | 0 | 0% | 0 | 0 | 99.46% | 99.53% |
| `github.com/duckdb/duckdb` | 11 | 0 | 0 | 0% | 0 | 0 | 99.46% | 99.32% |
| `github.com/elixir-lang/elixir` | 11 | 0 | 0 | 0% | 0 | 0 | 99.39% | 99.53% |
| `github.com/erlang/otp` | 11 | 0 | 0 | 0.04% | 0 | 0 | 99.9% | 99.89% |
| `github.com/eslint/eslint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.35% | 99.03% |
| `github.com/etcd-io/etcd` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.87% |
| `github.com/evanw/esbuild` | 6 | 0 | 0 | 0% | 0 | 0 | 99.34% | 99.64% |
| `github.com/facebook/react` | 11 | 11 | 0 | 1.74% | 0 | 0 | 99.73% | 99.59% |
| `github.com/fastapi/fastapi` | 11 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.77% |
| `github.com/fastlane/fastlane` | 11 | 0 | 0 | 0% | 0 | 0 | 99.64% | 99.64% |
| `github.com/flutter/flutter` | 11 | 0 | 0 | 0% | 0 | 0 | 99.27% | 99.78% |
| `github.com/flutter/packages` | 11 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.85% |
| `github.com/fmtlib/fmt` | 11 | 0 | 0 | 0% | 0 | 0 | 97.66% | 99.21% |
| `github.com/gin-gonic/gin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.78% |
| `github.com/gohugoio/hugo` | 11 | 0 | 0 | 0% | 0 | 0 | 98.94% | 98.97% |
| `github.com/golangci/golangci-lint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.81% |
| `github.com/google/auto` | 11 | 11 | 0 | 0% | 0 | 0 | 88.9% | 89.64% |
| `github.com/google/benchmark` | 7 | 0 | 0 | 0% | 0 | 0 | 99.38% | 99.41% |
| `github.com/google/error-prone` | 11 | 11 | 0 | 0% | 0 | 0 | 99.42% | 99.74% |
| `github.com/google/googletest` | 11 | 0 | 0 | 0% | 0 | 0 | 96.41% | 99.41% |
| `github.com/google/guava` | 9 | 0 | 0 | 0% | 0 | 0 | 99.14% | 99.63% |
| `github.com/google/re2` | 11 | 11 | 0 | 0% | 0 | 0 | 97.13% | 98.02% |
| `github.com/google/xls` | 11 | 11 | 0 | 0% | 0 | 0 | 97.75% | 97.75% |
| `github.com/gradle/gradle` | 11 | 0 | 0 | 0% | 0 | 0 | 99.39% | 99.75% |
| `github.com/grafana/helm-charts` | 11 | 11 | 0 | 0% | 0 | 0 | 99.93% | 99.93% |
| `github.com/grafana/loki` | 11 | 0 | 0 | 0% | 0 | 0 | 95.55% | 95.55% |
| `github.com/grpc/grpc-go` | 11 | 0 | 0 | 0% | 0 | 0 | 98.43% | 99.14% |
| `github.com/hadolint/hadolint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.78% | 99.79% |
| `github.com/hashicorp/terraform` | 11 | 11 | 0 | 1.32% | 0 | 0 | 99.68% | 99.68% |
| `github.com/haskell/cabal` | 11 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.87% |
| `github.com/haskell/haskell-language-server` | 11 | 0 | 0 | 0% | 0 | 0 | 99.39% | 99.7% |
| `github.com/helm/helm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.87% |
| `github.com/honojs/hono` | 11 | 0 | 0 | 0% | 0 | 0 | 98.91% | 99.46% |
| `github.com/hyperium/hyper` | 11 | 0 | 0 | 0% | 0 | 0 | 97.87% | 99.55% |
| `github.com/jekyll/jekyll` | 11 | 0 | 0 | 0.09% | 0 | 0 | 98.03% | 98.8% |
| `github.com/jgm/pandoc` | 11 | 0 | 0 | 0% | 0 | 0 | 90.97% | 99.72% |
| `github.com/koalaman/shellcheck` | 11 | 0 | 0 | 0% | 0 | 0 | 98.38% | 99.19% |
| `github.com/kubernetes/kubernetes` | 3 | 0 | 0 | 0% | 0 | 0 | 99.99% | 99.99% |
| `github.com/laravel/framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.05% | 99.59% |
| `github.com/libuv/libuv` | 11 | 0 | 0 | 0% | 0 | 0 | 98.91% | 99.46% |
| `github.com/luarocks/luarocks` | 11 | 0 | 0 | 0% | 0 | 0 | 99.74% | 99.73% |
| `github.com/meta/buck2` | 11 | 11 | 0 | 0% | 0 | 0 | 99.71% | 99.84% |
| `github.com/microsoft/TypeScript` | 11 | 0 | 0 | 0.1% | 0 | 0 | 99.13% | 99.59% |
| `github.com/microsoft/playwright` | 11 | 0 | 0 | 0% | 0 | 0 | 98.89% | 99.54% |
| `github.com/mitmproxy/mitmproxy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.73% | 99.73% |
| `github.com/moby/moby` | 8 | 0 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/mockito/mockito` | 11 | 0 | 0 | 0% | 0 | 0 | 99.13% | 99.8% |
| `github.com/mvdan/sh` | 11 | 0 | 0 | 0% | 0 | 0 | 92.19% | 92.19% |
| `github.com/neovim/neovim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.83% | 99.89% |
| `github.com/niri-wm/niri` | 19 | 0 | 0 | 0% | 0 | 0 | 99.67% | 99.88% |
| `github.com/nix-community/home-manager` | 19 | 0 | 0 | 0% | 0 | 0 | 99.34% | 99.72% |
| `github.com/nix-community/nix-direnv` | 4 | 0 | 0 | 0% | 0 | 0 | 99.6% | 99.76% |
| `github.com/nlohmann/json` | 10 | 0 | 0 | 0% | 0 | 0 | 99.51% | 99.63% |
| `github.com/nvim-telescope/telescope.nvim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.52% | 99.34% |
| `github.com/openai/openai-python` | 11 | 0 | 0 | 0% | 0 | 0 | 99.02% | 99.63% |
| `github.com/opencv/opencv` | 11 | 0 | 0 | 0% | 0 | 0 | 98.42% | 98.42% |
| `github.com/openssl/openssl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.83% |
| `github.com/opentofu/opentofu` | 11 | 11 | 0 | 0% | 0 | 0 | 99.23% | 99.35% |
| `github.com/oven-sh/bun` | 11 | 0 | 0 | 0% | 0 | 0 | 99.43% | 99.6% |
| `github.com/pallets/flask` | 9 | 0 | 0 | 0% | 0 | 0 | 97.77% | 98.61% |
| `github.com/pandas-dev/pandas` | 11 | 0 | 0 | 0% | 0 | 0 | 99.67% | 98.68% |
| `github.com/phoenixframework/phoenix` | 11 | 0 | 0 | 0% | 0 | 0 | 98.8% | 99.6% |
| `github.com/phpstan/phpstan` | 11 | 0 | 0 | 0% | 0 | 0 | 98.94% | 99.54% |
| `github.com/pnpm/pnpm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.77% |
| `github.com/prettier/prettier` | 6 | 0 | 0 | 0% | 0 | 0 | 87.62% | 99.34% |
| `github.com/prometheus-community/helm-charts` | 11 | 11 | 3 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/protocolbuffers/protobuf` | 11 | 0 | 0 | 0% | 0 | 0 | 98.74% | 94.22% |
| `github.com/psf/black` | 11 | 0 | 0 | 0% | 0 | 0 | 99.18% | 99.4% |
| `github.com/psf/requests` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.22% |
| `github.com/puma/puma` | 11 | 0 | 0 | 0.15% | 0 | 0 | 97.74% | 99.64% |
| `github.com/pydantic/pydantic` | 11 | 0 | 0 | 0% | 0 | 0 | 99.19% | 99.45% |
| `github.com/pytest-dev/pytest` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.64% |
| `github.com/python-poetry/poetry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.64% | 99.85% |
| `github.com/qdrant/qdrant` | 11 | 0 | 0 | 0% | 0 | 0 | 99.71% | 99.75% |
| `github.com/rails/rails` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.91% |
| `github.com/redis/redis` | 11 | 0 | 0 | 0% | 0 | 0 | 99.97% | 99.97% |
| `github.com/redisson/redisson` | 11 | 11 | 0 | 0% | 0 | 0 | 99.59% | 99.79% |
| `github.com/rhysd/actionlint` | 10 | 0 | 0 | 0% | 0 | 0 | 98.27% | 99.59% |
| `github.com/rollup/rollup` | 11 | 0 | 0 | 0% | 0 | 0 | 99.82% | 99.86% |
| `github.com/rrrene/credo` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 96.19% |
| `github.com/rubocop/rubocop` | 11 | 0 | 0 | 0% | 0 | 0 | 98.4% | 98.4% |
| `github.com/rust-analyzer/rust-analyzer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.89% | 99.88% |
| `github.com/scikit-learn/scikit-learn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.82% | 99.89% |
| `github.com/sebastianbergmann/phpunit` | 11 | 0 | 0 | 0% | 0 | 0 | 89.54% | 89.54% |
| `github.com/semgrep/semgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.92% |
| `github.com/serde-rs/serde` | 11 | 0 | 0 | 0% | 0 | 0 | 97.81% | 98.48% |
| `github.com/sharkdp/bat` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.71% |
| `github.com/sharkdp/fd` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.4% |
| `github.com/spf13/cobra` | 3 | 0 | 0 | 0% | 0 | 0 | 98.76% | 98.76% |
| `github.com/spf13/viper` | 5 | 0 | 0 | 0% | 0 | 0 | 98.23% | 98.82% |
| `github.com/spring-projects/spring-boot` | 11 | 0 | 0 | 0.18% | 0 | 0 | 99.36% | 99.73% |
| `github.com/spring-projects/spring-framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.25% | 99.7% |
| `github.com/square/okhttp` | 11 | 0 | 0 | 0% | 0 | 0 | 98.95% | 99.75% |
| `github.com/starship/starship` | 11 | 0 | 0 | 0% | 0 | 0 | 99.61% | 99.78% |
| `github.com/stylelint/stylelint` | 11 | 0 | 0 | 0% | 0 | 0 | 92.53% | 99.4% |
| `github.com/sveltejs/svelte` | 11 | 0 | 0 | 0% | 0 | 0 | 99.54% | 99.74% |
| `github.com/swiftlang/swift-format` | 11 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.96% |
| `github.com/swiftlang/swift-syntax` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.9% |
| `github.com/symfony/symfony` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.93% |
| `github.com/tailwindlabs/tailwindcss` | 11 | 0 | 0 | 0% | 0 | 0 | 97.27% | 99.02% |
| `github.com/terraform-aws-modules/terraform-aws-vpc` | 9 | 9 | 0 | 0% | 0 | 0 | 98.21% | 98.74% |
| `github.com/tokio-rs/tokio` | 11 | 0 | 0 | 0% | 0 | 0 | 99.31% | 99.55% |
| `github.com/trufflesecurity/trufflehog` | 11 | 0 | 0 | 0% | 0 | 0 | 99.83% | 99.83% |
| `github.com/uutils/coreutils` | 11 | 0 | 0 | 0% | 0 | 0 | 99.89% | 99.91% |
| `github.com/vapor/vapor` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 98.96% |
| `github.com/vercel/next.js` | 11 | 0 | 0 | 0% | 0 | 0 | 99.5% | 99.63% |
| `github.com/vitejs/vite` | 11 | 0 | 0 | 0% | 0 | 0 | 97.75% | 98.89% |
| `github.com/vuejs/core` | 11 | 0 | 0 | 0% | 0 | 0 | 94.39% | 98.97% |
| `github.com/withastro/astro` | 11 | 0 | 0 | 0% | 0 | 0 | 99.73% | 99.87% |
| `github.com/yarnpkg/berry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.28% | 99.52% |
| `github.com/zigtools/zls` | 11 | 0 | 0 | 0% | 0 | 0 | 94.98% | 98.31% |

注: FN/FP 为诊断视图 (不分 gated/exempt, 看未适配仓离达标多远); 零块/边界为全域口径。
</details>

<details>
<summary>规则 × 仓 命中矩阵 (467 规则) — 命中分布与零命中 (死规则候选)</summary>

| 规则 | 总命中 | 命中仓分布 (top 8) |
| --- | --- | --- |
| `gradle-task-progress-noise` | 122708 | github.com/spring-projects/spring-boot (96526), github.com/gradle/gradle (12413), github.com/detekt/detekt (5761), github.com/square/okhttp (3293), github.com/spring-projects/spring-framework (2492), github.com/mockito/mockito (1576), github.com/diffplug/spotless (610), github.com/google/guava (26) … +1 仓 |
| `python-unittest-progress-noise` | 80162 | github.com/rust-analyzer/rust-analyzer (19977), github.com/django/django (18626), github.com/uutils/coreutils (12590), github.com/meta/buck2 (7521), github.com/anomalyco/opencode (4931), github.com/alacritty/alacritty (3161), github.com/dandavison/delta (3085), github.com/starship/starship (3009) … +14 仓 |
| `cargo-progress-noise` | 54945 | github.com/uutils/coreutils (6026), github.com/cachix/devenv (5456), github.com/coreos/rpm-ostree (5261), github.com/denoland/deno (4566), github.com/rust-analyzer/rust-analyzer (4181), github.com/dandavison/delta (4175), github.com/alacritty/alacritty (3263), github.com/pnpm/pnpm (2813) … +21 仓 |
| `node-test-pass-noise` | 53124 | github.com/withastro/astro (29427), github.com/rollup/rollup (12376), github.com/Alamofire/Alamofire (6596), github.com/commercialhaskell/stack (2231), github.com/hadolint/hadolint (1742), github.com/stylelint/stylelint (740), github.com/pandas-dev/pandas (9), github.com/eslint/eslint (2) … +1 仓 |
| `go-test-progress-noise` | 20818 | github.com/aquasecurity/trivy (9215), github.com/golangci/golangci-lint (8712), github.com/gohugoio/hugo (1525), github.com/cli/cli (668), github.com/opentofu/opentofu (192), github.com/grpc/grpc-go (177), github.com/helm/helm (173), github.com/mvdan/sh (135) … +1 仓 |
| `ghc-module-progress-noise` | 20122 | github.com/commercialhaskell/stack (14625), github.com/haskell/haskell-language-server (4056), github.com/haskell/cabal (653), github.com/hadolint/hadolint (384), github.com/jgm/pandoc (288), github.com/koalaman/shellcheck (116) |
| `ninja-progress-noise` | 15522 | github.com/neovim/neovim (7199), github.com/bitcoin/bitcoin (2738), github.com/libuv/libuv (991), github.com/nlohmann/json (627), github.com/coreos/rpm-ostree (572), github.com/scikit-learn/scikit-learn (508), github.com/catchorg/Catch2 (502), github.com/duckdb/duckdb (497) … +10 仓 |
| `cmake-build-progress-noise` | 10442 | github.com/bitcoin/bitcoin (6403), github.com/libuv/libuv (1476), github.com/protocolbuffers/protobuf (1164), github.com/nlohmann/json (944), github.com/fmtlib/fmt (337), github.com/luarocks/luarocks (118) |
| `go-download-noise` | 8408 | github.com/aquasecurity/trivy (2302), github.com/golangci/golangci-lint (1164), github.com/etcd-io/etcd (1119), github.com/opentofu/opentofu (946), github.com/helm/helm (694), github.com/gohugoio/hugo (530), github.com/trufflesecurity/trufflehog (382), github.com/hashicorp/terraform (360) … +14 仓 |
| `github-actions-error-annotation` | 5451 | github.com/google/auto (1976), github.com/grafana/loki (579), github.com/sebastianbergmann/phpunit (553), github.com/gohugoio/hugo (498), github.com/google/xls (136), github.com/mvdan/sh (105), github.com/google/re2 (90), github.com/jekyll/jekyll (89) … +139 仓 |
| `pip-install-progress-noise` | 5439 | github.com/psf/requests (618), github.com/scikit-learn/scikit-learn (570), github.com/fastapi/fastapi (525), github.com/doccano/doccano (481), github.com/AvaloniaUI/Avalonia (375), github.com/psf/black (328), github.com/django/django (270), github.com/pydantic/pydantic (249) … +99 仓 |
| `maven-test-progress-noise` | 5251 | github.com/google/error-prone (5251) |
| `github-actions-annotation-substantive` | 4457 | github.com/google/auto (1971), github.com/grafana/loki (572), github.com/sebastianbergmann/phpunit (546), github.com/gohugoio/hugo (490), github.com/google/xls (128), github.com/mvdan/sh (97), github.com/jekyll/jekyll (83), github.com/google/re2 (82) … +85 仓 |
| `credo-result-diff-issue` | 2698 | github.com/rrrene/credo (2698) |
| `make-directory-noise` | 2570 | github.com/coreos/rpm-ostree (1234), github.com/erlang/otp (562), github.com/curl/curl (266), github.com/redis/redis (250), github.com/semgrep/semgrep (140), github.com/openssl/openssl (46), github.com/luarocks/luarocks (26), github.com/duckdb/duckdb (20) … +6 仓 |
| `github-actions-runner-version-info` | 1607 | github.com/anomalyco/opencode (19), github.com/niri-wm/niri (19), github.com/nix-community/home-manager (19), github.com/Alamofire/Alamofire (11), github.com/AvaloniaUI/Avalonia (11), github.com/BurntSushi/ripgrep (11), github.com/ClickHouse/ClickHouse (11), github.com/DavidAnson/markdownlint (11) … +142 仓 |
| `vitest-pass-noise` | 1601 | github.com/vitejs/vite (857), github.com/tailwindlabs/tailwindcss (732), github.com/withastro/astro (12) |
| `javac-compile-error` | 1306 | github.com/google/auto (1272), github.com/google/error-prone (24), github.com/diffplug/spotless (10) |
| `bazel-error` | 956 | github.com/protocolbuffers/protobuf (949), github.com/chipsalliance/verible (7) |
| `swift-benchmark-regression` | 860 | github.com/vapor/vapor (860) |
| `python-traceback-uncaught-exception` | 427 | github.com/spring-projects/spring-boot (337), github.com/anomalyco/opencode (24), github.com/tailwindlabs/tailwindcss (12), github.com/laravel/framework (6), github.com/microsoft/TypeScript (6), github.com/openai/openai-python (6), github.com/python-poetry/poetry (6), github.com/mockito/mockito (5) … +12 仓 |
| `git-merge-conflict` | 276 | github.com/pandas-dev/pandas (274), github.com/openssl/openssl (1), github.com/pydantic/pydantic (1) |
| `pytest-progress-noise` | 276 | github.com/fastapi/fastapi (143), github.com/bitcoin/bitcoin (85), github.com/psf/requests (24), github.com/duckdb/duckdb (9), github.com/elixir-lang/elixir (8), github.com/phoenixframework/phoenix (2), github.com/composer/composer (1), github.com/fastlane/fastlane (1) … +3 仓 |
| `maven-download-progress-noise` | 256 | github.com/google/auto (256) |
| `gcc-clang-diagnostic-error` | 248 | github.com/curl/curl (122), github.com/zigtools/zls (50), github.com/protocolbuffers/protobuf (25), github.com/haskell/haskell-language-server (15), github.com/catchorg/Catch2 (7), github.com/fmtlib/fmt (7), github.com/google/googletest (4), github.com/koalaman/shellcheck (4) … +7 仓 |
| `rustc-error-tree` | 179 | github.com/serde-rs/serde (96), github.com/astral-sh/ruff (25), github.com/rust-analyzer/rust-analyzer (24), github.com/tokio-rs/tokio (14), github.com/alacritty/alacritty (11), github.com/pnpm/pnpm (4), github.com/vercel/next.js (4), github.com/dandavison/delta (1) |
| `eslint-stylish-offense` | 147 | github.com/DavidAnson/markdownlint (146), github.com/rollup/rollup (1) |
| `ninja-failed` | 135 | github.com/curl/curl (105), github.com/catchorg/Catch2 (7), github.com/neovim/neovim (7), github.com/nlohmann/json (5), github.com/swiftlang/swift-format (5), github.com/google/benchmark (3), github.com/protocolbuffers/protobuf (2), github.com/oven-sh/bun (1) |
| `ninja-build-stopped` | 124 | github.com/curl/curl (105), github.com/neovim/neovim (5), github.com/swiftlang/swift-format (5), github.com/google/benchmark (3), github.com/nlohmann/json (3), github.com/catchorg/Catch2 (2), github.com/ClickHouse/ClickHouse (1) |
| `gcc-clang-driver-error` | 107 | github.com/curl/curl (71), github.com/luarocks/luarocks (14), github.com/catchorg/Catch2 (7), github.com/commercialhaskell/stack (6), github.com/google/benchmark (3), github.com/nlohmann/json (3), github.com/haskell/haskell-language-server (2), github.com/openssl/openssl (1) |
| `go-compile-error` | 104 | github.com/mvdan/sh (97), github.com/opentofu/opentofu (3), github.com/trufflesecurity/trufflehog (2), github.com/caddyserver/caddy (1), github.com/golangci/golangci-lint (1) |
| `ld-linker-error` | 92 | github.com/curl/curl (44), github.com/commercialhaskell/stack (15), github.com/libuv/libuv (15), github.com/erlang/otp (11), github.com/google/benchmark (3), github.com/bitcoin/bitcoin (2), github.com/chipsalliance/verible (2) |
| `make-target-error` | 84 | github.com/elixir-lang/elixir (8), github.com/luarocks/luarocks (7), github.com/nvim-telescope/telescope.nvim (7), github.com/coreos/rpm-ostree (6), github.com/golangci/golangci-lint (6), github.com/containers/podman (5), github.com/duckdb/duckdb (5), github.com/openssl/openssl (5) … +15 仓 |
| `gradle-test-case-failed` | 81 | github.com/detekt/detekt (36), github.com/spring-projects/spring-boot (20), github.com/gradle/gradle (17), github.com/spring-projects/spring-framework (7), github.com/square/okhttp (1) |
| `github-actions-end-action-failure` | 76 | github.com/protocolbuffers/protobuf (11), github.com/grpc/grpc-go (7), github.com/jekyll/jekyll (6), github.com/gin-gonic/gin (5), github.com/microsoft/playwright (5), github.com/spring-projects/spring-boot (5), github.com/spring-projects/spring-framework (5), github.com/flutter/packages (4) … +20 仓 |
| `rust-test-panic` | 72 | github.com/dandavison/delta (40), github.com/serde-rs/serde (8), github.com/sharkdp/fd (5), github.com/niri-wm/niri (4), github.com/rust-analyzer/rust-analyzer (3), github.com/BurntSushi/ripgrep (2), github.com/anomalyco/opencode (2), github.com/meta/buck2 (2) … +4 仓 |
| `rspec-failure-error` | 67 | github.com/rubocop/rubocop (67) |
| `rspec-rerun-command` | 67 | github.com/rubocop/rubocop (63), github.com/fastlane/fastlane (4) |
| `jest-run-summary` | 64 | github.com/vercel/next.js (56), github.com/prometheus-community/helm-charts (8) |
| `nvim-test-run-fail` | 61 | github.com/neovim/neovim (61) |
| `apt-fetch-failed` | 60 | github.com/catchorg/Catch2 (56), github.com/koalaman/shellcheck (2), github.com/neovim/neovim (1), github.com/openssl/openssl (1) |
| `git-unified-diff-drift` | 58 | github.com/fastapi/fastapi (30), github.com/mitmproxy/mitmproxy (8), github.com/fmtlib/fmt (5), github.com/bbernhard/signal-cli-rest-api (2), github.com/coreos/rpm-ostree (2), github.com/microsoft/TypeScript (2), github.com/oven-sh/bun (2), github.com/prettier/prettier (2) … +4 仓 |
| `rust-libtest-failed` | 56 | github.com/dandavison/delta (14), github.com/serde-rs/serde (8), github.com/qdrant/qdrant (6), github.com/uutils/coreutils (6), github.com/sharkdp/fd (5), github.com/rust-analyzer/rust-analyzer (4), github.com/tokio-rs/tokio (3), github.com/BurntSushi/ripgrep (2) … +5 仓 |
| `jest-test-fail` | 55 | github.com/vercel/next.js (55) |
| `tap-test-failed` | 55 | github.com/libuv/libuv (52), github.com/openssl/openssl (2), github.com/nix-community/nix-direnv (1) |
| `vitest-test-fail` | 51 | github.com/tailwindlabs/tailwindcss (22), github.com/vitejs/vite (21), github.com/sveltejs/svelte (8) |
| `zig-compile-error` | 50 | github.com/zigtools/zls (50) |
| `pnpm-elifecycle-exit` | 49 | github.com/withastro/astro (14), github.com/tailwindlabs/tailwindcss (9), github.com/vitejs/vite (8), github.com/honojs/hono (6), github.com/sveltejs/svelte (6), github.com/eslint/eslint (3), github.com/pnpm/pnpm (3) |
| `rust-libtest-summary-failed` | 45 | github.com/serde-rs/serde (8), github.com/qdrant/qdrant (6), github.com/uutils/coreutils (6), github.com/dandavison/delta (4), github.com/sharkdp/fd (4), github.com/rust-analyzer/rust-analyzer (3), github.com/tokio-rs/tokio (3), github.com/BurntSushi/ripgrep (2) … +5 仓 |
| `cargo-could-not-compile` | 44 | github.com/meta/buck2 (12), github.com/alacritty/alacritty (6), github.com/astral-sh/ruff (5), github.com/dandavison/delta (5), github.com/rust-analyzer/rust-analyzer (4), github.com/vercel/next.js (4), github.com/coreos/rpm-ostree (2), github.com/denoland/deno (2) … +3 仓 |
| `fileutils-cannot-access` | 43 | github.com/luarocks/luarocks (15), github.com/containers/podman (12), github.com/haskell/haskell-language-server (7), github.com/curl/curl (5), github.com/ant-design/ant-design (3), github.com/uutils/coreutils (1) |
| `gradle-build-failed` | 39 | github.com/diffplug/spotless (8), github.com/mockito/mockito (7), github.com/gradle/gradle (6), github.com/detekt/detekt (5), github.com/spring-projects/spring-boot (5), github.com/spring-projects/spring-framework (4), github.com/square/okhttp (4) |
| `dependabot-update-errors` | 38 | github.com/cli/cli (4), github.com/doccano/doccano (4), github.com/square/okhttp (4), github.com/stylelint/stylelint (4), github.com/google/auto (3), github.com/helm/helm (3), github.com/spring-projects/spring-boot (3), github.com/cachix/devenv (2) … +10 仓 |
| `duckdb-batch-retries-exhausted` | 38 | github.com/duckdb/duckdb (38) |
| `gradle-task-failed` | 38 | github.com/detekt/detekt (11), github.com/gradle/gradle (6), github.com/spring-projects/spring-boot (5), github.com/diffplug/spotless (4), github.com/mockito/mockito (4), github.com/spring-projects/spring-framework (4), github.com/square/okhttp (4) |
| `maven-goal-failed` | 37 | github.com/google/auto (20), github.com/google/error-prone (8), github.com/google/guava (5), github.com/redisson/redisson (4) |
| `nix-drv-list-noise` | 37 | github.com/nix-community/home-manager (26), github.com/LnL7/nix-darwin (7), github.com/nix-community/nix-direnv (2), github.com/cachix/devenv (1), github.com/grafana/loki (1) |
| `duel-regression` | 35 | github.com/puma/puma (35) |
| `node-test-fail` | 35 | github.com/withastro/astro (25), github.com/stylelint/stylelint (10) |
| `pytest-failures-section` | 35 | github.com/pytest-dev/pytest (9), github.com/psf/requests (5), github.com/scikit-learn/scikit-learn (5), github.com/python-poetry/poetry (4), github.com/semgrep/semgrep (4), github.com/curl/curl (3), github.com/fastapi/fastapi (2), github.com/pandas-dev/pandas (1) … +2 仓 |
| `vitest-run-summary` | 32 | github.com/vitejs/vite (16), github.com/tailwindlabs/tailwindcss (12), github.com/sveltejs/svelte (4) |
| `sphinx-linkcheck-broken-link` | 30 | github.com/pytest-dev/pytest (30) |
| `cargo-test-failed-rerun` | 29 | github.com/serde-rs/serde (8), github.com/sharkdp/fd (4), github.com/BurntSushi/ripgrep (2), github.com/anomalyco/opencode (2), github.com/dandavison/delta (2), github.com/meta/buck2 (2), github.com/niri-wm/niri (2), github.com/rust-analyzer/rust-analyzer (2) … +4 仓 |
| `go-test-fail` | 29 | github.com/gohugoio/hugo (11), github.com/containers/podman (4), github.com/mvdan/sh (4), github.com/helm/helm (3), github.com/cli/cli (2), github.com/golangci/golangci-lint (2), github.com/opentofu/opentofu (2), github.com/aquasecurity/trivy (1) |
| `turbo-run-failed` | 28 | github.com/withastro/astro (13), github.com/anomalyco/opencode (12), github.com/tailwindlabs/tailwindcss (3) |
| `tsc-diagnostic` | 26 | github.com/oven-sh/bun (7), github.com/rollup/rollup (4), github.com/sveltejs/svelte (4), github.com/tailwindlabs/tailwindcss (4), github.com/DavidAnson/markdownlint (3), github.com/microsoft/TypeScript (3), github.com/honojs/hono (1) |
| `go-test-pkg-fail` | 25 | github.com/gohugoio/hugo (5), github.com/mvdan/sh (5), github.com/opentofu/opentofu (5), github.com/trufflesecurity/trufflehog (4), github.com/cli/cli (2), github.com/helm/helm (2), github.com/aquasecurity/trivy (1), github.com/golangci/golangci-lint (1) |
| `nvim-test-failure-list-entry` | 24 | github.com/nvim-telescope/telescope.nvim (18), github.com/neovim/neovim (6) |
| `cargo-deny-lint-error` | 22 | github.com/aquasecurity/trivy (12), github.com/tokio-rs/tokio (10) |
| `zizmor-audit-error` | 22 | github.com/aquasecurity/trivy (12), github.com/tokio-rs/tokio (10) |
| `dotnet-nuget-restore-error` | 21 | github.com/AvaloniaUI/Avalonia (21) |
| `gradle-test-summary-failed` | 21 | github.com/spring-projects/spring-boot (8), github.com/detekt/detekt (7), github.com/spring-projects/spring-framework (3), github.com/gradle/gradle (2), github.com/square/okhttp (1) |
| `bun-test-fail` | 20 | github.com/anomalyco/opencode (11), github.com/oven-sh/bun (6), github.com/honojs/hono (3) |
| `ghc-source-error` | 19 | github.com/haskell/haskell-language-server (15), github.com/koalaman/shellcheck (4) |
| `curl-cli-error` | 18 | github.com/redisson/redisson (8), github.com/protocolbuffers/protobuf (4), github.com/anomalyco/opencode (2), github.com/luarocks/luarocks (2), github.com/sharkdp/bat (2) |
| `pre-commit-hook-failed` | 18 | github.com/pandas-dev/pandas (6), github.com/psf/requests (3), github.com/fastapi/fastapi (2), github.com/haskell/haskell-language-server (2), github.com/pallets/flask (2), github.com/terraform-aws-modules/terraform-aws-vpc (2), github.com/psf/black (1) |
| `shell-command-not-found` | 18 | github.com/chipsalliance/verible (6), github.com/curl/curl (4), github.com/ant-design/ant-design (3), github.com/containers/podman (2), github.com/qdrant/qdrant (2), github.com/protocolbuffers/protobuf (1) |
| `nix-build-failed` | 17 | github.com/LnL7/nix-darwin (17) |
| `nix-deprecation-warning` | 17 | github.com/DeterminateSystems/nix-installer (14), github.com/DeterminateSystems/magic-nix-cache (3) |
| `pytest-test-failed` | 17 | github.com/python-poetry/poetry (6), github.com/semgrep/semgrep (4), github.com/fastapi/fastapi (2), github.com/pandas-dev/pandas (2), github.com/pytest-dev/pytest (2), github.com/qdrant/qdrant (1) |
| `ghc-gcc-phase-failure` | 16 | github.com/commercialhaskell/stack (16) |
| `mypy-type-error` | 16 | github.com/pandas-dev/pandas (6), github.com/psf/black (6), github.com/python-poetry/poetry (3), github.com/pallets/flask (1) |
| `rustfmt-diff-drift` | 16 | github.com/hyperium/hyper (7), github.com/niri-wm/niri (7), github.com/starship/starship (1), github.com/tokio-rs/tokio (1) |
| `xctest-assert-failed` | 16 | github.com/swiftlang/swift-syntax (16) |
| `xctest-test-case-failed` | 16 | github.com/swiftlang/swift-syntax (16) |
| `flutter-bots-error-box` | 15 | github.com/flutter/flutter (15) |
| `node-uncaught-exception` | 15 | github.com/tailwindlabs/tailwindcss (8), github.com/laravel/framework (6), github.com/ant-design/ant-design (1) |
| `playwright-assert-failed` | 15 | github.com/microsoft/playwright (14), github.com/meta/buck2 (1) |
| `golangci-lint-issues-summary` | 14 | github.com/opentofu/opentofu (4), github.com/aquasecurity/trivy (3), github.com/golangci/golangci-lint (3), github.com/caddyserver/caddy (2), github.com/helm/helm (2) |
| `maven-surefire-test-failed` | 14 | github.com/google/error-prone (10), github.com/google/auto (4) |
| `redis-test-err` | 14 | github.com/redis/redis (14) |
| `ruby-uncaught-exception` | 14 | github.com/puma/puma (14) |
| `tox-env-fail` | 14 | github.com/pytest-dev/pytest (8), github.com/pallets/flask (5), github.com/psf/black (1) |
| `phpunit-failure-list-header` | 13 | github.com/laravel/framework (5), github.com/phpstan/phpstan (5), github.com/symfony/symfony (2), github.com/composer/composer (1) |
| `swiftc-compile-error` | 13 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (5) |
| `gh-api-integration-error` | 12 | github.com/facebook/react (11), github.com/anomalyco/opencode (1) |
| `nixfmt-fail-on-change` | 12 | github.com/nix-community/home-manager (12) |
| `npm-network-error` | 12 | github.com/evanw/esbuild (7), github.com/microsoft/TypeScript (5) |
| `phpunit-failed-asserting` | 12 | github.com/phpstan/phpstan (9), github.com/laravel/framework (3) |
| `treefmt-fail-on-change` | 12 | github.com/nix-community/home-manager (12) |
| `cabal-structured-error` | 11 | github.com/haskell/haskell-language-server (5), github.com/koalaman/shellcheck (5), github.com/hadolint/hadolint (1) |
| `github-actions-workflow-gate-echo` | 11 | github.com/apache/kafka (5), github.com/psf/black (3), github.com/grpc/grpc-go (1), github.com/protocolbuffers/protobuf (1), github.com/scikit-learn/scikit-learn (1) |
| `npm-run-all-task-exit-error` | 11 | github.com/rollup/rollup (7), github.com/DavidAnson/markdownlint (4) |
| `stack-structured-error` | 11 | github.com/commercialhaskell/stack (10), github.com/haskell/haskell-language-server (1) |
| `zizmor-gate-severity-fail` | 11 | github.com/google/xls (8), github.com/google/re2 (3) |
| `curl-runtests-test-part-failed` | 10 | github.com/curl/curl (10) |
| `eslint-ecosystem-plugin-failed` | 10 | github.com/eslint/eslint (10) |
| `flutter-bots-command-failed` | 10 | github.com/flutter/flutter (10) |
| `forgejo-actions-job-failed` | 10 | github.com/moby/moby (8), github.com/haskell/cabal (2) |
| `gotestsum-run-summary` | 10 | github.com/moby/moby (6), github.com/microsoft/TypeScript (2), github.com/grafana/loki (1), github.com/trufflesecurity/trufflehog (1) |
| `msvc-compiler-error` | 10 | github.com/google/googletest (10) |
| `pnpm-error-tree` | 10 | github.com/vuejs/core (8), github.com/pnpm/pnpm (2) |
| `cargo-msrv-unsupported` | 9 | github.com/niri-wm/niri (8), github.com/alacritty/alacritty (1) |
| `go-http-request-failed` | 9 | github.com/etcd-io/etcd (8), github.com/containers/podman (1) |
| `maven-surefire-failures-summary` | 9 | github.com/google/error-prone (5), github.com/google/auto (4) |
| `bun-script-exit-fail` | 8 | github.com/anomalyco/opencode (8) |
| `commit-lint-violation` | 8 | github.com/JetBrains/Exposed (7), github.com/django/django (1) |
| `minitest-failure-report` | 8 | github.com/puma/puma (8) |
| `rubocop-self-lint-failed` | 8 | github.com/rubocop/rubocop (5), github.com/Homebrew/brew (2), github.com/fastlane/fastlane (1) |
| `stack-http-exception-request` | 8 | github.com/commercialhaskell/stack (8) |
| `apt-unable-to-locate-package` | 7 | github.com/rollup/rollup (4), github.com/erlang/otp (1), github.com/koalaman/shellcheck (1), github.com/nlohmann/json (1) |
| `cmake-configure-error` | 7 | github.com/neovim/neovim (3), github.com/swiftlang/swift-format (3), github.com/google/re2 (1) |
| `msbuild-build-failed` | 7 | github.com/AvaloniaUI/Avalonia (6), github.com/bitcoin/bitcoin (1) |
| `node-test-fail-plain` | 7 | github.com/DavidAnson/markdownlint (6), github.com/stylelint/stylelint (1) |
| `rust-io-no-such-file` | 7 | github.com/ClickHouse/ClickHouse (5), github.com/Homebrew/brew (1), github.com/dandavison/delta (1) |
| `actionlint-generate-drift` | 6 | github.com/rhysd/actionlint (6) |
| `cargo-nextest-run-failed` | 6 | github.com/qdrant/qdrant (2), github.com/tokio-rs/tokio (2), github.com/rust-analyzer/rust-analyzer (1), github.com/uutils/coreutils (1) |
| `check-spelling-unrecognized-words` | 6 | github.com/jekyll/jekyll (6) |
| `git-fetch-ref-not-found` | 6 | github.com/bitcoin/bitcoin (6) |
| `mypy-found-errors` | 6 | github.com/pandas-dev/pandas (2), github.com/python-poetry/poetry (2), github.com/pallets/flask (1), github.com/psf/black (1) |
| `node-uncaught-source-excerpt` | 6 | github.com/evanw/esbuild (2), github.com/yarnpkg/berry (2), github.com/eslint/eslint (1), github.com/rollup/rollup (1) |
| `nvim-test-assertion-detail` | 6 | github.com/neovim/neovim (6) |
| `phpstan-error-table` | 6 | github.com/laravel/framework (3), github.com/phpstan/phpstan (2), github.com/composer/composer (1) |
| `ruby-errno-exception` | 6 | github.com/puma/puma (6) |
| `tar-unrecoverable-error` | 6 | github.com/koalaman/shellcheck (5), github.com/BurntSushi/ripgrep (1) |
| `codeql-action-job-status-failure` | 5 | github.com/diffplug/spotless (1), github.com/elixir-lang/elixir (1), github.com/fmtlib/fmt (1), github.com/neovim/neovim (1), github.com/redisson/redisson (1) |
| `docker-build-failed` | 5 | github.com/doccano/doccano (2), github.com/erlang/otp (2), github.com/grafana/loki (1) |
| `minitest-run-summary` | 5 | github.com/puma/puma (5) |
| `phpstan-found-errors` | 5 | github.com/laravel/framework (3), github.com/composer/composer (1), github.com/phpstan/phpstan (1) |
| `playwright-failed-test-header` | 5 | github.com/microsoft/playwright (5) |
| `praktika-job-fail` | 5 | github.com/ClickHouse/ClickHouse (5) |
| `praktika-run-failed` | 5 | github.com/ClickHouse/ClickHouse (5) |
| `trivy-vuln-found` | 5 | github.com/gin-gonic/gin (5) |
| `apt-error-package-not-found` | 4 | github.com/google/re2 (2), github.com/libuv/libuv (2) |
| `cargo-deny-check-summary` | 4 | github.com/tokio-rs/tokio (4) |
| `copilot-harness-attempt-failed` | 4 | github.com/dotnet/aspnetcore (4) |
| `deno-test-failed` | 4 | github.com/denoland/deno (4) |
| `fileutils-checksum-no-such-file` | 4 | github.com/BurntSushi/ripgrep (4) |
| `ghcup-install-and-set-failed` | 4 | github.com/jgm/pandoc (4) |
| `git-am-apply-failed` | 4 | github.com/pandas-dev/pandas (2), github.com/openssl/openssl (1), github.com/pydantic/pydantic (1) |
| `mix-error` | 4 | github.com/phoenixframework/phoenix (2), github.com/rrrene/credo (2) |
| `nix-eval-error-tree` | 4 | github.com/LnL7/nix-darwin (3), github.com/jgm/pandoc (1) |
| `npm-run-all-failed-tasks` | 4 | github.com/microsoft/TypeScript (4) |
| `phpunit-failures-banner` | 4 | github.com/laravel/framework (3), github.com/phpstan/phpstan (1) |
| `powershell-error-record` | 4 | github.com/containers/podman (2), github.com/denoland/deno (1), github.com/dotnet/aspnetcore (1) |
| `pytest-conftest-import-error` | 4 | github.com/pallets/flask (4) |
| `scorecard-action-signing-error` | 4 | github.com/erlang/otp (4) |
| `swift-build-error` | 4 | github.com/swiftlang/swift-syntax (2), github.com/vapor/vapor (2) |
| `bazel-bazelisk-download-failed` | 3 | github.com/dtolnay/cxx (1), github.com/google/benchmark (1), github.com/google/googletest (1) |
| `bazel-loading-phase-error` | 3 | github.com/protocolbuffers/protobuf (3) |
| `copilot-cli-error` | 3 | github.com/dotnet/aspnetcore (3) |
| `duckdb-test-failed` | 3 | github.com/duckdb/duckdb (3) |
| `eslint-stylish-summary` | 3 | github.com/DavidAnson/markdownlint (2), github.com/rollup/rollup (1) |
| `exunit-failed-summary` | 3 | github.com/elixir-lang/elixir (2), github.com/phoenixframework/phoenix (1) |
| `exunit-failure-entry` | 3 | github.com/elixir-lang/elixir (2), github.com/phoenixframework/phoenix (1) |
| `gh-api-non-json-response` | 3 | github.com/ClickHouse/ClickHouse (3) |
| `kotlinc-compile-error` | 3 | github.com/detekt/detekt (3) |
| `nix-flake-attr-missing` | 3 | github.com/anomalyco/opencode (3) |
| `node-command-failed-exit` | 3 | github.com/swiftlang/swift-syntax (3) |
| `pip-build-metadata-error` | 3 | github.com/pandas-dev/pandas (2), github.com/google/re2 (1) |
| `playwright-no-report-files` | 3 | github.com/microsoft/playwright (3) |
| `prettier-check-drift` | 3 | github.com/eslint/eslint (2), github.com/tailwindlabs/tailwindcss (1) |
| `sccache-server-startup-timeout` | 3 | github.com/google/googletest (3) |
| `shell-segmentation-fault` | 3 | github.com/erlang/otp (2), github.com/withastro/astro (1) |
| `wait-on-check-conclusion-not-allowed` | 3 | github.com/flutter/packages (3) |
| `zig-build-summary-failed` | 3 | github.com/zigtools/zls (2), github.com/neovim/neovim (1) |
| `cabal-changelog-yaml-parse-exception` | 2 | github.com/haskell/cabal (2) |
| `cargo-build-script-failed` | 2 | github.com/denoland/deno (1), github.com/dtolnay/cxx (1) |
| `cargo-manifest-load-failed` | 2 | github.com/niri-wm/niri (2) |
| `coverage-fail-under` | 2 | github.com/fastapi/fastapi (2) |
| `deno-fmt-not-formatted` | 2 | github.com/microsoft/TypeScript (2) |
| `fastlane-exit-status` | 2 | github.com/fastlane/fastlane (2) |
| `fastlane-finished-with-errors` | 2 | github.com/fastlane/fastlane (2) |
| `gh-api-non-200-status` | 2 | github.com/dotnet/roslyn (1), github.com/starship/starship (1) |
| `git-push-rejected` | 2 | github.com/pandas-dev/pandas (2) |
| `go-toolchain-mismatch` | 2 | github.com/grafana/loki (2) |
| `goreleaser-pipe-timeout` | 2 | github.com/aquasecurity/trivy (2) |
| `meson-subproject-not-buildable` | 2 | github.com/pandas-dev/pandas (2) |
| `muffet-link-error` | 2 | github.com/phpstan/phpstan (2) |
| `node-test-snapshot-assert-fail` | 2 | github.com/DavidAnson/markdownlint (2) |
| `npm-tlog-entry-error` | 2 | github.com/rollup/rollup (2) |
| `php-fatal-error` | 2 | github.com/composer/composer (2) |
| `pnpm-error-code-bracketed` | 2 | github.com/withastro/astro (2) |
| `python-unittest-fail` | 2 | github.com/django/django (2) |
| `rustc-doc-failed` | 2 | github.com/astral-sh/ruff (2) |
| `size-limit-exceeded` | 2 | github.com/ant-design/ant-design (2) |
| `sphinx-build-problems` | 2 | github.com/libuv/libuv (1), github.com/pandas-dev/pandas (1) |
| `swift-docc-compile-failed` | 2 | github.com/swiftlang/swift-syntax (2) |
| `typos-correction-error` | 2 | github.com/rust-analyzer/rust-analyzer (2) |
| `bitcoin-lint-check-failure` | 1 | github.com/bitcoin/bitcoin (1) |
| `black-would-reformat` | 1 | github.com/scikit-learn/scikit-learn (1) |
| `busted-htest-failure-banner` | 1 | github.com/luarocks/luarocks (1) |
| `cabal-update-unexpected-response` | 1 | github.com/hadolint/hadolint (1) |
| `cloudflare-apierror-box` | 1 | github.com/anomalyco/opencode (1) |
| `codecov-upload-failed` | 1 | github.com/microsoft/TypeScript (1) |
| `composer-missing-composer-json` | 1 | github.com/composer/composer (1) |
| `credo-strict-suggestions` | 1 | github.com/rrrene/credo (1) |
| `ctest-tests-failed-list` | 1 | github.com/catchorg/Catch2 (1) |
| `deno-ts-diagnostic` | 1 | github.com/honojs/hono (1) |
| `docker-failed-request` | 1 | github.com/flutter/packages (1) |
| `docker-failed-to-copy` | 1 | github.com/sharkdp/bat (1) |
| `docker-registry-pull-failed` | 1 | github.com/flutter/packages (1) |
| `dotnet-unhandled-exception` | 1 | github.com/dotnet/roslyn (1) |
| `gh-attestation-remote-image-fetch-failed` | 1 | github.com/cli/cli (1) |
| `gh-graphql-error` | 1 | github.com/prometheus-community/helm-charts (1) |
| `gh-release-verify-tag-missing` | 1 | github.com/BurntSushi/ripgrep (1) |
| `gha-mjolnir-issue-close-failed` | 1 | github.com/gradle/gradle (1) |
| `git-http-access-denied` | 1 | github.com/pydantic/pydantic (1) |
| `go-fix-diff` | 1 | github.com/cli/cli (1) |
| `go-inconsistent-vendoring` | 1 | github.com/containers/podman (1) |
| `gotmplfmt-diff` | 1 | github.com/gohugoio/hugo (1) |
| `just-recipe-fail` | 1 | github.com/pnpm/pnpm (1) |
| `linkinator-broken-links` | 1 | github.com/DavidAnson/markdownlint (1) |
| `logrus-fatal` | 1 | github.com/containers/podman (1) |
| `maven-wrapper-main-missing` | 1 | github.com/google/guava (1) |
| `mocha-test-fail` | 1 | github.com/eslint/eslint (1) |
| `nix-activation-conflict` | 1 | github.com/LnL7/nix-darwin (1) |
| `node-unhandled-error-event` | 1 | github.com/flutter/packages (1) |
| `oxlint-found-errors` | 1 | github.com/oven-sh/bun (1) |
| `python-traceback-warning-as-error` | 1 | github.com/pytest-dev/pytest (1) |
| `rsync-error` | 1 | github.com/spring-projects/spring-framework (1) |
| `rustup-download-failed` | 1 | github.com/sharkdp/fd (1) |
| `swift-fatal-error` | 1 | github.com/swiftlang/swift-syntax (1) |
| `wait-on-check-never-run` | 1 | github.com/flutter/packages (1) |
| `zig-build-command-failed` | 1 | github.com/zigtools/zls (1) |
| `actionlint-shellcheck-issue` | 0 |  |
| `antora-fatal` | 0 |  |
| `api-extractor-semantic-error` | 0 |  |
| `apt-held-broken-packages` | 0 |  |
| `apt-package-unavailable` | 0 |  |
| `autoconf-configure-error` | 0 |  |
| `bazel-test-target-failed` | 0 |  |
| `bazel-undeclared-target-option` | 0 |  |
| `bitcoin-fuzz-target-failure` | 0 |  |
| `bitcoin-qa-assets-download-failed` | 0 |  |
| `box-requirements-not-ready` | 0 |  |
| `bun-errno-fatal` | 0 |  |
| `bun-error-json` | 0 |  |
| `bun-install-download-fail` | 0 |  |
| `bundler-lockfile-missing-frozen` | 0 |  |
| `busted-htest-error-entry` | 0 |  |
| `busted-htest-failed-test-entry` | 0 |  |
| `cabal-build-failed` | 0 |  |
| `cabal-changelog-parse-failed` | 0 |  |
| `cabal-changelog-validation-failed` | 0 |  |
| `cargo-build-warnings-denied` | 0 |  |
| `cargo-cooldowns-violation` | 0 |  |
| `cargo-deny-cargo-invocation-failed` | 0 |  |
| `cargo-dep-source-load-failed` | 0 |  |
| `cargo-dist-missing-requirement` | 0 |  |
| `cargo-llvm-cov-error` | 0 |  |
| `cargo-locked-lockfile-drift` | 0 |  |
| `cargo-machete-unused-deps` | 0 |  |
| `cargo-publish-failed` | 0 |  |
| `cargo-publish-prepare-failed` | 0 |  |
| `cargo-verify-manifest-failed` | 0 |  |
| `cargo-version-conflict` | 0 |  |
| `changesets-exited-error` | 0 |  |
| `checksrc-failed` | 0 |  |
| `checkstyle-error` | 0 |  |
| `chocolatey-install-failed` | 0 |  |
| `clang-format-lint-diff` | 0 |  |
| `cloudflare-api-error` | 0 |  |
| `cloudflare-wrangler-error-box` | 0 |  |
| `cloudflare-wrangler-strict-abort` | 0 |  |
| `cmake-dev-warning-error` | 0 |  |
| `cmakelint-violation` | 0 |  |
| `cocoon-wait-for-tests-failed` | 0 |  |
| `codeowners-validator-checks-failed` | 0 |  |
| `commit-lint-msg-overlong-line` | 0 |  |
| `composer-repo-download-fail` | 0 |  |
| `copilot-cli-no-platform-package` | 0 |  |
| `copilot-harness-model-alias-failed` | 0 |  |
| `copilot-quota-exhausted` | 0 |  |
| `copilot-review-worker-verification-failed` | 0 |  |
| `copilot-session-model-rate-limit` | 0 |  |
| `copilot-session-transcript-missing` | 0 |  |
| `csc-diagnostic-error` | 0 |  |
| `cspell-issues-found` | 0 |  |
| `ctest-test-failed` | 0 |  |
| `curl-linkcheck-missing-url` | 0 |  |
| `curl-runtests-testfail` | 0 |  |
| `docusaurus-bundle-error` | 0 |  |
| `dotnet-nuget-push-timeout` | 0 |  |
| `dpkg-error-processing` | 0 |  |
| `duckdb-plan-cost-regression` | 0 |  |
| `duckdb-ran-tests-incomplete` | 0 |  |
| `duel-regressed-summary` | 0 |  |
| `ecosystem-analyzer-new-project-failures` | 0 |  |
| `emmylua-diagnostic` | 0 |  |
| `erlang-signal-stack-failed` | 0 |  |
| `esbuild-build-failed` | 0 |  |
| `esbuild-js-api-tests-failed` | 0 |  |
| `escript-exception` | 0 |  |
| `eslint-cli-fatal-error` | 0 |  |
| `eslint-offense-line` | 0 |  |
| `fastlane-itms-probe-failed` | 0 |  |
| `fileutils-cp-usage-error` | 0 |  |
| `flake8-violation` | 0 |  |
| `forgejo-actions-poll-noise` | 0 |  |
| `forgejo-actions-runner-version-info` | 0 |  |
| `freebsd-rtld-shared-object-missing` | 0 |  |
| `gh-api-empty-json-response` | 0 |  |
| `gh-api-http-error` | 0 |  |
| `gh-api-http-reason-error` | 0 |  |
| `gh-api-validation-failed` | 0 |  |
| `gh-cli-error` | 0 |  |
| `gh-pr-create-already-exists` | 0 |  |
| `ghc-commit-buffer-encoding-error` | 0 |  |
| `git-checkout-local-changes` | 0 |  |
| `git-fatal-invalid-commit-name` | 0 |  |
| `git-http-connect-failed` | 0 |  |
| `git-pkgs-lookup-error` | 0 |  |
| `git-push-auth-failed` | 0 |  |
| `git-ssh-remote-read-failed` | 0 |  |
| `github-actions-cache-not-found` | 0 |  |
| `github-actions-checkout-ref-mismatch` | 0 |  |
| `github-actions-raw-error-command` | 0 |  |
| `gitleaks-leaks-found` | 0 |  |
| `go-mod-fetch-error` | 0 |  |
| `go-mod-gosum-missing` | 0 |  |
| `go-mod-parse-error` | 0 |  |
| `go-mod-tidy-diff` | 0 |  |
| `go-mod-updates-needed` | 0 |  |
| `go-test-compile-error` | 0 |  |
| `gofmt-diff` | 0 |  |
| `golangci-lint-config-invalid` | 0 |  |
| `goreleaser-release-failed` | 0 |  |
| `gotestfmt-test-fail` | 0 |  |
| `govulncheck-loading-packages-err` | 0 |  |
| `grafana-backport-failed` | 0 |  |
| `hawk-finding-error` | 0 |  |
| `hdiutil-cmd-failed` | 0 |  |
| `homebrew-portable-ruby-failed` | 0 |  |
| `homebrew-update-locked` | 0 |  |
| `html-proofer-external-link-failed` | 0 |  |
| `html-proofer-found-failures` | 0 |  |
| `infra-disk-quota-exceeded` | 0 |  |
| `infra-fallocate-enospc` | 0 |  |
| `infra-runner-file-command-eacces` | 0 |  |
| `insta-unreferenced-snapshots` | 0 |  |
| `knip-unused-section` | 0 |  |
| `ld-so-glibc-version-not-found` | 0 |  |
| `ld-so-shared-object-load-error` | 0 |  |
| `lintcommit-invalid-message` | 0 |  |
| `mage-drift-gate-echo` | 0 |  |
| `mastodon-github-action-post-error` | 0 |  |
| `mdl-finding` | 0 |  |
| `mkdocs-strict-mode-abort` | 0 |  |
| `mordant-findings-over-baseline` | 0 |  |
| `mport-fetch-error` | 0 |  |
| `msvc-linker-error` | 0 |  |
| `nim-segv` | 0 |  |
| `nix-buildenv-collision` | 0 |  |
| `nix-cannot-build-drv` | 0 |  |
| `nix-download-failed` | 0 |  |
| `nix-eval-missing-store-path` | 0 |  |
| `nix-experimental-feature-disabled` | 0 |  |
| `nix-fetch-input-noise` | 0 |  |
| `nix-flake-attr-not-derivation` | 0 |  |
| `nix-getting-status-missing` | 0 |  |
| `nix-hash-mismatch-fod` | 0 |  |
| `nix-lockfile-missing-node` | 0 |  |
| `nix-option-conflict` | 0 |  |
| `nix-path-not-exist` | 0 |  |
| `nix-pure-eval-restriction` | 0 |  |
| `nix-remote-store-connection-failed` | 0 |  |
| `nix-stack-overflow-recursion` | 0 |  |
| `nix-syntax-error` | 0 |  |
| `nix-undefined-variable-inline` | 0 |  |
| `node-error-errno-bracket` | 0 |  |
| `node-network-error` | 0 |  |
| `notarytool-agreement-expired` | 0 |  |
| `npm-audit-unresolved` | 0 |  |
| `npm-auth-error` | 0 |  |
| `npm-config-error` | 0 |  |
| `npm-missing-script` | 0 |  |
| `npm-not-found` | 0 |  |
| `npm-notarget` | 0 |  |
| `octokit-request-error` | 0 |  |
| `opencv-build-warnings-counted` | 0 |  |
| `opencv-dnn-test-error` | 0 |  |
| `openssl-configure-failed` | 0 |  |
| `pacman-retrieve-failed` | 0 |  |
| `php-fatal-out-of-memory` | 0 |  |
| `phpunit-compact-error-entry` | 0 |  |
| `phpunit-fatal-error-during-test` | 0 |  |
| `phpunit-php-version-mismatch` | 0 |  |
| `pip-install-error` | 0 |  |
| `pkgin-could-not-fetch` | 0 |  |
| `pkgin-download-error` | 0 |  |
| `playwright-missing-browser-deps` | 0 |  |
| `playwright-progress-noise` | 0 |  |
| `plenary-test-fail` | 0 |  |
| `plenary-tests-failed` | 0 |  |
| `pnpm-audit-vulnerability` | 0 |  |
| `podman-image-copy-failed` | 0 |  |
| `powershell-cim-object-not-found` | 0 |  |
| `powershell-fully-qualified-error-id` | 0 |  |
| `powershell-method-invocation-exception` | 0 |  |
| `proselint-finding` | 0 |  |
| `pyanalyze-error-findings` | 0 |  |
| `pyright-error-summary` | 0 |  |
| `pyright-type-error` | 0 |  |
| `pyspelling-check-failed` | 0 |  |
| `python-argparse-expected-argument` | 0 |  |
| `python-argparse-missing-required-args` | 0 |  |
| `python-logging-critical-message` | 0 |  |
| `qunit-headless-chrome-failed` | 0 |  |
| `redis-cli-cluster-node-error` | 0 |  |
| `redis-cli-could-not-connect` | 0 |  |
| `redis-server-bugreport` | 0 |  |
| `redis-test-exception` | 0 |  |
| `ruby-name-error` | 0 |  |
| `rubygems-repush-not-allowed` | 0 |  |
| `ruff-found-errors` | 0 |  |
| `rust-error-timestamped` | 0 |  |
| `rust-panic-abort-nonunwinding` | 0 |  |
| `rust-test-panic-timestamped` | 0 |  |
| `scorecard-action-error` | 0 |  |
| `sde-execve-failed` | 0 |  |
| `sdkmanager-package-prepare-failed` | 0 |  |
| `semgrep-findings` | 0 |  |
| `semgrep-invalid-api-key` | 0 |  |
| `semgrep-scan-start-failed` | 0 |  |
| `shell-bash-unbound-variable` | 0 |  |
| `shell-cp-usage-error` | 0 |  |
| `shellcheck-finding` | 0 |  |
| `signtool-error` | 0 |  |
| `sst-concurrent-lock` | 0 |  |
| `sst-unexpected-error` | 0 |  |
| `stack-hackage-verification-error` | 0 |  |
| `swift-testing-runner-crash` | 0 |  |
| `swift-testing-test-failed` | 0 |  |
| `swift-tools-version-mismatch` | 0 |  |
| `systemd-ci-unit-fail` | 0 |  |
| `tap-render-fail` | 0 |  |
| `taplo-fmt-check-not-formatted` | 0 |  |
| `tar-exiting-failure-status` | 0 |  |
| `trivy-misconf-failures` | 0 |  |
| `trufflehog-secret-found` | 0 |  |
| `trufflehog-unverified-secret` | 0 |  |
| `unzip-cannot-find-zipfile-directory` | 0 |  |
| `utoo-dependency-resolution-failed` | 0 |  |
| `utoo-install-download-failed` | 0 |  |
| `uv-require-hashes-unpinned` | 0 |  |
| `verify-pr-title-invalid` | 0 |  |
| `vite-plus-runtime-download-failed` | 0 |  |
| `warp-out-of-credits` | 0 |  |
| `webpack-hook-error` | 0 |  |
| `winget-releaser-token-invalid` | 0 |  |
| `xmllint-parser-error` | 0 |  |
| `xunit-assert-failure` | 0 |  |
| `yarn-berry-error` | 0 |  |
| `yum-repo-unavailable` | 0 |  |
| `zizmor-fatal-no-audit` | 0 |  |
| `zizmor-findings-summary` | 0 |  |

零命中规则 (232 条, dead_rules 候选 — 语料未覆盖的工具或正则失效):
- `actionlint-shellcheck-issue`
- `antora-fatal`
- `api-extractor-semantic-error`
- `apt-held-broken-packages`
- `apt-package-unavailable`
- `autoconf-configure-error`
- `bazel-test-target-failed`
- `bazel-undeclared-target-option`
- `bitcoin-fuzz-target-failure`
- `bitcoin-qa-assets-download-failed`
- `box-requirements-not-ready`
- `bun-errno-fatal`
- `bun-error-json`
- `bun-install-download-fail`
- `bundler-lockfile-missing-frozen`
- `busted-htest-error-entry`
- `busted-htest-failed-test-entry`
- `cabal-build-failed`
- `cabal-changelog-parse-failed`
- `cabal-changelog-validation-failed`
- `cargo-build-warnings-denied`
- `cargo-cooldowns-violation`
- `cargo-deny-cargo-invocation-failed`
- `cargo-dep-source-load-failed`
- `cargo-dist-missing-requirement`
- `cargo-llvm-cov-error`
- `cargo-locked-lockfile-drift`
- `cargo-machete-unused-deps`
- `cargo-publish-failed`
- `cargo-publish-prepare-failed`
- `cargo-verify-manifest-failed`
- `cargo-version-conflict`
- `changesets-exited-error`
- `checksrc-failed`
- `checkstyle-error`
- `chocolatey-install-failed`
- `clang-format-lint-diff`
- `cloudflare-api-error`
- `cloudflare-wrangler-error-box`
- `cloudflare-wrangler-strict-abort`
- `cmake-dev-warning-error`
- `cmakelint-violation`
- `cocoon-wait-for-tests-failed`
- `codeowners-validator-checks-failed`
- `commit-lint-msg-overlong-line`
- `composer-repo-download-fail`
- `copilot-cli-no-platform-package`
- `copilot-harness-model-alias-failed`
- `copilot-quota-exhausted`
- `copilot-review-worker-verification-failed`
- `copilot-session-model-rate-limit`
- `copilot-session-transcript-missing`
- `csc-diagnostic-error`
- `cspell-issues-found`
- `ctest-test-failed`
- `curl-linkcheck-missing-url`
- `curl-runtests-testfail`
- `docusaurus-bundle-error`
- `dotnet-nuget-push-timeout`
- `dpkg-error-processing`
- `duckdb-plan-cost-regression`
- `duckdb-ran-tests-incomplete`
- `duel-regressed-summary`
- `ecosystem-analyzer-new-project-failures`
- `emmylua-diagnostic`
- `erlang-signal-stack-failed`
- `esbuild-build-failed`
- `esbuild-js-api-tests-failed`
- `escript-exception`
- `eslint-cli-fatal-error`
- `eslint-offense-line`
- `fastlane-itms-probe-failed`
- `fileutils-cp-usage-error`
- `flake8-violation`
- `forgejo-actions-poll-noise`
- `forgejo-actions-runner-version-info`
- `freebsd-rtld-shared-object-missing`
- `gh-api-empty-json-response`
- `gh-api-http-error`
- `gh-api-http-reason-error`
- `gh-api-validation-failed`
- `gh-cli-error`
- `gh-pr-create-already-exists`
- `ghc-commit-buffer-encoding-error`
- `git-checkout-local-changes`
- `git-fatal-invalid-commit-name`
- `git-http-connect-failed`
- `git-pkgs-lookup-error`
- `git-push-auth-failed`
- `git-ssh-remote-read-failed`
- `github-actions-cache-not-found`
- `github-actions-checkout-ref-mismatch`
- `github-actions-raw-error-command`
- `gitleaks-leaks-found`
- `go-mod-fetch-error`
- `go-mod-gosum-missing`
- `go-mod-parse-error`
- `go-mod-tidy-diff`
- `go-mod-updates-needed`
- `go-test-compile-error`
- `gofmt-diff`
- `golangci-lint-config-invalid`
- `goreleaser-release-failed`
- `gotestfmt-test-fail`
- `govulncheck-loading-packages-err`
- `grafana-backport-failed`
- `hawk-finding-error`
- `hdiutil-cmd-failed`
- `homebrew-portable-ruby-failed`
- `homebrew-update-locked`
- `html-proofer-external-link-failed`
- `html-proofer-found-failures`
- `infra-disk-quota-exceeded`
- `infra-fallocate-enospc`
- `infra-runner-file-command-eacces`
- `insta-unreferenced-snapshots`
- `knip-unused-section`
- `ld-so-glibc-version-not-found`
- `ld-so-shared-object-load-error`
- `lintcommit-invalid-message`
- `mage-drift-gate-echo`
- `mastodon-github-action-post-error`
- `mdl-finding`
- `mkdocs-strict-mode-abort`
- `mordant-findings-over-baseline`
- `mport-fetch-error`
- `msvc-linker-error`
- `nim-segv`
- `nix-buildenv-collision`
- `nix-cannot-build-drv`
- `nix-download-failed`
- `nix-eval-missing-store-path`
- `nix-experimental-feature-disabled`
- `nix-fetch-input-noise`
- `nix-flake-attr-not-derivation`
- `nix-getting-status-missing`
- `nix-hash-mismatch-fod`
- `nix-lockfile-missing-node`
- `nix-option-conflict`
- `nix-path-not-exist`
- `nix-pure-eval-restriction`
- `nix-remote-store-connection-failed`
- `nix-stack-overflow-recursion`
- `nix-syntax-error`
- `nix-undefined-variable-inline`
- `node-error-errno-bracket`
- `node-network-error`
- `notarytool-agreement-expired`
- `npm-audit-unresolved`
- `npm-auth-error`
- `npm-config-error`
- `npm-missing-script`
- `npm-not-found`
- `npm-notarget`
- `octokit-request-error`
- `opencv-build-warnings-counted`
- `opencv-dnn-test-error`
- `openssl-configure-failed`
- `pacman-retrieve-failed`
- `php-fatal-out-of-memory`
- `phpunit-compact-error-entry`
- `phpunit-fatal-error-during-test`
- `phpunit-php-version-mismatch`
- `pip-install-error`
- `pkgin-could-not-fetch`
- `pkgin-download-error`
- `playwright-missing-browser-deps`
- `playwright-progress-noise`
- `plenary-test-fail`
- `plenary-tests-failed`
- `pnpm-audit-vulnerability`
- `podman-image-copy-failed`
- `powershell-cim-object-not-found`
- `powershell-fully-qualified-error-id`
- `powershell-method-invocation-exception`
- `proselint-finding`
- `pyanalyze-error-findings`
- `pyright-error-summary`
- `pyright-type-error`
- `pyspelling-check-failed`
- `python-argparse-expected-argument`
- `python-argparse-missing-required-args`
- `python-logging-critical-message`
- `qunit-headless-chrome-failed`
- `redis-cli-cluster-node-error`
- `redis-cli-could-not-connect`
- `redis-server-bugreport`
- `redis-test-exception`
- `ruby-name-error`
- `rubygems-repush-not-allowed`
- `ruff-found-errors`
- `rust-error-timestamped`
- `rust-panic-abort-nonunwinding`
- `rust-test-panic-timestamped`
- `scorecard-action-error`
- `sde-execve-failed`
- `sdkmanager-package-prepare-failed`
- `semgrep-findings`
- `semgrep-invalid-api-key`
- `semgrep-scan-start-failed`
- `shell-bash-unbound-variable`
- `shell-cp-usage-error`
- `shellcheck-finding`
- `signtool-error`
- `sst-concurrent-lock`
- `sst-unexpected-error`
- `stack-hackage-verification-error`
- `swift-testing-runner-crash`
- `swift-testing-test-failed`
- `swift-tools-version-mismatch`
- `systemd-ci-unit-fail`
- `tap-render-fail`
- `taplo-fmt-check-not-formatted`
- `tar-exiting-failure-status`
- `trivy-misconf-failures`
- `trufflehog-secret-found`
- `trufflehog-unverified-secret`
- `unzip-cannot-find-zipfile-directory`
- `utoo-dependency-resolution-failed`
- `utoo-install-download-failed`
- `uv-require-hashes-unpinned`
- `verify-pr-title-invalid`
- `vite-plus-runtime-download-failed`
- `warp-out-of-credits`
- `webpack-hook-error`
- `winget-releaser-token-invalid`
- `xmllint-parser-error`
- `xunit-assert-failure`
- `yarn-berry-error`
- `yum-repo-unavailable`
- `zizmor-fatal-no-audit`
- `zizmor-findings-summary`

总命中口径 = signal fragment ∪ noise 剔除区块, 全样本域 (liveness)。
</details>
