# log-skimmer 回测报告 (每周自动刷新)

- 时点: 2026-12-26 · verdict: **pass** · 引擎 `0efc7e7` · 规则 `51907d6` · 语料 `7de2c4b`
- 运行记录: https://github.com/luochen1990/log-skimmer-rules/actions/runs/51934572344 · 消费方: README 徽章 — 本文件即其数据源, 勿手工编辑
- 规则 bundle: rules-bundle.json (531 规则) — userscript 消费源 (README §5)

## 判定: ✅ PASS

- 对比模式: dual-run compare

语料集漂移 (非违例, 人工核对):
- github.com/ClickHouse/ClickHouse: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/bitnami/charts: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/curl/curl: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/microsoft/playwright: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/psf/black: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/rails/rails: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/yarnpkg/berry: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent

## gated 组 (断言面)

| 样本 | FN | FP率 | FP行 | 零块 | 边界违例 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1334 | 0 | 0.01% | 54 | 0 | 0 | 98.5% | 99.58% |

## exempt 组 (报告面, 不进断言 — 豁免余量 = 逐仓适配进度)

豁免样本 252 对 / 豁免仓 24 个 (sidecar gate_exempt: true)。

| 样本 | FN(镜像) | FP率(镜像) | 零块(镜像) | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- |
| 250 | 1 | 0.02% | 0 | 99.39% | 99.71% |

## 规则健康档案

- 诊断覆盖率: 1037/1138 = 91.12% (含 ≥1 非 restating/trivial 失败块的失败族样本 — FN 保证有块, 覆盖保证块由内容决定)
- 分级: trivial (原 restating) 1 (结论复述安全网) / diagnostic 221 (内容决定, 计覆盖) / boundary 5 (断裂带, 人工审)
- 完整健康表 (PPV/Wilson/lift/spec/intent 核对): [reports 分支 rules-health.md](https://github.com/luochen1990/log-skimmer-rules/blob/reports/rules-health.md)

<details>
<summary>逐仓分解 (150 仓) — 样本/豁免/FN/FP/零块/压缩率</summary>

| repo | 样本 | 豁免 | FN | FP率 | 零块 | 边界 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `github.com/Alamofire/Alamofire` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.8% |
| `github.com/AvaloniaUI/Avalonia` | 11 | 0 | 0 | 0.29% | 0 | 0 | 98.81% | 99.42% |
| `github.com/BurntSushi/ripgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.49% | 99.62% |
| `github.com/ClickHouse/ClickHouse` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.97% |
| `github.com/DavidAnson/markdownlint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.34% | 98.04% |
| `github.com/DeterminateSystems/magic-nix-cache` | 9 | 9 | 0 | 0.11% | 0 | 0 | 99.51% | 99.6% |
| `github.com/DeterminateSystems/nix-installer` | 11 | 11 | 0 | 0% | 0 | 0 | 99.87% | 99.84% |
| `github.com/Homebrew/brew` | 11 | 0 | 0 | 0% | 0 | 0 | 99.33% | 99.61% |
| `github.com/JamesNK/Newtonsoft.Json` | 3 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/JetBrains/Exposed` | 11 | 0 | 0 | 0% | 0 | 0 | 98.32% | 99.54% |
| `github.com/LnL7/nix-darwin` | 10 | 0 | 0 | 0% | 0 | 0 | 99.36% | 99.78% |
| `github.com/alacritty/alacritty` | 11 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.59% |
| `github.com/anomalyco/opencode` | 19 | 0 | 0 | 0% | 0 | 0 | 99.25% | 99.85% |
| `github.com/ant-design/ant-design` | 11 | 0 | 0 | 0% | 0 | 0 | 96.35% | 98.78% |
| `github.com/apache/kafka` | 10 | 0 | 0 | 0% | 0 | 0 | 99.65% | 99.73% |
| `github.com/aquasecurity/trivy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.92% |
| `github.com/astral-sh/ruff` | 8 | 0 | 0 | 0% | 0 | 0 | 99.76% | 99.78% |
| `github.com/bbernhard/signal-cli-rest-api` | 11 | 11 | 0 | 0% | 0 | 0 | 99.45% | 99.45% |
| `github.com/bitcoin/bitcoin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.89% |
| `github.com/bitnami/charts` | 3 | 3 | 0 | 0% | 0 | 0 | 99.47% | 99.47% |
| `github.com/cachix/devenv` | 11 | 11 | 0 | 0% | 0 | 0 | 98.49% | 99.89% |
| `github.com/caddyserver/caddy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.83% | 99.88% |
| `github.com/catchorg/Catch2` | 11 | 0 | 0 | 0% | 0 | 0 | 96.69% | 99.3% |
| `github.com/chipsalliance/verible` | 10 | 10 | 0 | 0.01% | 0 | 0 | 99.89% | 99.92% |
| `github.com/cli/cli` | 7 | 0 | 0 | 0% | 0 | 0 | 99.83% | 99.83% |
| `github.com/commercialhaskell/stack` | 11 | 0 | 0 | 0.13% | 0 | 0 | 97.14% | 99.82% |
| `github.com/composer/composer` | 11 | 0 | 0 | 0% | 0 | 0 | 98.79% | 98.98% |
| `github.com/containers/podman` | 11 | 11 | 0 | 0% | 0 | 0 | 99.81% | 99.86% |
| `github.com/coreos/rpm-ostree` | 11 | 11 | 1 | 0% | 0 | 0 | 99.89% | 99.91% |
| `github.com/curl/curl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.66% | 99.7% |
| `github.com/dandavison/delta` | 11 | 0 | 0 | 0% | 0 | 0 | 99.25% | 99.49% |
| `github.com/denoland/deno` | 11 | 0 | 0 | 0% | 0 | 0 | 99.82% | 99.89% |
| `github.com/detekt/detekt` | 11 | 0 | 0 | 0% | 0 | 0 | 99.26% | 99.58% |
| `github.com/diffplug/spotless` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.77% |
| `github.com/django/django` | 11 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.3% |
| `github.com/doccano/doccano` | 11 | 11 | 0 | 0.21% | 0 | 0 | 96.97% | 99.4% |
| `github.com/dotnet/aspnetcore` | 11 | 0 | 0 | 0% | 0 | 0 | 99.85% | 99.86% |
| `github.com/dotnet/roslyn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.95% |
| `github.com/dotnet/runtime` | 11 | 0 | 0 | 0% | 0 | 0 | 99.65% | 99.61% |
| `github.com/dtolnay/cxx` | 11 | 11 | 0 | 0% | 0 | 0 | 99.38% | 99.45% |
| `github.com/duckdb/duckdb` | 11 | 0 | 0 | 0% | 0 | 0 | 97.3% | 98.68% |
| `github.com/elixir-lang/elixir` | 11 | 0 | 0 | 0.12% | 0 | 0 | 99.32% | 99.57% |
| `github.com/erlang/otp` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.8% |
| `github.com/eslint/eslint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.54% | 99.49% |
| `github.com/etcd-io/etcd` | 11 | 0 | 0 | 0.03% | 0 | 0 | 99.8% | 99.8% |
| `github.com/evanw/esbuild` | 5 | 0 | 0 | 0% | 0 | 0 | 99.43% | 99.76% |
| `github.com/facebook/react` | 11 | 11 | 0 | 0.24% | 0 | 0 | 99.21% | 99.15% |
| `github.com/fastapi/fastapi` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.82% |
| `github.com/fastlane/fastlane` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.73% |
| `github.com/flutter/flutter` | 11 | 0 | 0 | 0% | 0 | 0 | 99.75% | 99.86% |
| `github.com/flutter/packages` | 9 | 0 | 0 | 0% | 0 | 0 | 99.68% | 99.79% |
| `github.com/fmtlib/fmt` | 11 | 0 | 0 | 0% | 0 | 0 | 99.37% | 99.48% |
| `github.com/gin-gonic/gin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.23% | 99.47% |
| `github.com/gohugoio/hugo` | 9 | 0 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/golangci/golangci-lint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.87% |
| `github.com/google/auto` | 11 | 11 | 0 | 0% | 0 | 0 | 88.8% | 94.57% |
| `github.com/google/benchmark` | 3 | 0 | 0 | 0% | 0 | 0 | 99.48% | 99.48% |
| `github.com/google/error-prone` | 11 | 11 | 0 | 0% | 0 | 0 | 99.5% | 99.84% |
| `github.com/google/googletest` | 11 | 0 | 0 | 0% | 0 | 0 | 93.97% | 99.37% |
| `github.com/google/guava` | 11 | 0 | 0 | 0.25% | 0 | 0 | 96.64% | 99.44% |
| `github.com/google/re2` | 11 | 11 | 0 | 0% | 0 | 0 | 97.13% | 98.02% |
| `github.com/google/xls` | 11 | 11 | 0 | 0% | 0 | 0 | 99.88% | 99.89% |
| `github.com/gradle/gradle` | 11 | 0 | 0 | 0% | 0 | 0 | 98.13% | 99.84% |
| `github.com/grafana/helm-charts` | 9 | 9 | 0 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/grafana/loki` | 11 | 0 | 0 | 0% | 0 | 0 | 99.2% | 99.62% |
| `github.com/grpc/grpc-go` | 11 | 0 | 0 | 0% | 0 | 0 | 98.93% | 98.93% |
| `github.com/hadolint/hadolint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.79% |
| `github.com/hashicorp/terraform` | 11 | 11 | 0 | 1.32% | 0 | 0 | 99.68% | 99.68% |
| `github.com/haskell/cabal` | 11 | 0 | 0 | 0% | 0 | 0 | 99.95% | 99.96% |
| `github.com/haskell/haskell-language-server` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.8% |
| `github.com/helm/helm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.42% | 99.56% |
| `github.com/honojs/hono` | 11 | 0 | 0 | 0% | 0 | 0 | 99.16% | 99.52% |
| `github.com/hyperium/hyper` | 11 | 0 | 0 | 0% | 0 | 0 | 99.08% | 99.36% |
| `github.com/jekyll/jekyll` | 11 | 0 | 0 | 0.08% | 0 | 0 | 98.53% | 99.1% |
| `github.com/jgm/pandoc` | 11 | 0 | 0 | 0% | 0 | 0 | 95.62% | 99.91% |
| `github.com/koalaman/shellcheck` | 11 | 0 | 0 | 0% | 0 | 0 | 98.38% | 99.19% |
| `github.com/kubernetes/kubernetes` | 3 | 0 | 0 | 0.02% | 0 | 0 | 99.79% | 99.92% |
| `github.com/laravel/framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.42% | 99.78% |
| `github.com/libuv/libuv` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.82% |
| `github.com/luarocks/luarocks` | 11 | 0 | 0 | 0% | 0 | 0 | 99.79% | 99.79% |
| `github.com/meta/buck2` | 11 | 11 | 0 | 0% | 0 | 0 | 99.84% | 99.89% |
| `github.com/microsoft/TypeScript` | 11 | 0 | 0 | 0.05% | 0 | 0 | 98.87% | 98.86% |
| `github.com/microsoft/playwright` | 11 | 0 | 0 | 0% | 0 | 0 | 97.64% | 99.45% |
| `github.com/mitmproxy/mitmproxy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.79% | 99.84% |
| `github.com/moby/moby` | 11 | 0 | 0 | 0% | 0 | 0 | 99.74% | 99.83% |
| `github.com/mockito/mockito` | 11 | 0 | 0 | 0% | 0 | 0 | 99.11% | 99.8% |
| `github.com/mvdan/sh` | 11 | 0 | 0 | 0% | 0 | 0 | 97.54% | 98.8% |
| `github.com/neovim/neovim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.95% |
| `github.com/niri-wm/niri` | 19 | 0 | 0 | 0% | 0 | 0 | 99.25% | 99.45% |
| `github.com/nix-community/home-manager` | 19 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.71% |
| `github.com/nix-community/nix-direnv` | 5 | 0 | 0 | 0% | 0 | 0 | 99.08% | 99.78% |
| `github.com/nlohmann/json` | 11 | 0 | 0 | 0% | 0 | 0 | 99.79% | 99.85% |
| `github.com/nvim-telescope/telescope.nvim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.48% | 99.29% |
| `github.com/openai/openai-python` | 11 | 0 | 0 | 0% | 0 | 0 | 99.38% | 99.55% |
| `github.com/opencv/opencv` | 8 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.85% |
| `github.com/openssl/openssl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.71% | 99.76% |
| `github.com/opentofu/opentofu` | 11 | 11 | 0 | 0% | 0 | 0 | 99.42% | 99.44% |
| `github.com/oven-sh/bun` | 11 | 0 | 0 | 0% | 0 | 0 | 99.63% | 99.75% |
| `github.com/pallets/flask` | 7 | 0 | 0 | 0% | 0 | 0 | 97.54% | 98.51% |
| `github.com/pandas-dev/pandas` | 11 | 0 | 0 | 0% | 0 | 0 | 99.81% | 99.86% |
| `github.com/phoenixframework/phoenix` | 11 | 0 | 0 | 0% | 0 | 0 | 95.65% | 99.79% |
| `github.com/phpstan/phpstan` | 11 | 0 | 0 | 0% | 0 | 0 | 99.1% | 99.55% |
| `github.com/pnpm/pnpm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.94% |
| `github.com/prettier/prettier` | 11 | 0 | 0 | 0% | 0 | 0 | 81.93% | 96.2% |
| `github.com/prometheus-community/helm-charts` | 11 | 11 | 0 | 0% | 0 | 0 | 99.92% | 99.94% |
| `github.com/protocolbuffers/protobuf` | 11 | 0 | 0 | 0% | 0 | 0 | 98.96% | 99.33% |
| `github.com/psf/black` | 11 | 0 | 0 | 0% | 0 | 0 | 99.01% | 99.13% |
| `github.com/psf/requests` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.22% |
| `github.com/puma/puma` | 11 | 0 | 0 | 0% | 0 | 0 | 99.27% | 99.72% |
| `github.com/pydantic/pydantic` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.59% |
| `github.com/pytest-dev/pytest` | 11 | 0 | 0 | 0% | 0 | 0 | 99.54% | 99.77% |
| `github.com/python-poetry/poetry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.42% | 99.77% |
| `github.com/qdrant/qdrant` | 7 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.97% |
| `github.com/rails/rails` | 11 | 0 | 0 | 0% | 0 | 0 | 99.89% | 99.9% |
| `github.com/redis/redis` | 11 | 0 | 0 | 0% | 0 | 0 | 99.96% | 99.96% |
| `github.com/redisson/redisson` | 11 | 11 | 0 | 0% | 0 | 0 | 99.77% | 99.86% |
| `github.com/rhysd/actionlint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.11% | 99.61% |
| `github.com/rollup/rollup` | 11 | 0 | 0 | 0% | 0 | 0 | 99.81% | 99.88% |
| `github.com/rrrene/credo` | 8 | 0 | 0 | 0% | 0 | 0 | 99.35% | 99.35% |
| `github.com/rubocop/rubocop` | 10 | 0 | 0 | 0.13% | 0 | 0 | 99.26% | 99.26% |
| `github.com/rust-analyzer/rust-analyzer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.62% | 99.86% |
| `github.com/scikit-learn/scikit-learn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.52% | 99.63% |
| `github.com/sebastianbergmann/phpunit` | 11 | 0 | 0 | 0% | 0 | 0 | 97.41% | 98.95% |
| `github.com/semgrep/semgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.92% |
| `github.com/serde-rs/serde` | 11 | 0 | 0 | 0% | 0 | 0 | 98.05% | 98.67% |
| `github.com/sharkdp/bat` | 11 | 0 | 0 | 0% | 0 | 0 | 99.5% | 99.5% |
| `github.com/sharkdp/fd` | 11 | 0 | 0 | 0% | 0 | 0 | 98.58% | 99.56% |
| `github.com/spf13/cobra` | 5 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.88% |
| `github.com/spf13/viper` | 7 | 0 | 0 | 0% | 0 | 0 | 98.56% | 98.88% |
| `github.com/spring-projects/spring-boot` | 11 | 0 | 0 | 0% | 0 | 0 | 99.65% | 99.84% |
| `github.com/spring-projects/spring-framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.09% | 99.55% |
| `github.com/square/okhttp` | 10 | 0 | 0 | 0% | 0 | 0 | 99.18% | 99.72% |
| `github.com/starship/starship` | 11 | 0 | 0 | 0% | 0 | 0 | 99.66% | 99.81% |
| `github.com/stylelint/stylelint` | 11 | 0 | 0 | 0% | 0 | 0 | 96.42% | 99.02% |
| `github.com/sveltejs/svelte` | 11 | 0 | 0 | 0% | 0 | 0 | 98.75% | 99.74% |
| `github.com/swiftlang/swift-format` | 11 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.96% |
| `github.com/swiftlang/swift-syntax` | 11 | 0 | 0 | 0% | 0 | 0 | 99.81% | 99.87% |
| `github.com/symfony/symfony` | 11 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.88% |
| `github.com/tailwindlabs/tailwindcss` | 10 | 0 | 0 | 0% | 0 | 0 | 97.74% | 99.02% |
| `github.com/terraform-aws-modules/terraform-aws-vpc` | 10 | 10 | 0 | 0% | 0 | 0 | 98.73% | 99.25% |
| `github.com/tokio-rs/tokio` | 11 | 0 | 0 | 0% | 0 | 0 | 99.63% | 99.67% |
| `github.com/trufflesecurity/trufflehog` | 11 | 0 | 0 | 0.11% | 0 | 0 | 99.69% | 99.76% |
| `github.com/uutils/coreutils` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.87% |
| `github.com/vapor/vapor` | 11 | 0 | 0 | 0% | 0 | 0 | 99.85% | 99.82% |
| `github.com/vercel/next.js` | 11 | 0 | 0 | 0% | 0 | 0 | 99.4% | 99.67% |
| `github.com/vitejs/vite` | 11 | 0 | 0 | 0% | 0 | 0 | 97.94% | 98.89% |
| `github.com/vuejs/core` | 11 | 0 | 0 | 0% | 0 | 0 | 94.27% | 95.51% |
| `github.com/withastro/astro` | 11 | 0 | 0 | 0.25% | 0 | 0 | 99.74% | 99.87% |
| `github.com/yarnpkg/berry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.49% | 99.6% |
| `github.com/zigtools/zls` | 11 | 0 | 0 | 0% | 0 | 0 | 97.73% | 98.96% |

注: FN/FP 为诊断视图 (不分 gated/exempt, 看未适配仓离达标多远); 零块/边界为全域口径。
</details>

<details>
<summary>规则 × 仓 命中矩阵 (531 规则) — 命中分布与零命中 (死规则候选)</summary>

| 规则 | 总命中 | 命中仓分布 (top 8) |
| --- | --- | --- |
| `node-test-pass-noise` | 55379 | github.com/withastro/astro (24114), github.com/rollup/rollup (19455), github.com/Alamofire/Alamofire (6596), github.com/commercialhaskell/stack (2660), github.com/hadolint/hadolint (1802), github.com/stylelint/stylelint (741), github.com/pandas-dev/pandas (5), github.com/openai/openai-python (4) … +1 仓 |
| `cargo-progress-noise` | 54564 | github.com/qdrant/qdrant (7882), github.com/coreos/rpm-ostree (7258), github.com/uutils/coreutils (6177), github.com/dandavison/delta (4944), github.com/rust-analyzer/rust-analyzer (4505), github.com/meta/buck2 (4397), github.com/alacritty/alacritty (3318), github.com/pnpm/pnpm (2460) … +20 仓 |
| `python-unittest-progress-noise` | 53308 | github.com/uutils/coreutils (16485), github.com/meta/buck2 (10143), github.com/rust-analyzer/rust-analyzer (8354), github.com/starship/starship (5847), github.com/alacritty/alacritty (3394), github.com/BurntSushi/ripgrep (3106), github.com/dandavison/delta (2071), github.com/serde-rs/serde (1869) … +9 仓 |
| `go-test-progress-noise` | 43141 | github.com/aquasecurity/trivy (18956), github.com/golangci/golangci-lint (12685), github.com/containers/podman (5177), github.com/gohugoio/hugo (1818), github.com/opentofu/opentofu (1372), github.com/moby/moby (1266), github.com/spf13/cobra (710), github.com/grpc/grpc-go (541) … +4 仓 |
| `gradle-task-progress-noise` | 42448 | github.com/spring-projects/spring-boot (17320), github.com/gradle/gradle (14730), github.com/spring-projects/spring-framework (4006), github.com/square/okhttp (3050), github.com/mockito/mockito (1542), github.com/detekt/detekt (1295), github.com/opencv/opencv (272), github.com/diffplug/spotless (222) … +1 仓 |
| `ninja-progress-noise` | 19814 | github.com/opencv/opencv (7571), github.com/neovim/neovim (4882), github.com/libuv/libuv (2467), github.com/curl/curl (1269), github.com/catchorg/Catch2 (923), github.com/coreos/rpm-ostree (750), github.com/nlohmann/json (532), github.com/swiftlang/swift-format (487) … +11 仓 |
| `ghc-module-progress-noise` | 9015 | github.com/commercialhaskell/stack (6401), github.com/jgm/pandoc (1659), github.com/hadolint/hadolint (491), github.com/haskell/haskell-language-server (348), github.com/koalaman/shellcheck (116) |
| `go-download-noise` | 7390 | github.com/opentofu/opentofu (1306), github.com/aquasecurity/trivy (1301), github.com/golangci/golangci-lint (743), github.com/gohugoio/hugo (637), github.com/helm/helm (602), github.com/cli/cli (520), github.com/etcd-io/etcd (439), github.com/hashicorp/terraform (360) … +15 仓 |
| `maven-test-progress-noise` | 7194 | github.com/google/error-prone (6042), github.com/google/guava (1042), github.com/google/auto (110) |
| `pip-install-progress-noise` | 5235 | github.com/AvaloniaUI/Avalonia (754), github.com/psf/requests (618), github.com/psf/black (444), github.com/django/django (401), github.com/fastapi/fastapi (368), github.com/pydantic/pydantic (354), github.com/duckdb/duckdb (216), github.com/square/okhttp (196) … +95 仓 |
| `cmake-build-progress-noise` | 4300 | github.com/bitcoin/bitcoin (1621), github.com/libuv/libuv (1154), github.com/fmtlib/fmt (719), github.com/nlohmann/json (688), github.com/luarocks/luarocks (118) |
| `playwright-assert-failed` | 4272 | github.com/prettier/prettier (4257), github.com/microsoft/playwright (15) |
| `make-directory-noise` | 3059 | github.com/coreos/rpm-ostree (1420), github.com/nlohmann/json (924), github.com/redis/redis (331), github.com/curl/curl (232), github.com/luarocks/luarocks (32), github.com/openssl/openssl (28), github.com/semgrep/semgrep (28), github.com/duckdb/duckdb (20) … +6 仓 |
| `vitest-pass-noise` | 2860 | github.com/vitejs/vite (823), github.com/tailwindlabs/tailwindcss (732), github.com/vuejs/core (662), github.com/microsoft/playwright (630), github.com/withastro/astro (13) |
| `pytest-progress-noise` | 2734 | github.com/openai/openai-python (2456), github.com/fastapi/fastapi (143), github.com/duckdb/duckdb (80), github.com/psf/requests (24), github.com/Homebrew/brew (16), github.com/elixir-lang/elixir (7), github.com/containers/podman (2), github.com/pandas-dev/pandas (2) … +4 仓 |
| `github-actions-error-annotation` | 2472 | github.com/google/auto (503), github.com/vuejs/core (150), github.com/google/re2 (90), github.com/jekyll/jekyll (90), github.com/duckdb/duckdb (86), github.com/python-poetry/poetry (47), github.com/AvaloniaUI/Avalonia (40), github.com/helm/helm (38) … +138 仓 |
| `jest-test-fail` | 2078 | github.com/prettier/prettier (2022), github.com/vercel/next.js (48), github.com/facebook/react (8) |
| `github-actions-runner-version-info` | 1592 | github.com/anomalyco/opencode (19), github.com/niri-wm/niri (19), github.com/nix-community/home-manager (19), github.com/Alamofire/Alamofire (11), github.com/AvaloniaUI/Avalonia (11), github.com/BurntSushi/ripgrep (11), github.com/ClickHouse/ClickHouse (11), github.com/DavidAnson/markdownlint (11) … +142 仓 |
| `github-actions-annotation-substantive` | 1512 | github.com/google/auto (500), github.com/vuejs/core (143), github.com/jekyll/jekyll (84), github.com/google/re2 (82), github.com/duckdb/duckdb (78), github.com/python-poetry/poetry (39), github.com/helm/helm (34), github.com/AvaloniaUI/Avalonia (32) … +83 仓 |
| `maven-download-progress-noise` | 984 | github.com/google/guava (882), github.com/google/auto (102) |
| `eslint-stylish-offense` | 402 | github.com/DavidAnson/markdownlint (402) |
| `javac-compile-error` | 326 | github.com/google/auto (318), github.com/diffplug/spotless (4), github.com/opencv/opencv (4) |
| `python-traceback-uncaught-exception` | 220 | github.com/anomalyco/opencode (100), github.com/python-poetry/poetry (35), github.com/google/guava (31), github.com/doccano/doccano (10), github.com/vercel/next.js (7), github.com/ant-design/ant-design (6), github.com/tailwindlabs/tailwindcss (6), github.com/mockito/mockito (5) … +13 仓 |
| `rustc-error-tree` | 162 | github.com/serde-rs/serde (80), github.com/niri-wm/niri (53), github.com/alacritty/alacritty (11), github.com/rust-analyzer/rust-analyzer (7), github.com/dandavison/delta (5), github.com/coreos/rpm-ostree (2), github.com/uutils/coreutils (2), github.com/sharkdp/fd (1) … +1 仓 |
| `tsc-diagnostic` | 151 | github.com/vuejs/core (121), github.com/microsoft/TypeScript (22), github.com/tailwindlabs/tailwindcss (4), github.com/prettier/prettier (3), github.com/vercel/next.js (1) |
| `ninja-build-stopped` | 131 | github.com/curl/curl (95), github.com/nlohmann/json (9), github.com/neovim/neovim (7), github.com/duckdb/duckdb (6), github.com/swiftlang/swift-format (6), github.com/ClickHouse/ClickHouse (4), github.com/catchorg/Catch2 (3), github.com/fmtlib/fmt (1) |
| `ninja-failed` | 128 | github.com/curl/curl (95), github.com/nlohmann/json (9), github.com/neovim/neovim (7), github.com/duckdb/duckdb (6), github.com/swiftlang/swift-format (6), github.com/catchorg/Catch2 (3), github.com/fmtlib/fmt (1), github.com/google/xls (1) |
| `gcc-clang-diagnostic-error` | 121 | github.com/catchorg/Catch2 (45), github.com/curl/curl (32), github.com/zigtools/zls (10), github.com/google/googletest (7), github.com/nlohmann/json (7), github.com/duckdb/duckdb (6), github.com/koalaman/shellcheck (4), github.com/protocolbuffers/protobuf (4) … +4 仓 |
| `make-target-error` | 109 | github.com/coreos/rpm-ostree (15), github.com/openssl/openssl (12), github.com/duckdb/duckdb (8), github.com/luarocks/luarocks (8), github.com/nvim-telescope/telescope.nvim (7), github.com/semgrep/semgrep (7), github.com/redis/redis (6), github.com/erlang/otp (5) … +17 仓 |
| `pytest-test-failed` | 94 | github.com/python-poetry/poetry (41), github.com/openai/openai-python (33), github.com/semgrep/semgrep (7), github.com/pandas-dev/pandas (6), github.com/fastapi/fastapi (4), github.com/qdrant/qdrant (2), github.com/pytest-dev/pytest (1) |
| `github-actions-end-action-failure` | 89 | github.com/flutter/flutter (16), github.com/spring-projects/spring-framework (8), github.com/microsoft/playwright (7), github.com/jekyll/jekyll (6), github.com/terraform-aws-modules/terraform-aws-vpc (5), github.com/protocolbuffers/protobuf (4), github.com/flutter/packages (3), github.com/spring-projects/spring-boot (3) … +26 仓 |
| `rust-libtest-failed` | 81 | github.com/astral-sh/ruff (42), github.com/serde-rs/serde (7), github.com/BurntSushi/ripgrep (6), github.com/uutils/coreutils (6), github.com/starship/starship (4), github.com/tokio-rs/tokio (4), github.com/pnpm/pnpm (3), github.com/dandavison/delta (2) … +5 仓 |
| `rust-libtest-summary-failed` | 75 | github.com/astral-sh/ruff (42), github.com/serde-rs/serde (7), github.com/starship/starship (4), github.com/tokio-rs/tokio (4), github.com/BurntSushi/ripgrep (3), github.com/pnpm/pnpm (3), github.com/uutils/coreutils (3), github.com/dandavison/delta (2) … +5 仓 |
| `vitest-test-fail` | 74 | github.com/vuejs/core (34), github.com/tailwindlabs/tailwindcss (22), github.com/vitejs/vite (18) |
| `jest-run-summary` | 69 | github.com/vercel/next.js (58), github.com/prettier/prettier (9), github.com/facebook/react (2) |
| `git-unified-diff-drift` | 67 | github.com/bitcoin/bitcoin (26), github.com/microsoft/TypeScript (11), github.com/rollup/rollup (8), github.com/mitmproxy/mitmproxy (6), github.com/oven-sh/bun (5), github.com/swiftlang/swift-syntax (3), github.com/bbernhard/signal-cli-rest-api (2), github.com/coreos/rpm-ostree (1) … +5 仓 |
| `rust-test-panic` | 64 | github.com/dandavison/delta (30), github.com/serde-rs/serde (7), github.com/BurntSushi/ripgrep (6), github.com/uutils/coreutils (6), github.com/starship/starship (4), github.com/vercel/next.js (4), github.com/meta/buck2 (2), github.com/alacritty/alacritty (1) … +4 仓 |
| `pnpm-elifecycle-exit` | 49 | github.com/withastro/astro (14), github.com/tailwindlabs/tailwindcss (8), github.com/vitejs/vite (8), github.com/vercel/next.js (7), github.com/vuejs/core (5), github.com/honojs/hono (4), github.com/pnpm/pnpm (3) |
| `dependabot-update-errors` | 47 | github.com/sveltejs/svelte (8), github.com/cachix/devenv (7), github.com/niri-wm/niri (6), github.com/phoenixframework/phoenix (5), github.com/doccano/doccano (4), github.com/gradle/gradle (3), github.com/denoland/deno (2), github.com/google/auto (2) … +8 仓 |
| `cargo-could-not-compile` | 44 | github.com/alacritty/alacritty (7), github.com/niri-wm/niri (7), github.com/dandavison/delta (6), github.com/rust-analyzer/rust-analyzer (6), github.com/coreos/rpm-ostree (5), github.com/sharkdp/fd (3), github.com/tokio-rs/tokio (3), github.com/uutils/coreutils (3) … +4 仓 |
| `turbo-run-failed` | 43 | github.com/anomalyco/opencode (24), github.com/withastro/astro (12), github.com/vercel/next.js (4), github.com/tailwindlabs/tailwindcss (3) |
| `pytest-failures-section` | 42 | github.com/python-poetry/poetry (9), github.com/pytest-dev/pytest (7), github.com/semgrep/semgrep (7), github.com/psf/requests (5), github.com/openai/openai-python (4), github.com/fastapi/fastapi (3), github.com/mitmproxy/mitmproxy (3), github.com/qdrant/qdrant (2) … +2 仓 |
| `gradle-task-failed` | 41 | github.com/spring-projects/spring-framework (20), github.com/diffplug/spotless (5), github.com/gradle/gradle (5), github.com/mockito/mockito (4), github.com/square/okhttp (4), github.com/spring-projects/spring-boot (2), github.com/detekt/detekt (1) |
| `go-test-pkg-fail` | 40 | github.com/trufflesecurity/trufflehog (9), github.com/opentofu/opentofu (8), github.com/gohugoio/hugo (7), github.com/mvdan/sh (4), github.com/aquasecurity/trivy (3), github.com/helm/helm (3), github.com/caddyserver/caddy (2), github.com/golangci/golangci-lint (2) … +2 仓 |
| `nix-drv-list-noise` | 40 | github.com/nix-community/home-manager (26), github.com/LnL7/nix-darwin (6), github.com/nix-community/nix-direnv (5), github.com/anomalyco/opencode (1), github.com/grafana/loki (1), github.com/jgm/pandoc (1) |
| `go-test-fail` | 37 | github.com/opentofu/opentofu (9), github.com/containers/podman (7), github.com/helm/helm (5), github.com/mvdan/sh (4), github.com/gohugoio/hugo (3), github.com/golangci/golangci-lint (3), github.com/aquasecurity/trivy (2), github.com/caddyserver/caddy (2) … +2 仓 |
| `github-actions-workflow-gate-echo` | 34 | github.com/grpc/grpc-go (9), github.com/psf/black (7), github.com/apache/kafka (6), github.com/protocolbuffers/protobuf (6), github.com/scikit-learn/scikit-learn (6) |
| `gcc-clang-driver-error` | 33 | github.com/luarocks/luarocks (16), github.com/curl/curl (10), github.com/commercialhaskell/stack (4), github.com/openssl/openssl (2), github.com/nlohmann/json (1) |
| `gradle-test-case-failed` | 33 | github.com/spring-projects/spring-boot (24), github.com/gradle/gradle (6), github.com/square/okhttp (3) |
| `swift-benchmark-regression` | 32 | github.com/vapor/vapor (32) |
| `apt-fetch-failed` | 29 | github.com/catchorg/Catch2 (20), github.com/niri-wm/niri (5), github.com/koalaman/shellcheck (2), github.com/redis/redis (2) |
| `make-prefixed-target-error` | 29 | github.com/opencv/opencv (16), github.com/nlohmann/json (8), github.com/fmtlib/fmt (3), github.com/libuv/libuv (2) |
| `gradle-build-failed` | 28 | github.com/mockito/mockito (7), github.com/gradle/gradle (5), github.com/detekt/detekt (4), github.com/diffplug/spotless (4), github.com/square/okhttp (4), github.com/spring-projects/spring-boot (2), github.com/spring-projects/spring-framework (2) |
| `vitest-run-summary` | 28 | github.com/vitejs/vite (14), github.com/tailwindlabs/tailwindcss (12), github.com/vuejs/core (2) |
| `ld-linker-error` | 27 | github.com/commercialhaskell/stack (21), github.com/curl/curl (4), github.com/chipsalliance/verible (2) |
| `node-test-fail` | 27 | github.com/withastro/astro (19), github.com/stylelint/stylelint (8) |
| `cargo-test-failed-rerun` | 25 | github.com/serde-rs/serde (7), github.com/starship/starship (4), github.com/BurntSushi/ripgrep (3), github.com/uutils/coreutils (3), github.com/dandavison/delta (2), github.com/meta/buck2 (2), github.com/alacritty/alacritty (1), github.com/oven-sh/bun (1) … +2 仓 |
| `nvim-test-failure-list-entry` | 25 | github.com/nvim-telescope/telescope.nvim (18), github.com/neovim/neovim (7) |
| `maven-goal-failed` | 24 | github.com/google/auto (9), github.com/google/error-prone (8), github.com/google/guava (5), github.com/redisson/redisson (2) |
| `stack-hackage-verification-error` | 22 | github.com/commercialhaskell/stack (22) |
| `cmake-configure-error` | 21 | github.com/duckdb/duckdb (9), github.com/neovim/neovim (5), github.com/opencv/opencv (4), github.com/swiftlang/swift-format (2), github.com/google/re2 (1) |
| `phpunit-failed-asserting` | 21 | github.com/symfony/symfony (12), github.com/composer/composer (9) |
| `rspec-failure-error` | 21 | github.com/rubocop/rubocop (13), github.com/Homebrew/brew (8) |
| `bun-test-fail` | 20 | github.com/anomalyco/opencode (18), github.com/honojs/hono (2) |
| `node-uncaught-exception` | 20 | github.com/vercel/next.js (7), github.com/ant-design/ant-design (6), github.com/tailwindlabs/tailwindcss (4), github.com/vuejs/core (2), github.com/anomalyco/opencode (1) |
| `pre-commit-hook-failed` | 18 | github.com/terraform-aws-modules/terraform-aws-vpc (7), github.com/pandas-dev/pandas (4), github.com/psf/requests (3), github.com/fastapi/fastapi (1), github.com/haskell/haskell-language-server (1), github.com/openssl/openssl (1), github.com/psf/black (1) |
| `maven-surefire-test-failed` | 17 | github.com/google/error-prone (12), github.com/google/guava (4), github.com/google/auto (1) |
| `phpunit-failure-list-header` | 17 | github.com/laravel/framework (8), github.com/symfony/symfony (6), github.com/composer/composer (3) |
| `cocoon-wait-for-tests-failed` | 16 | github.com/flutter/flutter (16) |
| `xctest-assert-failed` | 16 | github.com/swiftlang/swift-syntax (16) |
| `nix-deprecation-warning` | 15 | github.com/DeterminateSystems/nix-installer (14), github.com/DeterminateSystems/magic-nix-cache (1) |
| `treefmt-fail-on-change` | 15 | github.com/nix-community/home-manager (13), github.com/LnL7/nix-darwin (2) |
| `bun-script-exit-fail` | 14 | github.com/anomalyco/opencode (14) |
| `curl-cli-error` | 14 | github.com/haskell/cabal (5), github.com/bitcoin/bitcoin (2), github.com/luarocks/luarocks (2), github.com/BurntSushi/ripgrep (1), github.com/anomalyco/opencode (1), github.com/apache/kafka (1), github.com/cli/cli (1), github.com/pytest-dev/pytest (1) |
| `gcc-clang-diagnostic-error-winpath` | 14 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (6) |
| `nix-cannot-build-drv` | 14 | github.com/jgm/pandoc (5), github.com/LnL7/nix-darwin (4), github.com/anomalyco/opencode (2), github.com/nix-community/nix-direnv (2), github.com/grafana/loki (1) |
| `swiftc-compile-error` | 14 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (6) |
| `bazel-error` | 13 | github.com/chipsalliance/verible (7), github.com/protocolbuffers/protobuf (4), github.com/catchorg/Catch2 (2) |
| `cabal-structured-error` | 13 | github.com/haskell/haskell-language-server (5), github.com/koalaman/shellcheck (5), github.com/jgm/pandoc (2), github.com/hadolint/hadolint (1) |
| `fileutils-cannot-access` | 13 | github.com/containers/podman (6), github.com/haskell/haskell-language-server (5), github.com/cli/cli (2) |
| `nixfmt-fail-on-change` | 13 | github.com/nix-community/home-manager (13) |
| `node-uncaught-source-excerpt` | 13 | github.com/eslint/eslint (7), github.com/evanw/esbuild (2), github.com/vuejs/core (2), github.com/vercel/next.js (1), github.com/yarnpkg/berry (1) |
| `redis-test-err` | 13 | github.com/redis/redis (13) |
| `tar-unrecoverable-error` | 13 | github.com/symfony/symfony (6), github.com/koalaman/shellcheck (5), github.com/BurntSushi/ripgrep (2) |
| `msvc-compiler-error` | 12 | github.com/catchorg/Catch2 (6), github.com/google/googletest (6) |
| `tox-env-fail` | 12 | github.com/pytest-dev/pytest (5), github.com/pallets/flask (4), github.com/mitmproxy/mitmproxy (3) |
| `zig-compile-error` | 12 | github.com/zigtools/zls (10), github.com/neovim/neovim (2) |
| `golangci-lint-issues-summary` | 11 | github.com/gin-gonic/gin (5), github.com/caddyserver/caddy (3), github.com/helm/helm (2), github.com/opentofu/opentofu (1) |
| `msbuild-build-failed` | 11 | github.com/AvaloniaUI/Avalonia (10), github.com/containers/podman (1) |
| `npm-run-all-task-exit-error` | 11 | github.com/rollup/rollup (6), github.com/DavidAnson/markdownlint (5) |
| `shell-command-not-found` | 11 | github.com/chipsalliance/verible (6), github.com/golangci/golangci-lint (4), github.com/containers/podman (1) |
| `forgejo-actions-job-failed` | 10 | github.com/moby/moby (8), github.com/haskell/cabal (2) |
| `maven-surefire-failures-summary` | 10 | github.com/google/error-prone (6), github.com/google/guava (3), github.com/google/auto (1) |
| `phpstan-error-table` | 10 | github.com/phpstan/phpstan (6), github.com/composer/composer (4) |
| `cargo-nextest-run-failed` | 9 | github.com/pnpm/pnpm (3), github.com/tokio-rs/tokio (3), github.com/astral-sh/ruff (1), github.com/cachix/devenv (1), github.com/rust-analyzer/rust-analyzer (1) |
| `ctest-tests-failed-list` | 9 | github.com/fmtlib/fmt (3), github.com/libuv/libuv (3), github.com/nlohmann/json (2), github.com/bitcoin/bitcoin (1) |
| `git-merge-conflict` | 9 | github.com/openssl/openssl (9) |
| `msvc-linker-error` | 9 | github.com/openssl/openssl (9) |
| `playwright-failed-test-header` | 9 | github.com/microsoft/playwright (9) |
| `rust-io-no-such-file` | 9 | github.com/ClickHouse/ClickHouse (6), github.com/dandavison/delta (3) |
| `tap-test-failed` | 9 | github.com/libuv/libuv (4), github.com/openssl/openssl (4), github.com/nix-community/nix-direnv (1) |
| `xctest-test-case-failed` | 9 | github.com/swiftlang/swift-syntax (9) |
| `copilot-harness-attempt-failed` | 8 | github.com/dotnet/runtime (6), github.com/dotnet/aspnetcore (2) |
| `csc-diagnostic-error` | 8 | github.com/AvaloniaUI/Avalonia (8) |
| `go-http-request-failed` | 8 | github.com/etcd-io/etcd (8) |
| `praktika-job-fail` | 8 | github.com/ClickHouse/ClickHouse (8) |
| `praktika-run-failed` | 8 | github.com/ClickHouse/ClickHouse (8) |
| `swift-build-error` | 8 | github.com/vapor/vapor (6), github.com/swiftlang/swift-syntax (2) |
| `actionlint-generate-drift` | 7 | github.com/rhysd/actionlint (7) |
| `codeql-action-job-status-failure` | 7 | github.com/diffplug/spotless (2), github.com/elixir-lang/elixir (2), github.com/curl/curl (1), github.com/opencv/opencv (1), github.com/vapor/vapor (1) |
| `ctest-test-failed` | 7 | github.com/libuv/libuv (4), github.com/fmtlib/fmt (2), github.com/nlohmann/json (1) |
| `eslint-stylish-summary` | 7 | github.com/DavidAnson/markdownlint (4), github.com/eslint/eslint (2), github.com/withastro/astro (1) |
| `phpunit-failures-banner` | 7 | github.com/laravel/framework (7) |
| `podman-image-copy-failed` | 7 | github.com/rails/rails (7) |
| `rspec-rerun-command` | 7 | github.com/rubocop/rubocop (4), github.com/fastlane/fastlane (3) |
| `check-spelling-unrecognized-words` | 6 | github.com/jekyll/jekyll (6) |
| `deno-test-failed` | 6 | github.com/denoland/deno (6) |
| `node-test-fail-plain` | 6 | github.com/DavidAnson/markdownlint (6) |
| `prettier-check-drift` | 6 | github.com/rollup/rollup (5), github.com/eslint/eslint (1) |
| `cmd-path-not-found` | 5 | github.com/denoland/deno (3), github.com/openssl/openssl (1), github.com/tailwindlabs/tailwindcss (1) |
| `commit-lint-violation` | 5 | github.com/JetBrains/Exposed (5) |
| `exunit-failed-summary` | 5 | github.com/elixir-lang/elixir (3), github.com/phoenixframework/phoenix (1), github.com/rrrene/credo (1) |
| `exunit-failure-entry` | 5 | github.com/elixir-lang/elixir (3), github.com/phoenixframework/phoenix (1), github.com/rrrene/credo (1) |
| `flake8-violation` | 5 | github.com/scikit-learn/scikit-learn (3), github.com/django/django (1), github.com/doccano/doccano (1) |
| `gotestsum-run-summary` | 5 | github.com/microsoft/TypeScript (3), github.com/grafana/loki (1), github.com/moby/moby (1) |
| `gradle-test-summary-failed` | 5 | github.com/gradle/gradle (2), github.com/square/okhttp (2), github.com/spring-projects/spring-boot (1) |
| `mocha-test-fail` | 5 | github.com/eslint/eslint (5) |
| `pytest-conftest-import-error` | 5 | github.com/pallets/flask (3), github.com/pandas-dev/pandas (2) |
| `rustfmt-diff-drift` | 5 | github.com/sharkdp/fd (4), github.com/hyperium/hyper (1) |
| `stack-structured-error` | 5 | github.com/commercialhaskell/stack (4), github.com/jgm/pandoc (1) |
| `zizmor-gate-severity-fail` | 5 | github.com/google/re2 (3), github.com/google/xls (2) |
| `bazel-test-target-failed` | 4 | github.com/google/xls (4) |
| `composer-script-returned-error` | 4 | github.com/composer/composer (4) |
| `esbuild-build-failed` | 4 | github.com/prettier/prettier (4) |
| `fastlane-finished-with-errors` | 4 | github.com/fastlane/fastlane (4) |
| `ghc-source-error` | 4 | github.com/koalaman/shellcheck (4) |
| `nix-activation-conflict` | 4 | github.com/LnL7/nix-darwin (4) |
| `php-fatal-error-prefixed` | 4 | github.com/dotnet/aspnetcore (4) |
| `phpstan-found-errors` | 4 | github.com/phpstan/phpstan (3), github.com/composer/composer (1) |
| `podman-build-step-failed` | 4 | github.com/coreos/rpm-ostree (4) |
| `rubocop-self-lint-failed` | 4 | github.com/rubocop/rubocop (4) |
| `ruff-found-errors` | 4 | github.com/bitcoin/bitcoin (2), github.com/honojs/hono (1), github.com/scikit-learn/scikit-learn (1) |
| `stack-subprocess-exit-failure` | 4 | github.com/commercialhaskell/stack (4) |
| `zig-build-command-failed` | 4 | github.com/zigtools/zls (4) |
| `zig-build-summary-failed` | 4 | github.com/zigtools/zls (4) |
| `antora-fatal` | 3 | github.com/spring-projects/spring-boot (3) |
| `deno-ts-diagnostic` | 3 | github.com/honojs/hono (3) |
| `duckdb-test-failed` | 3 | github.com/duckdb/duckdb (3) |
| `duel-regression` | 3 | github.com/puma/puma (3) |
| `gh-api-http-reason-error` | 3 | github.com/elixir-lang/elixir (3) |
| `git-fetch-ref-not-found` | 3 | github.com/gin-gonic/gin (3) |
| `git-http-connect-failed` | 3 | github.com/meta/buck2 (3) |
| `github-actions-cache-not-found` | 3 | github.com/elixir-lang/elixir (3) |
| `go-compile-error` | 3 | github.com/aquasecurity/trivy (1), github.com/caddyserver/caddy (1), github.com/helm/helm (1) |
| `go-inconsistent-vendoring` | 3 | github.com/grafana/loki (3) |
| `gofmt-diff-wrapped` | 3 | github.com/mvdan/sh (3) |
| `mypy-type-error` | 3 | github.com/pandas-dev/pandas (2), github.com/pallets/flask (1) |
| `nix-eval-error-tree` | 3 | github.com/jgm/pandoc (3) |
| `node-command-failed-exit` | 3 | github.com/swiftlang/swift-syntax (3) |
| `npm-run-all-failed-tasks` | 3 | github.com/microsoft/TypeScript (3) |
| `nvim-test-assertion-detail` | 3 | github.com/neovim/neovim (3) |
| `phpunit-compact-failure-entry` | 3 | github.com/sebastianbergmann/phpunit (3) |
| `pnpm-error-code-bracketed` | 3 | github.com/withastro/astro (3) |
| `ruby-uncaught-exception` | 3 | github.com/Homebrew/brew (3) |
| `sphinx-build-problems` | 3 | github.com/pandas-dev/pandas (2), github.com/libuv/libuv (1) |
| `wait-on-check-conclusion-not-allowed` | 3 | github.com/flutter/packages (3) |
| `apt-error-package-not-found` | 2 | github.com/google/re2 (2) |
| `bazel-bazelisk-download-failed` | 2 | github.com/dtolnay/cxx (1), github.com/google/googletest (1) |
| `bitcoin-lint-check-failure` | 2 | github.com/bitcoin/bitcoin (2) |
| `cabal-testsuite-unexpected-fail` | 2 | github.com/haskell/cabal (2) |
| `cargo-msrv-unsupported` | 2 | github.com/niri-wm/niri (2) |
| `chocolatey-install-failed` | 2 | github.com/haskell/cabal (2) |
| `coverage-fail-under` | 2 | github.com/fastapi/fastapi (2) |
| `deno-fmt-not-formatted` | 2 | github.com/starship/starship (2) |
| `docker-build-failed` | 2 | github.com/Homebrew/brew (1), github.com/erlang/otp (1) |
| `eslint-ecosystem-plugin-failed` | 2 | github.com/dotnet/aspnetcore (2) |
| `fastlane-exit-status` | 2 | github.com/fastlane/fastlane (2) |
| `fileutils-bsd-illegal-option` | 2 | github.com/commercialhaskell/stack (2) |
| `fileutils-find-no-such-file` | 2 | github.com/dotnet/roslyn (1), github.com/microsoft/playwright (1) |
| `gh-api-validation-failed` | 2 | github.com/elixir-lang/elixir (2) |
| `gh-graphql-error` | 2 | github.com/prometheus-community/helm-charts (2) |
| `git-am-apply-failed` | 2 | github.com/openssl/openssl (2) |
| `go-runtime-panic` | 2 | github.com/containers/podman (1), github.com/google/googletest (1) |
| `goreleaser-pipe-timeout` | 2 | github.com/aquasecurity/trivy (2) |
| `hawk-finding-error` | 2 | github.com/astral-sh/ruff (2) |
| `just-recipe-fail` | 2 | github.com/pnpm/pnpm (2) |
| `maven-wrapper-main-missing` | 2 | github.com/google/guava (2) |
| `minitest-failure-report` | 2 | github.com/puma/puma (2) |
| `mix-error` | 2 | github.com/rrrene/credo (2) |
| `mypy-found-errors` | 2 | github.com/pallets/flask (1), github.com/pandas-dev/pandas (1) |
| `node-test-snapshot-assert-fail` | 2 | github.com/DavidAnson/markdownlint (2) |
| `phing-build-failed` | 2 | github.com/dtolnay/cxx (2) |
| `playwright-no-report-files` | 2 | github.com/microsoft/playwright (2) |
| `pnpm-error-tree` | 2 | github.com/pnpm/pnpm (2) |
| `powershell-error-record` | 2 | github.com/containers/podman (2) |
| `powershell-fully-qualified-error-id` | 2 | github.com/moby/moby (2) |
| `powershell-method-invocation-exception` | 2 | github.com/moby/moby (2) |
| `pyright-error-summary` | 2 | github.com/pandas-dev/pandas (2) |
| `pyright-type-error` | 2 | github.com/pandas-dev/pandas (2) |
| `pytest-timeout-dump` | 2 | github.com/python-poetry/poetry (2) |
| `python-unittest-fail` | 2 | github.com/doccano/doccano (2) |
| `redis-server-bugreport` | 2 | github.com/redis/redis (2) |
| `redis-test-exception` | 2 | github.com/redis/redis (2) |
| `sccache-server-startup-timeout` | 2 | github.com/google/googletest (2) |
| `swift-docc-compile-failed` | 2 | github.com/swiftlang/swift-syntax (2) |
| `verify-pr-title-invalid` | 2 | github.com/aquasecurity/trivy (2) |
| `apt-unable-to-locate-package` | 1 | github.com/koalaman/shellcheck (1) |
| `cabal-update-unexpected-response` | 1 | github.com/haskell/cabal (1) |
| `cargo-build-script-failed` | 1 | github.com/dtolnay/cxx (1) |
| `cargo-workspace-lints-errors` | 1 | github.com/oven-sh/bun (1) |
| `commit-lint-msg-overlong-line` | 1 | github.com/jgm/pandoc (1) |
| `credo-strict-suggestions` | 1 | github.com/rrrene/credo (1) |
| `docker-failed-to-copy` | 1 | github.com/BurntSushi/ripgrep (1) |
| `docker-push-unknown-blob` | 1 | github.com/erlang/otp (1) |
| `docker-registry-pull-failed` | 1 | github.com/phpstan/phpstan (1) |
| `dotnet-nuget-push-timeout` | 1 | github.com/AvaloniaUI/Avalonia (1) |
| `duckdb-binary-size-regression` | 1 | github.com/duckdb/duckdb (1) |
| `fileutils-checksum-no-such-file` | 1 | github.com/BurntSushi/ripgrep (1) |
| `ghcup-install-and-set-failed` | 1 | github.com/haskell/cabal (1) |
| `git-checkout-start-point-not-commit` | 1 | github.com/mvdan/sh (1) |
| `github-actions-checkout-ref-mismatch` | 1 | github.com/haskell/haskell-language-server (1) |
| `goreleaser-release-failed` | 1 | github.com/trufflesecurity/trufflehog (1) |
| `govulncheck-loading-packages-err` | 1 | github.com/grafana/loki (1) |
| `homebrew-master-branch-unsupported` | 1 | github.com/haskell/haskell-language-server (1) |
| `kotlinc-compile-error` | 1 | github.com/detekt/detekt (1) |
| `linkinator-broken-links` | 1 | github.com/DavidAnson/markdownlint (1) |
| `minitest-run-summary` | 1 | github.com/puma/puma (1) |
| `nix-hash-mismatch-fod` | 1 | github.com/anomalyco/opencode (1) |
| `node-exec-command-failed` | 1 | github.com/vercel/next.js (1) |
| `npm-invalid-dist-tag` | 1 | github.com/honojs/hono (1) |
| `pip-build-metadata-error` | 1 | github.com/google/re2 (1) |
| `pnpm-install-error-box` | 1 | github.com/vuejs/core (1) |
| `rust-error-timestamped` | 1 | github.com/ClickHouse/ClickHouse (1) |
| `rustc-doc-failed` | 1 | github.com/rust-analyzer/rust-analyzer (1) |
| `scorecard-action-error` | 1 | github.com/google/guava (1) |
| `semgrep-findings` | 1 | github.com/withastro/astro (1) |
| `shellcheck-finding` | 1 | github.com/hadolint/hadolint (1) |
| `size-limit-exceeded` | 1 | github.com/ant-design/ant-design (1) |
| `stack-http-exception-request` | 1 | github.com/haskell/haskell-language-server (1) |
| `swift-fatal-error` | 1 | github.com/vapor/vapor (1) |
| `swift-testing-runner-crash` | 1 | github.com/vapor/vapor (1) |
| `winget-releaser-token-invalid` | 1 | github.com/pnpm/pnpm (1) |
| `xcodebuild-build-failed` | 1 | github.com/curl/curl (1) |
| `actionlint-shellcheck-issue` | 0 |  |
| `adb-device-not-found` | 0 |  |
| `api-extractor-semantic-error` | 0 |  |
| `apt-error-fetch-failed` | 0 |  |
| `apt-held-broken-packages` | 0 |  |
| `apt-package-unavailable` | 0 |  |
| `apt-subprocess-error` | 0 |  |
| `autoconf-configure-error` | 0 |  |
| `bazel-loading-phase-error` | 0 |  |
| `bazel-undeclared-target-option` | 0 |  |
| `bitcoin-fuzz-target-failure` | 0 |  |
| `bitcoin-qa-assets-download-failed` | 0 |  |
| `black-would-reformat` | 0 |  |
| `box-requirements-not-ready` | 0 |  |
| `bun-errno-fatal` | 0 |  |
| `bun-error-json` | 0 |  |
| `bun-install-download-fail` | 0 |  |
| `bundler-gem-install-failed` | 0 |  |
| `bundler-lockfile-missing-frozen` | 0 |  |
| `busted-htest-error-entry` | 0 |  |
| `busted-htest-failed-test-entry` | 0 |  |
| `busted-htest-failure-banner` | 0 |  |
| `cabal-build-failed` | 0 |  |
| `cabal-changelog-parse-failed` | 0 |  |
| `cabal-changelog-validation-failed` | 0 |  |
| `cabal-changelog-yaml-parse-exception` | 0 |  |
| `cargo-build-warnings-denied` | 0 |  |
| `cargo-cooldowns-violation` | 0 |  |
| `cargo-deny-cargo-invocation-failed` | 0 |  |
| `cargo-deny-check-summary` | 0 |  |
| `cargo-deny-lint-error` | 0 |  |
| `cargo-dep-source-load-failed` | 0 |  |
| `cargo-dist-missing-requirement` | 0 |  |
| `cargo-git-checkout-failed` | 0 |  |
| `cargo-llvm-cov-error` | 0 |  |
| `cargo-locked-lockfile-drift` | 0 |  |
| `cargo-machete-unused-deps` | 0 |  |
| `cargo-manifest-load-failed` | 0 |  |
| `cargo-no-matching-package` | 0 |  |
| `cargo-publish-failed` | 0 |  |
| `cargo-publish-prepare-failed` | 0 |  |
| `cargo-verify-manifest-failed` | 0 |  |
| `cargo-version-conflict` | 0 |  |
| `changesets-exited-error` | 0 |  |
| `checksrc-failed` | 0 |  |
| `checkstyle-error` | 0 |  |
| `clang-format-lint-diff` | 0 |  |
| `cloudflare-api-error` | 0 |  |
| `cloudflare-apierror-box` | 0 |  |
| `cloudflare-wrangler-error-box` | 0 |  |
| `cloudflare-wrangler-strict-abort` | 0 |  |
| `cmake-dev-warning-error` | 0 |  |
| `cmakelint-violation` | 0 |  |
| `codecov-upload-failed` | 0 |  |
| `codeowners-validator-checks-failed` | 0 |  |
| `composer-missing-composer-json` | 0 |  |
| `composer-repo-download-fail` | 0 |  |
| `copilot-cli-error` | 0 |  |
| `copilot-cli-no-platform-package` | 0 |  |
| `copilot-harness-model-alias-failed` | 0 |  |
| `copilot-quota-exhausted` | 0 |  |
| `copilot-review-worker-verification-failed` | 0 |  |
| `copilot-session-model-rate-limit` | 0 |  |
| `copilot-session-transcript-missing` | 0 |  |
| `corepack-fetch-http-error` | 0 |  |
| `credo-result-diff-issue` | 0 |  |
| `cspell-issues-found` | 0 |  |
| `curl-linkcheck-missing-url` | 0 |  |
| `curl-runtests-test-part-failed` | 0 |  |
| `curl-runtests-testfail` | 0 |  |
| `docker-daemon-connect-failed` | 0 |  |
| `docker-failed-request` | 0 |  |
| `docusaurus-bundle-error` | 0 |  |
| `dotnet-nuget-restore-error` | 0 |  |
| `dotnet-unhandled-exception` | 0 |  |
| `dpkg-error-processing` | 0 |  |
| `dpkg-unrecoverable-fatal-error` | 0 |  |
| `duckdb-batch-retries-exhausted` | 0 |  |
| `duckdb-plan-cost-regression` | 0 |  |
| `duckdb-ran-tests-incomplete` | 0 |  |
| `duel-regressed-summary` | 0 |  |
| `ecosystem-analyzer-clone-failed` | 0 |  |
| `ecosystem-analyzer-new-project-failures` | 0 |  |
| `emmylua-diagnostic` | 0 |  |
| `erlang-signal-stack-failed` | 0 |  |
| `esbuild-js-api-tests-failed` | 0 |  |
| `escript-exception` | 0 |  |
| `eslint-cli-fatal-error` | 0 |  |
| `eslint-offense-line` | 0 |  |
| `fastlane-itms-probe-failed` | 0 |  |
| `fileutils-cp-usage-error` | 0 |  |
| `flutter-bots-command-failed` | 0 |  |
| `flutter-bots-error-box` | 0 |  |
| `fnm-download-failed` | 0 |  |
| `forgejo-actions-poll-noise` | 0 |  |
| `forgejo-actions-runner-version-info` | 0 |  |
| `freebsd-rtld-shared-object-missing` | 0 |  |
| `gh-actions-lock-token-not-found` | 0 |  |
| `gh-actions-lock-verify-drift` | 0 |  |
| `gh-api-empty-json-response` | 0 |  |
| `gh-api-http-error` | 0 |  |
| `gh-api-http-server-error` | 0 |  |
| `gh-api-integration-error` | 0 |  |
| `gh-api-json-decode-invalid-char` | 0 |  |
| `gh-api-non-200-status` | 0 |  |
| `gh-api-non-json-response` | 0 |  |
| `gh-attestation-remote-image-fetch-failed` | 0 |  |
| `gh-cli-error` | 0 |  |
| `gh-pr-create-already-exists` | 0 |  |
| `gh-release-verify-tag-missing` | 0 |  |
| `gha-mjolnir-issue-close-failed` | 0 |  |
| `ghc-commit-buffer-encoding-error` | 0 |  |
| `ghc-gcc-phase-failure` | 0 |  |
| `git-checkout-local-changes` | 0 |  |
| `git-fatal-invalid-commit-name` | 0 |  |
| `git-http-access-denied` | 0 |  |
| `git-http-transport-failed` | 0 |  |
| `git-pkgs-lookup-error` | 0 |  |
| `git-push-auth-failed` | 0 |  |
| `git-push-rejected` | 0 |  |
| `git-ssh-remote-read-failed` | 0 |  |
| `github-actions-raw-error-command` | 0 |  |
| `gitleaks-leaks-found` | 0 |  |
| `go-fix-diff` | 0 |  |
| `go-install-toolchain-mismatch` | 0 |  |
| `go-mod-fetch-error` | 0 |  |
| `go-mod-gosum-missing` | 0 |  |
| `go-mod-parse-error` | 0 |  |
| `go-mod-tidy-diff` | 0 |  |
| `go-mod-updates-needed` | 0 |  |
| `go-mod-verify-failed` | 0 |  |
| `go-test-compile-error` | 0 |  |
| `go-toolchain-mismatch` | 0 |  |
| `gofmt-diff` | 0 |  |
| `golangci-lint-config-invalid` | 0 |  |
| `gotestfmt-test-fail` | 0 |  |
| `gotmplfmt-diff` | 0 |  |
| `grafana-backport-failed` | 0 |  |
| `hdiutil-cmd-failed` | 0 |  |
| `homebrew-portable-ruby-failed` | 0 |  |
| `homebrew-update-locked` | 0 |  |
| `html-proofer-external-link-failed` | 0 |  |
| `html-proofer-found-failures` | 0 |  |
| `infra-disk-quota-exceeded` | 0 |  |
| `infra-fallocate-enospc` | 0 |  |
| `infra-runner-file-command-eacces` | 0 |  |
| `insta-unreferenced-snapshots` | 0 |  |
| `jq-error` | 0 |  |
| `knip-unused-section` | 0 |  |
| `ld-so-glibc-version-not-found` | 0 |  |
| `ld-so-shared-object-load-error` | 0 |  |
| `lintcommit-invalid-message` | 0 |  |
| `logrus-fatal` | 0 |  |
| `mage-drift-gate-echo` | 0 |  |
| `mastodon-github-action-post-error` | 0 |  |
| `mdl-finding` | 0 |  |
| `meson-subproject-not-buildable` | 0 |  |
| `mkdocs-strict-mode-abort` | 0 |  |
| `mordant-findings-over-baseline` | 0 |  |
| `mport-fetch-error` | 0 |  |
| `muffet-link-error` | 0 |  |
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
| `node-unhandled-error-event` | 0 |  |
| `notarytool-agreement-expired` | 0 |  |
| `npm-audit-unresolved` | 0 |  |
| `npm-auth-error` | 0 |  |
| `npm-config-error` | 0 |  |
| `npm-git-reference-not-found` | 0 |  |
| `npm-missing-script` | 0 |  |
| `npm-network-error` | 0 |  |
| `npm-not-found` | 0 |  |
| `npm-notarget` | 0 |  |
| `npm-tlog-entry-error` | 0 |  |
| `nvim-test-run-fail` | 0 |  |
| `octokit-request-error` | 0 |  |
| `opencv-build-warnings-counted` | 0 |  |
| `opencv-dnn-test-error` | 0 |  |
| `openssl-configure-failed` | 0 |  |
| `oxlint-found-errors` | 0 |  |
| `pacman-retrieve-failed` | 0 |  |
| `php-fatal-error` | 0 |  |
| `php-fatal-out-of-memory` | 0 |  |
| `php-heap-init-failed` | 0 |  |
| `phpstan-invalid-configuration` | 0 |  |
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
| `powershell-cim-object-not-found` | 0 |  |
| `powershell-concise-view-error` | 0 |  |
| `powershell-concise-view-exception-head` | 0 |  |
| `proselint-finding` | 0 |  |
| `puppeteer-browser-download-failed` | 0 |  |
| `pyanalyze-error-findings` | 0 |  |
| `pyspelling-check-failed` | 0 |  |
| `python-argparse-expected-argument` | 0 |  |
| `python-argparse-missing-required-args` | 0 |  |
| `python-logging-critical-message` | 0 |  |
| `python-traceback-warning-as-error` | 0 |  |
| `qunit-headless-chrome-failed` | 0 |  |
| `redis-cli-cluster-node-error` | 0 |  |
| `redis-cli-could-not-connect` | 0 |  |
| `rsync-error` | 0 |  |
| `ruby-errno-exception` | 0 |  |
| `ruby-name-error` | 0 |  |
| `rubygems-ext-build-exit-code` | 0 |  |
| `rubygems-extconf-failed` | 0 |  |
| `rubygems-native-ext-build-error` | 0 |  |
| `rubygems-repush-not-allowed` | 0 |  |
| `rust-panic-abort-nonunwinding` | 0 |  |
| `rust-test-panic-timestamped` | 0 |  |
| `rustup-download-failed` | 0 |  |
| `scorecard-action-signing-error` | 0 |  |
| `sde-execve-failed` | 0 |  |
| `sdkmanager-package-prepare-failed` | 0 |  |
| `semgrep-invalid-api-key` | 0 |  |
| `semgrep-scan-start-failed` | 0 |  |
| `shell-bash-unbound-variable` | 0 |  |
| `shell-bus-error` | 0 |  |
| `shell-cp-usage-error` | 0 |  |
| `shell-segmentation-fault` | 0 |  |
| `shell-syntax-error` | 0 |  |
| `signtool-error` | 0 |  |
| `simple-token-service-request-failed` | 0 |  |
| `sorbet-error` | 0 |  |
| `sphinx-build-traceback` | 0 |  |
| `sphinx-linkcheck-broken-link` | 0 |  |
| `sphinx-lint-finding` | 0 |  |
| `sst-concurrent-lock` | 0 |  |
| `sst-unexpected-error` | 0 |  |
| `swift-api-digester-breaking-change` | 0 |  |
| `swift-testing-test-failed` | 0 |  |
| `swift-tools-version-mismatch` | 0 |  |
| `systemd-ci-unit-fail` | 0 |  |
| `tap-render-fail` | 0 |  |
| `taplo-fmt-check-not-formatted` | 0 |  |
| `tar-exiting-failure-status` | 0 |  |
| `tmt-usage-error` | 0 |  |
| `tombi-lint-failed` | 0 |  |
| `trivy-misconf-failures` | 0 |  |
| `trivy-vuln-found` | 0 |  |
| `trufflehog-secret-found` | 0 |  |
| `trufflehog-unverified-secret` | 0 |  |
| `typos-correction-error` | 0 |  |
| `unzip-cannot-find-zipfile-directory` | 0 |  |
| `utoo-dependency-resolution-failed` | 0 |  |
| `utoo-install-download-failed` | 0 |  |
| `uv-require-hashes-unpinned` | 0 |  |
| `vale-alert-line` | 0 |  |
| `valgrind-suppression-template` | 0 |  |
| `vite-plus-runtime-download-failed` | 0 |  |
| `wait-on-check-never-run` | 0 |  |
| `warp-out-of-credits` | 0 |  |
| `webpack-hook-error` | 0 |  |
| `xcodebuild-command-failed` | 0 |  |
| `xmllint-parser-error` | 0 |  |
| `xunit-assert-failure` | 0 |  |
| `yarn-berry-error` | 0 |  |
| `yum-repo-unavailable` | 0 |  |
| `zizmor-audit-error` | 0 |  |
| `zizmor-fatal-no-audit` | 0 |  |
| `zizmor-findings-summary` | 0 |  |

零命中规则 (288 条, dead_rules 候选 — 语料未覆盖的工具或正则失效):
- `actionlint-shellcheck-issue`
- `adb-device-not-found`
- `api-extractor-semantic-error`
- `apt-error-fetch-failed`
- `apt-held-broken-packages`
- `apt-package-unavailable`
- `apt-subprocess-error`
- `autoconf-configure-error`
- `bazel-loading-phase-error`
- `bazel-undeclared-target-option`
- `bitcoin-fuzz-target-failure`
- `bitcoin-qa-assets-download-failed`
- `black-would-reformat`
- `box-requirements-not-ready`
- `bun-errno-fatal`
- `bun-error-json`
- `bun-install-download-fail`
- `bundler-gem-install-failed`
- `bundler-lockfile-missing-frozen`
- `busted-htest-error-entry`
- `busted-htest-failed-test-entry`
- `busted-htest-failure-banner`
- `cabal-build-failed`
- `cabal-changelog-parse-failed`
- `cabal-changelog-validation-failed`
- `cabal-changelog-yaml-parse-exception`
- `cargo-build-warnings-denied`
- `cargo-cooldowns-violation`
- `cargo-deny-cargo-invocation-failed`
- `cargo-deny-check-summary`
- `cargo-deny-lint-error`
- `cargo-dep-source-load-failed`
- `cargo-dist-missing-requirement`
- `cargo-git-checkout-failed`
- `cargo-llvm-cov-error`
- `cargo-locked-lockfile-drift`
- `cargo-machete-unused-deps`
- `cargo-manifest-load-failed`
- `cargo-no-matching-package`
- `cargo-publish-failed`
- `cargo-publish-prepare-failed`
- `cargo-verify-manifest-failed`
- `cargo-version-conflict`
- `changesets-exited-error`
- `checksrc-failed`
- `checkstyle-error`
- `clang-format-lint-diff`
- `cloudflare-api-error`
- `cloudflare-apierror-box`
- `cloudflare-wrangler-error-box`
- `cloudflare-wrangler-strict-abort`
- `cmake-dev-warning-error`
- `cmakelint-violation`
- `codecov-upload-failed`
- `codeowners-validator-checks-failed`
- `composer-missing-composer-json`
- `composer-repo-download-fail`
- `copilot-cli-error`
- `copilot-cli-no-platform-package`
- `copilot-harness-model-alias-failed`
- `copilot-quota-exhausted`
- `copilot-review-worker-verification-failed`
- `copilot-session-model-rate-limit`
- `copilot-session-transcript-missing`
- `corepack-fetch-http-error`
- `credo-result-diff-issue`
- `cspell-issues-found`
- `curl-linkcheck-missing-url`
- `curl-runtests-test-part-failed`
- `curl-runtests-testfail`
- `docker-daemon-connect-failed`
- `docker-failed-request`
- `docusaurus-bundle-error`
- `dotnet-nuget-restore-error`
- `dotnet-unhandled-exception`
- `dpkg-error-processing`
- `dpkg-unrecoverable-fatal-error`
- `duckdb-batch-retries-exhausted`
- `duckdb-plan-cost-regression`
- `duckdb-ran-tests-incomplete`
- `duel-regressed-summary`
- `ecosystem-analyzer-clone-failed`
- `ecosystem-analyzer-new-project-failures`
- `emmylua-diagnostic`
- `erlang-signal-stack-failed`
- `esbuild-js-api-tests-failed`
- `escript-exception`
- `eslint-cli-fatal-error`
- `eslint-offense-line`
- `fastlane-itms-probe-failed`
- `fileutils-cp-usage-error`
- `flutter-bots-command-failed`
- `flutter-bots-error-box`
- `fnm-download-failed`
- `forgejo-actions-poll-noise`
- `forgejo-actions-runner-version-info`
- `freebsd-rtld-shared-object-missing`
- `gh-actions-lock-token-not-found`
- `gh-actions-lock-verify-drift`
- `gh-api-empty-json-response`
- `gh-api-http-error`
- `gh-api-http-server-error`
- `gh-api-integration-error`
- `gh-api-json-decode-invalid-char`
- `gh-api-non-200-status`
- `gh-api-non-json-response`
- `gh-attestation-remote-image-fetch-failed`
- `gh-cli-error`
- `gh-pr-create-already-exists`
- `gh-release-verify-tag-missing`
- `gha-mjolnir-issue-close-failed`
- `ghc-commit-buffer-encoding-error`
- `ghc-gcc-phase-failure`
- `git-checkout-local-changes`
- `git-fatal-invalid-commit-name`
- `git-http-access-denied`
- `git-http-transport-failed`
- `git-pkgs-lookup-error`
- `git-push-auth-failed`
- `git-push-rejected`
- `git-ssh-remote-read-failed`
- `github-actions-raw-error-command`
- `gitleaks-leaks-found`
- `go-fix-diff`
- `go-install-toolchain-mismatch`
- `go-mod-fetch-error`
- `go-mod-gosum-missing`
- `go-mod-parse-error`
- `go-mod-tidy-diff`
- `go-mod-updates-needed`
- `go-mod-verify-failed`
- `go-test-compile-error`
- `go-toolchain-mismatch`
- `gofmt-diff`
- `golangci-lint-config-invalid`
- `gotestfmt-test-fail`
- `gotmplfmt-diff`
- `grafana-backport-failed`
- `hdiutil-cmd-failed`
- `homebrew-portable-ruby-failed`
- `homebrew-update-locked`
- `html-proofer-external-link-failed`
- `html-proofer-found-failures`
- `infra-disk-quota-exceeded`
- `infra-fallocate-enospc`
- `infra-runner-file-command-eacces`
- `insta-unreferenced-snapshots`
- `jq-error`
- `knip-unused-section`
- `ld-so-glibc-version-not-found`
- `ld-so-shared-object-load-error`
- `lintcommit-invalid-message`
- `logrus-fatal`
- `mage-drift-gate-echo`
- `mastodon-github-action-post-error`
- `mdl-finding`
- `meson-subproject-not-buildable`
- `mkdocs-strict-mode-abort`
- `mordant-findings-over-baseline`
- `mport-fetch-error`
- `muffet-link-error`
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
- `node-unhandled-error-event`
- `notarytool-agreement-expired`
- `npm-audit-unresolved`
- `npm-auth-error`
- `npm-config-error`
- `npm-git-reference-not-found`
- `npm-missing-script`
- `npm-network-error`
- `npm-not-found`
- `npm-notarget`
- `npm-tlog-entry-error`
- `nvim-test-run-fail`
- `octokit-request-error`
- `opencv-build-warnings-counted`
- `opencv-dnn-test-error`
- `openssl-configure-failed`
- `oxlint-found-errors`
- `pacman-retrieve-failed`
- `php-fatal-error`
- `php-fatal-out-of-memory`
- `php-heap-init-failed`
- `phpstan-invalid-configuration`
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
- `powershell-cim-object-not-found`
- `powershell-concise-view-error`
- `powershell-concise-view-exception-head`
- `proselint-finding`
- `puppeteer-browser-download-failed`
- `pyanalyze-error-findings`
- `pyspelling-check-failed`
- `python-argparse-expected-argument`
- `python-argparse-missing-required-args`
- `python-logging-critical-message`
- `python-traceback-warning-as-error`
- `qunit-headless-chrome-failed`
- `redis-cli-cluster-node-error`
- `redis-cli-could-not-connect`
- `rsync-error`
- `ruby-errno-exception`
- `ruby-name-error`
- `rubygems-ext-build-exit-code`
- `rubygems-extconf-failed`
- `rubygems-native-ext-build-error`
- `rubygems-repush-not-allowed`
- `rust-panic-abort-nonunwinding`
- `rust-test-panic-timestamped`
- `rustup-download-failed`
- `scorecard-action-signing-error`
- `sde-execve-failed`
- `sdkmanager-package-prepare-failed`
- `semgrep-invalid-api-key`
- `semgrep-scan-start-failed`
- `shell-bash-unbound-variable`
- `shell-bus-error`
- `shell-cp-usage-error`
- `shell-segmentation-fault`
- `shell-syntax-error`
- `signtool-error`
- `simple-token-service-request-failed`
- `sorbet-error`
- `sphinx-build-traceback`
- `sphinx-linkcheck-broken-link`
- `sphinx-lint-finding`
- `sst-concurrent-lock`
- `sst-unexpected-error`
- `swift-api-digester-breaking-change`
- `swift-testing-test-failed`
- `swift-tools-version-mismatch`
- `systemd-ci-unit-fail`
- `tap-render-fail`
- `taplo-fmt-check-not-formatted`
- `tar-exiting-failure-status`
- `tmt-usage-error`
- `tombi-lint-failed`
- `trivy-misconf-failures`
- `trivy-vuln-found`
- `trufflehog-secret-found`
- `trufflehog-unverified-secret`
- `typos-correction-error`
- `unzip-cannot-find-zipfile-directory`
- `utoo-dependency-resolution-failed`
- `utoo-install-download-failed`
- `uv-require-hashes-unpinned`
- `vale-alert-line`
- `valgrind-suppression-template`
- `vite-plus-runtime-download-failed`
- `wait-on-check-never-run`
- `warp-out-of-credits`
- `webpack-hook-error`
- `xcodebuild-command-failed`
- `xmllint-parser-error`
- `xunit-assert-failure`
- `yarn-berry-error`
- `yum-repo-unavailable`
- `zizmor-audit-error`
- `zizmor-fatal-no-audit`
- `zizmor-findings-summary`

总命中口径 = signal fragment ∪ noise 剔除区块, 全样本域 (liveness)。
</details>
