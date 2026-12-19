# log-skimmer 回测报告 (每周自动刷新)

- 时点: 2026-12-19 · verdict: **pass** · 引擎 `0efc7e7` · 规则 `cf6b35b` · 语料 `8041272`
- 运行记录: https://github.com/luochen1990/log-skimmer-rules/actions/runs/50470979086 · 消费方: README 徽章 — 本文件即其数据源, 勿手工编辑
- 规则 bundle: rules-bundle.json (492 规则) — userscript 消费源 (README §5)

## 判定: ✅ PASS

- 对比模式: dual-run compare

语料集漂移 (非违例, 人工核对):
- github.com/ClickHouse/ClickHouse: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/anomalyco/opencode: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/caddyserver/caddy: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/detekt/detekt: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/duckdb/duckdb: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/facebook/react: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/kubernetes/kubernetes: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/microsoft/playwright: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/neovim/neovim: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/opentofu/opentofu: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/pnpm/pnpm: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/scikit-learn/scikit-learn: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/uutils/coreutils: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/vercel/next.js: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/yarnpkg/berry: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent

## gated 组 (断言面)

| 样本 | FN | FP率 | FP行 | 零块 | 边界违例 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1345 | 0 | 0.11% | 633 | 0 | 0 | 99.39% | 99.64% |

## exempt 组 (报告面, 不进断言 — 豁免余量 = 逐仓适配进度)

豁免样本 261 对 / 豁免仓 24 个 (sidecar gate_exempt: true)。

| 样本 | FN(镜像) | FP率(镜像) | 零块(镜像) | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- |
| 261 | 1 | 0.01% | 0 | 99.18% | 99.48% |

## 规则健康档案

- 诊断覆盖率: 1033/1161 = 88.98% (含 ≥1 非 restating/trivial 失败块的失败族样本 — FN 保证有块, 覆盖保证块由内容决定)
- 分级: trivial (原 restating) 1 (结论复述安全网) / diagnostic 222 (内容决定, 计覆盖) / boundary 4 (断裂带, 人工审)
- 完整健康表 (PPV/Wilson/lift/spec/intent 核对): [reports 分支 rules-health.md](https://github.com/luochen1990/log-skimmer-rules/blob/reports/rules-health.md)

<details>
<summary>逐仓分解 (150 仓) — 样本/豁免/FN/FP/零块/压缩率</summary>

| repo | 样本 | 豁免 | FN | FP率 | 零块 | 边界 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `github.com/Alamofire/Alamofire` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.8% |
| `github.com/AvaloniaUI/Avalonia` | 11 | 0 | 0 | 0% | 0 | 0 | 99.09% | 99.49% |
| `github.com/BurntSushi/ripgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.59% | 99.7% |
| `github.com/ClickHouse/ClickHouse` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.95% |
| `github.com/DavidAnson/markdownlint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.31% | 97.99% |
| `github.com/DeterminateSystems/magic-nix-cache` | 9 | 9 | 0 | 0.04% | 0 | 0 | 99.59% | 99.66% |
| `github.com/DeterminateSystems/nix-installer` | 11 | 11 | 0 | 0.04% | 0 | 0 | 99.87% | 99.85% |
| `github.com/Homebrew/brew` | 11 | 0 | 0 | 0.17% | 0 | 0 | 98.94% | 99.34% |
| `github.com/JamesNK/Newtonsoft.Json` | 3 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.93% |
| `github.com/JetBrains/Exposed` | 11 | 0 | 0 | 0% | 0 | 0 | 98.5% | 99.59% |
| `github.com/LnL7/nix-darwin` | 11 | 0 | 0 | 0% | 0 | 0 | 95.4% | 99.82% |
| `github.com/alacritty/alacritty` | 11 | 0 | 0 | 0% | 0 | 0 | 99.21% | 99.53% |
| `github.com/anomalyco/opencode` | 19 | 0 | 0 | 0% | 0 | 0 | 99.5% | 99.86% |
| `github.com/ant-design/ant-design` | 11 | 0 | 0 | 0% | 0 | 0 | 99.31% | 99.67% |
| `github.com/apache/kafka` | 11 | 0 | 0 | 1.06% | 0 | 0 | 99.43% | 99.6% |
| `github.com/aquasecurity/trivy` | 11 | 0 | 0 | 0.12% | 0 | 0 | 99.89% | 99.91% |
| `github.com/astral-sh/ruff` | 11 | 0 | 0 | 0% | 0 | 0 | 99.67% | 99.82% |
| `github.com/bbernhard/signal-cli-rest-api` | 11 | 11 | 0 | 0% | 0 | 0 | 99.45% | 99.45% |
| `github.com/bitcoin/bitcoin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.95% |
| `github.com/bitnami/charts` | 11 | 11 | 0 | 0% | 0 | 0 | 99% | 99% |
| `github.com/cachix/devenv` | 11 | 11 | 0 | 0% | 0 | 0 | 99.74% | 99.89% |
| `github.com/caddyserver/caddy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.84% |
| `github.com/catchorg/Catch2` | 11 | 0 | 0 | 0% | 0 | 0 | 96.98% | 99.36% |
| `github.com/chipsalliance/verible` | 11 | 11 | 0 | 0.02% | 0 | 0 | 99.86% | 99.89% |
| `github.com/cli/cli` | 7 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.72% |
| `github.com/commercialhaskell/stack` | 11 | 0 | 0 | 2.02% | 0 | 0 | 99.07% | 99.9% |
| `github.com/composer/composer` | 11 | 0 | 0 | 0% | 0 | 0 | 98.84% | 99.39% |
| `github.com/containers/podman` | 11 | 11 | 0 | 0% | 0 | 0 | 99.77% | 99.81% |
| `github.com/coreos/rpm-ostree` | 11 | 11 | 1 | 0% | 0 | 0 | 99.9% | 99.92% |
| `github.com/curl/curl` | 11 | 0 | 0 | 0% | 0 | 0 | 97.93% | 99.76% |
| `github.com/dandavison/delta` | 11 | 0 | 0 | 0% | 0 | 0 | 99.16% | 99.44% |
| `github.com/denoland/deno` | 10 | 0 | 0 | 0% | 0 | 0 | 99.82% | 99.88% |
| `github.com/detekt/detekt` | 11 | 0 | 0 | 0% | 0 | 0 | 98.46% | 99.57% |
| `github.com/diffplug/spotless` | 11 | 0 | 0 | 0% | 0 | 0 | 99.53% | 99.19% |
| `github.com/django/django` | 11 | 0 | 0 | 0% | 0 | 0 | 98.75% | 98.98% |
| `github.com/doccano/doccano` | 11 | 11 | 0 | 0.04% | 0 | 0 | 98.85% | 99.89% |
| `github.com/dotnet/aspnetcore` | 11 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.85% |
| `github.com/dotnet/roslyn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.93% |
| `github.com/dotnet/runtime` | 11 | 0 | 0 | 0% | 0 | 0 | 94.74% | 94.74% |
| `github.com/dtolnay/cxx` | 11 | 11 | 0 | 0% | 0 | 0 | 99.35% | 99.42% |
| `github.com/duckdb/duckdb` | 11 | 0 | 0 | 0% | 0 | 0 | 99.41% | 99.61% |
| `github.com/elixir-lang/elixir` | 11 | 0 | 0 | 0% | 0 | 0 | 99.4% | 99.55% |
| `github.com/erlang/otp` | 11 | 0 | 0 | 0% | 0 | 0 | 99.04% | 99.25% |
| `github.com/eslint/eslint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.21% | 98.76% |
| `github.com/etcd-io/etcd` | 11 | 0 | 0 | 0.01% | 0 | 0 | 99.84% | 99.84% |
| `github.com/evanw/esbuild` | 6 | 0 | 0 | 0% | 0 | 0 | 99.34% | 99.64% |
| `github.com/facebook/react` | 11 | 11 | 0 | 0.6% | 0 | 0 | 99.74% | 99.74% |
| `github.com/fastapi/fastapi` | 11 | 0 | 0 | 0% | 0 | 0 | 99.64% | 99.77% |
| `github.com/fastlane/fastlane` | 11 | 0 | 0 | 0% | 0 | 0 | 99.68% | 99.72% |
| `github.com/flutter/flutter` | 11 | 0 | 0 | 1.07% | 0 | 0 | 97.38% | 97.88% |
| `github.com/flutter/packages` | 9 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.83% |
| `github.com/fmtlib/fmt` | 11 | 0 | 0 | 0% | 0 | 0 | 98.27% | 99.35% |
| `github.com/gin-gonic/gin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.34% | 99.66% |
| `github.com/gohugoio/hugo` | 11 | 0 | 0 | 0.02% | 0 | 0 | 99.91% | 99.91% |
| `github.com/golangci/golangci-lint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.88% |
| `github.com/google/auto` | 11 | 11 | 0 | 0% | 0 | 0 | 88.3% | 91.67% |
| `github.com/google/benchmark` | 7 | 0 | 0 | 0% | 0 | 0 | 99.51% | 99.69% |
| `github.com/google/error-prone` | 11 | 11 | 0 | 0% | 0 | 0 | 99.5% | 99.84% |
| `github.com/google/googletest` | 11 | 0 | 0 | 0% | 0 | 0 | 94.54% | 99.43% |
| `github.com/google/guava` | 11 | 0 | 0 | 0% | 0 | 0 | 96.95% | 99.45% |
| `github.com/google/re2` | 11 | 11 | 0 | 0% | 0 | 0 | 96.49% | 97.58% |
| `github.com/google/xls` | 11 | 11 | 0 | 0% | 0 | 0 | 99.78% | 99.79% |
| `github.com/gradle/gradle` | 11 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.93% |
| `github.com/grafana/helm-charts` | 11 | 11 | 0 | 0% | 0 | 0 | 99.93% | 99.93% |
| `github.com/grafana/loki` | 11 | 0 | 0 | 0% | 0 | 0 | 99.64% | 99.7% |
| `github.com/grpc/grpc-go` | 11 | 0 | 0 | 0% | 0 | 0 | 98.92% | 99.34% |
| `github.com/hadolint/hadolint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.75% | 99.77% |
| `github.com/hashicorp/terraform` | 11 | 11 | 0 | 1.32% | 0 | 0 | 99.68% | 99.68% |
| `github.com/haskell/cabal` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.95% |
| `github.com/haskell/haskell-language-server` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.82% |
| `github.com/helm/helm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.66% |
| `github.com/honojs/hono` | 11 | 0 | 0 | 0% | 0 | 0 | 99.05% | 99.53% |
| `github.com/hyperium/hyper` | 10 | 0 | 0 | 0% | 0 | 0 | 98.2% | 99.19% |
| `github.com/jekyll/jekyll` | 11 | 0 | 0 | 0.09% | 0 | 0 | 98.44% | 99.05% |
| `github.com/jgm/pandoc` | 10 | 0 | 0 | 0% | 0 | 0 | 97.03% | 99.92% |
| `github.com/koalaman/shellcheck` | 11 | 0 | 0 | 0% | 0 | 0 | 98.48% | 99.24% |
| `github.com/kubernetes/kubernetes` | 3 | 0 | 0 | 0.01% | 0 | 0 | 99.93% | 99.98% |
| `github.com/laravel/framework` | 11 | 0 | 0 | 0% | 0 | 0 | 98.99% | 99.69% |
| `github.com/libuv/libuv` | 11 | 0 | 0 | 0% | 0 | 0 | 99.59% | 99.8% |
| `github.com/luarocks/luarocks` | 11 | 0 | 0 | 0% | 0 | 0 | 99.79% | 99.79% |
| `github.com/meta/buck2` | 11 | 11 | 0 | 0% | 0 | 0 | 99.81% | 99.89% |
| `github.com/microsoft/TypeScript` | 11 | 0 | 0 | 0% | 0 | 0 | 99.49% | 99.49% |
| `github.com/microsoft/playwright` | 11 | 0 | 0 | 0% | 0 | 0 | 98.57% | 99.64% |
| `github.com/mitmproxy/mitmproxy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.76% | 99.8% |
| `github.com/moby/moby` | 11 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.92% |
| `github.com/mockito/mockito` | 11 | 0 | 0 | 0% | 0 | 0 | 99.11% | 99.8% |
| `github.com/mvdan/sh` | 11 | 0 | 0 | 0% | 0 | 0 | 98.89% | 98.89% |
| `github.com/neovim/neovim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.93% |
| `github.com/niri-wm/niri` | 17 | 0 | 0 | 0% | 0 | 0 | 99.34% | 99.75% |
| `github.com/nix-community/home-manager` | 19 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.71% |
| `github.com/nix-community/nix-direnv` | 4 | 0 | 0 | 0.13% | 0 | 0 | 99.56% | 99.72% |
| `github.com/nlohmann/json` | 11 | 0 | 0 | 0% | 0 | 0 | 98.48% | 98.55% |
| `github.com/nvim-telescope/telescope.nvim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.48% | 99.3% |
| `github.com/openai/openai-python` | 11 | 0 | 0 | 0% | 0 | 0 | 99.58% | 99.76% |
| `github.com/opencv/opencv` | 8 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.93% |
| `github.com/openssl/openssl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.85% |
| `github.com/opentofu/opentofu` | 11 | 11 | 0 | 0% | 0 | 0 | 99.62% | 99.63% |
| `github.com/oven-sh/bun` | 11 | 0 | 0 | 0% | 0 | 0 | 99.56% | 99.62% |
| `github.com/pallets/flask` | 7 | 0 | 0 | 0% | 0 | 0 | 97.54% | 98.51% |
| `github.com/pandas-dev/pandas` | 11 | 0 | 0 | 0% | 0 | 0 | 99.63% | 99.73% |
| `github.com/phoenixframework/phoenix` | 11 | 0 | 0 | 0% | 0 | 0 | 95.37% | 99.8% |
| `github.com/phpstan/phpstan` | 11 | 0 | 0 | 0% | 0 | 0 | 99.36% | 99.46% |
| `github.com/pnpm/pnpm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.69% |
| `github.com/prettier/prettier` | 11 | 0 | 0 | 0% | 0 | 0 | 96.5% | 99.12% |
| `github.com/prometheus-community/helm-charts` | 11 | 11 | 0 | 0% | 0 | 0 | 99.93% | 99.93% |
| `github.com/protocolbuffers/protobuf` | 11 | 0 | 0 | 0% | 0 | 0 | 99.56% | 99.45% |
| `github.com/psf/black` | 11 | 0 | 0 | 0% | 0 | 0 | 99.42% | 99.61% |
| `github.com/psf/requests` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.22% |
| `github.com/puma/puma` | 11 | 0 | 0 | 0% | 0 | 0 | 93.9% | 98.82% |
| `github.com/pydantic/pydantic` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.25% |
| `github.com/pytest-dev/pytest` | 11 | 0 | 0 | 0% | 0 | 0 | 99.44% | 99.68% |
| `github.com/python-poetry/poetry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.07% | 99.61% |
| `github.com/qdrant/qdrant` | 11 | 0 | 0 | 0% | 0 | 0 | 99.82% | 99.85% |
| `github.com/rails/rails` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.92% |
| `github.com/redis/redis` | 11 | 0 | 0 | 0% | 0 | 0 | 99.96% | 99.97% |
| `github.com/redisson/redisson` | 11 | 11 | 0 | 0% | 0 | 0 | 99.6% | 99.71% |
| `github.com/rhysd/actionlint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.15% | 99.61% |
| `github.com/rollup/rollup` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.91% |
| `github.com/rrrene/credo` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 96.19% |
| `github.com/rubocop/rubocop` | 11 | 0 | 0 | 0.15% | 0 | 0 | 99.19% | 99.19% |
| `github.com/rust-analyzer/rust-analyzer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.9% |
| `github.com/scikit-learn/scikit-learn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.37% | 99.45% |
| `github.com/sebastianbergmann/phpunit` | 10 | 0 | 0 | 0% | 0 | 0 | 99.61% | 99.61% |
| `github.com/semgrep/semgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.91% |
| `github.com/serde-rs/serde` | 11 | 0 | 0 | 0% | 0 | 0 | 97.96% | 98.58% |
| `github.com/sharkdp/bat` | 11 | 0 | 0 | 0.09% | 0 | 0 | 99.33% | 99.64% |
| `github.com/sharkdp/fd` | 11 | 0 | 0 | 0% | 0 | 0 | 99.04% | 99.49% |
| `github.com/spf13/cobra` | 3 | 0 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/spf13/viper` | 7 | 0 | 0 | 0% | 0 | 0 | 98.56% | 98.88% |
| `github.com/spring-projects/spring-boot` | 10 | 0 | 0 | 0% | 0 | 0 | 99.68% | 99.89% |
| `github.com/spring-projects/spring-framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.36% | 99.28% |
| `github.com/square/okhttp` | 10 | 0 | 0 | 0% | 0 | 0 | 98.47% | 99.62% |
| `github.com/starship/starship` | 11 | 0 | 0 | 0% | 0 | 0 | 98.49% | 99.28% |
| `github.com/stylelint/stylelint` | 11 | 0 | 0 | 0% | 0 | 0 | 93.73% | 99.04% |
| `github.com/sveltejs/svelte` | 11 | 0 | 0 | 0% | 0 | 0 | 98.83% | 99.44% |
| `github.com/swiftlang/swift-format` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.97% |
| `github.com/swiftlang/swift-syntax` | 11 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.79% |
| `github.com/symfony/symfony` | 11 | 0 | 0 | 0% | 0 | 0 | 99.89% | 99.93% |
| `github.com/tailwindlabs/tailwindcss` | 11 | 0 | 0 | 0% | 0 | 0 | 97.27% | 99.02% |
| `github.com/terraform-aws-modules/terraform-aws-vpc` | 10 | 10 | 0 | 0% | 0 | 0 | 98.66% | 99.21% |
| `github.com/tokio-rs/tokio` | 11 | 0 | 0 | 0% | 0 | 0 | 98.78% | 99.59% |
| `github.com/trufflesecurity/trufflehog` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.74% |
| `github.com/uutils/coreutils` | 11 | 0 | 0 | 0% | 0 | 0 | 99.66% | 99.77% |
| `github.com/vapor/vapor` | 11 | 0 | 0 | 0.03% | 0 | 0 | 99.9% | 99.78% |
| `github.com/vercel/next.js` | 11 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.69% |
| `github.com/vitejs/vite` | 11 | 0 | 0 | 0% | 0 | 0 | 97.71% | 98.96% |
| `github.com/vuejs/core` | 11 | 0 | 0 | 0% | 0 | 0 | 96.32% | 99.05% |
| `github.com/withastro/astro` | 11 | 0 | 0 | 0.48% | 0 | 0 | 99.15% | 98.49% |
| `github.com/yarnpkg/berry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.4% | 99.52% |
| `github.com/zigtools/zls` | 11 | 0 | 0 | 0% | 0 | 0 | 98.81% | 99.25% |

注: FN/FP 为诊断视图 (不分 gated/exempt, 看未适配仓离达标多远); 零块/边界为全域口径。
</details>

<details>
<summary>规则 × 仓 命中矩阵 (492 规则) — 命中分布与零命中 (死规则候选)</summary>

| 规则 | 总命中 | 命中仓分布 (top 8) |
| --- | --- | --- |
| `gradle-task-progress-noise` | 120904 | github.com/gradle/gradle (92270), github.com/spring-projects/spring-boot (15755), github.com/spring-projects/spring-framework (4797), github.com/detekt/detekt (3551), github.com/square/okhttp (2393), github.com/mockito/mockito (1542), github.com/diffplug/spotless (559), github.com/google/guava (26) … +1 仓 |
| `cargo-progress-noise` | 56000 | github.com/qdrant/qdrant (9455), github.com/uutils/coreutils (5741), github.com/coreos/rpm-ostree (5205), github.com/meta/buck2 (4885), github.com/dandavison/delta (4567), github.com/rust-analyzer/rust-analyzer (4190), github.com/cachix/devenv (3971), github.com/alacritty/alacritty (3102) … +19 仓 |
| `python-unittest-progress-noise` | 54879 | github.com/rust-analyzer/rust-analyzer (16526), github.com/uutils/coreutils (16526), github.com/meta/buck2 (10373), github.com/BurntSushi/ripgrep (2772), github.com/alacritty/alacritty (2713), github.com/serde-rs/serde (1865), github.com/dandavison/delta (1275), github.com/sharkdp/fd (1064) … +10 仓 |
| `node-test-pass-noise` | 44697 | github.com/withastro/astro (20268), github.com/rollup/rollup (12544), github.com/Alamofire/Alamofire (6596), github.com/commercialhaskell/stack (3116), github.com/hadolint/hadolint (1797), github.com/stylelint/stylelint (370), github.com/pandas-dev/pandas (6) |
| `go-test-progress-noise` | 39962 | github.com/aquasecurity/trivy (18733), github.com/golangci/golangci-lint (12686), github.com/opentofu/opentofu (5962), github.com/gohugoio/hugo (1825), github.com/grpc/grpc-go (268), github.com/spf13/viper (245), github.com/mvdan/sh (125), github.com/helm/helm (62) … +3 仓 |
| `ninja-progress-noise` | 29496 | github.com/opencv/opencv (19792), github.com/neovim/neovim (2726), github.com/libuv/libuv (1968), github.com/bitcoin/bitcoin (815), github.com/catchorg/Catch2 (781), github.com/coreos/rpm-ostree (626), github.com/duckdb/duckdb (574), github.com/swiftlang/swift-format (549) … +12 仓 |
| `ghc-module-progress-noise` | 28194 | github.com/commercialhaskell/stack (14837), github.com/haskell/haskell-language-server (8487), github.com/jgm/pandoc (2705), github.com/haskell/cabal (1661), github.com/hadolint/hadolint (388), github.com/koalaman/shellcheck (116) |
| `cmake-build-progress-noise` | 8488 | github.com/bitcoin/bitcoin (6736), github.com/nlohmann/json (921), github.com/fmtlib/fmt (558), github.com/libuv/libuv (155), github.com/luarocks/luarocks (118) |
| `maven-test-progress-noise` | 6687 | github.com/google/error-prone (6041), github.com/google/guava (536), github.com/google/auto (110) |
| `go-download-noise` | 6317 | github.com/aquasecurity/trivy (1012), github.com/etcd-io/etcd (779), github.com/trufflesecurity/trufflehog (775), github.com/golangci/golangci-lint (743), github.com/gohugoio/hugo (579), github.com/cli/cli (405), github.com/hashicorp/terraform (360), github.com/caddyserver/caddy (348) … +15 仓 |
| `pip-install-progress-noise` | 4310 | github.com/psf/requests (618), github.com/doccano/doccano (487), github.com/psf/black (482), github.com/AvaloniaUI/Avalonia (462), github.com/pydantic/pydantic (343), github.com/google/xls (173), github.com/django/django (129), github.com/prometheus-community/helm-charts (99) … +99 仓 |
| `github-actions-error-annotation` | 3452 | github.com/google/auto (1484), github.com/google/re2 (90), github.com/jekyll/jekyll (90), github.com/python-poetry/poetry (85), github.com/flutter/flutter (66), github.com/helm/helm (65), github.com/google/xls (36), github.com/Alamofire/Alamofire (32) … +139 仓 |
| `credo-result-diff-issue` | 2698 | github.com/rrrene/credo (2698) |
| `github-actions-annotation-substantive` | 2442 | github.com/google/auto (1478), github.com/jekyll/jekyll (84), github.com/google/re2 (82), github.com/python-poetry/poetry (79), github.com/helm/helm (62), github.com/flutter/flutter (58), github.com/google/xls (28), github.com/Alamofire/Alamofire (24) … +91 仓 |
| `make-directory-noise` | 2231 | github.com/coreos/rpm-ostree (1420), github.com/redis/redis (365), github.com/containers/podman (176), github.com/curl/curl (142), github.com/openssl/openssl (44), github.com/luarocks/luarocks (32), github.com/semgrep/semgrep (24), github.com/elixir-lang/elixir (14) … +3 仓 |
| `vitest-pass-noise` | 1774 | github.com/vitejs/vite (1005), github.com/tailwindlabs/tailwindcss (732), github.com/honojs/hono (26), github.com/withastro/astro (10), github.com/anomalyco/opencode (1) |
| `github-actions-runner-version-info` | 1615 | github.com/anomalyco/opencode (19), github.com/niri-wm/niri (19), github.com/nix-community/home-manager (19), github.com/Alamofire/Alamofire (11), github.com/AvaloniaUI/Avalonia (11), github.com/BurntSushi/ripgrep (11), github.com/ClickHouse/ClickHouse (11), github.com/DavidAnson/markdownlint (11) … +142 仓 |
| `javac-compile-error` | 1061 | github.com/google/auto (954), github.com/diffplug/spotless (106), github.com/spring-projects/spring-boot (1) |
| `node-test-fail` | 955 | github.com/withastro/astro (950), github.com/stylelint/stylelint (5) |
| `maven-download-progress-noise` | 818 | github.com/google/guava (588), github.com/google/auto (230) |
| `eslint-stylish-offense` | 392 | github.com/DavidAnson/markdownlint (391), github.com/vercel/next.js (1) |
| `gcc-clang-diagnostic-error` | 190 | github.com/curl/curl (91), github.com/catchorg/Catch2 (45), github.com/haskell/haskell-language-server (15), github.com/haskell/cabal (10), github.com/fmtlib/fmt (8), github.com/google/googletest (7), github.com/koalaman/shellcheck (4), github.com/zigtools/zls (4) … +5 仓 |
| `python-traceback-uncaught-exception` | 175 | github.com/python-poetry/poetry (51), github.com/anomalyco/opencode (29), github.com/google/guava (29), github.com/tailwindlabs/tailwindcss (12), github.com/pytest-dev/pytest (8), github.com/square/okhttp (8), github.com/laravel/framework (6), github.com/mockito/mockito (5) … +12 仓 |
| `rustc-error-tree` | 130 | github.com/serde-rs/serde (96), github.com/alacritty/alacritty (11), github.com/uutils/coreutils (6), github.com/dandavison/delta (5), github.com/tokio-rs/tokio (5), github.com/rust-analyzer/rust-analyzer (3), github.com/coreos/rpm-ostree (2), github.com/niri-wm/niri (1) … +1 仓 |
| `msvc-compiler-error` | 114 | github.com/nlohmann/json (96), github.com/catchorg/Catch2 (6), github.com/google/googletest (6), github.com/curl/curl (4), github.com/protocolbuffers/protobuf (2) |
| `pytest-test-failed` | 105 | github.com/python-poetry/poetry (79), github.com/pandas-dev/pandas (16), github.com/semgrep/semgrep (6), github.com/pytest-dev/pytest (4) |
| `duel-regression` | 96 | github.com/puma/puma (96) |
| `make-target-error` | 94 | github.com/coreos/rpm-ostree (12), github.com/openssl/openssl (10), github.com/containers/podman (9), github.com/luarocks/luarocks (8), github.com/nvim-telescope/telescope.nvim (7), github.com/elixir-lang/elixir (6), github.com/redis/redis (6), github.com/semgrep/semgrep (6) … +15 仓 |
| `playwright-assert-failed` | 92 | github.com/prettier/prettier (64), github.com/microsoft/playwright (24), github.com/meta/buck2 (4) |
| `gradle-test-case-failed` | 91 | github.com/spring-projects/spring-framework (79), github.com/gradle/gradle (12) |
| `pytest-progress-noise` | 89 | github.com/duckdb/duckdb (30), github.com/psf/requests (24), github.com/catchorg/Catch2 (14), github.com/Homebrew/brew (12), github.com/elixir-lang/elixir (7), github.com/pandas-dev/pandas (1), github.com/phoenixframework/phoenix (1) |
| `github-actions-end-action-failure` | 86 | github.com/duckdb/duckdb (7), github.com/microsoft/playwright (7), github.com/spring-projects/spring-framework (7), github.com/jekyll/jekyll (6), github.com/gin-gonic/gin (5), github.com/spring-projects/spring-boot (5), github.com/terraform-aws-modules/terraform-aws-vpc (5), github.com/flutter/packages (4) … +25 仓 |
| `gradle-task-failed` | 79 | github.com/gradle/gradle (45), github.com/spring-projects/spring-framework (13), github.com/detekt/detekt (7), github.com/diffplug/spotless (5), github.com/mockito/mockito (4), github.com/spring-projects/spring-boot (3), github.com/square/okhttp (2) |
| `rust-test-panic` | 70 | github.com/dandavison/delta (29), github.com/uutils/coreutils (18), github.com/serde-rs/serde (8), github.com/sharkdp/fd (5), github.com/BurntSushi/ripgrep (2), github.com/pnpm/pnpm (2), github.com/pydantic/pydantic (2), github.com/qdrant/qdrant (2) … +2 仓 |
| `jest-test-fail` | 67 | github.com/prettier/prettier (38), github.com/vercel/next.js (29) |
| `swift-benchmark-regression` | 66 | github.com/vapor/vapor (66) |
| `ninja-failed` | 57 | github.com/curl/curl (38), github.com/swiftlang/swift-format (7), github.com/catchorg/Catch2 (3), github.com/neovim/neovim (3), github.com/bitcoin/bitcoin (2), github.com/protocolbuffers/protobuf (2), github.com/google/xls (1), github.com/nlohmann/json (1) |
| `ninja-build-stopped` | 55 | github.com/curl/curl (38), github.com/swiftlang/swift-format (7), github.com/catchorg/Catch2 (3), github.com/neovim/neovim (3), github.com/bitcoin/bitcoin (2), github.com/nlohmann/json (1), github.com/protocolbuffers/protobuf (1) |
| `rust-libtest-failed` | 54 | github.com/uutils/coreutils (18), github.com/qdrant/qdrant (15), github.com/serde-rs/serde (8), github.com/sharkdp/fd (5), github.com/BurntSushi/ripgrep (2), github.com/dandavison/delta (2), github.com/rust-analyzer/rust-analyzer (2), github.com/alacritty/alacritty (1) … +1 仓 |
| `gcc-clang-driver-error` | 53 | github.com/curl/curl (32), github.com/luarocks/luarocks (16), github.com/commercialhaskell/stack (4), github.com/fmtlib/fmt (1) |
| `bazel-error` | 51 | github.com/protocolbuffers/protobuf (39), github.com/chipsalliance/verible (7), github.com/google/xls (3), github.com/catchorg/Catch2 (2) |
| `pnpm-elifecycle-exit` | 51 | github.com/withastro/astro (18), github.com/tailwindlabs/tailwindcss (9), github.com/vitejs/vite (8), github.com/sveltejs/svelte (5), github.com/honojs/hono (4), github.com/vuejs/core (4), github.com/vercel/next.js (3) |
| `vitest-test-fail` | 47 | github.com/tailwindlabs/tailwindcss (22), github.com/vitejs/vite (20), github.com/sveltejs/svelte (5) |
| `ld-linker-error` | 46 | github.com/commercialhaskell/stack (28), github.com/curl/curl (10), github.com/haskell/cabal (3), github.com/haskell/haskell-language-server (3), github.com/chipsalliance/verible (2) |
| `git-http-connect-failed` | 44 | github.com/flutter/flutter (9), github.com/meta/buck2 (8), github.com/openai/openai-python (8), github.com/django/django (3), github.com/erlang/otp (3), github.com/pnpm/pnpm (3), github.com/rails/rails (3), github.com/AvaloniaUI/Avalonia (2) … +3 仓 |
| `dependabot-update-errors` | 41 | github.com/doccano/doccano (6), github.com/square/okhttp (6), github.com/phoenixframework/phoenix (5), github.com/cachix/devenv (4), github.com/helm/helm (3), github.com/niri-wm/niri (3), github.com/caddyserver/caddy (2), github.com/google/auto (2) … +7 仓 |
| `go-test-fail` | 40 | github.com/opentofu/opentofu (16), github.com/mvdan/sh (7), github.com/gohugoio/hugo (5), github.com/aquasecurity/trivy (4), github.com/containers/podman (3), github.com/golangci/golangci-lint (3), github.com/grpc/grpc-go (1), github.com/spf13/viper (1) |
| `curl-cli-error` | 39 | github.com/redisson/redisson (20), github.com/anomalyco/opencode (4), github.com/libuv/libuv (4), github.com/bitcoin/bitcoin (2), github.com/luarocks/luarocks (2), github.com/BurntSushi/ripgrep (1), github.com/cli/cli (1), github.com/grafana/loki (1) … +4 仓 |
| `go-test-pkg-fail` | 38 | github.com/opentofu/opentofu (12), github.com/mvdan/sh (7), github.com/gohugoio/hugo (6), github.com/trufflesecurity/trufflehog (6), github.com/aquasecurity/trivy (3), github.com/golangci/golangci-lint (2), github.com/grpc/grpc-go (1), github.com/spf13/viper (1) |
| `pytest-failures-section` | 38 | github.com/pytest-dev/pytest (10), github.com/python-poetry/poetry (8), github.com/semgrep/semgrep (6), github.com/pandas-dev/pandas (5), github.com/psf/requests (5), github.com/mitmproxy/mitmproxy (2), github.com/pydantic/pydantic (2) |
| `rust-libtest-summary-failed` | 38 | github.com/qdrant/qdrant (15), github.com/serde-rs/serde (8), github.com/sharkdp/fd (4), github.com/uutils/coreutils (3), github.com/BurntSushi/ripgrep (2), github.com/dandavison/delta (2), github.com/rust-analyzer/rust-analyzer (2), github.com/alacritty/alacritty (1) … +1 仓 |
| `jest-run-summary` | 37 | github.com/vercel/next.js (20), github.com/prettier/prettier (17) |
| `nix-drv-list-noise` | 37 | github.com/nix-community/home-manager (26), github.com/LnL7/nix-darwin (7), github.com/jgm/pandoc (2), github.com/nix-community/nix-direnv (2) |
| `cargo-could-not-compile` | 35 | github.com/alacritty/alacritty (7), github.com/dandavison/delta (6), github.com/tokio-rs/tokio (5), github.com/coreos/rpm-ostree (4), github.com/rust-analyzer/rust-analyzer (4), github.com/uutils/coreutils (4), github.com/starship/starship (2), github.com/cachix/devenv (1) … +2 仓 |
| `sphinx-linkcheck-broken-link` | 35 | github.com/pytest-dev/pytest (35) |
| `turbo-run-failed` | 35 | github.com/withastro/astro (24), github.com/anomalyco/opencode (6), github.com/tailwindlabs/tailwindcss (3), github.com/vercel/next.js (2) |
| `maven-goal-failed` | 34 | github.com/google/auto (19), github.com/google/error-prone (8), github.com/google/guava (6), github.com/redisson/redisson (1) |
| `apt-fetch-failed` | 31 | github.com/catchorg/Catch2 (20), github.com/niri-wm/niri (5), github.com/koalaman/shellcheck (2), github.com/libuv/libuv (2), github.com/redis/redis (2) |
| `make-prefixed-target-error` | 31 | github.com/nlohmann/json (24), github.com/fmtlib/fmt (6), github.com/uutils/coreutils (1) |
| `pre-commit-hook-failed` | 31 | github.com/fastapi/fastapi (8), github.com/terraform-aws-modules/terraform-aws-vpc (7), github.com/pandas-dev/pandas (4), github.com/psf/black (4), github.com/google/benchmark (3), github.com/psf/requests (3), github.com/haskell/haskell-language-server (2) |
| `git-unified-diff-drift` | 30 | github.com/mitmproxy/mitmproxy (6), github.com/fmtlib/fmt (4), github.com/fastapi/fastapi (3), github.com/oven-sh/bun (3), github.com/swiftlang/swift-syntax (3), github.com/bbernhard/signal-cli-rest-api (2), github.com/microsoft/TypeScript (2), github.com/dtolnay/cxx (1) … +6 仓 |
| `gradle-build-failed` | 30 | github.com/detekt/detekt (8), github.com/mockito/mockito (7), github.com/diffplug/spotless (6), github.com/gradle/gradle (3), github.com/spring-projects/spring-boot (3), github.com/spring-projects/spring-framework (3) |
| `ghc-source-error` | 29 | github.com/haskell/haskell-language-server (15), github.com/haskell/cabal (10), github.com/koalaman/shellcheck (4) |
| `rspec-failure-error` | 27 | github.com/Homebrew/brew (14), github.com/rubocop/rubocop (13) |
| `fileutils-cannot-access` | 26 | github.com/containers/podman (18), github.com/haskell/haskell-language-server (5), github.com/uutils/coreutils (2), github.com/ant-design/ant-design (1) |
| `vitest-run-summary` | 25 | github.com/tailwindlabs/tailwindcss (12), github.com/vitejs/vite (10), github.com/sveltejs/svelte (3) |
| `nvim-test-failure-list-entry` | 22 | github.com/nvim-telescope/telescope.nvim (18), github.com/neovim/neovim (4) |
| `cargo-test-failed-rerun` | 21 | github.com/serde-rs/serde (8), github.com/sharkdp/fd (4), github.com/uutils/coreutils (3), github.com/BurntSushi/ripgrep (2), github.com/dandavison/delta (2), github.com/alacritty/alacritty (1), github.com/rust-analyzer/rust-analyzer (1) |
| `node-uncaught-exception` | 21 | github.com/tailwindlabs/tailwindcss (8), github.com/laravel/framework (6), github.com/pytest-dev/pytest (4), github.com/vuejs/core (3) |
| `github-actions-workflow-gate-echo` | 20 | github.com/scikit-learn/scikit-learn (7), github.com/apache/kafka (4), github.com/grpc/grpc-go (4), github.com/protocolbuffers/protobuf (4), github.com/psf/black (1) |
| `tsc-diagnostic` | 19 | github.com/microsoft/TypeScript (6), github.com/tailwindlabs/tailwindcss (4), github.com/DavidAnson/markdownlint (3), github.com/ant-design/ant-design (3), github.com/honojs/hono (1), github.com/oven-sh/bun (1), github.com/sveltejs/svelte (1) |
| `phpunit-failed-asserting` | 18 | github.com/laravel/framework (10), github.com/composer/composer (6), github.com/phpstan/phpstan (1), github.com/symfony/symfony (1) |
| `phpunit-failure-list-header` | 18 | github.com/laravel/framework (9), github.com/composer/composer (6), github.com/symfony/symfony (2), github.com/phpstan/phpstan (1) |
| `maven-surefire-test-failed` | 17 | github.com/google/error-prone (12), github.com/google/auto (3), github.com/google/guava (2) |
| `ghc-gcc-phase-failure` | 16 | github.com/commercialhaskell/stack (16) |
| `nix-deprecation-warning` | 16 | github.com/DeterminateSystems/nix-installer (13), github.com/DeterminateSystems/magic-nix-cache (3) |
| `xctest-assert-failed` | 16 | github.com/swiftlang/swift-syntax (16) |
| `cabal-structured-error` | 15 | github.com/haskell/haskell-language-server (5), github.com/koalaman/shellcheck (5), github.com/haskell/cabal (2), github.com/jgm/pandoc (2), github.com/hadolint/hadolint (1) |
| `gcc-clang-diagnostic-error-winpath` | 15 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (7) |
| `stack-structured-error` | 15 | github.com/commercialhaskell/stack (11), github.com/haskell/haskell-language-server (2), github.com/jgm/pandoc (2) |
| `swiftc-compile-error` | 15 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (7) |
| `shell-command-not-found` | 14 | github.com/chipsalliance/verible (6), github.com/golangci/golangci-lint (4), github.com/libuv/libuv (2), github.com/cachix/devenv (1), github.com/moby/moby (1) |
| `tox-env-fail` | 14 | github.com/pytest-dev/pytest (8), github.com/pallets/flask (4), github.com/mitmproxy/mitmproxy (2) |
| `nixfmt-fail-on-change` | 13 | github.com/nix-community/home-manager (13) |
| `redis-test-err` | 13 | github.com/redis/redis (13) |
| `treefmt-fail-on-change` | 13 | github.com/nix-community/home-manager (13) |
| `go-http-request-failed` | 12 | github.com/etcd-io/etcd (8), github.com/gohugoio/hugo (3), github.com/trufflesecurity/trufflehog (1) |
| `swift-build-error` | 12 | github.com/vapor/vapor (10), github.com/swiftlang/swift-syntax (2) |
| `eslint-ecosystem-plugin-failed` | 11 | github.com/eslint/eslint (10), github.com/dotnet/roslyn (1) |
| `golangci-lint-issues-summary` | 11 | github.com/caddyserver/caddy (3), github.com/gin-gonic/gin (3), github.com/helm/helm (3), github.com/containers/podman (1), github.com/opentofu/opentofu (1) |
| `maven-surefire-failures-summary` | 11 | github.com/google/error-prone (6), github.com/google/auto (3), github.com/google/guava (2) |
| `tap-test-failed` | 11 | github.com/libuv/libuv (6), github.com/openssl/openssl (4), github.com/nix-community/nix-direnv (1) |
| `zig-build-summary-failed` | 10 | github.com/zigtools/zls (6), github.com/neovim/neovim (4) |
| `docker-build-failed` | 9 | github.com/moby/moby (4), github.com/Homebrew/brew (2), github.com/gohugoio/hugo (2), github.com/mvdan/sh (1) |
| `gotestsum-run-summary` | 9 | github.com/trufflesecurity/trufflehog (3), github.com/grafana/loki (2), github.com/microsoft/TypeScript (2), github.com/moby/moby (2) |
| `mypy-type-error` | 9 | github.com/pandas-dev/pandas (6), github.com/google/benchmark (1), github.com/pallets/flask (1), github.com/psf/black (1) |
| `node-uncaught-source-excerpt` | 9 | github.com/eslint/eslint (3), github.com/vuejs/core (3), github.com/evanw/esbuild (2), github.com/yarnpkg/berry (1) |
| `rust-io-no-such-file` | 9 | github.com/ClickHouse/ClickHouse (6), github.com/dandavison/delta (3) |
| `rustfmt-diff-drift` | 9 | github.com/hyperium/hyper (3), github.com/niri-wm/niri (2), github.com/sharkdp/bat (2), github.com/sharkdp/fd (1), github.com/tokio-rs/tokio (1) |
| `tar-unrecoverable-error` | 9 | github.com/koalaman/shellcheck (5), github.com/BurntSushi/ripgrep (2), github.com/ant-design/ant-design (1), github.com/grafana/loki (1) |
| `xctest-test-case-failed` | 9 | github.com/swiftlang/swift-syntax (9) |
| `zizmor-gate-severity-fail` | 9 | github.com/google/xls (4), github.com/google/re2 (3), github.com/protocolbuffers/protobuf (2) |
| `csc-diagnostic-error` | 8 | github.com/AvaloniaUI/Avalonia (8) |
| `deno-test-failed` | 8 | github.com/denoland/deno (8) |
| `forgejo-actions-job-failed` | 8 | github.com/moby/moby (4), github.com/grpc/grpc-go (2), github.com/haskell/cabal (2) |
| `stack-http-exception-request` | 8 | github.com/commercialhaskell/stack (8) |
| `actionlint-generate-drift` | 7 | github.com/rhysd/actionlint (7) |
| `bun-test-fail` | 7 | github.com/anomalyco/opencode (3), github.com/honojs/hono (2), github.com/oven-sh/bun (2) |
| `cargo-nextest-run-failed` | 7 | github.com/qdrant/qdrant (5), github.com/rust-analyzer/rust-analyzer (1), github.com/tokio-rs/tokio (1) |
| `duckdb-test-failed` | 7 | github.com/duckdb/duckdb (7) |
| `eslint-stylish-summary` | 7 | github.com/DavidAnson/markdownlint (3), github.com/eslint/eslint (3), github.com/vercel/next.js (1) |
| `kotlinc-compile-error` | 7 | github.com/detekt/detekt (7) |
| `npm-network-error` | 7 | github.com/evanw/esbuild (7) |
| `phpstan-error-table` | 7 | github.com/phpstan/phpstan (7) |
| `phpunit-failures-banner` | 7 | github.com/laravel/framework (6), github.com/phpstan/phpstan (1) |
| `playwright-failed-test-header` | 7 | github.com/microsoft/playwright (7) |
| `rspec-rerun-command` | 7 | github.com/rubocop/rubocop (4), github.com/fastlane/fastlane (3) |
| `cargo-msrv-unsupported` | 6 | github.com/niri-wm/niri (6) |
| `check-spelling-unrecognized-words` | 6 | github.com/jekyll/jekyll (6) |
| `codeql-action-job-status-failure` | 6 | github.com/diffplug/spotless (2), github.com/openai/openai-python (1), github.com/opencv/opencv (1), github.com/redisson/redisson (1), github.com/vapor/vapor (1) |
| `node-test-fail-plain` | 6 | github.com/DavidAnson/markdownlint (6) |
| `npm-run-all-task-exit-error` | 6 | github.com/DavidAnson/markdownlint (5), github.com/rollup/rollup (1) |
| `trivy-vuln-found` | 6 | github.com/gin-gonic/gin (5), github.com/aquasecurity/trivy (1) |
| `cabal-testsuite-unexpected-fail` | 5 | github.com/haskell/cabal (5) |
| `commit-lint-violation` | 5 | github.com/JetBrains/Exposed (5) |
| `goreleaser-pipe-timeout` | 5 | github.com/aquasecurity/trivy (5) |
| `msbuild-build-failed` | 5 | github.com/AvaloniaUI/Avalonia (4), github.com/containers/podman (1) |
| `mypy-found-errors` | 5 | github.com/pandas-dev/pandas (2), github.com/google/benchmark (1), github.com/pallets/flask (1), github.com/psf/black (1) |
| `nix-cannot-build-drv` | 5 | github.com/jgm/pandoc (5) |
| `pnpm-error-tree` | 5 | github.com/vuejs/core (5) |
| `rubocop-self-lint-failed` | 5 | github.com/rubocop/rubocop (5) |
| `ruff-found-errors` | 5 | github.com/withastro/astro (2), github.com/bitcoin/bitcoin (1), github.com/google/benchmark (1), github.com/honojs/hono (1) |
| `antora-fatal` | 4 | github.com/spring-projects/spring-boot (3), github.com/spring-projects/spring-framework (1) |
| `corepack-fetch-http-error` | 4 | github.com/dotnet/aspnetcore (4) |
| `exunit-failed-summary` | 4 | github.com/elixir-lang/elixir (4) |
| `exunit-failure-entry` | 4 | github.com/elixir-lang/elixir (4) |
| `fastlane-finished-with-errors` | 4 | github.com/fastlane/fastlane (4) |
| `gh-api-non-json-response` | 4 | github.com/ClickHouse/ClickHouse (4) |
| `git-fetch-ref-not-found` | 4 | github.com/DeterminateSystems/nix-installer (1), github.com/dotnet/aspnetcore (1), github.com/pandas-dev/pandas (1), github.com/vapor/vapor (1) |
| `gradle-test-summary-failed` | 4 | github.com/gradle/gradle (2), github.com/spring-projects/spring-framework (2) |
| `muffet-link-error` | 4 | github.com/phpstan/phpstan (4) |
| `nix-activation-conflict` | 4 | github.com/LnL7/nix-darwin (4) |
| `nix-eval-error-tree` | 4 | github.com/LnL7/nix-darwin (2), github.com/jgm/pandoc (2) |
| `nvim-test-assertion-detail` | 4 | github.com/neovim/neovim (4) |
| `php-fatal-error-prefixed` | 4 | github.com/dotnet/aspnetcore (4) |
| `phpstan-found-errors` | 4 | github.com/phpstan/phpstan (4) |
| `praktika-job-fail` | 4 | github.com/ClickHouse/ClickHouse (4) |
| `praktika-run-failed` | 4 | github.com/ClickHouse/ClickHouse (4) |
| `ruby-uncaught-exception` | 4 | github.com/Homebrew/brew (4) |
| `wait-on-check-conclusion-not-allowed` | 4 | github.com/flutter/packages (4) |
| `zig-compile-error` | 4 | github.com/zigtools/zls (4) |
| `bazel-bazelisk-download-failed` | 3 | github.com/dtolnay/cxx (1), github.com/google/benchmark (1), github.com/google/googletest (1) |
| `bun-script-exit-fail` | 3 | github.com/anomalyco/opencode (3) |
| `cargo-build-script-failed` | 3 | github.com/denoland/deno (1), github.com/dtolnay/cxx (1), github.com/rollup/rollup (1) |
| `cargo-deny-lint-error` | 3 | github.com/tokio-rs/tokio (3) |
| `cmake-configure-error` | 3 | github.com/google/re2 (1), github.com/neovim/neovim (1), github.com/swiftlang/swift-format (1) |
| `ctest-tests-failed-list` | 3 | github.com/bitcoin/bitcoin (1), github.com/fmtlib/fmt (1), github.com/libuv/libuv (1) |
| `deno-fmt-not-formatted` | 3 | github.com/starship/starship (3) |
| `deno-ts-diagnostic` | 3 | github.com/honojs/hono (3) |
| `fileutils-checksum-no-such-file` | 3 | github.com/BurntSushi/ripgrep (3) |
| `gh-api-http-reason-error` | 3 | github.com/elixir-lang/elixir (3) |
| `git-merge-conflict` | 3 | github.com/openssl/openssl (3) |
| `just-recipe-fail` | 3 | github.com/pnpm/pnpm (3) |
| `node-command-failed-exit` | 3 | github.com/swiftlang/swift-syntax (3) |
| `podman-image-copy-failed` | 3 | github.com/rails/rails (3) |
| `powershell-error-record` | 3 | github.com/containers/podman (1), github.com/denoland/deno (1), github.com/dotnet/aspnetcore (1) |
| `pytest-conftest-import-error` | 3 | github.com/pallets/flask (3) |
| `size-limit-exceeded` | 3 | github.com/ant-design/ant-design (3) |
| `zizmor-audit-error` | 3 | github.com/tokio-rs/tokio (3) |
| `apt-error-package-not-found` | 2 | github.com/google/re2 (2) |
| `bazel-test-target-failed` | 2 | github.com/google/xls (2) |
| `cargo-deny-cargo-invocation-failed` | 2 | github.com/starship/starship (2) |
| `cargo-dep-source-load-failed` | 2 | github.com/starship/starship (2) |
| `cargo-manifest-load-failed` | 2 | github.com/niri-wm/niri (2) |
| `ctest-test-failed` | 2 | github.com/fmtlib/fmt (1), github.com/libuv/libuv (1) |
| `esbuild-build-failed` | 2 | github.com/prettier/prettier (2) |
| `fastlane-exit-status` | 2 | github.com/fastlane/fastlane (2) |
| `gh-api-validation-failed` | 2 | github.com/elixir-lang/elixir (2) |
| `gh-graphql-error` | 2 | github.com/prometheus-community/helm-charts (2) |
| `git-am-apply-failed` | 2 | github.com/openssl/openssl (2) |
| `git-http-access-denied` | 2 | github.com/openssl/openssl (2) |
| `git-push-auth-failed` | 2 | github.com/opencv/opencv (2) |
| `git-ssh-remote-read-failed` | 2 | github.com/haskell/cabal (2) |
| `go-mod-tidy-diff` | 2 | github.com/helm/helm (2) |
| `maven-wrapper-main-missing` | 2 | github.com/google/guava (2) |
| `minitest-failure-report` | 2 | github.com/puma/puma (2) |
| `minitest-run-summary` | 2 | github.com/puma/puma (2) |
| `mix-error` | 2 | github.com/rrrene/credo (2) |
| `node-test-snapshot-assert-fail` | 2 | github.com/DavidAnson/markdownlint (2) |
| `npm-run-all-failed-tasks` | 2 | github.com/microsoft/TypeScript (2) |
| `oxlint-found-errors` | 2 | github.com/oven-sh/bun (2) |
| `phing-build-failed` | 2 | github.com/dtolnay/cxx (2) |
| `redis-server-bugreport` | 2 | github.com/redis/redis (2) |
| `redis-test-exception` | 2 | github.com/redis/redis (2) |
| `sccache-server-startup-timeout` | 2 | github.com/google/googletest (2) |
| `stack-subprocess-exit-failure` | 2 | github.com/commercialhaskell/stack (2) |
| `swift-docc-compile-failed` | 2 | github.com/swiftlang/swift-syntax (2) |
| `systemd-ci-unit-fail` | 2 | github.com/moby/moby (2) |
| `zig-build-command-failed` | 2 | github.com/zigtools/zls (2) |
| `apt-unable-to-locate-package` | 1 | github.com/koalaman/shellcheck (1) |
| `bazel-loading-phase-error` | 1 | github.com/protocolbuffers/protobuf (1) |
| `bitcoin-lint-check-failure` | 1 | github.com/bitcoin/bitcoin (1) |
| `cabal-changelog-validation-failed` | 1 | github.com/haskell/cabal (1) |
| `cargo-build-warnings-denied` | 1 | github.com/starship/starship (1) |
| `cargo-deny-check-summary` | 1 | github.com/tokio-rs/tokio (1) |
| `cargo-no-matching-package` | 1 | github.com/starship/starship (1) |
| `commit-lint-msg-overlong-line` | 1 | github.com/jgm/pandoc (1) |
| `copilot-cli-error` | 1 | github.com/dotnet/aspnetcore (1) |
| `copilot-harness-attempt-failed` | 1 | github.com/dotnet/aspnetcore (1) |
| `coverage-fail-under` | 1 | github.com/fastapi/fastapi (1) |
| `credo-strict-suggestions` | 1 | github.com/rrrene/credo (1) |
| `curl-runtests-test-part-failed` | 1 | github.com/curl/curl (1) |
| `curl-runtests-testfail` | 1 | github.com/curl/curl (1) |
| `docker-registry-pull-failed` | 1 | github.com/helm/helm (1) |
| `dotnet-nuget-push-timeout` | 1 | github.com/AvaloniaUI/Avalonia (1) |
| `fileutils-find-no-such-file` | 1 | github.com/dotnet/roslyn (1) |
| `gh-actions-lock-token-not-found` | 1 | github.com/LnL7/nix-darwin (1) |
| `gh-cli-error` | 1 | github.com/apache/kafka (1) |
| `git-push-rejected` | 1 | github.com/laravel/framework (1) |
| `go-compile-error` | 1 | github.com/caddyserver/caddy (1) |
| `go-inconsistent-vendoring` | 1 | github.com/containers/podman (1) |
| `go-runtime-panic` | 1 | github.com/google/googletest (1) |
| `gofmt-diff` | 1 | github.com/grpc/grpc-go (1) |
| `goreleaser-release-failed` | 1 | github.com/trufflesecurity/trufflehog (1) |
| `grafana-backport-failed` | 1 | github.com/grafana/loki (1) |
| `linkinator-broken-links` | 1 | github.com/DavidAnson/markdownlint (1) |
| `lintcommit-invalid-message` | 1 | github.com/neovim/neovim (1) |
| `mdl-finding` | 1 | github.com/openssl/openssl (1) |
| `node-unhandled-error-event` | 1 | github.com/spring-projects/spring-boot (1) |
| `npm-invalid-dist-tag` | 1 | github.com/honojs/hono (1) |
| `pip-build-metadata-error` | 1 | github.com/google/re2 (1) |
| `pip-install-error` | 1 | github.com/curl/curl (1) |
| `playwright-no-report-files` | 1 | github.com/microsoft/playwright (1) |
| `prettier-check-drift` | 1 | github.com/tailwindlabs/tailwindcss (1) |
| `redis-cli-could-not-connect` | 1 | github.com/laravel/framework (1) |
| `rsync-error` | 1 | github.com/spring-projects/spring-framework (1) |
| `rustup-download-failed` | 1 | github.com/sharkdp/fd (1) |
| `sdkmanager-package-prepare-failed` | 1 | github.com/square/okhttp (1) |
| `semgrep-findings` | 1 | github.com/withastro/astro (1) |
| `shellcheck-finding` | 1 | github.com/hadolint/hadolint (1) |
| `unzip-cannot-find-zipfile-directory` | 1 | github.com/symfony/symfony (1) |
| `verify-pr-title-invalid` | 1 | github.com/aquasecurity/trivy (1) |
| `zizmor-fatal-no-audit` | 1 | github.com/neovim/neovim (1) |
| `actionlint-shellcheck-issue` | 0 |  |
| `api-extractor-semantic-error` | 0 |  |
| `apt-error-fetch-failed` | 0 |  |
| `apt-held-broken-packages` | 0 |  |
| `apt-package-unavailable` | 0 |  |
| `apt-subprocess-error` | 0 |  |
| `autoconf-configure-error` | 0 |  |
| `bazel-undeclared-target-option` | 0 |  |
| `bitcoin-fuzz-target-failure` | 0 |  |
| `bitcoin-qa-assets-download-failed` | 0 |  |
| `black-would-reformat` | 0 |  |
| `box-requirements-not-ready` | 0 |  |
| `bun-errno-fatal` | 0 |  |
| `bun-error-json` | 0 |  |
| `bun-install-download-fail` | 0 |  |
| `bundler-lockfile-missing-frozen` | 0 |  |
| `busted-htest-error-entry` | 0 |  |
| `busted-htest-failed-test-entry` | 0 |  |
| `busted-htest-failure-banner` | 0 |  |
| `cabal-build-failed` | 0 |  |
| `cabal-changelog-parse-failed` | 0 |  |
| `cabal-changelog-yaml-parse-exception` | 0 |  |
| `cabal-update-unexpected-response` | 0 |  |
| `cargo-cooldowns-violation` | 0 |  |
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
| `cloudflare-apierror-box` | 0 |  |
| `cloudflare-wrangler-error-box` | 0 |  |
| `cloudflare-wrangler-strict-abort` | 0 |  |
| `cmake-dev-warning-error` | 0 |  |
| `cmakelint-violation` | 0 |  |
| `cocoon-wait-for-tests-failed` | 0 |  |
| `codecov-upload-failed` | 0 |  |
| `codeowners-validator-checks-failed` | 0 |  |
| `composer-missing-composer-json` | 0 |  |
| `composer-repo-download-fail` | 0 |  |
| `copilot-cli-no-platform-package` | 0 |  |
| `copilot-harness-model-alias-failed` | 0 |  |
| `copilot-quota-exhausted` | 0 |  |
| `copilot-review-worker-verification-failed` | 0 |  |
| `copilot-session-model-rate-limit` | 0 |  |
| `copilot-session-transcript-missing` | 0 |  |
| `cspell-issues-found` | 0 |  |
| `curl-linkcheck-missing-url` | 0 |  |
| `docker-daemon-connect-failed` | 0 |  |
| `docker-failed-request` | 0 |  |
| `docker-failed-to-copy` | 0 |  |
| `docusaurus-bundle-error` | 0 |  |
| `dotnet-nuget-restore-error` | 0 |  |
| `dotnet-unhandled-exception` | 0 |  |
| `dpkg-error-processing` | 0 |  |
| `dpkg-unrecoverable-fatal-error` | 0 |  |
| `duckdb-batch-retries-exhausted` | 0 |  |
| `duckdb-plan-cost-regression` | 0 |  |
| `duckdb-ran-tests-incomplete` | 0 |  |
| `duel-regressed-summary` | 0 |  |
| `ecosystem-analyzer-new-project-failures` | 0 |  |
| `emmylua-diagnostic` | 0 |  |
| `erlang-signal-stack-failed` | 0 |  |
| `esbuild-js-api-tests-failed` | 0 |  |
| `escript-exception` | 0 |  |
| `eslint-cli-fatal-error` | 0 |  |
| `eslint-offense-line` | 0 |  |
| `fastlane-itms-probe-failed` | 0 |  |
| `fileutils-cp-usage-error` | 0 |  |
| `flake8-violation` | 0 |  |
| `flutter-bots-command-failed` | 0 |  |
| `flutter-bots-error-box` | 0 |  |
| `forgejo-actions-poll-noise` | 0 |  |
| `forgejo-actions-runner-version-info` | 0 |  |
| `freebsd-rtld-shared-object-missing` | 0 |  |
| `gh-api-empty-json-response` | 0 |  |
| `gh-api-http-error` | 0 |  |
| `gh-api-http-server-error` | 0 |  |
| `gh-api-integration-error` | 0 |  |
| `gh-api-non-200-status` | 0 |  |
| `gh-attestation-remote-image-fetch-failed` | 0 |  |
| `gh-pr-create-already-exists` | 0 |  |
| `gh-release-verify-tag-missing` | 0 |  |
| `gha-mjolnir-issue-close-failed` | 0 |  |
| `ghc-commit-buffer-encoding-error` | 0 |  |
| `ghcup-install-and-set-failed` | 0 |  |
| `git-checkout-local-changes` | 0 |  |
| `git-fatal-invalid-commit-name` | 0 |  |
| `git-pkgs-lookup-error` | 0 |  |
| `github-actions-cache-not-found` | 0 |  |
| `github-actions-checkout-ref-mismatch` | 0 |  |
| `github-actions-raw-error-command` | 0 |  |
| `gitleaks-leaks-found` | 0 |  |
| `go-fix-diff` | 0 |  |
| `go-mod-fetch-error` | 0 |  |
| `go-mod-gosum-missing` | 0 |  |
| `go-mod-parse-error` | 0 |  |
| `go-mod-updates-needed` | 0 |  |
| `go-mod-verify-failed` | 0 |  |
| `go-test-compile-error` | 0 |  |
| `go-toolchain-mismatch` | 0 |  |
| `golangci-lint-config-invalid` | 0 |  |
| `gotestfmt-test-fail` | 0 |  |
| `gotmplfmt-diff` | 0 |  |
| `govulncheck-loading-packages-err` | 0 |  |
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
| `logrus-fatal` | 0 |  |
| `mage-drift-gate-echo` | 0 |  |
| `mastodon-github-action-post-error` | 0 |  |
| `meson-subproject-not-buildable` | 0 |  |
| `mkdocs-strict-mode-abort` | 0 |  |
| `mocha-test-fail` | 0 |  |
| `mordant-findings-over-baseline` | 0 |  |
| `mport-fetch-error` | 0 |  |
| `msvc-linker-error` | 0 |  |
| `nim-segv` | 0 |  |
| `nix-build-failed` | 0 |  |
| `nix-buildenv-collision` | 0 |  |
| `nix-download-failed` | 0 |  |
| `nix-eval-missing-store-path` | 0 |  |
| `nix-experimental-feature-disabled` | 0 |  |
| `nix-fetch-input-noise` | 0 |  |
| `nix-flake-attr-missing` | 0 |  |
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
| `npm-tlog-entry-error` | 0 |  |
| `nvim-test-run-fail` | 0 |  |
| `octokit-request-error` | 0 |  |
| `opencv-build-warnings-counted` | 0 |  |
| `opencv-dnn-test-error` | 0 |  |
| `openssl-configure-failed` | 0 |  |
| `pacman-retrieve-failed` | 0 |  |
| `php-fatal-error` | 0 |  |
| `php-fatal-out-of-memory` | 0 |  |
| `phpstan-invalid-configuration` | 0 |  |
| `phpunit-compact-error-entry` | 0 |  |
| `phpunit-fatal-error-during-test` | 0 |  |
| `phpunit-php-version-mismatch` | 0 |  |
| `pkgin-could-not-fetch` | 0 |  |
| `pkgin-download-error` | 0 |  |
| `playwright-missing-browser-deps` | 0 |  |
| `playwright-progress-noise` | 0 |  |
| `plenary-test-fail` | 0 |  |
| `plenary-tests-failed` | 0 |  |
| `pnpm-audit-vulnerability` | 0 |  |
| `pnpm-error-code-bracketed` | 0 |  |
| `powershell-cim-object-not-found` | 0 |  |
| `powershell-fully-qualified-error-id` | 0 |  |
| `powershell-method-invocation-exception` | 0 |  |
| `proselint-finding` | 0 |  |
| `puppeteer-browser-download-failed` | 0 |  |
| `pyanalyze-error-findings` | 0 |  |
| `pyright-error-summary` | 0 |  |
| `pyright-type-error` | 0 |  |
| `pyspelling-check-failed` | 0 |  |
| `python-argparse-expected-argument` | 0 |  |
| `python-argparse-missing-required-args` | 0 |  |
| `python-logging-critical-message` | 0 |  |
| `python-traceback-warning-as-error` | 0 |  |
| `python-unittest-fail` | 0 |  |
| `qunit-headless-chrome-failed` | 0 |  |
| `redis-cli-cluster-node-error` | 0 |  |
| `ruby-errno-exception` | 0 |  |
| `ruby-name-error` | 0 |  |
| `rubygems-repush-not-allowed` | 0 |  |
| `rust-error-timestamped` | 0 |  |
| `rust-panic-abort-nonunwinding` | 0 |  |
| `rust-test-panic-timestamped` | 0 |  |
| `rustc-doc-failed` | 0 |  |
| `scorecard-action-error` | 0 |  |
| `scorecard-action-signing-error` | 0 |  |
| `sde-execve-failed` | 0 |  |
| `semgrep-invalid-api-key` | 0 |  |
| `semgrep-scan-start-failed` | 0 |  |
| `shell-bash-unbound-variable` | 0 |  |
| `shell-bus-error` | 0 |  |
| `shell-cp-usage-error` | 0 |  |
| `shell-segmentation-fault` | 0 |  |
| `signtool-error` | 0 |  |
| `sorbet-error` | 0 |  |
| `sphinx-build-problems` | 0 |  |
| `sst-concurrent-lock` | 0 |  |
| `sst-unexpected-error` | 0 |  |
| `stack-hackage-verification-error` | 0 |  |
| `swift-api-digester-breaking-change` | 0 |  |
| `swift-fatal-error` | 0 |  |
| `swift-testing-runner-crash` | 0 |  |
| `swift-testing-test-failed` | 0 |  |
| `swift-tools-version-mismatch` | 0 |  |
| `tap-render-fail` | 0 |  |
| `taplo-fmt-check-not-formatted` | 0 |  |
| `tar-exiting-failure-status` | 0 |  |
| `tombi-lint-failed` | 0 |  |
| `trivy-misconf-failures` | 0 |  |
| `trufflehog-secret-found` | 0 |  |
| `trufflehog-unverified-secret` | 0 |  |
| `typos-correction-error` | 0 |  |
| `utoo-dependency-resolution-failed` | 0 |  |
| `utoo-install-download-failed` | 0 |  |
| `uv-require-hashes-unpinned` | 0 |  |
| `vale-alert-line` | 0 |  |
| `vite-plus-runtime-download-failed` | 0 |  |
| `wait-on-check-never-run` | 0 |  |
| `warp-out-of-credits` | 0 |  |
| `webpack-hook-error` | 0 |  |
| `winget-releaser-token-invalid` | 0 |  |
| `xmllint-parser-error` | 0 |  |
| `xunit-assert-failure` | 0 |  |
| `yarn-berry-error` | 0 |  |
| `yum-repo-unavailable` | 0 |  |
| `zizmor-findings-summary` | 0 |  |

零命中规则 (249 条, dead_rules 候选 — 语料未覆盖的工具或正则失效):
- `actionlint-shellcheck-issue`
- `api-extractor-semantic-error`
- `apt-error-fetch-failed`
- `apt-held-broken-packages`
- `apt-package-unavailable`
- `apt-subprocess-error`
- `autoconf-configure-error`
- `bazel-undeclared-target-option`
- `bitcoin-fuzz-target-failure`
- `bitcoin-qa-assets-download-failed`
- `black-would-reformat`
- `box-requirements-not-ready`
- `bun-errno-fatal`
- `bun-error-json`
- `bun-install-download-fail`
- `bundler-lockfile-missing-frozen`
- `busted-htest-error-entry`
- `busted-htest-failed-test-entry`
- `busted-htest-failure-banner`
- `cabal-build-failed`
- `cabal-changelog-parse-failed`
- `cabal-changelog-yaml-parse-exception`
- `cabal-update-unexpected-response`
- `cargo-cooldowns-violation`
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
- `cloudflare-apierror-box`
- `cloudflare-wrangler-error-box`
- `cloudflare-wrangler-strict-abort`
- `cmake-dev-warning-error`
- `cmakelint-violation`
- `cocoon-wait-for-tests-failed`
- `codecov-upload-failed`
- `codeowners-validator-checks-failed`
- `composer-missing-composer-json`
- `composer-repo-download-fail`
- `copilot-cli-no-platform-package`
- `copilot-harness-model-alias-failed`
- `copilot-quota-exhausted`
- `copilot-review-worker-verification-failed`
- `copilot-session-model-rate-limit`
- `copilot-session-transcript-missing`
- `cspell-issues-found`
- `curl-linkcheck-missing-url`
- `docker-daemon-connect-failed`
- `docker-failed-request`
- `docker-failed-to-copy`
- `docusaurus-bundle-error`
- `dotnet-nuget-restore-error`
- `dotnet-unhandled-exception`
- `dpkg-error-processing`
- `dpkg-unrecoverable-fatal-error`
- `duckdb-batch-retries-exhausted`
- `duckdb-plan-cost-regression`
- `duckdb-ran-tests-incomplete`
- `duel-regressed-summary`
- `ecosystem-analyzer-new-project-failures`
- `emmylua-diagnostic`
- `erlang-signal-stack-failed`
- `esbuild-js-api-tests-failed`
- `escript-exception`
- `eslint-cli-fatal-error`
- `eslint-offense-line`
- `fastlane-itms-probe-failed`
- `fileutils-cp-usage-error`
- `flake8-violation`
- `flutter-bots-command-failed`
- `flutter-bots-error-box`
- `forgejo-actions-poll-noise`
- `forgejo-actions-runner-version-info`
- `freebsd-rtld-shared-object-missing`
- `gh-api-empty-json-response`
- `gh-api-http-error`
- `gh-api-http-server-error`
- `gh-api-integration-error`
- `gh-api-non-200-status`
- `gh-attestation-remote-image-fetch-failed`
- `gh-pr-create-already-exists`
- `gh-release-verify-tag-missing`
- `gha-mjolnir-issue-close-failed`
- `ghc-commit-buffer-encoding-error`
- `ghcup-install-and-set-failed`
- `git-checkout-local-changes`
- `git-fatal-invalid-commit-name`
- `git-pkgs-lookup-error`
- `github-actions-cache-not-found`
- `github-actions-checkout-ref-mismatch`
- `github-actions-raw-error-command`
- `gitleaks-leaks-found`
- `go-fix-diff`
- `go-mod-fetch-error`
- `go-mod-gosum-missing`
- `go-mod-parse-error`
- `go-mod-updates-needed`
- `go-mod-verify-failed`
- `go-test-compile-error`
- `go-toolchain-mismatch`
- `golangci-lint-config-invalid`
- `gotestfmt-test-fail`
- `gotmplfmt-diff`
- `govulncheck-loading-packages-err`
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
- `logrus-fatal`
- `mage-drift-gate-echo`
- `mastodon-github-action-post-error`
- `meson-subproject-not-buildable`
- `mkdocs-strict-mode-abort`
- `mocha-test-fail`
- `mordant-findings-over-baseline`
- `mport-fetch-error`
- `msvc-linker-error`
- `nim-segv`
- `nix-build-failed`
- `nix-buildenv-collision`
- `nix-download-failed`
- `nix-eval-missing-store-path`
- `nix-experimental-feature-disabled`
- `nix-fetch-input-noise`
- `nix-flake-attr-missing`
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
- `npm-tlog-entry-error`
- `nvim-test-run-fail`
- `octokit-request-error`
- `opencv-build-warnings-counted`
- `opencv-dnn-test-error`
- `openssl-configure-failed`
- `pacman-retrieve-failed`
- `php-fatal-error`
- `php-fatal-out-of-memory`
- `phpstan-invalid-configuration`
- `phpunit-compact-error-entry`
- `phpunit-fatal-error-during-test`
- `phpunit-php-version-mismatch`
- `pkgin-could-not-fetch`
- `pkgin-download-error`
- `playwright-missing-browser-deps`
- `playwright-progress-noise`
- `plenary-test-fail`
- `plenary-tests-failed`
- `pnpm-audit-vulnerability`
- `pnpm-error-code-bracketed`
- `powershell-cim-object-not-found`
- `powershell-fully-qualified-error-id`
- `powershell-method-invocation-exception`
- `proselint-finding`
- `puppeteer-browser-download-failed`
- `pyanalyze-error-findings`
- `pyright-error-summary`
- `pyright-type-error`
- `pyspelling-check-failed`
- `python-argparse-expected-argument`
- `python-argparse-missing-required-args`
- `python-logging-critical-message`
- `python-traceback-warning-as-error`
- `python-unittest-fail`
- `qunit-headless-chrome-failed`
- `redis-cli-cluster-node-error`
- `ruby-errno-exception`
- `ruby-name-error`
- `rubygems-repush-not-allowed`
- `rust-error-timestamped`
- `rust-panic-abort-nonunwinding`
- `rust-test-panic-timestamped`
- `rustc-doc-failed`
- `scorecard-action-error`
- `scorecard-action-signing-error`
- `sde-execve-failed`
- `semgrep-invalid-api-key`
- `semgrep-scan-start-failed`
- `shell-bash-unbound-variable`
- `shell-bus-error`
- `shell-cp-usage-error`
- `shell-segmentation-fault`
- `signtool-error`
- `sorbet-error`
- `sphinx-build-problems`
- `sst-concurrent-lock`
- `sst-unexpected-error`
- `stack-hackage-verification-error`
- `swift-api-digester-breaking-change`
- `swift-fatal-error`
- `swift-testing-runner-crash`
- `swift-testing-test-failed`
- `swift-tools-version-mismatch`
- `tap-render-fail`
- `taplo-fmt-check-not-formatted`
- `tar-exiting-failure-status`
- `tombi-lint-failed`
- `trivy-misconf-failures`
- `trufflehog-secret-found`
- `trufflehog-unverified-secret`
- `typos-correction-error`
- `utoo-dependency-resolution-failed`
- `utoo-install-download-failed`
- `uv-require-hashes-unpinned`
- `vale-alert-line`
- `vite-plus-runtime-download-failed`
- `wait-on-check-never-run`
- `warp-out-of-credits`
- `webpack-hook-error`
- `winget-releaser-token-invalid`
- `xmllint-parser-error`
- `xunit-assert-failure`
- `yarn-berry-error`
- `yum-repo-unavailable`
- `zizmor-findings-summary`

总命中口径 = signal fragment ∪ noise 剔除区块, 全样本域 (liveness)。
</details>
