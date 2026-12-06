# log-skimmer 回测报告 (每周自动刷新)

- 时点: 2026-12-06 · verdict: **pass** · 引擎 `0efc7e7` · 规则 `2d2dd74` · 语料 `5ade237`
- 运行记录: https://github.com/luochen1990/log-skimmer-rules/actions/runs/47648630431 · 消费方: README 徽章 — 本文件即其数据源, 勿手工编辑
- 规则 bundle: rules-bundle.json (456 规则) — userscript 消费源 (README §5)

## 判定: ✅ PASS

- 对比模式: dual-run compare

语料集漂移 (非违例, 人工核对):
- github.com/ClickHouse/ClickHouse: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/DeterminateSystems/nix-installer: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/JamesNK/Newtonsoft.Json: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/anomalyco/opencode: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/apache/kafka: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/astral-sh/ruff: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/bitnami/charts: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/django/django: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/duckdb/duckdb: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/facebook/react: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/kubernetes/kubernetes: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/nix-community/nix-direnv: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/openssl/openssl: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/pandas-dev/pandas: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/pnpm/pnpm: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/protocolbuffers/protobuf: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/psf/black: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/serde-rs/serde: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/symfony/symfony: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/uutils/coreutils: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/vercel/next.js: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/yarnpkg/berry: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent

## gated 组 (断言面)

| 样本 | FN | FP率 | FP行 | 零块 | 边界违例 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1341 | 0 | 0.02% | 111 | 0 | 0 | 99.29% | 99.39% |

## exempt 组 (报告面, 不进断言 — 豁免余量 = 逐仓适配进度)

豁免样本 246 对 / 豁免仓 24 个 (sidecar gate_exempt: true)。

| 样本 | FN(镜像) | FP率(镜像) | 零块(镜像) | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- |
| 246 | 1 | 0.47% | 0 | 99.1% | 99.34% |

## 规则健康档案

- 诊断覆盖率: 1009/1136 = 88.82% (含 ≥1 非 restating/trivial 失败块的失败族样本 — FN 保证有块, 覆盖保证块由内容决定)
- 分级: trivial (原 restating) 1 (结论复述安全网) / diagnostic 216 (内容决定, 计覆盖) / boundary 5 (断裂带, 人工审)
- 完整健康表 (PPV/Wilson/lift/spec/intent 核对): [reports 分支 rules-health.md](https://github.com/luochen1990/log-skimmer-rules/blob/reports/rules-health.md)

<details>
<summary>逐仓分解 (150 仓) — 样本/豁免/FN/FP/零块/压缩率</summary>

| repo | 样本 | 豁免 | FN | FP率 | 零块 | 边界 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `github.com/Alamofire/Alamofire` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.8% |
| `github.com/AvaloniaUI/Avalonia` | 11 | 0 | 0 | 0% | 0 | 0 | 99.32% | 99.49% |
| `github.com/BurntSushi/ripgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.58% | 99.68% |
| `github.com/ClickHouse/ClickHouse` | 11 | 0 | 0 | 0% | 0 | 0 | 99.49% | 99.3% |
| `github.com/DavidAnson/markdownlint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.47% | 99.11% |
| `github.com/DeterminateSystems/magic-nix-cache` | 7 | 7 | 0 | 0.04% | 0 | 0 | 99.75% | 99.75% |
| `github.com/DeterminateSystems/nix-installer` | 3 | 3 | 0 | 0% | 0 | 0 | 99.66% | 99.45% |
| `github.com/Homebrew/brew` | 11 | 0 | 0 | 0% | 0 | 0 | 99.66% | 99.66% |
| `github.com/JamesNK/Newtonsoft.Json` | 3 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.92% |
| `github.com/JetBrains/Exposed` | 11 | 0 | 0 | 0% | 0 | 0 | 99.01% | 99.64% |
| `github.com/LnL7/nix-darwin` | 11 | 0 | 0 | 0% | 0 | 0 | 84.58% | 99.76% |
| `github.com/alacritty/alacritty` | 11 | 0 | 0 | 0% | 0 | 0 | 99.05% | 99.44% |
| `github.com/anomalyco/opencode` | 19 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.9% |
| `github.com/ant-design/ant-design` | 11 | 0 | 0 | 0% | 0 | 0 | 97.02% | 98.33% |
| `github.com/apache/kafka` | 11 | 0 | 0 | 0% | 0 | 0 | 99.76% | 99.79% |
| `github.com/aquasecurity/trivy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.56% | 99.64% |
| `github.com/astral-sh/ruff` | 11 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.94% |
| `github.com/bbernhard/signal-cli-rest-api` | 11 | 11 | 0 | 0% | 0 | 0 | 99.44% | 99.44% |
| `github.com/bitcoin/bitcoin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.35% | 99.72% |
| `github.com/bitnami/charts` | 11 | 11 | 0 | 0% | 0 | 0 | 98.94% | 98.94% |
| `github.com/cachix/devenv` | 11 | 11 | 0 | 0% | 0 | 0 | 99.01% | 99.07% |
| `github.com/caddyserver/caddy` | 7 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.92% |
| `github.com/catchorg/Catch2` | 11 | 0 | 0 | 0% | 0 | 0 | 98.51% | 98.77% |
| `github.com/chipsalliance/verible` | 11 | 11 | 0 | 0.06% | 0 | 0 | 99.84% | 99.88% |
| `github.com/cli/cli` | 11 | 0 | 0 | 0% | 0 | 0 | 97.23% | 99.23% |
| `github.com/commercialhaskell/stack` | 10 | 0 | 0 | 0.02% | 0 | 0 | 99.91% | 99.91% |
| `github.com/composer/composer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.42% | 99.48% |
| `github.com/containers/podman` | 11 | 11 | 0 | 0% | 0 | 0 | 99.72% | 99.76% |
| `github.com/coreos/rpm-ostree` | 11 | 11 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/curl/curl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.49% | 99.8% |
| `github.com/dandavison/delta` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.29% |
| `github.com/denoland/deno` | 10 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.93% |
| `github.com/detekt/detekt` | 11 | 0 | 0 | 0% | 0 | 0 | 99.04% | 99.62% |
| `github.com/diffplug/spotless` | 11 | 0 | 0 | 0% | 0 | 0 | 99.41% | 99.78% |
| `github.com/django/django` | 11 | 0 | 0 | 0% | 0 | 0 | 99.71% | 99.91% |
| `github.com/doccano/doccano` | 11 | 11 | 0 | 0% | 0 | 0 | 99.79% | 99.87% |
| `github.com/dotnet/aspnetcore` | 11 | 0 | 0 | 0% | 0 | 0 | 99.74% | 99.71% |
| `github.com/dotnet/roslyn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.96% |
| `github.com/dotnet/runtime` | 11 | 0 | 0 | 0% | 0 | 0 | 99.82% | 99.93% |
| `github.com/dtolnay/cxx` | 11 | 11 | 0 | 0% | 0 | 0 | 99.55% | 99.59% |
| `github.com/duckdb/duckdb` | 11 | 0 | 0 | 0% | 0 | 0 | 98.85% | 97.07% |
| `github.com/elixir-lang/elixir` | 11 | 0 | 0 | 0% | 0 | 0 | 99.51% | 99.63% |
| `github.com/erlang/otp` | 11 | 0 | 0 | 0% | 0 | 0 | 98.17% | 99.41% |
| `github.com/eslint/eslint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.44% |
| `github.com/etcd-io/etcd` | 11 | 0 | 0 | 0.05% | 0 | 0 | 99.72% | 99.72% |
| `github.com/evanw/esbuild` | 6 | 0 | 0 | 0% | 0 | 0 | 99.34% | 99.64% |
| `github.com/facebook/react` | 11 | 11 | 0 | 0% | 0 | 0 | 99.02% | 99.63% |
| `github.com/fastapi/fastapi` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.85% |
| `github.com/fastlane/fastlane` | 11 | 0 | 0 | 0% | 0 | 0 | 99.56% | 99.56% |
| `github.com/flutter/flutter` | 11 | 0 | 0 | 0% | 0 | 0 | 99.56% | 99.84% |
| `github.com/flutter/packages` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.8% |
| `github.com/fmtlib/fmt` | 11 | 0 | 0 | 0% | 0 | 0 | 99.45% | 99.6% |
| `github.com/gin-gonic/gin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.78% |
| `github.com/gohugoio/hugo` | 11 | 0 | 0 | 0% | 0 | 0 | 97.46% | 97.15% |
| `github.com/golangci/golangci-lint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.81% |
| `github.com/google/auto` | 11 | 11 | 0 | 7.42% | 0 | 0 | 89.51% | 92.37% |
| `github.com/google/benchmark` | 6 | 0 | 0 | 0% | 0 | 0 | 99.48% | 99.48% |
| `github.com/google/error-prone` | 11 | 11 | 0 | 0% | 0 | 0 | 99.42% | 99.74% |
| `github.com/google/googletest` | 11 | 0 | 0 | 0% | 0 | 0 | 96.64% | 99.46% |
| `github.com/google/guava` | 9 | 0 | 0 | 0% | 0 | 0 | 99.01% | 99.43% |
| `github.com/google/re2` | 7 | 7 | 0 | 0% | 0 | 0 | 95.42% | 95.42% |
| `github.com/google/xls` | 11 | 11 | 0 | 0% | 0 | 0 | 99.61% | 99.93% |
| `github.com/gradle/gradle` | 11 | 0 | 0 | 0% | 0 | 0 | 99.47% | 99.9% |
| `github.com/grafana/helm-charts` | 11 | 11 | 0 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/grafana/loki` | 11 | 0 | 0 | 0.35% | 0 | 0 | 99.39% | 99.48% |
| `github.com/grpc/grpc-go` | 11 | 0 | 0 | 0% | 0 | 0 | 98.04% | 98.64% |
| `github.com/hadolint/hadolint` | 9 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.8% |
| `github.com/hashicorp/terraform` | 11 | 11 | 0 | 1.32% | 0 | 0 | 99.68% | 99.68% |
| `github.com/haskell/cabal` | 11 | 0 | 0 | 0% | 0 | 0 | 99.97% | 99.97% |
| `github.com/haskell/haskell-language-server` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.87% |
| `github.com/helm/helm` | 11 | 0 | 0 | 0.03% | 0 | 0 | 99.74% | 99.9% |
| `github.com/honojs/hono` | 11 | 0 | 0 | 0% | 0 | 0 | 98.97% | 99.54% |
| `github.com/hyperium/hyper` | 11 | 0 | 0 | 0% | 0 | 0 | 99.37% | 99.56% |
| `github.com/jekyll/jekyll` | 11 | 0 | 0 | 0.1% | 0 | 0 | 97.34% | 98.38% |
| `github.com/jgm/pandoc` | 11 | 0 | 0 | 0% | 0 | 0 | 97.12% | 99.94% |
| `github.com/koalaman/shellcheck` | 11 | 0 | 0 | 0% | 0 | 0 | 98.55% | 99.27% |
| `github.com/kubernetes/kubernetes` | 3 | 0 | 0 | 0% | 0 | 0 | 99.98% | 99.98% |
| `github.com/laravel/framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.18% | 99.74% |
| `github.com/libuv/libuv` | 11 | 0 | 0 | 0% | 0 | 0 | 99.68% | 99.84% |
| `github.com/luarocks/luarocks` | 11 | 0 | 0 | 0% | 0 | 0 | 99.66% | 99.66% |
| `github.com/meta/buck2` | 11 | 11 | 0 | 0% | 0 | 0 | 99.78% | 99.93% |
| `github.com/microsoft/TypeScript` | 11 | 0 | 0 | 0.04% | 0 | 0 | 99.11% | 99.34% |
| `github.com/microsoft/playwright` | 11 | 0 | 0 | 0% | 0 | 0 | 98.52% | 99.54% |
| `github.com/mitmproxy/mitmproxy` | 11 | 0 | 0 | 0% | 0 | 0 | 98.4% | 99.19% |
| `github.com/moby/moby` | 11 | 0 | 0 | 0% | 0 | 0 | 98.33% | 98.33% |
| `github.com/mockito/mockito` | 11 | 0 | 0 | 0% | 0 | 0 | 99.13% | 99.8% |
| `github.com/mvdan/sh` | 11 | 0 | 0 | 0% | 0 | 0 | 92.18% | 92.18% |
| `github.com/neovim/neovim` | 11 | 0 | 0 | 0.01% | 0 | 0 | 99.78% | 99.31% |
| `github.com/niri-wm/niri` | 18 | 0 | 0 | 0% | 0 | 0 | 99.3% | 99.73% |
| `github.com/nix-community/home-manager` | 19 | 0 | 0 | 0% | 0 | 0 | 96.54% | 99.69% |
| `github.com/nix-community/nix-direnv` | 4 | 0 | 0 | 0% | 0 | 0 | 99.74% | 99.84% |
| `github.com/nlohmann/json` | 11 | 0 | 0 | 0.18% | 0 | 0 | 99.58% | 99.72% |
| `github.com/nvim-telescope/telescope.nvim` | 11 | 0 | 0 | 0% | 0 | 0 | 86.69% | 82.82% |
| `github.com/openai/openai-python` | 11 | 0 | 0 | 0% | 0 | 0 | 99.27% | 99.69% |
| `github.com/opencv/opencv` | 10 | 0 | 0 | 0.08% | 0 | 0 | 99.89% | 99.87% |
| `github.com/openssl/openssl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.81% | 99.83% |
| `github.com/opentofu/opentofu` | 11 | 11 | 0 | 0% | 0 | 0 | 99.57% | 99.33% |
| `github.com/oven-sh/bun` | 11 | 0 | 0 | 0.04% | 0 | 0 | 99.6% | 99.7% |
| `github.com/pallets/flask` | 11 | 0 | 0 | 0% | 0 | 0 | 97.68% | 98.63% |
| `github.com/pandas-dev/pandas` | 11 | 0 | 0 | 0% | 0 | 0 | 99.76% | 99.86% |
| `github.com/phoenixframework/phoenix` | 11 | 0 | 0 | 0% | 0 | 0 | 93.36% | 99.51% |
| `github.com/phpstan/phpstan` | 11 | 0 | 0 | 0% | 0 | 0 | 94.97% | 99.16% |
| `github.com/pnpm/pnpm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.92% |
| `github.com/prettier/prettier` | 11 | 0 | 0 | 0% | 0 | 0 | 94.18% | 99.47% |
| `github.com/prometheus-community/helm-charts` | 11 | 11 | 1 | 0% | 0 | 0 | 99.92% | 99.93% |
| `github.com/protocolbuffers/protobuf` | 11 | 0 | 0 | 0% | 0 | 0 | 93.1% | 93.51% |
| `github.com/psf/black` | 11 | 0 | 0 | 0% | 0 | 0 | 99.62% | 99.71% |
| `github.com/psf/requests` | 10 | 0 | 0 | 0% | 0 | 0 | 98.9% | 98.98% |
| `github.com/puma/puma` | 11 | 0 | 0 | 0% | 0 | 0 | 99.23% | 99.7% |
| `github.com/pydantic/pydantic` | 11 | 0 | 0 | 0% | 0 | 0 | 99.35% | 94.5% |
| `github.com/pytest-dev/pytest` | 11 | 0 | 0 | 0.01% | 0 | 0 | 99.5% | 99.59% |
| `github.com/python-poetry/poetry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.75% | 99.88% |
| `github.com/qdrant/qdrant` | 11 | 0 | 0 | 0% | 0 | 0 | 99.74% | 99.87% |
| `github.com/rails/rails` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.9% |
| `github.com/redis/redis` | 11 | 0 | 0 | 0% | 0 | 0 | 99.96% | 99.96% |
| `github.com/redisson/redisson` | 11 | 11 | 0 | 0% | 0 | 0 | 99.61% | 99.8% |
| `github.com/rhysd/actionlint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.03% | 99.58% |
| `github.com/rollup/rollup` | 11 | 0 | 0 | 0% | 0 | 0 | 99.45% | 99.68% |
| `github.com/rrrene/credo` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 96.19% |
| `github.com/rubocop/rubocop` | 11 | 0 | 0 | 0% | 0 | 0 | 98.32% | 98.32% |
| `github.com/rust-analyzer/rust-analyzer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.6% | 99.41% |
| `github.com/scikit-learn/scikit-learn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.57% | 99.69% |
| `github.com/sebastianbergmann/phpunit` | 11 | 0 | 0 | 0% | 0 | 0 | 88.82% | 88.82% |
| `github.com/semgrep/semgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.77% | 99.89% |
| `github.com/serde-rs/serde` | 3 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.84% |
| `github.com/sharkdp/bat` | 11 | 0 | 0 | 0% | 0 | 0 | 99.69% | 99.8% |
| `github.com/sharkdp/fd` | 11 | 0 | 0 | 0% | 0 | 0 | 98.94% | 99.38% |
| `github.com/spf13/cobra` | 3 | 0 | 0 | 0% | 0 | 0 | 98.76% | 98.76% |
| `github.com/spf13/viper` | 5 | 0 | 0 | 0% | 0 | 0 | 98.23% | 98.82% |
| `github.com/spring-projects/spring-boot` | 11 | 0 | 0 | 0.3% | 0 | 0 | 99.39% | 99.69% |
| `github.com/spring-projects/spring-framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.19% | 99.69% |
| `github.com/square/okhttp` | 11 | 0 | 0 | 0% | 0 | 0 | 98.93% | 99.71% |
| `github.com/starship/starship` | 11 | 0 | 0 | 0% | 0 | 0 | 99% | 99.5% |
| `github.com/stylelint/stylelint` | 11 | 0 | 0 | 0% | 0 | 0 | 94.05% | 99.33% |
| `github.com/sveltejs/svelte` | 11 | 0 | 0 | 0% | 0 | 0 | 98.68% | 99.27% |
| `github.com/swiftlang/swift-format` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.88% |
| `github.com/swiftlang/swift-syntax` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.91% |
| `github.com/symfony/symfony` | 11 | 0 | 0 | 0% | 0 | 0 | 99.85% | 99.88% |
| `github.com/tailwindlabs/tailwindcss` | 11 | 0 | 0 | 0% | 0 | 0 | 96.89% | 99.14% |
| `github.com/terraform-aws-modules/terraform-aws-vpc` | 9 | 9 | 0 | 0% | 0 | 0 | 98.21% | 98.74% |
| `github.com/tokio-rs/tokio` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 93.93% |
| `github.com/trufflesecurity/trufflehog` | 11 | 0 | 0 | 0% | 0 | 0 | 99.87% | 99.87% |
| `github.com/uutils/coreutils` | 11 | 0 | 0 | 0% | 0 | 0 | 99.73% | 99.81% |
| `github.com/vapor/vapor` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.41% |
| `github.com/vercel/next.js` | 11 | 0 | 0 | 0% | 0 | 0 | 99.58% | 99.68% |
| `github.com/vitejs/vite` | 10 | 0 | 0 | 0% | 0 | 0 | 98.5% | 99.16% |
| `github.com/vuejs/core` | 11 | 0 | 0 | 0% | 0 | 0 | 99.04% | 99.55% |
| `github.com/withastro/astro` | 11 | 0 | 0 | 0% | 0 | 0 | 99.74% | 99.86% |
| `github.com/yarnpkg/berry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.28% | 99.52% |
| `github.com/zigtools/zls` | 11 | 0 | 0 | 0% | 0 | 0 | 92.86% | 97.58% |

注: FN/FP 为诊断视图 (不分 gated/exempt, 看未适配仓离达标多远); 零块/边界为全域口径。
</details>

<details>
<summary>规则 × 仓 命中矩阵 (456 规则) — 命中分布与零命中 (死规则候选)</summary>

| 规则 | 总命中 | 命中仓分布 (top 8) |
| --- | --- | --- |
| `python-unittest-progress-noise` | 78985 | github.com/django/django (37307), github.com/meta/buck2 (11047), github.com/uutils/coreutils (5045), github.com/anomalyco/opencode (4750), github.com/opencv/opencv (4113), github.com/dandavison/delta (2985), github.com/BurntSushi/ripgrep (2772), github.com/alacritty/alacritty (1814) … +18 仓 |
| `gradle-task-progress-noise` | 60881 | github.com/gradle/gradle (26170), github.com/spring-projects/spring-boot (22114), github.com/detekt/detekt (4332), github.com/spring-projects/spring-framework (2983), github.com/square/okhttp (2949), github.com/mockito/mockito (1542), github.com/diffplug/spotless (618), github.com/JetBrains/Exposed (151) … +1 仓 |
| `cargo-progress-noise` | 55056 | github.com/qdrant/qdrant (7941), github.com/coreos/rpm-ostree (6951), github.com/rust-analyzer/rust-analyzer (4990), github.com/dandavison/delta (4822), github.com/denoland/deno (4628), github.com/meta/buck2 (4575), github.com/uutils/coreutils (3423), github.com/alacritty/alacritty (2908) … +21 仓 |
| `node-test-pass-noise` | 43460 | github.com/withastro/astro (33804), github.com/Alamofire/Alamofire (6596), github.com/commercialhaskell/stack (2231), github.com/stylelint/stylelint (740), github.com/rollup/rollup (82), github.com/pandas-dev/pandas (5), github.com/scikit-learn/scikit-learn (2) |
| `ninja-progress-noise` | 35897 | github.com/opencv/opencv (22593), github.com/neovim/neovim (5348), github.com/libuv/libuv (2954), github.com/bitcoin/bitcoin (1138), github.com/nlohmann/json (1061), github.com/coreos/rpm-ostree (794), github.com/google/benchmark (542), github.com/catchorg/Catch2 (502) … +13 仓 |
| `ghc-module-progress-noise` | 25883 | github.com/commercialhaskell/stack (14625), github.com/haskell/haskell-language-server (7907), github.com/jgm/pandoc (1439), github.com/haskell/cabal (1222), github.com/hadolint/hadolint (574), github.com/koalaman/shellcheck (116) |
| `go-test-progress-noise` | 17646 | github.com/golangci/golangci-lint (8712), github.com/opentofu/opentofu (5337), github.com/containers/podman (1047), github.com/aquasecurity/trivy (668), github.com/cli/cli (668), github.com/gohugoio/hugo (667), github.com/grafana/loki (316), github.com/mvdan/sh (135) … +2 仓 |
| `go-download-noise` | 7463 | github.com/aquasecurity/trivy (2315), github.com/golangci/golangci-lint (1164), github.com/trufflesecurity/trufflehog (1048), github.com/opentofu/opentofu (789), github.com/helm/helm (426), github.com/hashicorp/terraform (360), github.com/grafana/loki (303), github.com/gohugoio/hugo (281) … +12 仓 |
| `pip-install-progress-noise` | 6351 | github.com/psf/black (950), github.com/doccano/doccano (872), github.com/django/django (680), github.com/AvaloniaUI/Avalonia (500), github.com/nlohmann/json (459), github.com/pydantic/pydantic (392), github.com/psf/requests (288), github.com/google/xls (245) … +94 仓 |
| `cmake-build-progress-noise` | 5902 | github.com/nlohmann/json (2333), github.com/bitcoin/bitcoin (1637), github.com/opencv/opencv (749), github.com/libuv/libuv (650), github.com/fmtlib/fmt (296), github.com/luarocks/luarocks (236), github.com/protocolbuffers/protobuf (1) |
| `github-actions-error-annotation` | 5430 | github.com/google/auto (1976), github.com/gohugoio/hugo (744), github.com/sebastianbergmann/phpunit (553), github.com/protocolbuffers/protobuf (308), github.com/google/re2 (160), github.com/mvdan/sh (105), github.com/jekyll/jekyll (88), github.com/duckdb/duckdb (84) … +137 仓 |
| `maven-test-progress-noise` | 5392 | github.com/google/error-prone (5252), github.com/google/auto (140) |
| `github-actions-annotation-substantive` | 4458 | github.com/google/auto (1971), github.com/gohugoio/hugo (737), github.com/sebastianbergmann/phpunit (546), github.com/protocolbuffers/protobuf (300), github.com/google/re2 (156), github.com/mvdan/sh (97), github.com/jekyll/jekyll (82), github.com/duckdb/duckdb (76) … +78 仓 |
| `rust-test-panic` | 3152 | github.com/tokio-rs/tokio (3071), github.com/dandavison/delta (54), github.com/niri-wm/niri (9), github.com/sharkdp/bat (8), github.com/sharkdp/fd (5), github.com/BurntSushi/ripgrep (2), github.com/alacritty/alacritty (1), github.com/denoland/deno (1) … +1 仓 |
| `credo-result-diff-issue` | 2698 | github.com/rrrene/credo (2698) |
| `make-directory-noise` | 2002 | github.com/coreos/rpm-ostree (1246), github.com/redis/redis (260), github.com/opencv/opencv (144), github.com/curl/curl (138), github.com/semgrep/semgrep (132), github.com/openssl/openssl (22), github.com/duckdb/duckdb (20), github.com/luarocks/luarocks (14) … +5 仓 |
| `vitest-pass-noise` | 1608 | github.com/vitejs/vite (920), github.com/vuejs/core (493), github.com/tailwindlabs/tailwindcss (158), github.com/honojs/hono (25), github.com/withastro/astro (12) |
| `github-actions-runner-version-info` | 1589 | github.com/anomalyco/opencode (19), github.com/niri-wm/niri (19), github.com/nix-community/home-manager (19), github.com/Alamofire/Alamofire (11), github.com/AvaloniaUI/Avalonia (11), github.com/BurntSushi/ripgrep (11), github.com/ClickHouse/ClickHouse (11), github.com/DavidAnson/markdownlint (11) … +142 仓 |
| `nvim-test-assertion-detail` | 1304 | github.com/nvim-telescope/telescope.nvim (1288), github.com/neovim/neovim (16) |
| `javac-compile-error` | 1302 | github.com/google/auto (1272), github.com/google/error-prone (24), github.com/diffplug/spotless (6) |
| `nvim-test-run-fail` | 755 | github.com/neovim/neovim (755) |
| `maven-download-progress-noise` | 664 | github.com/google/auto (664) |
| `nvim-test-failure-list-entry` | 653 | github.com/nvim-telescope/telescope.nvim (647), github.com/neovim/neovim (6) |
| `duckdb-batch-retries-exhausted` | 583 | github.com/duckdb/duckdb (583) |
| `nix-deprecation-warning` | 531 | github.com/cachix/devenv (517), github.com/DeterminateSystems/nix-installer (13), github.com/DeterminateSystems/magic-nix-cache (1) |
| `gcc-clang-diagnostic-error` | 318 | github.com/bitcoin/bitcoin (120), github.com/zigtools/zls (104), github.com/curl/curl (53), github.com/duckdb/duckdb (8), github.com/catchorg/Catch2 (7), github.com/google/googletest (4), github.com/hadolint/hadolint (4), github.com/koalaman/shellcheck (4) … +6 仓 |
| `pyright-type-error` | 290 | github.com/pydantic/pydantic (290) |
| `python-traceback-uncaught-exception` | 277 | github.com/spring-projects/spring-boot (78), github.com/anomalyco/opencode (58), github.com/phpstan/phpstan (40), github.com/django/django (21), github.com/tailwindlabs/tailwindcss (18), github.com/meta/buck2 (10), github.com/python-poetry/poetry (7), github.com/laravel/framework (6) … +14 仓 |
| `swift-benchmark-regression` | 213 | github.com/vapor/vapor (213) |
| `eslint-stylish-offense` | 146 | github.com/DavidAnson/markdownlint (146) |
| `go-test-pkg-fail` | 124 | github.com/gohugoio/hugo (103), github.com/mvdan/sh (5), github.com/opentofu/opentofu (4), github.com/trufflesecurity/trufflehog (4), github.com/aquasecurity/trivy (2), github.com/cli/cli (2), github.com/containers/podman (1), github.com/golangci/golangci-lint (1) … +2 仓 |
| `pytest-progress-noise` | 117 | github.com/duckdb/duckdb (27), github.com/bitcoin/bitcoin (26), github.com/psf/black (25), github.com/elixir-lang/elixir (13), github.com/phoenixframework/phoenix (8), github.com/psf/requests (5), github.com/Homebrew/brew (4), github.com/containers/podman (2) … +5 仓 |
| `rustc-error-tree` | 116 | github.com/rust-analyzer/rust-analyzer (83), github.com/alacritty/alacritty (11), github.com/dandavison/delta (4), github.com/qdrant/qdrant (4), github.com/uutils/coreutils (4), github.com/astral-sh/ruff (3), github.com/vercel/next.js (3), github.com/oven-sh/bun (2) … +2 仓 |
| `go-test-fail` | 107 | github.com/opentofu/opentofu (84), github.com/gohugoio/hugo (7), github.com/mvdan/sh (4), github.com/containers/podman (3), github.com/aquasecurity/trivy (2), github.com/cli/cli (2), github.com/golangci/golangci-lint (2), github.com/helm/helm (2) … +1 仓 |
| `zig-compile-error` | 104 | github.com/zigtools/zls (104) |
| `go-compile-error` | 103 | github.com/mvdan/sh (97), github.com/containers/podman (3), github.com/caddyserver/caddy (1), github.com/gohugoio/hugo (1), github.com/golangci/golangci-lint (1) |
| `ld-linker-error` | 103 | github.com/curl/curl (36), github.com/opencv/opencv (30), github.com/commercialhaskell/stack (15), github.com/haskell/cabal (15), github.com/chipsalliance/verible (4), github.com/google/benchmark (3) |
| `make-target-error` | 93 | github.com/openssl/openssl (14), github.com/elixir-lang/elixir (7), github.com/coreos/rpm-ostree (6), github.com/duckdb/duckdb (6), github.com/golangci/golangci-lint (6), github.com/nvim-telescope/telescope.nvim (6), github.com/redis/redis (6), github.com/containers/podman (5) … +16 仓 |
| `github-actions-end-action-failure` | 73 | github.com/flutter/flutter (8), github.com/jekyll/jekyll (6), github.com/spring-projects/spring-boot (6), github.com/gin-gonic/gin (5), github.com/meta/buck2 (5), github.com/microsoft/playwright (5), github.com/spring-projects/spring-framework (5), github.com/haskell/haskell-language-server (4) … +18 仓 |
| `rspec-rerun-command` | 71 | github.com/rubocop/rubocop (63), github.com/fastlane/fastlane (8) |
| `rspec-failure-error` | 69 | github.com/rubocop/rubocop (67), github.com/Homebrew/brew (2) |
| `gcc-clang-driver-error` | 68 | github.com/curl/curl (42), github.com/catchorg/Catch2 (7), github.com/commercialhaskell/stack (6), github.com/luarocks/luarocks (6), github.com/haskell/haskell-language-server (4), github.com/google/benchmark (3) |
| `opencv-dnn-test-error` | 62 | github.com/opencv/opencv (62) |
| `apt-fetch-failed` | 58 | github.com/catchorg/Catch2 (56), github.com/koalaman/shellcheck (2) |
| `node-uncaught-exception` | 56 | github.com/phpstan/phpstan (40), github.com/tailwindlabs/tailwindcss (12), github.com/ant-design/ant-design (2), github.com/django/django (2) |
| `pnpm-elifecycle-exit` | 56 | github.com/withastro/astro (23), github.com/honojs/hono (7), github.com/tailwindlabs/tailwindcss (7), github.com/vitejs/vite (7), github.com/sveltejs/svelte (6), github.com/pnpm/pnpm (2), github.com/vercel/next.js (2), github.com/vuejs/core (2) |
| `rust-libtest-failed` | 55 | github.com/dandavison/delta (15), github.com/rust-analyzer/rust-analyzer (8), github.com/sharkdp/bat (8), github.com/niri-wm/niri (5), github.com/sharkdp/fd (5), github.com/tokio-rs/tokio (5), github.com/qdrant/qdrant (3), github.com/BurntSushi/ripgrep (2) … +3 仓 |
| `gradle-test-case-failed` | 51 | github.com/detekt/detekt (18), github.com/spring-projects/spring-boot (17), github.com/gradle/gradle (6), github.com/spring-projects/spring-framework (6), github.com/square/okhttp (4) |
| `vitest-test-fail` | 47 | github.com/vuejs/core (19), github.com/sveltejs/svelte (10), github.com/vitejs/vite (10), github.com/tailwindlabs/tailwindcss (8) |
| `turbo-run-failed` | 45 | github.com/anomalyco/opencode (20), github.com/withastro/astro (18), github.com/tailwindlabs/tailwindcss (4), github.com/vercel/next.js (3) |
| `cargo-could-not-compile` | 44 | github.com/rust-analyzer/rust-analyzer (7), github.com/alacritty/alacritty (6), github.com/dandavison/delta (6), github.com/denoland/deno (5), github.com/qdrant/qdrant (5), github.com/astral-sh/ruff (3), github.com/uutils/coreutils (3), github.com/coreos/rpm-ostree (2) … +5 仓 |
| `ninja-failed` | 44 | github.com/neovim/neovim (23), github.com/catchorg/Catch2 (7), github.com/duckdb/duckdb (6), github.com/google/benchmark (3), github.com/curl/curl (2), github.com/nlohmann/json (2), github.com/swiftlang/swift-format (1) |
| `dependabot-update-errors` | 42 | github.com/cli/cli (5), github.com/facebook/react (5), github.com/helm/helm (5), github.com/phoenixframework/phoenix (4), github.com/google/auto (3), github.com/square/okhttp (3), github.com/stylelint/stylelint (3), github.com/vuejs/core (3) … +9 仓 |
| `gradle-build-failed` | 41 | github.com/detekt/detekt (8), github.com/diffplug/spotless (7), github.com/mockito/mockito (7), github.com/gradle/gradle (6), github.com/square/okhttp (5), github.com/spring-projects/spring-boot (4), github.com/spring-projects/spring-framework (4) |
| `maven-goal-failed` | 38 | github.com/google/auto (22), github.com/google/error-prone (8), github.com/google/guava (4), github.com/redisson/redisson (4) |
| `node-test-fail` | 38 | github.com/withastro/astro (28), github.com/stylelint/stylelint (10) |
| `nix-drv-list-noise` | 34 | github.com/nix-community/home-manager (20), github.com/LnL7/nix-darwin (6), github.com/nix-community/nix-direnv (4), github.com/jgm/pandoc (2), github.com/DeterminateSystems/magic-nix-cache (1), github.com/cachix/devenv (1) |
| `fileutils-cannot-access` | 33 | github.com/luarocks/luarocks (15), github.com/containers/podman (6), github.com/haskell/haskell-language-server (6), github.com/curl/curl (5), github.com/uutils/coreutils (1) |
| `rust-libtest-summary-failed` | 33 | github.com/rust-analyzer/rust-analyzer (6), github.com/dandavison/delta (5), github.com/tokio-rs/tokio (5), github.com/sharkdp/fd (4), github.com/niri-wm/niri (3), github.com/qdrant/qdrant (3), github.com/BurntSushi/ripgrep (2), github.com/uutils/coreutils (2) … +3 仓 |
| `csc-diagnostic-error` | 32 | github.com/AvaloniaUI/Avalonia (32) |
| `git-unified-diff-drift` | 30 | github.com/microsoft/TypeScript (6), github.com/bitcoin/bitcoin (5), github.com/coreos/rpm-ostree (3), github.com/mitmproxy/mitmproxy (3), github.com/bbernhard/signal-cli-rest-api (2), github.com/fmtlib/fmt (2), github.com/oven-sh/bun (2), github.com/starship/starship (2) … +4 仓 |
| `pytest-failures-section` | 30 | github.com/pytest-dev/pytest (11), github.com/psf/black (6), github.com/python-poetry/poetry (5), github.com/pandas-dev/pandas (2), github.com/semgrep/semgrep (2), github.com/curl/curl (1), github.com/psf/requests (1), github.com/qdrant/qdrant (1) … +1 仓 |
| `sphinx-linkcheck-broken-link` | 30 | github.com/pytest-dev/pytest (30) |
| `pytest-test-failed` | 29 | github.com/psf/black (14), github.com/python-poetry/poetry (7), github.com/pytest-dev/pytest (3), github.com/pandas-dev/pandas (2), github.com/semgrep/semgrep (2), github.com/qdrant/qdrant (1) |
| `tsc-diagnostic` | 29 | github.com/microsoft/TypeScript (11), github.com/tailwindlabs/tailwindcss (4), github.com/DavidAnson/markdownlint (3), github.com/eslint/eslint (3), github.com/sveltejs/svelte (3), github.com/anomalyco/opencode (2), github.com/honojs/hono (1), github.com/oven-sh/bun (1) … +1 仓 |
| `gradle-task-failed` | 27 | github.com/detekt/detekt (5), github.com/mockito/mockito (4), github.com/spring-projects/spring-boot (4), github.com/spring-projects/spring-framework (4), github.com/square/okhttp (4), github.com/diffplug/spotless (3), github.com/gradle/gradle (3) |
| `vitest-run-summary` | 27 | github.com/vitejs/vite (10), github.com/vuejs/core (8), github.com/sveltejs/svelte (5), github.com/tailwindlabs/tailwindcss (4) |
| `cmake-configure-error` | 26 | github.com/duckdb/duckdb (9), github.com/swiftlang/swift-format (7), github.com/neovim/neovim (6), github.com/nlohmann/json (2), github.com/protocolbuffers/protobuf (2) |
| `jest-run-summary` | 24 | github.com/vercel/next.js (20), github.com/mitmproxy/mitmproxy (2), github.com/prometheus-community/helm-charts (2) |
| `ninja-build-stopped` | 23 | github.com/neovim/neovim (7), github.com/duckdb/duckdb (6), github.com/google/benchmark (3), github.com/catchorg/Catch2 (2), github.com/curl/curl (2), github.com/nlohmann/json (2), github.com/swiftlang/swift-format (1) |
| `bun-test-fail` | 22 | github.com/anomalyco/opencode (16), github.com/oven-sh/bun (4), github.com/honojs/hono (2) |
| `shell-command-not-found` | 22 | github.com/cachix/devenv (9), github.com/chipsalliance/verible (6), github.com/grafana/loki (6), github.com/containers/podman (1) |
| `gh-cli-error` | 21 | github.com/ClickHouse/ClickHouse (21) |
| `github-actions-workflow-gate-echo` | 21 | github.com/grpc/grpc-go (9), github.com/apache/kafka (6), github.com/protocolbuffers/protobuf (3), github.com/scikit-learn/scikit-learn (2), github.com/psf/black (1) |
| `jest-test-fail` | 21 | github.com/vercel/next.js (13), github.com/mitmproxy/mitmproxy (8) |
| `tox-env-fail` | 21 | github.com/pytest-dev/pytest (8), github.com/pallets/flask (7), github.com/mitmproxy/mitmproxy (3), github.com/psf/black (3) |
| `cargo-test-failed-rerun` | 19 | github.com/sharkdp/fd (4), github.com/dandavison/delta (3), github.com/niri-wm/niri (3), github.com/BurntSushi/ripgrep (2), github.com/tokio-rs/tokio (2), github.com/alacritty/alacritty (1), github.com/denoland/deno (1), github.com/rust-analyzer/rust-analyzer (1) … +2 仓 |
| `playwright-assert-failed` | 18 | github.com/microsoft/playwright (14), github.com/withastro/astro (3), github.com/tokio-rs/tokio (1) |
| `pre-commit-hook-failed` | 18 | github.com/psf/requests (6), github.com/haskell/haskell-language-server (3), github.com/fastapi/fastapi (2), github.com/pallets/flask (2), github.com/pydantic/pydantic (2), github.com/terraform-aws-modules/terraform-aws-vpc (2), github.com/google/xls (1) |
| `forgejo-actions-job-failed` | 17 | github.com/grafana/loki (13), github.com/haskell/cabal (3), github.com/opencv/opencv (1) |
| `nix-build-failed` | 17 | github.com/LnL7/nix-darwin (17) |
| `npm-network-error` | 17 | github.com/microsoft/TypeScript (10), github.com/evanw/esbuild (7) |
| `ghc-gcc-phase-failure` | 16 | github.com/commercialhaskell/stack (16) |
| `golangci-lint-issues-summary` | 16 | github.com/microsoft/TypeScript (4), github.com/golangci/golangci-lint (3), github.com/aquasecurity/trivy (2), github.com/caddyserver/caddy (2), github.com/grafana/loki (2), github.com/helm/helm (2), github.com/opentofu/opentofu (1) |
| `mypy-type-error` | 16 | github.com/mitmproxy/mitmproxy (12), github.com/python-poetry/poetry (3), github.com/pallets/flask (1) |
| `bun-script-exit-fail` | 15 | github.com/anomalyco/opencode (14), github.com/oven-sh/bun (1) |
| `gradle-test-summary-failed` | 15 | github.com/detekt/detekt (5), github.com/square/okhttp (4), github.com/gradle/gradle (2), github.com/spring-projects/spring-boot (2), github.com/spring-projects/spring-framework (2) |
| `xctest-test-case-failed` | 15 | github.com/swiftlang/swift-syntax (15) |
| `cabal-structured-error` | 14 | github.com/haskell/haskell-language-server (5), github.com/koalaman/shellcheck (5), github.com/hadolint/hadolint (4) |
| `maven-surefire-test-failed` | 14 | github.com/google/error-prone (10), github.com/google/auto (4) |
| `node-uncaught-source-excerpt` | 14 | github.com/mitmproxy/mitmproxy (8), github.com/evanw/esbuild (2), github.com/yarnpkg/berry (2), github.com/eslint/eslint (1), github.com/openai/openai-python (1) |
| `curl-cli-error` | 13 | github.com/redisson/redisson (8), github.com/luarocks/luarocks (2), github.com/qdrant/qdrant (2), github.com/hyperium/hyper (1) |
| `msvc-compiler-error` | 13 | github.com/google/googletest (10), github.com/luarocks/luarocks (3) |
| `phpunit-failed-asserting` | 13 | github.com/phpstan/phpstan (8), github.com/laravel/framework (3), github.com/symfony/symfony (2) |
| `phpunit-failure-list-header` | 13 | github.com/laravel/framework (6), github.com/phpstan/phpstan (5), github.com/symfony/symfony (2) |
| `stack-structured-error` | 13 | github.com/commercialhaskell/stack (10), github.com/haskell/haskell-language-server (2), github.com/jgm/pandoc (1) |
| `tap-test-failed` | 13 | github.com/libuv/libuv (10), github.com/openssl/openssl (2), github.com/nix-community/nix-direnv (1) |
| `docker-build-failed` | 12 | github.com/doccano/doccano (4), github.com/spring-projects/spring-boot (3), github.com/bitcoin/bitcoin (2), github.com/fmtlib/fmt (1), github.com/grafana/loki (1), github.com/koalaman/shellcheck (1) |
| `python-unittest-fail` | 12 | github.com/django/django (12) |
| `php-fatal-error` | 11 | github.com/composer/composer (11) |
| `bazel-error` | 10 | github.com/chipsalliance/verible (7), github.com/google/xls (3) |
| `codeql-action-job-status-failure` | 10 | github.com/diffplug/spotless (2), github.com/elixir-lang/elixir (2), github.com/fmtlib/fmt (2), github.com/opencv/opencv (2), github.com/gohugoio/hugo (1), github.com/redisson/redisson (1) |
| `ctest-tests-failed-list` | 10 | github.com/nlohmann/json (5), github.com/libuv/libuv (3), github.com/bitcoin/bitcoin (1), github.com/catchorg/Catch2 (1) |
| `curl-runtests-test-part-failed` | 10 | github.com/curl/curl (10) |
| `git-push-auth-failed` | 10 | github.com/nlohmann/json (3), github.com/protocolbuffers/protobuf (3), github.com/haskell/cabal (2), github.com/opencv/opencv (2) |
| `html-proofer-external-link-failed` | 10 | github.com/Homebrew/brew (10) |
| `nix-eval-error-tree` | 10 | github.com/LnL7/nix-darwin (4), github.com/jgm/pandoc (3), github.com/nix-community/home-manager (2), github.com/cachix/devenv (1) |
| `pacman-retrieve-failed` | 10 | github.com/openssl/openssl (10) |
| `maven-surefire-failures-summary` | 9 | github.com/google/error-prone (5), github.com/google/auto (4) |
| `nix-cannot-build-drv` | 9 | github.com/jgm/pandoc (9) |
| `nixfmt-fail-on-change` | 9 | github.com/nix-community/home-manager (9) |
| `swiftc-compile-error` | 9 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (1) |
| `treefmt-fail-on-change` | 9 | github.com/nix-community/home-manager (9) |
| `yarn-berry-error` | 9 | github.com/prettier/prettier (9) |
| `cargo-msrv-unsupported` | 8 | github.com/niri-wm/niri (7), github.com/alacritty/alacritty (1) |
| `cocoon-wait-for-tests-failed` | 8 | github.com/flutter/flutter (8) |
| `copilot-harness-attempt-failed` | 8 | github.com/dotnet/aspnetcore (4), github.com/dotnet/runtime (4) |
| `ctest-test-failed` | 8 | github.com/libuv/libuv (4), github.com/nlohmann/json (3), github.com/bitcoin/bitcoin (1) |
| `fastlane-finished-with-errors` | 8 | github.com/fastlane/fastlane (8) |
| `ghc-source-error` | 8 | github.com/hadolint/hadolint (4), github.com/koalaman/shellcheck (4) |
| `go-http-request-failed` | 8 | github.com/etcd-io/etcd (8) |
| `redis-test-err` | 8 | github.com/redis/redis (8) |
| `rustfmt-diff-drift` | 8 | github.com/niri-wm/niri (7), github.com/hyperium/hyper (1) |
| `shellcheck-finding` | 8 | github.com/uutils/coreutils (8) |
| `swift-build-error` | 8 | github.com/vapor/vapor (6), github.com/swiftlang/swift-syntax (2) |
| `tar-unrecoverable-error` | 8 | github.com/koalaman/shellcheck (5), github.com/BurntSushi/ripgrep (1), github.com/neovim/neovim (1), github.com/zigtools/zls (1) |
| `xctest-assert-failed` | 8 | github.com/swiftlang/swift-syntax (8) |
| `zizmor-gate-severity-fail` | 8 | github.com/google/re2 (4), github.com/protocolbuffers/protobuf (4) |
| `actionlint-generate-drift` | 7 | github.com/rhysd/actionlint (7) |
| `cargo-nextest-run-failed` | 7 | github.com/tokio-rs/tokio (4), github.com/qdrant/qdrant (1), github.com/rust-analyzer/rust-analyzer (1), github.com/uutils/coreutils (1) |
| `fastlane-exit-status` | 7 | github.com/fastlane/fastlane (7) |
| `flutter-bots-error-box` | 7 | github.com/flutter/flutter (7) |
| `playwright-failed-test-header` | 7 | github.com/microsoft/playwright (6), github.com/withastro/astro (1) |
| `zig-build-summary-failed` | 7 | github.com/zigtools/zls (7) |
| `check-spelling-unrecognized-words` | 6 | github.com/jekyll/jekyll (6) |
| `eslint-ecosystem-plugin-failed` | 6 | github.com/eslint/eslint (6) |
| `msvc-linker-error` | 6 | github.com/luarocks/luarocks (6) |
| `pytest-conftest-import-error` | 6 | github.com/pallets/flask (6) |
| `busted-htest-error-entry` | 5 | github.com/luarocks/luarocks (5) |
| `flake8-violation` | 5 | github.com/django/django (5) |
| `flutter-bots-command-failed` | 5 | github.com/flutter/flutter (5) |
| `gh-graphql-error` | 5 | github.com/JetBrains/Exposed (4), github.com/prometheus-community/helm-charts (1) |
| `npm-audit-unresolved` | 5 | github.com/rollup/rollup (5) |
| `npm-run-all-failed-tasks` | 5 | github.com/microsoft/TypeScript (5) |
| `phpunit-failures-banner` | 5 | github.com/laravel/framework (5) |
| `powershell-fully-qualified-error-id` | 5 | github.com/erlang/otp (5) |
| `rubocop-self-lint-failed` | 5 | github.com/rubocop/rubocop (5) |
| `rustc-doc-failed` | 5 | github.com/astral-sh/ruff (3), github.com/rust-analyzer/rust-analyzer (1), github.com/vercel/next.js (1) |
| `trivy-vuln-found` | 5 | github.com/gin-gonic/gin (5) |
| `busted-htest-failure-banner` | 4 | github.com/luarocks/luarocks (4) |
| `commit-lint-violation` | 4 | github.com/JetBrains/Exposed (4) |
| `copilot-cli-error` | 4 | github.com/dotnet/aspnetcore (4) |
| `deno-test-failed` | 4 | github.com/denoland/deno (4) |
| `esbuild-build-failed` | 4 | github.com/prettier/prettier (4) |
| `exunit-failure-entry` | 4 | github.com/phoenixframework/phoenix (3), github.com/elixir-lang/elixir (1) |
| `fileutils-checksum-no-such-file` | 4 | github.com/BurntSushi/ripgrep (4) |
| `gotestsum-run-summary` | 4 | github.com/trufflesecurity/trufflehog (3), github.com/microsoft/TypeScript (1) |
| `msbuild-build-failed` | 4 | github.com/AvaloniaUI/Avalonia (4) |
| `muffet-link-error` | 4 | github.com/phpstan/phpstan (4) |
| `mypy-found-errors` | 4 | github.com/python-poetry/poetry (2), github.com/mitmproxy/mitmproxy (1), github.com/pallets/flask (1) |
| `node-test-fail-plain` | 4 | github.com/DavidAnson/markdownlint (3), github.com/stylelint/stylelint (1) |
| `npm-run-all-task-exit-error` | 4 | github.com/DavidAnson/markdownlint (4) |
| `pnpm-audit-vulnerability` | 4 | github.com/pnpm/pnpm (4) |
| `powershell-error-record` | 4 | github.com/containers/podman (3), github.com/gohugoio/hugo (1) |
| `cargo-build-script-failed` | 3 | github.com/rollup/rollup (2), github.com/dtolnay/cxx (1) |
| `curl-linkcheck-missing-url` | 3 | github.com/curl/curl (3) |
| `deno-fmt-not-formatted` | 3 | github.com/starship/starship (3) |
| `duckdb-test-failed` | 3 | github.com/duckdb/duckdb (3) |
| `eslint-stylish-summary` | 3 | github.com/DavidAnson/markdownlint (2), github.com/eslint/eslint (1) |
| `git-http-connect-failed` | 3 | github.com/pandas-dev/pandas (3) |
| `node-command-failed-exit` | 3 | github.com/swiftlang/swift-syntax (3) |
| `pip-build-metadata-error` | 3 | github.com/doccano/doccano (3) |
| `playwright-no-report-files` | 3 | github.com/microsoft/playwright (3) |
| `prettier-check-drift` | 3 | github.com/tailwindlabs/tailwindcss (2), github.com/eslint/eslint (1) |
| `sccache-server-startup-timeout` | 3 | github.com/google/googletest (3) |
| `busted-htest-failed-test-entry` | 2 | github.com/luarocks/luarocks (2) |
| `cargo-deny-cargo-invocation-failed` | 2 | github.com/starship/starship (2) |
| `cargo-deny-lint-error` | 2 | github.com/openai/openai-python (2) |
| `cargo-dep-source-load-failed` | 2 | github.com/starship/starship (2) |
| `cargo-manifest-load-failed` | 2 | github.com/niri-wm/niri (2) |
| `cargo-verify-manifest-failed` | 2 | github.com/astral-sh/ruff (2) |
| `chocolatey-install-failed` | 2 | github.com/nlohmann/json (2) |
| `commit-lint-msg-overlong-line` | 2 | github.com/jgm/pandoc (2) |
| `dotnet-unhandled-exception` | 2 | github.com/dotnet/roslyn (2) |
| `duel-regression` | 2 | github.com/puma/puma (2) |
| `git-fetch-ref-not-found` | 2 | github.com/oven-sh/bun (1), github.com/pytest-dev/pytest (1) |
| `go-inconsistent-vendoring` | 2 | github.com/grafana/loki (2) |
| `just-recipe-fail` | 2 | github.com/pnpm/pnpm (2) |
| `linkinator-broken-links` | 2 | github.com/DavidAnson/markdownlint (2) |
| `logrus-fatal` | 2 | github.com/aquasecurity/trivy (1), github.com/containers/podman (1) |
| `maven-wrapper-main-missing` | 2 | github.com/google/guava (2) |
| `minitest-failure-report` | 2 | github.com/puma/puma (2) |
| `minitest-run-summary` | 2 | github.com/puma/puma (2) |
| `mix-error` | 2 | github.com/rrrene/credo (2) |
| `nix-undefined-variable-inline` | 2 | github.com/nix-community/home-manager (2) |
| `pnpm-error-tree` | 2 | github.com/pnpm/pnpm (2) |
| `pyright-error-summary` | 2 | github.com/pydantic/pydantic (2) |
| `ruby-errno-exception` | 2 | github.com/puma/puma (2) |
| `ruby-uncaught-exception` | 2 | github.com/puma/puma (2) |
| `rust-panic-abort-nonunwinding` | 2 | github.com/tokio-rs/tokio (2) |
| `shell-segmentation-fault` | 2 | github.com/curl/curl (1), github.com/opencv/opencv (1) |
| `swift-fatal-error` | 2 | github.com/swiftlang/swift-syntax (1), github.com/vapor/vapor (1) |
| `wait-on-check-conclusion-not-allowed` | 2 | github.com/flutter/packages (2) |
| `zig-build-command-failed` | 2 | github.com/zigtools/zls (2) |
| `zizmor-audit-error` | 2 | github.com/openai/openai-python (2) |
| `antora-fatal` | 1 | github.com/spring-projects/spring-boot (1) |
| `bitcoin-lint-check-failure` | 1 | github.com/bitcoin/bitcoin (1) |
| `box-requirements-not-ready` | 1 | github.com/laravel/framework (1) |
| `checkstyle-error` | 1 | github.com/spring-projects/spring-framework (1) |
| `coverage-fail-under` | 1 | github.com/fastapi/fastapi (1) |
| `credo-strict-suggestions` | 1 | github.com/rrrene/credo (1) |
| `docker-failed-request` | 1 | github.com/flutter/packages (1) |
| `docker-registry-pull-failed` | 1 | github.com/flutter/packages (1) |
| `duckdb-ran-tests-incomplete` | 1 | github.com/duckdb/duckdb (1) |
| `duel-regressed-summary` | 1 | github.com/puma/puma (1) |
| `eslint-offense-line` | 1 | github.com/anomalyco/opencode (1) |
| `exunit-failed-summary` | 1 | github.com/phoenixframework/phoenix (1) |
| `gh-pr-create-already-exists` | 1 | github.com/neovim/neovim (1) |
| `gh-release-verify-tag-missing` | 1 | github.com/BurntSushi/ripgrep (1) |
| `gofmt-diff` | 1 | github.com/grpc/grpc-go (1) |
| `goreleaser-pipe-timeout` | 1 | github.com/aquasecurity/trivy (1) |
| `mordant-findings-over-baseline` | 1 | github.com/oven-sh/bun (1) |
| `node-network-error` | 1 | github.com/withastro/astro (1) |
| `node-test-snapshot-assert-fail` | 1 | github.com/DavidAnson/markdownlint (1) |
| `praktika-job-fail` | 1 | github.com/ClickHouse/ClickHouse (1) |
| `praktika-run-failed` | 1 | github.com/ClickHouse/ClickHouse (1) |
| `pyspelling-check-failed` | 1 | github.com/curl/curl (1) |
| `redis-cli-could-not-connect` | 1 | github.com/redis/redis (1) |
| `rsync-error` | 1 | github.com/spring-projects/spring-framework (1) |
| `ruff-found-errors` | 1 | github.com/withastro/astro (1) |
| `rust-io-no-such-file` | 1 | github.com/dandavison/delta (1) |
| `rustup-download-failed` | 1 | github.com/sharkdp/fd (1) |
| `semgrep-findings` | 1 | github.com/nlohmann/json (1) |
| `sphinx-build-problems` | 1 | github.com/libuv/libuv (1) |
| `swift-testing-runner-crash` | 1 | github.com/vapor/vapor (1) |
| `typos-correction-error` | 1 | github.com/haskell/cabal (1) |
| `verify-pr-title-invalid` | 1 | github.com/aquasecurity/trivy (1) |
| `wait-on-check-never-run` | 1 | github.com/flutter/packages (1) |
| `actionlint-shellcheck-issue` | 0 |  |
| `api-extractor-semantic-error` | 0 |  |
| `apt-error-package-not-found` | 0 |  |
| `apt-held-broken-packages` | 0 |  |
| `apt-package-unavailable` | 0 |  |
| `apt-unable-to-locate-package` | 0 |  |
| `autoconf-configure-error` | 0 |  |
| `bazel-loading-phase-error` | 0 |  |
| `bazel-test-target-failed` | 0 |  |
| `bazel-undeclared-target-option` | 0 |  |
| `bitcoin-fuzz-target-failure` | 0 |  |
| `bitcoin-qa-assets-download-failed` | 0 |  |
| `black-would-reformat` | 0 |  |
| `bun-errno-fatal` | 0 |  |
| `bun-error-json` | 0 |  |
| `bun-install-download-fail` | 0 |  |
| `bundler-lockfile-missing-frozen` | 0 |  |
| `cabal-build-failed` | 0 |  |
| `cabal-changelog-parse-failed` | 0 |  |
| `cabal-changelog-validation-failed` | 0 |  |
| `cabal-update-unexpected-response` | 0 |  |
| `cargo-build-warnings-denied` | 0 |  |
| `cargo-cooldowns-violation` | 0 |  |
| `cargo-deny-check-summary` | 0 |  |
| `cargo-dist-missing-requirement` | 0 |  |
| `cargo-llvm-cov-error` | 0 |  |
| `cargo-locked-lockfile-drift` | 0 |  |
| `cargo-machete-unused-deps` | 0 |  |
| `cargo-publish-failed` | 0 |  |
| `cargo-publish-prepare-failed` | 0 |  |
| `cargo-version-conflict` | 0 |  |
| `changesets-exited-error` | 0 |  |
| `checksrc-failed` | 0 |  |
| `clang-format-lint-diff` | 0 |  |
| `cloudflare-api-error` | 0 |  |
| `cloudflare-apierror-box` | 0 |  |
| `cloudflare-wrangler-error-box` | 0 |  |
| `cloudflare-wrangler-strict-abort` | 0 |  |
| `cmake-dev-warning-error` | 0 |  |
| `cmakelint-violation` | 0 |  |
| `codecov-upload-failed` | 0 |  |
| `codeowners-validator-checks-failed` | 0 |  |
| `composer-repo-download-fail` | 0 |  |
| `copilot-cli-no-platform-package` | 0 |  |
| `copilot-harness-model-alias-failed` | 0 |  |
| `copilot-quota-exhausted` | 0 |  |
| `copilot-review-worker-verification-failed` | 0 |  |
| `copilot-session-model-rate-limit` | 0 |  |
| `copilot-session-transcript-missing` | 0 |  |
| `cspell-issues-found` | 0 |  |
| `curl-runtests-testfail` | 0 |  |
| `docker-failed-to-copy` | 0 |  |
| `docusaurus-bundle-error` | 0 |  |
| `dotnet-nuget-push-timeout` | 0 |  |
| `dotnet-nuget-restore-error` | 0 |  |
| `dpkg-error-processing` | 0 |  |
| `duckdb-plan-cost-regression` | 0 |  |
| `ecosystem-analyzer-new-project-failures` | 0 |  |
| `emmylua-diagnostic` | 0 |  |
| `erlang-signal-stack-failed` | 0 |  |
| `esbuild-js-api-tests-failed` | 0 |  |
| `escript-exception` | 0 |  |
| `eslint-cli-fatal-error` | 0 |  |
| `fastlane-itms-probe-failed` | 0 |  |
| `fileutils-cp-usage-error` | 0 |  |
| `forgejo-actions-poll-noise` | 0 |  |
| `forgejo-actions-runner-version-info` | 0 |  |
| `freebsd-rtld-shared-object-missing` | 0 |  |
| `gh-api-empty-json-response` | 0 |  |
| `gh-api-http-error` | 0 |  |
| `gh-api-http-reason-error` | 0 |  |
| `gh-api-integration-error` | 0 |  |
| `gh-api-non-json-response` | 0 |  |
| `gh-api-validation-failed` | 0 |  |
| `gha-mjolnir-issue-close-failed` | 0 |  |
| `ghc-commit-buffer-encoding-error` | 0 |  |
| `git-am-apply-failed` | 0 |  |
| `git-checkout-local-changes` | 0 |  |
| `git-fatal-invalid-commit-name` | 0 |  |
| `git-http-access-denied` | 0 |  |
| `git-merge-conflict` | 0 |  |
| `git-pkgs-lookup-error` | 0 |  |
| `git-push-rejected` | 0 |  |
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
| `go-toolchain-mismatch` | 0 |  |
| `golangci-lint-config-invalid` | 0 |  |
| `goreleaser-release-failed` | 0 |  |
| `gotestfmt-test-fail` | 0 |  |
| `govulncheck-loading-packages-err` | 0 |  |
| `grafana-backport-failed` | 0 |  |
| `hawk-finding-error` | 0 |  |
| `hdiutil-cmd-failed` | 0 |  |
| `homebrew-portable-ruby-failed` | 0 |  |
| `homebrew-update-locked` | 0 |  |
| `html-proofer-found-failures` | 0 |  |
| `infra-disk-quota-exceeded` | 0 |  |
| `infra-fallocate-enospc` | 0 |  |
| `infra-runner-file-command-eacces` | 0 |  |
| `insta-unreferenced-snapshots` | 0 |  |
| `knip-unused-section` | 0 |  |
| `kotlinc-compile-error` | 0 |  |
| `ld-so-glibc-version-not-found` | 0 |  |
| `ld-so-shared-object-load-error` | 0 |  |
| `lintcommit-invalid-message` | 0 |  |
| `mage-drift-gate-echo` | 0 |  |
| `mastodon-github-action-post-error` | 0 |  |
| `mdl-finding` | 0 |  |
| `meson-subproject-not-buildable` | 0 |  |
| `mkdocs-strict-mode-abort` | 0 |  |
| `mocha-test-fail` | 0 |  |
| `mport-fetch-error` | 0 |  |
| `nim-segv` | 0 |  |
| `nix-activation-conflict` | 0 |  |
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
| `node-error-errno-bracket` | 0 |  |
| `notarytool-agreement-expired` | 0 |  |
| `npm-auth-error` | 0 |  |
| `npm-config-error` | 0 |  |
| `npm-missing-script` | 0 |  |
| `npm-not-found` | 0 |  |
| `npm-notarget` | 0 |  |
| `npm-tlog-entry-error` | 0 |  |
| `octokit-request-error` | 0 |  |
| `opencv-build-warnings-counted` | 0 |  |
| `openssl-configure-failed` | 0 |  |
| `oxlint-found-errors` | 0 |  |
| `php-fatal-out-of-memory` | 0 |  |
| `phpstan-error-table` | 0 |  |
| `phpstan-found-errors` | 0 |  |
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
| `pnpm-error-code-bracketed` | 0 |  |
| `podman-image-copy-failed` | 0 |  |
| `powershell-cim-object-not-found` | 0 |  |
| `powershell-method-invocation-exception` | 0 |  |
| `proselint-finding` | 0 |  |
| `pyanalyze-error-findings` | 0 |  |
| `python-argparse-expected-argument` | 0 |  |
| `python-argparse-missing-required-args` | 0 |  |
| `python-logging-critical-message` | 0 |  |
| `python-traceback-warning-as-error` | 0 |  |
| `qunit-headless-chrome-failed` | 0 |  |
| `redis-cli-cluster-node-error` | 0 |  |
| `redis-server-bugreport` | 0 |  |
| `redis-test-exception` | 0 |  |
| `ruby-name-error` | 0 |  |
| `rubygems-repush-not-allowed` | 0 |  |
| `rust-error-timestamped` | 0 |  |
| `rust-test-panic-timestamped` | 0 |  |
| `scorecard-action-error` | 0 |  |
| `scorecard-action-signing-error` | 0 |  |
| `sde-execve-failed` | 0 |  |
| `sdkmanager-package-prepare-failed` | 0 |  |
| `semgrep-invalid-api-key` | 0 |  |
| `semgrep-scan-start-failed` | 0 |  |
| `shell-bash-unbound-variable` | 0 |  |
| `shell-cp-usage-error` | 0 |  |
| `signtool-error` | 0 |  |
| `size-limit-exceeded` | 0 |  |
| `sst-concurrent-lock` | 0 |  |
| `sst-unexpected-error` | 0 |  |
| `stack-hackage-verification-error` | 0 |  |
| `swift-docc-compile-failed` | 0 |  |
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
| `vite-plus-runtime-download-failed` | 0 |  |
| `warp-out-of-credits` | 0 |  |
| `webpack-hook-error` | 0 |  |
| `winget-releaser-token-invalid` | 0 |  |
| `xmllint-parser-error` | 0 |  |
| `xunit-assert-failure` | 0 |  |
| `yum-repo-unavailable` | 0 |  |
| `zizmor-fatal-no-audit` | 0 |  |
| `zizmor-findings-summary` | 0 |  |

零命中规则 (218 条, dead_rules 候选 — 语料未覆盖的工具或正则失效):
- `actionlint-shellcheck-issue`
- `api-extractor-semantic-error`
- `apt-error-package-not-found`
- `apt-held-broken-packages`
- `apt-package-unavailable`
- `apt-unable-to-locate-package`
- `autoconf-configure-error`
- `bazel-loading-phase-error`
- `bazel-test-target-failed`
- `bazel-undeclared-target-option`
- `bitcoin-fuzz-target-failure`
- `bitcoin-qa-assets-download-failed`
- `black-would-reformat`
- `bun-errno-fatal`
- `bun-error-json`
- `bun-install-download-fail`
- `bundler-lockfile-missing-frozen`
- `cabal-build-failed`
- `cabal-changelog-parse-failed`
- `cabal-changelog-validation-failed`
- `cabal-update-unexpected-response`
- `cargo-build-warnings-denied`
- `cargo-cooldowns-violation`
- `cargo-deny-check-summary`
- `cargo-dist-missing-requirement`
- `cargo-llvm-cov-error`
- `cargo-locked-lockfile-drift`
- `cargo-machete-unused-deps`
- `cargo-publish-failed`
- `cargo-publish-prepare-failed`
- `cargo-version-conflict`
- `changesets-exited-error`
- `checksrc-failed`
- `clang-format-lint-diff`
- `cloudflare-api-error`
- `cloudflare-apierror-box`
- `cloudflare-wrangler-error-box`
- `cloudflare-wrangler-strict-abort`
- `cmake-dev-warning-error`
- `cmakelint-violation`
- `codecov-upload-failed`
- `codeowners-validator-checks-failed`
- `composer-repo-download-fail`
- `copilot-cli-no-platform-package`
- `copilot-harness-model-alias-failed`
- `copilot-quota-exhausted`
- `copilot-review-worker-verification-failed`
- `copilot-session-model-rate-limit`
- `copilot-session-transcript-missing`
- `cspell-issues-found`
- `curl-runtests-testfail`
- `docker-failed-to-copy`
- `docusaurus-bundle-error`
- `dotnet-nuget-push-timeout`
- `dotnet-nuget-restore-error`
- `dpkg-error-processing`
- `duckdb-plan-cost-regression`
- `ecosystem-analyzer-new-project-failures`
- `emmylua-diagnostic`
- `erlang-signal-stack-failed`
- `esbuild-js-api-tests-failed`
- `escript-exception`
- `eslint-cli-fatal-error`
- `fastlane-itms-probe-failed`
- `fileutils-cp-usage-error`
- `forgejo-actions-poll-noise`
- `forgejo-actions-runner-version-info`
- `freebsd-rtld-shared-object-missing`
- `gh-api-empty-json-response`
- `gh-api-http-error`
- `gh-api-http-reason-error`
- `gh-api-integration-error`
- `gh-api-non-json-response`
- `gh-api-validation-failed`
- `gha-mjolnir-issue-close-failed`
- `ghc-commit-buffer-encoding-error`
- `git-am-apply-failed`
- `git-checkout-local-changes`
- `git-fatal-invalid-commit-name`
- `git-http-access-denied`
- `git-merge-conflict`
- `git-pkgs-lookup-error`
- `git-push-rejected`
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
- `go-toolchain-mismatch`
- `golangci-lint-config-invalid`
- `goreleaser-release-failed`
- `gotestfmt-test-fail`
- `govulncheck-loading-packages-err`
- `grafana-backport-failed`
- `hawk-finding-error`
- `hdiutil-cmd-failed`
- `homebrew-portable-ruby-failed`
- `homebrew-update-locked`
- `html-proofer-found-failures`
- `infra-disk-quota-exceeded`
- `infra-fallocate-enospc`
- `infra-runner-file-command-eacces`
- `insta-unreferenced-snapshots`
- `knip-unused-section`
- `kotlinc-compile-error`
- `ld-so-glibc-version-not-found`
- `ld-so-shared-object-load-error`
- `lintcommit-invalid-message`
- `mage-drift-gate-echo`
- `mastodon-github-action-post-error`
- `mdl-finding`
- `meson-subproject-not-buildable`
- `mkdocs-strict-mode-abort`
- `mocha-test-fail`
- `mport-fetch-error`
- `nim-segv`
- `nix-activation-conflict`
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
- `node-error-errno-bracket`
- `notarytool-agreement-expired`
- `npm-auth-error`
- `npm-config-error`
- `npm-missing-script`
- `npm-not-found`
- `npm-notarget`
- `npm-tlog-entry-error`
- `octokit-request-error`
- `opencv-build-warnings-counted`
- `openssl-configure-failed`
- `oxlint-found-errors`
- `php-fatal-out-of-memory`
- `phpstan-error-table`
- `phpstan-found-errors`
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
- `pnpm-error-code-bracketed`
- `podman-image-copy-failed`
- `powershell-cim-object-not-found`
- `powershell-method-invocation-exception`
- `proselint-finding`
- `pyanalyze-error-findings`
- `python-argparse-expected-argument`
- `python-argparse-missing-required-args`
- `python-logging-critical-message`
- `python-traceback-warning-as-error`
- `qunit-headless-chrome-failed`
- `redis-cli-cluster-node-error`
- `redis-server-bugreport`
- `redis-test-exception`
- `ruby-name-error`
- `rubygems-repush-not-allowed`
- `rust-error-timestamped`
- `rust-test-panic-timestamped`
- `scorecard-action-error`
- `scorecard-action-signing-error`
- `sde-execve-failed`
- `sdkmanager-package-prepare-failed`
- `semgrep-invalid-api-key`
- `semgrep-scan-start-failed`
- `shell-bash-unbound-variable`
- `shell-cp-usage-error`
- `signtool-error`
- `size-limit-exceeded`
- `sst-concurrent-lock`
- `sst-unexpected-error`
- `stack-hackage-verification-error`
- `swift-docc-compile-failed`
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
- `vite-plus-runtime-download-failed`
- `warp-out-of-credits`
- `webpack-hook-error`
- `winget-releaser-token-invalid`
- `xmllint-parser-error`
- `xunit-assert-failure`
- `yum-repo-unavailable`
- `zizmor-fatal-no-audit`
- `zizmor-findings-summary`

总命中口径 = signal fragment ∪ noise 剔除区块, 全样本域 (liveness)。
</details>
