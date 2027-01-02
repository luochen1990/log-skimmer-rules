# log-skimmer 回测报告 (每周自动刷新)

- 时点: 2027-01-02 · verdict: **pass** · 引擎 `0efc7e7` · 规则 `30b829f` · 语料 `a6cea3b`
- 运行记录: https://github.com/luochen1990/log-skimmer-rules/actions/runs/53351722371 · 消费方: README 徽章 — 本文件即其数据源, 勿手工编辑
- 规则 bundle: rules-bundle.json (558 规则) — userscript 消费源 (README §5)

## 判定: ✅ PASS

- 对比模式: dual-run compare

语料集漂移 (非违例, 人工核对):
- github.com/ClickHouse/ClickHouse: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/Homebrew/brew: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/JamesNK/Newtonsoft.Json: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/anomalyco/opencode: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/apache/kafka: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/curl/curl: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/django/django: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/duckdb/duckdb: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/evanw/esbuild: only 1 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/facebook/react: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/flutter/flutter: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/google/benchmark: only 2 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/phpstan/phpstan: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/prettier/prettier: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/psf/black: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/sharkdp/bat: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/symfony/symfony: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/uutils/coreutils: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent
- github.com/yarnpkg/berry: only 0 shared sample(s) (< 3) — corpus rotation; needs manual review if persistent

## gated 组 (断言面)

| 样本 | FN | FP率 | FP行 | 零块 | 边界违例 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1313 | 0 | 0.01% | 56 | 0 | 0 | 99.47% | 99.72% |

## exempt 组 (报告面, 不进断言 — 豁免余量 = 逐仓适配进度)

豁免样本 254 对 / 豁免仓 24 个 (sidecar gate_exempt: true)。

| 样本 | FN(镜像) | FP率(镜像) | 零块(镜像) | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- |
| 251 | 1 | 0.01% | 0 | 99.49% | 99.64% |

## 规则健康档案

- 诊断覆盖率: 1019/1118 = 91.14% (含 ≥1 非 restating/trivial 失败块的失败族样本 — FN 保证有块, 覆盖保证块由内容决定)
- 分级: trivial (原 restating) 1 (结论复述安全网) / diagnostic 220 (内容决定, 计覆盖) / boundary 3 (断裂带, 人工审)
- 完整健康表 (PPV/Wilson/lift/spec/intent 核对): [reports 分支 rules-health.md](https://github.com/luochen1990/log-skimmer-rules/blob/reports/rules-health.md)

<details>
<summary>逐仓分解 (150 仓) — 样本/豁免/FN/FP/零块/压缩率</summary>

| repo | 样本 | 豁免 | FN | FP率 | 零块 | 边界 | 压缩 blk | 压缩 sig |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `github.com/Alamofire/Alamofire` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.8% |
| `github.com/AvaloniaUI/Avalonia` | 11 | 0 | 0 | 0% | 0 | 0 | 98.31% | 99.11% |
| `github.com/BurntSushi/ripgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.45% | 99.61% |
| `github.com/ClickHouse/ClickHouse` | 11 | 0 | 0 | 0% | 0 | 0 | 99.96% | 99.97% |
| `github.com/DavidAnson/markdownlint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.33% | 98.02% |
| `github.com/DeterminateSystems/magic-nix-cache` | 9 | 9 | 0 | 0.2% | 0 | 0 | 99.45% | 99.54% |
| `github.com/DeterminateSystems/nix-installer` | 11 | 11 | 0 | 0% | 0 | 0 | 99.88% | 99.85% |
| `github.com/Homebrew/brew` | 11 | 0 | 0 | 0% | 0 | 0 | 99.37% | 99.37% |
| `github.com/JamesNK/Newtonsoft.Json` | 2 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/JetBrains/Exposed` | 11 | 0 | 0 | 0% | 0 | 0 | 98.41% | 99.57% |
| `github.com/LnL7/nix-darwin` | 7 | 0 | 0 | 0% | 0 | 0 | 99.26% | 99.81% |
| `github.com/alacritty/alacritty` | 11 | 0 | 0 | 0% | 0 | 0 | 99.14% | 98.88% |
| `github.com/anomalyco/opencode` | 19 | 0 | 0 | 0% | 0 | 0 | 99.36% | 99.84% |
| `github.com/ant-design/ant-design` | 10 | 0 | 0 | 0% | 0 | 0 | 99.51% | 99.82% |
| `github.com/apache/kafka` | 11 | 0 | 0 | 0% | 0 | 0 | 99.85% | 99.87% |
| `github.com/aquasecurity/trivy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/astral-sh/ruff` | 10 | 0 | 0 | 0% | 0 | 0 | 99.78% | 99.87% |
| `github.com/bbernhard/signal-cli-rest-api` | 11 | 11 | 0 | 0% | 0 | 0 | 99.03% | 99.33% |
| `github.com/bitcoin/bitcoin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.84% |
| `github.com/bitnami/charts` | 8 | 8 | 0 | 0% | 0 | 0 | 99.02% | 99.02% |
| `github.com/cachix/devenv` | 11 | 11 | 0 | 0% | 0 | 0 | 99.89% | 99.93% |
| `github.com/caddyserver/caddy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.83% | 99.87% |
| `github.com/catchorg/Catch2` | 9 | 0 | 0 | 0% | 0 | 0 | 96.68% | 99.44% |
| `github.com/chipsalliance/verible` | 9 | 9 | 0 | 0.01% | 0 | 0 | 99.89% | 99.92% |
| `github.com/cli/cli` | 9 | 0 | 0 | 0% | 0 | 0 | 97.98% | 99.26% |
| `github.com/commercialhaskell/stack` | 11 | 0 | 0 | 0.13% | 0 | 0 | 97.14% | 99.82% |
| `github.com/composer/composer` | 11 | 0 | 0 | 0% | 0 | 0 | 98.41% | 98.53% |
| `github.com/containers/podman` | 11 | 11 | 0 | 0% | 0 | 0 | 99.83% | 99.83% |
| `github.com/coreos/rpm-ostree` | 11 | 11 | 0 | 0% | 0 | 0 | 99.9% | 99.92% |
| `github.com/curl/curl` | 11 | 0 | 0 | 0.14% | 0 | 0 | 99.57% | 99.64% |
| `github.com/dandavison/delta` | 11 | 0 | 0 | 0% | 0 | 0 | 97.76% | 99.41% |
| `github.com/denoland/deno` | 10 | 0 | 0 | 0% | 0 | 0 | 99.75% | 99.86% |
| `github.com/detekt/detekt` | 11 | 0 | 0 | 0% | 0 | 0 | 99.23% | 98.83% |
| `github.com/diffplug/spotless` | 11 | 0 | 0 | 0% | 0 | 0 | 99.68% | 99.76% |
| `github.com/django/django` | 11 | 0 | 0 | 0% | 0 | 0 | 98.98% | 99.07% |
| `github.com/doccano/doccano` | 11 | 11 | 0 | 0% | 0 | 0 | 98.96% | 99.8% |
| `github.com/dotnet/aspnetcore` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.92% |
| `github.com/dotnet/roslyn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.85% | 99.89% |
| `github.com/dotnet/runtime` | 11 | 0 | 0 | 0% | 0 | 0 | 96.88% | 96.88% |
| `github.com/dtolnay/cxx` | 11 | 11 | 0 | 0% | 0 | 0 | 99.42% | 99.49% |
| `github.com/duckdb/duckdb` | 11 | 0 | 0 | 0% | 0 | 0 | 99.36% | 99.66% |
| `github.com/elixir-lang/elixir` | 11 | 0 | 0 | 0% | 0 | 0 | 99.39% | 99.6% |
| `github.com/erlang/otp` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.86% |
| `github.com/eslint/eslint` | 11 | 0 | 0 | 0% | 0 | 0 | 98.66% | 98.83% |
| `github.com/etcd-io/etcd` | 11 | 0 | 0 | 0.06% | 0 | 0 | 99.51% | 99.51% |
| `github.com/evanw/esbuild` | 3 | 0 | 0 | 0% | 0 | 0 | 99.92% | 99.92% |
| `github.com/facebook/react` | 11 | 11 | 0 | 0% | 0 | 0 | 99.34% | 99.84% |
| `github.com/fastapi/fastapi` | 11 | 0 | 0 | 0% | 0 | 0 | 99.8% | 99.84% |
| `github.com/fastlane/fastlane` | 11 | 0 | 0 | 0% | 0 | 0 | 99.42% | 99.42% |
| `github.com/flutter/flutter` | 11 | 0 | 0 | 0.05% | 0 | 0 | 99.66% | 99.79% |
| `github.com/flutter/packages` | 7 | 0 | 0 | 0% | 0 | 0 | 99.51% | 99.6% |
| `github.com/fmtlib/fmt` | 7 | 0 | 0 | 0% | 0 | 0 | 97.87% | 99.2% |
| `github.com/gin-gonic/gin` | 11 | 0 | 0 | 0% | 0 | 0 | 99.19% | 99.36% |
| `github.com/gohugoio/hugo` | 11 | 0 | 0 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/golangci/golangci-lint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.91% | 99.91% |
| `github.com/google/auto` | 11 | 11 | 0 | 0% | 0 | 0 | 88.76% | 95.57% |
| `github.com/google/benchmark` | 3 | 0 | 0 | 0% | 0 | 0 | 99.97% | 99.97% |
| `github.com/google/error-prone` | 11 | 11 | 0 | 0% | 0 | 0 | 99.5% | 99.84% |
| `github.com/google/googletest` | 11 | 0 | 0 | 0% | 0 | 0 | 92.12% | 99.38% |
| `github.com/google/guava` | 11 | 0 | 0 | 0% | 0 | 0 | 96.92% | 99.51% |
| `github.com/google/re2` | 11 | 11 | 0 | 0% | 0 | 0 | 96.49% | 97.58% |
| `github.com/google/xls` | 11 | 11 | 0 | 0% | 0 | 0 | 99.92% | 99.92% |
| `github.com/gradle/gradle` | 11 | 0 | 0 | 0% | 0 | 0 | 98.93% | 99.76% |
| `github.com/grafana/helm-charts` | 8 | 8 | 0 | 0% | 0 | 0 | 99.95% | 99.95% |
| `github.com/grafana/loki` | 11 | 0 | 0 | 0.45% | 0 | 0 | 99.27% | 99.56% |
| `github.com/grpc/grpc-go` | 11 | 0 | 0 | 0% | 0 | 0 | 98.01% | 98.01% |
| `github.com/hadolint/hadolint` | 11 | 0 | 0 | 0% | 0 | 0 | 99.65% | 99.7% |
| `github.com/hashicorp/terraform` | 10 | 10 | 0 | 0% | 0 | 0 | 99.91% | 99.91% |
| `github.com/haskell/cabal` | 11 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.9% |
| `github.com/haskell/haskell-language-server` | 11 | 0 | 0 | 0% | 0 | 0 | 98.17% | 98.5% |
| `github.com/helm/helm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.57% | 99.69% |
| `github.com/honojs/hono` | 11 | 0 | 0 | 0% | 0 | 0 | 99.19% | 99.51% |
| `github.com/hyperium/hyper` | 11 | 0 | 0 | 0% | 0 | 0 | 98.6% | 98.6% |
| `github.com/jekyll/jekyll` | 11 | 0 | 0 | 0.09% | 0 | 0 | 98.44% | 99.05% |
| `github.com/jgm/pandoc` | 11 | 0 | 0 | 0% | 0 | 0 | 98.59% | 99.93% |
| `github.com/koalaman/shellcheck` | 10 | 0 | 0 | 0% | 0 | 0 | 98.26% | 99.18% |
| `github.com/kubernetes/kubernetes` | 3 | 0 | 0 | 0.1% | 0 | 0 | 99.22% | 99.82% |
| `github.com/laravel/framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.45% | 99.72% |
| `github.com/libuv/libuv` | 11 | 0 | 0 | 0.06% | 0 | 0 | 99.65% | 99.8% |
| `github.com/luarocks/luarocks` | 11 | 0 | 0 | 0% | 0 | 0 | 99.79% | 99.79% |
| `github.com/meta/buck2` | 11 | 11 | 0 | 0% | 0 | 0 | 99.9% | 98.48% |
| `github.com/microsoft/TypeScript` | 11 | 0 | 0 | 0.04% | 0 | 0 | 98.71% | 99.45% |
| `github.com/microsoft/playwright` | 11 | 0 | 0 | 0% | 0 | 0 | 99.6% | 99.65% |
| `github.com/mitmproxy/mitmproxy` | 11 | 0 | 0 | 0% | 0 | 0 | 99.66% | 99.73% |
| `github.com/moby/moby` | 11 | 0 | 0 | 0% | 0 | 0 | 99.89% | 99.89% |
| `github.com/mockito/mockito` | 11 | 0 | 0 | 0% | 0 | 0 | 99.19% | 99.8% |
| `github.com/mvdan/sh` | 11 | 0 | 0 | 0% | 0 | 0 | 99.19% | 99.64% |
| `github.com/neovim/neovim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99% |
| `github.com/niri-wm/niri` | 19 | 0 | 0 | 0% | 0 | 0 | 99.11% | 99.42% |
| `github.com/nix-community/home-manager` | 13 | 0 | 0 | 0% | 0 | 0 | 93.13% | 99.66% |
| `github.com/nix-community/nix-direnv` | 4 | 0 | 0 | 0.12% | 0 | 0 | 98.66% | 99.69% |
| `github.com/nlohmann/json` | 10 | 0 | 0 | 0.09% | 0 | 0 | 99.22% | 99.53% |
| `github.com/nvim-telescope/telescope.nvim` | 11 | 0 | 0 | 0% | 0 | 0 | 99.52% | 99.34% |
| `github.com/openai/openai-python` | 11 | 0 | 0 | 0% | 0 | 0 | 99.26% | 99.69% |
| `github.com/opencv/opencv` | 8 | 0 | 0 | 0% | 0 | 0 | 99.89% | 99.8% |
| `github.com/openssl/openssl` | 11 | 0 | 0 | 0% | 0 | 0 | 99.65% | 99.81% |
| `github.com/opentofu/opentofu` | 11 | 11 | 0 | 0% | 0 | 0 | 99.45% | 99.45% |
| `github.com/oven-sh/bun` | 11 | 0 | 0 | 0% | 0 | 0 | 99.36% | 99.64% |
| `github.com/pallets/flask` | 7 | 0 | 0 | 0% | 0 | 0 | 97.54% | 98.51% |
| `github.com/pandas-dev/pandas` | 11 | 0 | 0 | 0% | 0 | 0 | 99.78% | 99.42% |
| `github.com/phoenixframework/phoenix` | 11 | 0 | 0 | 0% | 0 | 0 | 96.06% | 99.69% |
| `github.com/phpstan/phpstan` | 11 | 0 | 0 | 0% | 0 | 0 | 97.52% | 99.38% |
| `github.com/pnpm/pnpm` | 11 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.89% |
| `github.com/prettier/prettier` | 3 | 0 | 0 | 0% | 0 | 0 | 97.78% | 97.78% |
| `github.com/prometheus-community/helm-charts` | 11 | 11 | 1 | 0% | 0 | 0 | 99.94% | 99.94% |
| `github.com/protocolbuffers/protobuf` | 11 | 0 | 0 | 0% | 0 | 0 | 90.41% | 90.55% |
| `github.com/psf/black` | 11 | 0 | 0 | 0% | 0 | 0 | 99.09% | 99.45% |
| `github.com/psf/requests` | 11 | 0 | 0 | 0% | 0 | 0 | 98.96% | 99.14% |
| `github.com/puma/puma` | 11 | 0 | 0 | 0% | 0 | 0 | 97.94% | 99.6% |
| `github.com/pydantic/pydantic` | 11 | 0 | 0 | 0% | 0 | 0 | 98.84% | 99.44% |
| `github.com/pytest-dev/pytest` | 11 | 0 | 0 | 0% | 0 | 0 | 99.84% | 99.93% |
| `github.com/python-poetry/poetry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.8% | 99.89% |
| `github.com/qdrant/qdrant` | 11 | 0 | 0 | 0% | 0 | 0 | 99.95% | 99.97% |
| `github.com/rails/rails` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.92% |
| `github.com/redis/redis` | 11 | 0 | 0 | 0% | 0 | 0 | 99.96% | 99.96% |
| `github.com/redisson/redisson` | 11 | 11 | 0 | 0% | 0 | 0 | 99.59% | 99.85% |
| `github.com/rhysd/actionlint` | 11 | 0 | 0 | 0% | 0 | 0 | 97.87% | 99.57% |
| `github.com/rollup/rollup` | 11 | 0 | 0 | 0% | 0 | 0 | 99.85% | 99.91% |
| `github.com/rrrene/credo` | 10 | 0 | 0 | 0% | 0 | 0 | 99.86% | 99.86% |
| `github.com/rubocop/rubocop` | 11 | 0 | 0 | 0% | 0 | 0 | 98.73% | 98.73% |
| `github.com/rust-analyzer/rust-analyzer` | 11 | 0 | 0 | 0% | 0 | 0 | 99.76% | 99.88% |
| `github.com/scikit-learn/scikit-learn` | 11 | 0 | 0 | 0% | 0 | 0 | 99.72% | 99.74% |
| `github.com/sebastianbergmann/phpunit` | 11 | 0 | 0 | 0% | 0 | 0 | 95.46% | 99.29% |
| `github.com/semgrep/semgrep` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.93% |
| `github.com/serde-rs/serde` | 11 | 0 | 0 | 0% | 0 | 0 | 98.08% | 98.68% |
| `github.com/sharkdp/bat` | 11 | 0 | 0 | 0% | 0 | 0 | 99.35% | 99.4% |
| `github.com/sharkdp/fd` | 11 | 0 | 0 | 0% | 0 | 0 | 98.32% | 99.48% |
| `github.com/spf13/cobra` | 5 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.88% |
| `github.com/spf13/viper` | 7 | 0 | 0 | 0% | 0 | 0 | 99.55% | 99.65% |
| `github.com/spring-projects/spring-boot` | 11 | 0 | 0 | 0.01% | 0 | 0 | 99.68% | 99.93% |
| `github.com/spring-projects/spring-framework` | 11 | 0 | 0 | 0% | 0 | 0 | 99.29% | 99.63% |
| `github.com/square/okhttp` | 11 | 0 | 0 | 0% | 0 | 0 | 98.87% | 99.66% |
| `github.com/starship/starship` | 11 | 0 | 0 | 0% | 0 | 0 | 99.68% | 99.72% |
| `github.com/stylelint/stylelint` | 11 | 0 | 0 | 0% | 0 | 0 | 89.68% | 99.53% |
| `github.com/sveltejs/svelte` | 11 | 0 | 0 | 0% | 0 | 0 | 98.82% | 99.22% |
| `github.com/swiftlang/swift-format` | 11 | 0 | 0 | 0% | 0 | 0 | 99.93% | 99.96% |
| `github.com/swiftlang/swift-syntax` | 11 | 0 | 0 | 0% | 0 | 0 | 99.7% | 99.79% |
| `github.com/symfony/symfony` | 11 | 0 | 0 | 0% | 0 | 0 | 99.9% | 99.93% |
| `github.com/tailwindlabs/tailwindcss` | 10 | 0 | 0 | 0% | 0 | 0 | 99.03% | 99.47% |
| `github.com/terraform-aws-modules/terraform-aws-vpc` | 9 | 9 | 0 | 0% | 0 | 0 | 98.7% | 99.25% |
| `github.com/tokio-rs/tokio` | 11 | 0 | 0 | 0% | 0 | 0 | 99.32% | 99.65% |
| `github.com/trufflesecurity/trufflehog` | 11 | 0 | 0 | 0% | 0 | 0 | 99.76% | 99.76% |
| `github.com/uutils/coreutils` | 11 | 0 | 0 | 0% | 0 | 0 | 99.88% | 99.94% |
| `github.com/vapor/vapor` | 11 | 0 | 0 | 0% | 0 | 0 | 99.61% | 99.89% |
| `github.com/vercel/next.js` | 11 | 0 | 0 | 0% | 0 | 0 | 99.54% | 99.63% |
| `github.com/vitejs/vite` | 11 | 0 | 0 | 0% | 0 | 0 | 98.24% | 99.07% |
| `github.com/vuejs/core` | 8 | 0 | 0 | 0% | 0 | 0 | 96.99% | 99.21% |
| `github.com/withastro/astro` | 11 | 0 | 0 | 0.25% | 0 | 0 | 94.77% | 98.08% |
| `github.com/yarnpkg/berry` | 11 | 11 | 0 | 0% | 0 | 0 | 99.46% | 99.57% |
| `github.com/zigtools/zls` | 11 | 0 | 0 | 0% | 0 | 0 | 94.27% | 98.5% |

注: FN/FP 为诊断视图 (不分 gated/exempt, 看未适配仓离达标多远); 零块/边界为全域口径。
</details>

<details>
<summary>规则 × 仓 命中矩阵 (558 规则) — 命中分布与零命中 (死规则候选)</summary>

| 规则 | 总命中 | 命中仓分布 (top 8) |
| --- | --- | --- |
| `python-unittest-progress-noise` | 64962 | github.com/rust-analyzer/rust-analyzer (16718), github.com/anomalyco/opencode (13383), github.com/uutils/coreutils (11349), github.com/meta/buck2 (9897), github.com/BurntSushi/ripgrep (3456), github.com/alacritty/alacritty (2973), github.com/tailwindlabs/tailwindcss (1592), github.com/starship/starship (1533) … +9 仓 |
| `cargo-progress-noise` | 57802 | github.com/meta/buck2 (10284), github.com/qdrant/qdrant (8040), github.com/coreos/rpm-ostree (5727), github.com/pnpm/pnpm (5554), github.com/denoland/deno (3942), github.com/alacritty/alacritty (3157), github.com/uutils/coreutils (3099), github.com/dandavison/delta (3039) … +19 仓 |
| `go-test-progress-noise` | 54415 | github.com/aquasecurity/trivy (29677), github.com/golangci/golangci-lint (17085), github.com/moby/moby (2180), github.com/opentofu/opentofu (1857), github.com/gohugoio/hugo (1141), github.com/spf13/cobra (710), github.com/cli/cli (660), github.com/mvdan/sh (261) … +5 仓 |
| `gradle-task-progress-noise` | 51263 | github.com/spring-projects/spring-boot (30215), github.com/detekt/detekt (5712), github.com/gradle/gradle (5077), github.com/square/okhttp (3472), github.com/spring-projects/spring-framework (3029), github.com/mockito/mockito (2114), github.com/apache/kafka (1064), github.com/diffplug/spotless (562) … +2 仓 |
| `ninja-progress-noise` | 23117 | github.com/opencv/opencv (14880), github.com/neovim/neovim (2967), github.com/libuv/libuv (1968), github.com/catchorg/Catch2 (753), github.com/coreos/rpm-ostree (525), github.com/niri-wm/niri (443), github.com/swiftlang/swift-format (372), github.com/curl/curl (306) … +11 仓 |
| `node-test-pass-noise` | 22505 | github.com/rollup/rollup (13239), github.com/Alamofire/Alamofire (6596), github.com/commercialhaskell/stack (2660), github.com/pandas-dev/pandas (7), github.com/openai/openai-python (3) |
| `ghc-module-progress-noise` | 9709 | github.com/commercialhaskell/stack (6401), github.com/jgm/pandoc (2292), github.com/haskell/cabal (769), github.com/koalaman/shellcheck (116), github.com/hadolint/hadolint (104), github.com/haskell/haskell-language-server (27) |
| `go-download-noise` | 8346 | github.com/aquasecurity/trivy (3614), github.com/golangci/golangci-lint (1053), github.com/trufflesecurity/trufflehog (808), github.com/opentofu/opentofu (769), github.com/gohugoio/hugo (555), github.com/helm/helm (517), github.com/hashicorp/terraform (360), github.com/containers/podman (240) … +11 仓 |
| `maven-test-progress-noise` | 7083 | github.com/google/error-prone (5301), github.com/google/guava (1628), github.com/google/auto (154) |
| `pip-install-progress-noise` | 4894 | github.com/AvaloniaUI/Avalonia (679), github.com/psf/black (676), github.com/psf/requests (477), github.com/doccano/doccano (381), github.com/duckdb/duckdb (348), github.com/pydantic/pydantic (175), github.com/pandas-dev/pandas (153), github.com/vercel/next.js (148) … +97 仓 |
| `cmake-build-progress-noise` | 3753 | github.com/bitcoin/bitcoin (2821), github.com/fmtlib/fmt (424), github.com/nlohmann/json (310), github.com/catchorg/Catch2 (115), github.com/luarocks/luarocks (59), github.com/opencv/opencv (24) |
| `github-actions-error-annotation` | 2991 | github.com/protocolbuffers/protobuf (820), github.com/google/auto (501), github.com/google/re2 (90), github.com/jekyll/jekyll (90), github.com/trufflesecurity/trufflehog (65), github.com/AvaloniaUI/Avalonia (60), github.com/helm/helm (40), github.com/Alamofire/Alamofire (32) … +137 仓 |
| `make-directory-noise` | 2812 | github.com/coreos/rpm-ostree (1404), github.com/erlang/otp (564), github.com/openssl/openssl (345), github.com/redis/redis (331), github.com/luarocks/luarocks (40), github.com/duckdb/duckdb (30), github.com/semgrep/semgrep (28), github.com/containers/podman (24) … +5 仓 |
| `maven-download-progress-noise` | 2330 | github.com/google/guava (2202), github.com/google/auto (128) |
| `pytest-progress-noise` | 2318 | github.com/openai/openai-python (2127), github.com/fastapi/fastapi (146), github.com/psf/requests (14), github.com/duckdb/duckdb (9), github.com/elixir-lang/elixir (8), github.com/containers/podman (4), github.com/phoenixframework/phoenix (4), github.com/erlang/otp (1) … +5 仓 |
| `github-actions-annotation-substantive` | 2059 | github.com/protocolbuffers/protobuf (812), github.com/google/auto (497), github.com/jekyll/jekyll (84), github.com/google/re2 (82), github.com/trufflesecurity/trufflehog (57), github.com/AvaloniaUI/Avalonia (52), github.com/helm/helm (36), github.com/Alamofire/Alamofire (24) … +84 仓 |
| `vitest-pass-noise` | 1854 | github.com/tailwindlabs/tailwindcss (1183), github.com/vitejs/vite (637), github.com/honojs/hono (26), github.com/withastro/astro (8) |
| `github-actions-runner-version-info` | 1573 | github.com/anomalyco/opencode (19), github.com/niri-wm/niri (19), github.com/nix-community/home-manager (13), github.com/Alamofire/Alamofire (11), github.com/AvaloniaUI/Avalonia (11), github.com/BurntSushi/ripgrep (11), github.com/ClickHouse/ClickHouse (11), github.com/DavidAnson/markdownlint (11) … +142 仓 |
| `gcc-clang-diagnostic-error` | 894 | github.com/meta/buck2 (574), github.com/curl/curl (175), github.com/zigtools/zls (60), github.com/catchorg/Catch2 (45), github.com/fmtlib/fmt (9), github.com/google/googletest (8), github.com/bitcoin/bitcoin (6), github.com/nlohmann/json (5) … +6 仓 |
| `nvim-test-failure-list-entry` | 768 | github.com/neovim/neovim (750), github.com/nvim-telescope/telescope.nvim (18) |
| `eslint-stylish-offense` | 402 | github.com/DavidAnson/markdownlint (402) |
| `javac-compile-error` | 331 | github.com/google/auto (318), github.com/diffplug/spotless (6), github.com/spring-projects/spring-framework (6), github.com/apache/kafka (1) |
| `ninja-failed` | 158 | github.com/curl/curl (137), github.com/neovim/neovim (6), github.com/swiftlang/swift-format (6), github.com/nlohmann/json (4), github.com/catchorg/Catch2 (3), github.com/duckdb/duckdb (1), github.com/google/xls (1) |
| `ninja-build-stopped` | 156 | github.com/curl/curl (137), github.com/neovim/neovim (6), github.com/swiftlang/swift-format (6), github.com/catchorg/Catch2 (3), github.com/nlohmann/json (2), github.com/ClickHouse/ClickHouse (1), github.com/duckdb/duckdb (1) |
| `opencv-dnn-test-error` | 156 | github.com/opencv/opencv (156) |
| `rustc-error-tree` | 152 | github.com/serde-rs/serde (68), github.com/niri-wm/niri (53), github.com/pydantic/pydantic (13), github.com/alacritty/alacritty (8), github.com/tokio-rs/tokio (3), github.com/coreos/rpm-ostree (2), github.com/pnpm/pnpm (2), github.com/oven-sh/bun (1) … +2 仓 |
| `git-merge-conflict` | 137 | github.com/pandas-dev/pandas (137) |
| `python-traceback-uncaught-exception` | 129 | github.com/anomalyco/opencode (50), github.com/google/guava (31), github.com/doccano/doccano (10), github.com/spring-projects/spring-boot (6), github.com/mockito/mockito (5), github.com/python-poetry/poetry (5), github.com/kubernetes/kubernetes (4), github.com/opencv/opencv (4) … +8 仓 |
| `gradle-test-case-failed` | 126 | github.com/detekt/detekt (120), github.com/square/okhttp (6) |
| `make-target-error` | 96 | github.com/coreos/rpm-ostree (15), github.com/luarocks/luarocks (9), github.com/erlang/otp (8), github.com/openssl/openssl (8), github.com/nvim-telescope/telescope.nvim (7), github.com/semgrep/semgrep (7), github.com/redis/redis (6), github.com/duckdb/duckdb (5) … +14 仓 |
| `jest-run-summary` | 91 | github.com/vercel/next.js (91) |
| `git-unified-diff-drift` | 89 | github.com/bitcoin/bitcoin (41), github.com/haskell/cabal (17), github.com/microsoft/TypeScript (10), github.com/mitmproxy/mitmproxy (5), github.com/rollup/rollup (3), github.com/swiftlang/swift-syntax (3), github.com/bbernhard/signal-cli-rest-api (2), github.com/coreos/rpm-ostree (2) … +6 仓 |
| `apt-fetch-failed` | 86 | github.com/haskell/haskell-language-server (69), github.com/libuv/libuv (10), github.com/niri-wm/niri (5), github.com/redis/redis (2) |
| `ld-linker-error` | 86 | github.com/curl/curl (41), github.com/commercialhaskell/stack (21), github.com/opencv/opencv (15), github.com/erlang/otp (7), github.com/chipsalliance/verible (2) |
| `rust-test-panic` | 84 | github.com/alacritty/alacritty (34), github.com/dandavison/delta (16), github.com/BurntSushi/ripgrep (7), github.com/serde-rs/serde (6), github.com/anomalyco/opencode (5), github.com/vercel/next.js (5), github.com/qdrant/qdrant (4), github.com/denoland/deno (2) … +4 仓 |
| `jest-test-fail` | 83 | github.com/vercel/next.js (83) |
| `github-actions-end-action-failure` | 77 | github.com/flutter/flutter (16), github.com/spring-projects/spring-framework (8), github.com/jekyll/jekyll (6), github.com/protocolbuffers/protobuf (5), github.com/terraform-aws-modules/terraform-aws-vpc (5), github.com/oven-sh/bun (4), github.com/composer/composer (3), github.com/duckdb/duckdb (3) … +20 仓 |
| `gcc-clang-driver-error` | 76 | github.com/curl/curl (47), github.com/luarocks/luarocks (20), github.com/commercialhaskell/stack (4), github.com/bitcoin/bitcoin (2), github.com/fmtlib/fmt (2), github.com/openssl/openssl (1) |
| `dependabot-update-errors` | 72 | github.com/niri-wm/niri (8), github.com/phpstan/phpstan (6), github.com/stylelint/stylelint (6), github.com/vapor/vapor (6), github.com/facebook/react (5), github.com/gradle/gradle (5), github.com/phoenixframework/phoenix (5), github.com/cli/cli (4) … +16 仓 |
| `rust-libtest-failed` | 71 | github.com/alacritty/alacritty (34), github.com/BurntSushi/ripgrep (7), github.com/qdrant/qdrant (6), github.com/serde-rs/serde (6), github.com/anomalyco/opencode (5), github.com/pnpm/pnpm (4), github.com/dandavison/delta (2), github.com/rust-analyzer/rust-analyzer (2) … +4 仓 |
| `zig-compile-error` | 60 | github.com/zigtools/zls (60) |
| `go-test-pkg-fail` | 59 | github.com/trufflesecurity/trufflehog (21), github.com/opentofu/opentofu (10), github.com/aquasecurity/trivy (7), github.com/caddyserver/caddy (5), github.com/gohugoio/hugo (4), github.com/mvdan/sh (3), github.com/cli/cli (2), github.com/golangci/golangci-lint (2) … +4 仓 |
| `pnpm-elifecycle-exit` | 47 | github.com/withastro/astro (16), github.com/eslint/eslint (7), github.com/vitejs/vite (7), github.com/sveltejs/svelte (5), github.com/pnpm/pnpm (4), github.com/tailwindlabs/tailwindcss (4), github.com/honojs/hono (3), github.com/vercel/next.js (1) |
| `gradle-task-failed` | 43 | github.com/spring-projects/spring-framework (16), github.com/detekt/detekt (7), github.com/diffplug/spotless (6), github.com/square/okhttp (6), github.com/mockito/mockito (4), github.com/gradle/gradle (2), github.com/apache/kafka (1), github.com/spring-projects/spring-boot (1) |
| `cargo-could-not-compile` | 41 | github.com/niri-wm/niri (7), github.com/tokio-rs/tokio (7), github.com/alacritty/alacritty (6), github.com/coreos/rpm-ostree (5), github.com/sharkdp/fd (3), github.com/uutils/coreutils (3), github.com/pnpm/pnpm (2), github.com/pydantic/pydantic (2) … +4 仓 |
| `rspec-rerun-command` | 41 | github.com/rubocop/rubocop (35), github.com/fastlane/fastlane (6) |
| `make-prefixed-target-error` | 39 | github.com/nlohmann/json (19), github.com/fmtlib/fmt (9), github.com/bitcoin/bitcoin (6), github.com/libuv/libuv (4), github.com/uutils/coreutils (1) |
| `pytest-failures-section` | 37 | github.com/pytest-dev/pytest (8), github.com/semgrep/semgrep (7), github.com/python-poetry/poetry (5), github.com/openai/openai-python (3), github.com/psf/requests (3), github.com/curl/curl (2), github.com/fastapi/fastapi (2), github.com/mitmproxy/mitmproxy (2) … +5 仓 |
| `rust-libtest-summary-failed` | 36 | github.com/qdrant/qdrant (6), github.com/serde-rs/serde (6), github.com/anomalyco/opencode (5), github.com/BurntSushi/ripgrep (4), github.com/pnpm/pnpm (4), github.com/alacritty/alacritty (2), github.com/dandavison/delta (2), github.com/rust-analyzer/rust-analyzer (2) … +4 仓 |
| `turbo-run-failed` | 36 | github.com/withastro/astro (24), github.com/anomalyco/opencode (12) |
| `go-test-fail` | 35 | github.com/opentofu/opentofu (8), github.com/aquasecurity/trivy (6), github.com/caddyserver/caddy (5), github.com/gohugoio/hugo (4), github.com/golangci/golangci-lint (3), github.com/helm/helm (3), github.com/cli/cli (2), github.com/mvdan/sh (2) … +2 仓 |
| `rspec-failure-error` | 35 | github.com/rubocop/rubocop (35) |
| `vitest-test-fail` | 32 | github.com/tailwindlabs/tailwindcss (18), github.com/vitejs/vite (11), github.com/sveltejs/svelte (3) |
| `gradle-build-failed` | 31 | github.com/detekt/detekt (7), github.com/mockito/mockito (7), github.com/square/okhttp (6), github.com/spring-projects/spring-framework (4), github.com/diffplug/spotless (3), github.com/gradle/gradle (2), github.com/apache/kafka (1), github.com/spring-projects/spring-boot (1) |
| `maven-goal-failed` | 30 | github.com/google/auto (11), github.com/google/error-prone (7), github.com/google/guava (6), github.com/redisson/redisson (6) |
| `pre-commit-hook-failed` | 26 | github.com/terraform-aws-modules/terraform-aws-vpc (7), github.com/psf/requests (5), github.com/fastapi/fastapi (4), github.com/pandas-dev/pandas (4), github.com/psf/black (3), github.com/openssl/openssl (2), github.com/haskell/haskell-language-server (1) |
| `cargo-test-failed-rerun` | 25 | github.com/serde-rs/serde (6), github.com/anomalyco/opencode (5), github.com/BurntSushi/ripgrep (4), github.com/alacritty/alacritty (2), github.com/denoland/deno (2), github.com/uutils/coreutils (2), github.com/dandavison/delta (1), github.com/rust-analyzer/rust-analyzer (1) … +2 仓 |
| `curl-runtests-test-part-failed` | 25 | github.com/curl/curl (25) |
| `github-actions-workflow-gate-echo` | 25 | github.com/grpc/grpc-go (9), github.com/apache/kafka (7), github.com/scikit-learn/scikit-learn (7), github.com/protocolbuffers/protobuf (2) |
| `csc-diagnostic-error` | 24 | github.com/AvaloniaUI/Avalonia (24) |
| `rust-test-panic-timestamped` | 24 | github.com/uutils/coreutils (24) |
| `tsc-diagnostic` | 23 | github.com/microsoft/TypeScript (19), github.com/sveltejs/svelte (3), github.com/oven-sh/bun (1) |
| `nix-drv-list-noise` | 22 | github.com/nix-community/home-manager (8), github.com/LnL7/nix-darwin (5), github.com/jgm/pandoc (3), github.com/grafana/loki (2), github.com/nix-community/nix-direnv (2), github.com/anomalyco/opencode (1), github.com/cachix/devenv (1) |
| `stack-hackage-verification-error` | 22 | github.com/commercialhaskell/stack (22) |
| `pytest-test-failed` | 21 | github.com/python-poetry/poetry (7), github.com/semgrep/semgrep (7), github.com/openai/openai-python (3), github.com/duckdb/duckdb (1), github.com/fastapi/fastapi (1), github.com/pandas-dev/pandas (1), github.com/qdrant/qdrant (1) |
| `rustfmt-diff-drift` | 19 | github.com/dandavison/delta (14), github.com/sharkdp/fd (4), github.com/rust-analyzer/rust-analyzer (1) |
| `shell-command-not-found` | 19 | github.com/chipsalliance/verible (6), github.com/golangci/golangci-lint (4), github.com/grafana/loki (4), github.com/containers/podman (2), github.com/protocolbuffers/protobuf (2), github.com/withastro/astro (1) |
| `ovsx-publish-publisher-agreement` | 18 | github.com/rust-analyzer/rust-analyzer (18) |
| `vitest-run-summary` | 18 | github.com/tailwindlabs/tailwindcss (8), github.com/vitejs/vite (8), github.com/sveltejs/svelte (2) |
| `nix-cannot-build-drv` | 17 | github.com/jgm/pandoc (8), github.com/LnL7/nix-darwin (4), github.com/grafana/loki (2), github.com/nix-community/nix-direnv (2), github.com/anomalyco/opencode (1) |
| `cocoon-wait-for-tests-failed` | 16 | github.com/flutter/flutter (16) |
| `eslint-ecosystem-plugin-failed` | 16 | github.com/eslint/eslint (14), github.com/dotnet/aspnetcore (1), github.com/dotnet/roslyn (1) |
| `maven-surefire-test-failed` | 16 | github.com/google/error-prone (10), github.com/google/guava (5), github.com/google/auto (1) |
| `msvc-compiler-error` | 16 | github.com/catchorg/Catch2 (6), github.com/google/googletest (6), github.com/curl/curl (4) |
| `rust-io-no-such-file` | 16 | github.com/ClickHouse/ClickHouse (9), github.com/anomalyco/opencode (4), github.com/dandavison/delta (3) |
| `xctest-assert-failed` | 16 | github.com/swiftlang/swift-syntax (16) |
| `bun-script-exit-fail` | 14 | github.com/anomalyco/opencode (14) |
| `bun-test-fail` | 14 | github.com/anomalyco/opencode (10), github.com/honojs/hono (2), github.com/oven-sh/bun (2) |
| `gcc-clang-diagnostic-error-winpath` | 14 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (6) |
| `msbuild-build-failed` | 14 | github.com/AvaloniaUI/Avalonia (14) |
| `mypy-type-error` | 14 | github.com/pandas-dev/pandas (8), github.com/psf/black (4), github.com/pallets/flask (1), github.com/python-poetry/poetry (1) |
| `swiftc-compile-error` | 14 | github.com/swiftlang/swift-syntax (8), github.com/swiftlang/swift-format (6) |
| `tap-test-failed` | 14 | github.com/libuv/libuv (12), github.com/openssl/openssl (2) |
| `tox-env-fail` | 14 | github.com/pytest-dev/pytest (6), github.com/pallets/flask (4), github.com/mitmproxy/mitmproxy (3), github.com/psf/black (1) |
| `forgejo-actions-job-failed` | 13 | github.com/grafana/loki (8), github.com/moby/moby (4), github.com/haskell/cabal (1) |
| `go-http-request-failed` | 13 | github.com/etcd-io/etcd (8), github.com/caddyserver/caddy (4), github.com/Homebrew/brew (1) |
| `nix-deprecation-warning` | 13 | github.com/DeterminateSystems/nix-installer (13) |
| `redis-test-err` | 13 | github.com/redis/redis (13) |
| `rustc-nested-error-tree` | 13 | github.com/pydantic/pydantic (13) |
| `cabal-structured-error` | 12 | github.com/koalaman/shellcheck (5), github.com/haskell/haskell-language-server (3), github.com/hadolint/hadolint (2), github.com/jgm/pandoc (2) |
| `duel-regression` | 11 | github.com/puma/puma (11) |
| `golangci-lint-issues-summary` | 11 | github.com/gin-gonic/gin (7), github.com/helm/helm (2), github.com/aquasecurity/trivy (1), github.com/caddyserver/caddy (1) |
| `gradle-test-summary-failed` | 10 | github.com/square/okhttp (6), github.com/detekt/detekt (3), github.com/mockito/mockito (1) |
| `maven-surefire-failures-summary` | 10 | github.com/google/error-prone (5), github.com/google/guava (4), github.com/google/auto (1) |
| `phing-build-failed` | 10 | github.com/meta/buck2 (7), github.com/dtolnay/cxx (2), github.com/sebastianbergmann/phpunit (1) |
| `bazel-error` | 9 | github.com/chipsalliance/verible (7), github.com/catchorg/Catch2 (2) |
| `cargo-nextest-run-failed` | 9 | github.com/pnpm/pnpm (4), github.com/qdrant/qdrant (2), github.com/astral-sh/ruff (1), github.com/rust-analyzer/rust-analyzer (1), github.com/tokio-rs/tokio (1) |
| `ld-so-shared-object-load-error` | 9 | github.com/composer/composer (9) |
| `msvc-linker-error` | 9 | github.com/openssl/openssl (9) |
| `nvim-test-assertion-detail` | 9 | github.com/neovim/neovim (9) |
| `ruff-found-errors` | 9 | github.com/withastro/astro (8), github.com/honojs/hono (1) |
| `xctest-test-case-failed` | 9 | github.com/swiftlang/swift-syntax (9) |
| `zig-build-summary-failed` | 9 | github.com/zigtools/zls (6), github.com/neovim/neovim (3) |
| `deno-test-failed` | 8 | github.com/denoland/deno (8) |
| `gotestsum-run-summary` | 8 | github.com/moby/moby (5), github.com/microsoft/TypeScript (2), github.com/trufflesecurity/trufflehog (1) |
| `tar-unrecoverable-error` | 8 | github.com/koalaman/shellcheck (5), github.com/BurntSushi/ripgrep (2), github.com/anomalyco/opencode (1) |
| `zizmor-gate-severity-fail` | 8 | github.com/protocolbuffers/protobuf (4), github.com/google/re2 (3), github.com/google/xls (1) |
| `actionlint-generate-drift` | 7 | github.com/rhysd/actionlint (7) |
| `codeql-action-job-status-failure` | 7 | github.com/opencv/opencv (3), github.com/diffplug/spotless (2), github.com/elixir-lang/elixir (2) |
| `make-jom-target-error` | 7 | github.com/openssl/openssl (7) |
| `node-test-fail-plain` | 7 | github.com/DavidAnson/markdownlint (6), github.com/stylelint/stylelint (1) |
| `openssl-test-assertion-failed` | 7 | github.com/openssl/openssl (7) |
| `playwright-no-report-files` | 7 | github.com/microsoft/playwright (7) |
| `praktika-job-fail` | 7 | github.com/ClickHouse/ClickHouse (7) |
| `praktika-run-failed` | 7 | github.com/ClickHouse/ClickHouse (7) |
| `bundler-incompatible-ruby-version` | 6 | github.com/rails/rails (6) |
| `check-spelling-unrecognized-words` | 6 | github.com/jekyll/jekyll (6) |
| `curl-cli-error` | 6 | github.com/haskell/haskell-language-server (2), github.com/luarocks/luarocks (2), github.com/BurntSushi/ripgrep (1), github.com/sharkdp/bat (1) |
| `git-fetch-ref-not-found` | 6 | github.com/bbernhard/signal-cli-rest-api (3), github.com/gin-gonic/gin (3) |
| `git-push-rejected` | 6 | github.com/dotnet/aspnetcore (3), github.com/laravel/framework (1), github.com/nix-community/home-manager (1), github.com/pandas-dev/pandas (1) |
| `hawk-finding-error` | 6 | github.com/astral-sh/ruff (6) |
| `html-proofer-found-failures` | 6 | github.com/Homebrew/brew (6) |
| `kotlinc-compile-error` | 6 | github.com/detekt/detekt (6) |
| `mypy-found-errors` | 6 | github.com/pandas-dev/pandas (2), github.com/psf/black (2), github.com/pallets/flask (1), github.com/python-poetry/poetry (1) |
| `npm-audit-unresolved` | 6 | github.com/rollup/rollup (6) |
| `npm-run-all-task-exit-error` | 6 | github.com/DavidAnson/markdownlint (5), github.com/rollup/rollup (1) |
| `phpstan-error-table` | 6 | github.com/composer/composer (3), github.com/phpstan/phpstan (2), github.com/laravel/framework (1) |
| `phpunit-failed-asserting` | 6 | github.com/laravel/framework (4), github.com/symfony/symfony (2) |
| `phpunit-failure-list-header` | 6 | github.com/laravel/framework (4), github.com/symfony/symfony (2) |
| `pnpm-error-tree` | 6 | github.com/vuejs/core (4), github.com/pnpm/pnpm (2) |
| `stack-structured-error` | 6 | github.com/commercialhaskell/stack (4), github.com/jgm/pandoc (2) |
| `treefmt-fail-on-change` | 6 | github.com/nix-community/home-manager (4), github.com/LnL7/nix-darwin (2) |
| `commit-lint-violation` | 5 | github.com/JetBrains/Exposed (5) |
| `exunit-failure-entry` | 5 | github.com/phoenixframework/phoenix (3), github.com/elixir-lang/elixir (2) |
| `fastlane-finished-with-errors` | 5 | github.com/fastlane/fastlane (5) |
| `go-compile-error` | 5 | github.com/grafana/loki (3), github.com/aquasecurity/trivy (1), github.com/helm/helm (1) |
| `python-unittest-fail` | 5 | github.com/duckdb/duckdb (3), github.com/doccano/doccano (2) |
| `antora-fatal` | 4 | github.com/spring-projects/spring-boot (4) |
| `bazel-test-target-failed` | 4 | github.com/google/xls (4) |
| `cmake-configure-error` | 4 | github.com/swiftlang/swift-format (2), github.com/google/re2 (1), github.com/neovim/neovim (1) |
| `cmd-path-not-found` | 4 | github.com/tailwindlabs/tailwindcss (3), github.com/openssl/openssl (1) |
| `composer-script-returned-error` | 4 | github.com/composer/composer (4) |
| `ctest-test-failed` | 4 | github.com/libuv/libuv (3), github.com/nlohmann/json (1) |
| `ctest-tests-failed-list` | 4 | github.com/libuv/libuv (2), github.com/nlohmann/json (2) |
| `curl-runtests-testfail` | 4 | github.com/curl/curl (4) |
| `deno-ts-diagnostic` | 4 | github.com/honojs/hono (4) |
| `eslint-stylish-summary` | 4 | github.com/DavidAnson/markdownlint (4) |
| `exunit-failed-summary` | 4 | github.com/elixir-lang/elixir (2), github.com/phoenixframework/phoenix (2) |
| `ghc-source-error` | 4 | github.com/koalaman/shellcheck (4) |
| `go-toolchain-mismatch` | 4 | github.com/grafana/loki (4) |
| `nix-eval-error-tree` | 4 | github.com/nix-community/home-manager (3), github.com/jgm/pandoc (1) |
| `nixfmt-fail-on-change` | 4 | github.com/nix-community/home-manager (4) |
| `node-module-not-found` | 4 | github.com/tailwindlabs/tailwindcss (4) |
| `phpstan-found-errors` | 4 | github.com/composer/composer (3), github.com/phpstan/phpstan (1) |
| `phpunit-failures-banner` | 4 | github.com/laravel/framework (4) |
| `podman-build-step-failed` | 4 | github.com/coreos/rpm-ostree (4) |
| `size-limit-exceeded` | 4 | github.com/ant-design/ant-design (4) |
| `stack-subprocess-exit-failure` | 4 | github.com/commercialhaskell/stack (4) |
| `cabal-changelog-yaml-parse-exception` | 3 | github.com/haskell/cabal (3) |
| `fastlane-exit-status` | 3 | github.com/fastlane/fastlane (3) |
| `gh-api-http-reason-error` | 3 | github.com/elixir-lang/elixir (3) |
| `gh-graphql-error` | 3 | github.com/prometheus-community/helm-charts (3) |
| `git-http-connect-failed` | 3 | github.com/curl/curl (3) |
| `gofmt-diff-wrapped` | 3 | github.com/mvdan/sh (3) |
| `mix-error` | 3 | github.com/rrrene/credo (3) |
| `node-command-failed-exit` | 3 | github.com/swiftlang/swift-syntax (3) |
| `pip-build-metadata-error` | 3 | github.com/psf/black (2), github.com/google/re2 (1) |
| `pytest-conftest-import-error` | 3 | github.com/pallets/flask (3) |
| `rubocop-self-lint-failed` | 3 | github.com/rubocop/rubocop (2), github.com/Homebrew/brew (1) |
| `rust-error-timestamped` | 3 | github.com/uutils/coreutils (3) |
| `symfony-console-exception` | 3 | github.com/sebastianbergmann/phpunit (3) |
| `tap-harness-summary-fail` | 3 | github.com/openssl/openssl (3) |
| `typos-correction-error` | 3 | github.com/haskell/cabal (2), github.com/phpstan/phpstan (1) |
| `apt-error-package-not-found` | 2 | github.com/google/re2 (2) |
| `apt-unable-to-locate-package` | 2 | github.com/erlang/otp (1), github.com/koalaman/shellcheck (1) |
| `bazel-bazelisk-download-failed` | 2 | github.com/dtolnay/cxx (1), github.com/google/googletest (1) |
| `black-would-reformat` | 2 | github.com/django/django (2) |
| `cargo-build-script-failed` | 2 | github.com/dandavison/delta (1), github.com/dtolnay/cxx (1) |
| `coverage-fail-under` | 2 | github.com/fastapi/fastapi (2) |
| `docker-failed-to-copy` | 2 | github.com/BurntSushi/ripgrep (1), github.com/sharkdp/bat (1) |
| `dotnet-unhandled-exception` | 2 | github.com/dotnet/roslyn (2) |
| `duckdb-test-failed` | 2 | github.com/duckdb/duckdb (2) |
| `fileutils-bsd-illegal-option` | 2 | github.com/commercialhaskell/stack (2) |
| `fileutils-cannot-access` | 2 | github.com/haskell/haskell-language-server (2) |
| `gh-api-validation-failed` | 2 | github.com/elixir-lang/elixir (2) |
| `gh-cli-error` | 2 | github.com/ClickHouse/ClickHouse (1), github.com/dotnet/aspnetcore (1) |
| `gitleaks-leaks-found` | 2 | github.com/prometheus-community/helm-charts (2) |
| `just-recipe-fail` | 2 | github.com/pnpm/pnpm (2) |
| `make-no-rule-target` | 2 | github.com/haskell/cabal (2) |
| `nix-undefined-variable-inline` | 2 | github.com/nix-community/home-manager (2) |
| `node-exec-command-failed` | 2 | github.com/vercel/next.js (2) |
| `node-test-snapshot-assert-fail` | 2 | github.com/DavidAnson/markdownlint (2) |
| `node-uncaught-source-excerpt` | 2 | github.com/openai/openai-python (1), github.com/yarnpkg/berry (1) |
| `npm-run-all-failed-tasks` | 2 | github.com/microsoft/TypeScript (2) |
| `php-cs-fixer-dry-run-fixable-files` | 2 | github.com/sebastianbergmann/phpunit (2) |
| `phpunit-compact-failure-entry` | 2 | github.com/sebastianbergmann/phpunit (2) |
| `redis-cli-cluster-node-error` | 2 | github.com/laravel/framework (2) |
| `redis-server-bugreport` | 2 | github.com/redis/redis (2) |
| `redis-test-exception` | 2 | github.com/redis/redis (2) |
| `sphinx-build-problems` | 2 | github.com/pandas-dev/pandas (2) |
| `swift-build-error` | 2 | github.com/swiftlang/swift-syntax (2) |
| `swift-docc-compile-failed` | 2 | github.com/swiftlang/swift-syntax (2) |
| `aws-s3-transfer-failed` | 1 | github.com/denoland/deno (1) |
| `bitcoin-lint-check-failure` | 1 | github.com/bitcoin/bitcoin (1) |
| `bun-uncaught-error-footer` | 1 | github.com/anomalyco/opencode (1) |
| `cabal-testsuite-unexpected-fail` | 1 | github.com/haskell/cabal (1) |
| `cargo-version-conflict` | 1 | github.com/dandavison/delta (1) |
| `commit-lint-msg-overlong-line` | 1 | github.com/jgm/pandoc (1) |
| `copilot-harness-attempt-failed` | 1 | github.com/dotnet/roslyn (1) |
| `docker-build-failed` | 1 | github.com/erlang/otp (1) |
| `dpkg-error-processing` | 1 | github.com/caddyserver/caddy (1) |
| `flake8-violation` | 1 | github.com/doccano/doccano (1) |
| `gh-api-http-error` | 1 | github.com/elixir-lang/elixir (1) |
| `git-am-apply-failed` | 1 | github.com/pandas-dev/pandas (1) |
| `git-checkout-start-point-not-commit` | 1 | github.com/mvdan/sh (1) |
| `git-http-access-denied` | 1 | github.com/cachix/devenv (1) |
| `git-pkgs-lookup-error` | 1 | github.com/Homebrew/brew (1) |
| `github-actions-checkout-ref-mismatch` | 1 | github.com/haskell/haskell-language-server (1) |
| `go-runtime-panic` | 1 | github.com/google/googletest (1) |
| `gradle-wrapper-download-failed` | 1 | github.com/gradle/gradle (1) |
| `linkinator-broken-links` | 1 | github.com/DavidAnson/markdownlint (1) |
| `logrus-fatal` | 1 | github.com/mvdan/sh (1) |
| `maven-wrapper-main-missing` | 1 | github.com/google/guava (1) |
| `mdl-finding` | 1 | github.com/Homebrew/brew (1) |
| `nix-activation-conflict` | 1 | github.com/LnL7/nix-darwin (1) |
| `nix-download-failed` | 1 | github.com/nix-community/home-manager (1) |
| `npm-invalid-dist-tag` | 1 | github.com/honojs/hono (1) |
| `npm-not-found` | 1 | github.com/microsoft/TypeScript (1) |
| `oxlint-found-errors` | 1 | github.com/vitejs/vite (1) |
| `playwright-failed-test-header` | 1 | github.com/microsoft/playwright (1) |
| `playwright-progress-noise` | 1 | github.com/microsoft/playwright (1) |
| `prettier-check-drift` | 1 | github.com/eslint/eslint (1) |
| `rustc-doc-failed` | 1 | github.com/serde-rs/serde (1) |
| `sccache-server-startup-timeout` | 1 | github.com/google/googletest (1) |
| `scorecard-action-error` | 1 | github.com/google/guava (1) |
| `sphinx-build-traceback` | 1 | github.com/pandas-dev/pandas (1) |
| `swift-fatal-error` | 1 | github.com/vapor/vapor (1) |
| `swift-testing-runner-crash` | 1 | github.com/vapor/vapor (1) |
| `unzip-cannot-find-zipfile-directory` | 1 | github.com/oven-sh/bun (1) |
| `verify-pr-title-invalid` | 1 | github.com/denoland/deno (1) |
| `wait-on-check-conclusion-not-allowed` | 1 | github.com/flutter/packages (1) |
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
| `cabal-update-unexpected-response` | 0 |  |
| `cargo-build-warnings-denied` | 0 |  |
| `cargo-cooldowns-violation` | 0 |  |
| `cargo-deny-cargo-invocation-failed` | 0 |  |
| `cargo-deny-check-summary` | 0 |  |
| `cargo-deny-lint-error` | 0 |  |
| `cargo-dep-source-load-failed` | 0 |  |
| `cargo-dist-missing-requirement` | 0 |  |
| `cargo-git-checkout-failed` | 0 |  |
| `cargo-llvm-cov-error` | 0 |  |
| `cargo-llvm-cov-merge-failed` | 0 |  |
| `cargo-locked-lockfile-drift` | 0 |  |
| `cargo-machete-unused-deps` | 0 |  |
| `cargo-manifest-load-failed` | 0 |  |
| `cargo-msrv-unsupported` | 0 |  |
| `cargo-no-matching-package` | 0 |  |
| `cargo-publish-failed` | 0 |  |
| `cargo-publish-prepare-failed` | 0 |  |
| `cargo-verify-manifest-failed` | 0 |  |
| `cargo-workspace-lints-errors` | 0 |  |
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
| `codecov-upload-failed` | 0 |  |
| `codeowners-validator-checks-failed` | 0 |  |
| `codespell-typo-found` | 0 |  |
| `composer-missing-composer-json` | 0 |  |
| `composer-repo-download-fail` | 0 |  |
| `copilot-cca-job-fetch-failed` | 0 |  |
| `copilot-cli-error` | 0 |  |
| `copilot-cli-no-platform-package` | 0 |  |
| `copilot-harness-model-alias-failed` | 0 |  |
| `copilot-quota-exhausted` | 0 |  |
| `copilot-review-worker-verification-failed` | 0 |  |
| `copilot-session-model-rate-limit` | 0 |  |
| `copilot-session-transcript-missing` | 0 |  |
| `corepack-fetch-http-error` | 0 |  |
| `credo-result-diff-issue` | 0 |  |
| `credo-strict-suggestions` | 0 |  |
| `cspell-issues-found` | 0 |  |
| `curl-linkcheck-missing-url` | 0 |  |
| `deno-fmt-not-formatted` | 0 |  |
| `docker-daemon-connect-failed` | 0 |  |
| `docker-failed-request` | 0 |  |
| `docker-push-unknown-blob` | 0 |  |
| `docker-registry-pull-failed` | 0 |  |
| `docusaurus-bundle-error` | 0 |  |
| `dotnet-internal-clr-error` | 0 |  |
| `dotnet-nuget-push-timeout` | 0 |  |
| `dotnet-nuget-restore-error` | 0 |  |
| `dpkg-unrecoverable-fatal-error` | 0 |  |
| `duckdb-batch-retries-exhausted` | 0 |  |
| `duckdb-binary-size-regression` | 0 |  |
| `duckdb-plan-cost-regression` | 0 |  |
| `duckdb-ran-tests-incomplete` | 0 |  |
| `duel-regressed-summary` | 0 |  |
| `ecosystem-analyzer-clone-failed` | 0 |  |
| `ecosystem-analyzer-new-project-failures` | 0 |  |
| `ecosystem-analyzer-pull-failed` | 0 |  |
| `eleventy-fatal-error` | 0 |  |
| `emmylua-diagnostic` | 0 |  |
| `erlang-signal-stack-failed` | 0 |  |
| `esbuild-build-failed` | 0 |  |
| `esbuild-js-api-tests-failed` | 0 |  |
| `escript-exception` | 0 |  |
| `eslint-cli-fatal-error` | 0 |  |
| `eslint-offense-line` | 0 |  |
| `fastlane-itms-probe-failed` | 0 |  |
| `fileutils-checksum-no-such-file` | 0 |  |
| `fileutils-cp-usage-error` | 0 |  |
| `fileutils-find-no-such-file` | 0 |  |
| `flutter-bots-command-failed` | 0 |  |
| `flutter-bots-error-box` | 0 |  |
| `fnm-download-failed` | 0 |  |
| `forgejo-actions-poll-noise` | 0 |  |
| `forgejo-actions-runner-version-info` | 0 |  |
| `freebsd-rtld-shared-object-missing` | 0 |  |
| `gh-actions-lock-token-not-found` | 0 |  |
| `gh-actions-lock-verify-drift` | 0 |  |
| `gh-api-empty-json-response` | 0 |  |
| `gh-api-http-server-error` | 0 |  |
| `gh-api-integration-error` | 0 |  |
| `gh-api-json-decode-invalid-char` | 0 |  |
| `gh-api-non-200-status` | 0 |  |
| `gh-api-non-json-response` | 0 |  |
| `gh-attestation-remote-image-fetch-failed` | 0 |  |
| `gh-pr-create-already-exists` | 0 |  |
| `gh-release-verify-tag-missing` | 0 |  |
| `gha-mjolnir-issue-close-failed` | 0 |  |
| `ghc-commit-buffer-encoding-error` | 0 |  |
| `ghc-gcc-phase-failure` | 0 |  |
| `ghcup-install-and-set-failed` | 0 |  |
| `git-checkout-local-changes` | 0 |  |
| `git-fatal-invalid-commit-name` | 0 |  |
| `git-http-transport-failed` | 0 |  |
| `git-push-auth-failed` | 0 |  |
| `git-remote-hung-up` | 0 |  |
| `git-ssh-remote-read-failed` | 0 |  |
| `github-actions-cache-not-found` | 0 |  |
| `github-actions-raw-error-command` | 0 |  |
| `go-fix-diff` | 0 |  |
| `go-inconsistent-vendoring` | 0 |  |
| `go-install-toolchain-mismatch` | 0 |  |
| `go-mod-fetch-error` | 0 |  |
| `go-mod-gosum-missing` | 0 |  |
| `go-mod-parse-error` | 0 |  |
| `go-mod-tidy-diff` | 0 |  |
| `go-mod-updates-needed` | 0 |  |
| `go-mod-verify-failed` | 0 |  |
| `go-test-compile-error` | 0 |  |
| `gofmt-diff` | 0 |  |
| `golangci-lint-config-invalid` | 0 |  |
| `goreleaser-build-failed` | 0 |  |
| `goreleaser-pipe-timeout` | 0 |  |
| `goreleaser-release-failed` | 0 |  |
| `gotestfmt-test-fail` | 0 |  |
| `gotmplfmt-diff` | 0 |  |
| `govulncheck-loading-packages-err` | 0 |  |
| `grafana-backport-failed` | 0 |  |
| `hdiutil-cmd-failed` | 0 |  |
| `homebrew-master-branch-unsupported` | 0 |  |
| `homebrew-portable-ruby-failed` | 0 |  |
| `homebrew-update-locked` | 0 |  |
| `html-proofer-external-link-failed` | 0 |  |
| `html-proofer-found-one-failure` | 0 |  |
| `infra-disk-quota-exceeded` | 0 |  |
| `infra-fallocate-enospc` | 0 |  |
| `infra-runner-file-command-eacces` | 0 |  |
| `insta-unreferenced-snapshots` | 0 |  |
| `jq-error` | 0 |  |
| `knip-unused-section` | 0 |  |
| `ld-so-glibc-version-not-found` | 0 |  |
| `lintcommit-invalid-message` | 0 |  |
| `mage-drift-gate-echo` | 0 |  |
| `mastodon-github-action-post-error` | 0 |  |
| `meson-subproject-not-buildable` | 0 |  |
| `minitest-failure-report` | 0 |  |
| `minitest-run-summary` | 0 |  |
| `mkdocs-strict-mode-abort` | 0 |  |
| `mocha-test-fail` | 0 |  |
| `mordant-findings-over-baseline` | 0 |  |
| `mport-fetch-error` | 0 |  |
| `muffet-link-error` | 0 |  |
| `nim-segv` | 0 |  |
| `nix-build-failed` | 0 |  |
| `nix-buildenv-collision` | 0 |  |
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
| `node-network-error` | 0 |  |
| `node-test-fail` | 0 |  |
| `node-uncaught-assertion-error` | 0 |  |
| `node-uncaught-exception` | 0 |  |
| `node-unhandled-error-event` | 0 |  |
| `notarytool-agreement-expired` | 0 |  |
| `npm-auth-error` | 0 |  |
| `npm-config-error` | 0 |  |
| `npm-git-reference-not-found` | 0 |  |
| `npm-missing-script` | 0 |  |
| `npm-network-error` | 0 |  |
| `npm-notarget` | 0 |  |
| `npm-tlog-entry-error` | 0 |  |
| `nvim-test-run-fail` | 0 |  |
| `octokit-request-error` | 0 |  |
| `opencv-build-warnings-counted` | 0 |  |
| `openssl-configure-failed` | 0 |  |
| `pacman-retrieve-failed` | 0 |  |
| `php-fatal-error` | 0 |  |
| `php-fatal-error-prefixed` | 0 |  |
| `php-fatal-out-of-memory` | 0 |  |
| `php-heap-init-failed` | 0 |  |
| `phpstan-invalid-configuration` | 0 |  |
| `phpunit-compact-error-entry` | 0 |  |
| `phpunit-fatal-error-during-test` | 0 |  |
| `phpunit-php-version-mismatch` | 0 |  |
| `pip-install-error` | 0 |  |
| `pkgin-could-not-fetch` | 0 |  |
| `pkgin-download-error` | 0 |  |
| `playwright-assert-failed` | 0 |  |
| `playwright-missing-browser-deps` | 0 |  |
| `plenary-test-fail` | 0 |  |
| `plenary-tests-failed` | 0 |  |
| `pnpm-audit-vulnerability` | 0 |  |
| `pnpm-error-code-bracketed` | 0 |  |
| `pnpm-install-error-box` | 0 |  |
| `podman-image-copy-failed` | 0 |  |
| `powershell-cim-object-not-found` | 0 |  |
| `powershell-concise-view-error` | 0 |  |
| `powershell-concise-view-exception-head` | 0 |  |
| `powershell-error-record` | 0 |  |
| `powershell-fully-qualified-error-id` | 0 |  |
| `powershell-method-invocation-exception` | 0 |  |
| `proselint-finding` | 0 |  |
| `puppeteer-browser-download-failed` | 0 |  |
| `pyanalyze-error-findings` | 0 |  |
| `pyright-error-summary` | 0 |  |
| `pyright-type-error` | 0 |  |
| `pyspelling-check-failed` | 0 |  |
| `pytest-timeout-dump` | 0 |  |
| `python-argparse-expected-argument` | 0 |  |
| `python-argparse-missing-required-args` | 0 |  |
| `python-fatal-error` | 0 |  |
| `python-logging-critical-message` | 0 |  |
| `python-traceback-warning-as-error` | 0 |  |
| `qunit-failed-summary` | 0 |  |
| `qunit-headless-chrome-failed` | 0 |  |
| `qunit-test-error` | 0 |  |
| `redis-cli-could-not-connect` | 0 |  |
| `rsync-error` | 0 |  |
| `ruby-errno-exception` | 0 |  |
| `ruby-name-error` | 0 |  |
| `ruby-uncaught-exception` | 0 |  |
| `rubygems-ext-build-exit-code` | 0 |  |
| `rubygems-extconf-failed` | 0 |  |
| `rubygems-native-ext-build-error` | 0 |  |
| `rubygems-repush-not-allowed` | 0 |  |
| `rust-panic-abort-nonunwinding` | 0 |  |
| `rustup-download-failed` | 0 |  |
| `scorecard-action-signing-error` | 0 |  |
| `sde-execve-failed` | 0 |  |
| `sdkmanager-package-prepare-failed` | 0 |  |
| `semgrep-findings` | 0 |  |
| `semgrep-invalid-api-key` | 0 |  |
| `semgrep-scan-start-failed` | 0 |  |
| `shell-argument-list-too-long` | 0 |  |
| `shell-bash-unbound-variable` | 0 |  |
| `shell-bus-error` | 0 |  |
| `shell-cp-usage-error` | 0 |  |
| `shell-segmentation-fault` | 0 |  |
| `shell-syntax-error` | 0 |  |
| `shellcheck-finding` | 0 |  |
| `signtool-error` | 0 |  |
| `simple-token-service-request-failed` | 0 |  |
| `sorbet-error` | 0 |  |
| `sphinx-linkcheck-broken-link` | 0 |  |
| `sphinx-lint-finding` | 0 |  |
| `sst-concurrent-lock` | 0 |  |
| `sst-unexpected-error` | 0 |  |
| `stack-http-exception-request` | 0 |  |
| `swift-api-digester-breaking-change` | 0 |  |
| `swift-benchmark-regression` | 0 |  |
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
| `utoo-dependency-resolution-failed` | 0 |  |
| `utoo-install-download-failed` | 0 |  |
| `uv-require-hashes-unpinned` | 0 |  |
| `vale-alert-line` | 0 |  |
| `valgrind-suppression-template` | 0 |  |
| `vite-plus-runtime-download-failed` | 0 |  |
| `wait-on-check-never-run` | 0 |  |
| `warp-out-of-credits` | 0 |  |
| `webpack-hook-error` | 0 |  |
| `winget-releaser-token-invalid` | 0 |  |
| `xcodebuild-build-failed` | 0 |  |
| `xcodebuild-command-failed` | 0 |  |
| `xmllint-parser-error` | 0 |  |
| `xunit-assert-failure` | 0 |  |
| `yarn-berry-error` | 0 |  |
| `yum-repo-unavailable` | 0 |  |
| `zig-build-command-failed` | 0 |  |
| `zizmor-audit-error` | 0 |  |
| `zizmor-fatal-no-audit` | 0 |  |
| `zizmor-findings-summary` | 0 |  |

零命中规则 (317 条, dead_rules 候选 — 语料未覆盖的工具或正则失效):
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
- `cabal-update-unexpected-response`
- `cargo-build-warnings-denied`
- `cargo-cooldowns-violation`
- `cargo-deny-cargo-invocation-failed`
- `cargo-deny-check-summary`
- `cargo-deny-lint-error`
- `cargo-dep-source-load-failed`
- `cargo-dist-missing-requirement`
- `cargo-git-checkout-failed`
- `cargo-llvm-cov-error`
- `cargo-llvm-cov-merge-failed`
- `cargo-locked-lockfile-drift`
- `cargo-machete-unused-deps`
- `cargo-manifest-load-failed`
- `cargo-msrv-unsupported`
- `cargo-no-matching-package`
- `cargo-publish-failed`
- `cargo-publish-prepare-failed`
- `cargo-verify-manifest-failed`
- `cargo-workspace-lints-errors`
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
- `codecov-upload-failed`
- `codeowners-validator-checks-failed`
- `codespell-typo-found`
- `composer-missing-composer-json`
- `composer-repo-download-fail`
- `copilot-cca-job-fetch-failed`
- `copilot-cli-error`
- `copilot-cli-no-platform-package`
- `copilot-harness-model-alias-failed`
- `copilot-quota-exhausted`
- `copilot-review-worker-verification-failed`
- `copilot-session-model-rate-limit`
- `copilot-session-transcript-missing`
- `corepack-fetch-http-error`
- `credo-result-diff-issue`
- `credo-strict-suggestions`
- `cspell-issues-found`
- `curl-linkcheck-missing-url`
- `deno-fmt-not-formatted`
- `docker-daemon-connect-failed`
- `docker-failed-request`
- `docker-push-unknown-blob`
- `docker-registry-pull-failed`
- `docusaurus-bundle-error`
- `dotnet-internal-clr-error`
- `dotnet-nuget-push-timeout`
- `dotnet-nuget-restore-error`
- `dpkg-unrecoverable-fatal-error`
- `duckdb-batch-retries-exhausted`
- `duckdb-binary-size-regression`
- `duckdb-plan-cost-regression`
- `duckdb-ran-tests-incomplete`
- `duel-regressed-summary`
- `ecosystem-analyzer-clone-failed`
- `ecosystem-analyzer-new-project-failures`
- `ecosystem-analyzer-pull-failed`
- `eleventy-fatal-error`
- `emmylua-diagnostic`
- `erlang-signal-stack-failed`
- `esbuild-build-failed`
- `esbuild-js-api-tests-failed`
- `escript-exception`
- `eslint-cli-fatal-error`
- `eslint-offense-line`
- `fastlane-itms-probe-failed`
- `fileutils-checksum-no-such-file`
- `fileutils-cp-usage-error`
- `fileutils-find-no-such-file`
- `flutter-bots-command-failed`
- `flutter-bots-error-box`
- `fnm-download-failed`
- `forgejo-actions-poll-noise`
- `forgejo-actions-runner-version-info`
- `freebsd-rtld-shared-object-missing`
- `gh-actions-lock-token-not-found`
- `gh-actions-lock-verify-drift`
- `gh-api-empty-json-response`
- `gh-api-http-server-error`
- `gh-api-integration-error`
- `gh-api-json-decode-invalid-char`
- `gh-api-non-200-status`
- `gh-api-non-json-response`
- `gh-attestation-remote-image-fetch-failed`
- `gh-pr-create-already-exists`
- `gh-release-verify-tag-missing`
- `gha-mjolnir-issue-close-failed`
- `ghc-commit-buffer-encoding-error`
- `ghc-gcc-phase-failure`
- `ghcup-install-and-set-failed`
- `git-checkout-local-changes`
- `git-fatal-invalid-commit-name`
- `git-http-transport-failed`
- `git-push-auth-failed`
- `git-remote-hung-up`
- `git-ssh-remote-read-failed`
- `github-actions-cache-not-found`
- `github-actions-raw-error-command`
- `go-fix-diff`
- `go-inconsistent-vendoring`
- `go-install-toolchain-mismatch`
- `go-mod-fetch-error`
- `go-mod-gosum-missing`
- `go-mod-parse-error`
- `go-mod-tidy-diff`
- `go-mod-updates-needed`
- `go-mod-verify-failed`
- `go-test-compile-error`
- `gofmt-diff`
- `golangci-lint-config-invalid`
- `goreleaser-build-failed`
- `goreleaser-pipe-timeout`
- `goreleaser-release-failed`
- `gotestfmt-test-fail`
- `gotmplfmt-diff`
- `govulncheck-loading-packages-err`
- `grafana-backport-failed`
- `hdiutil-cmd-failed`
- `homebrew-master-branch-unsupported`
- `homebrew-portable-ruby-failed`
- `homebrew-update-locked`
- `html-proofer-external-link-failed`
- `html-proofer-found-one-failure`
- `infra-disk-quota-exceeded`
- `infra-fallocate-enospc`
- `infra-runner-file-command-eacces`
- `insta-unreferenced-snapshots`
- `jq-error`
- `knip-unused-section`
- `ld-so-glibc-version-not-found`
- `lintcommit-invalid-message`
- `mage-drift-gate-echo`
- `mastodon-github-action-post-error`
- `meson-subproject-not-buildable`
- `minitest-failure-report`
- `minitest-run-summary`
- `mkdocs-strict-mode-abort`
- `mocha-test-fail`
- `mordant-findings-over-baseline`
- `mport-fetch-error`
- `muffet-link-error`
- `nim-segv`
- `nix-build-failed`
- `nix-buildenv-collision`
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
- `node-network-error`
- `node-test-fail`
- `node-uncaught-assertion-error`
- `node-uncaught-exception`
- `node-unhandled-error-event`
- `notarytool-agreement-expired`
- `npm-auth-error`
- `npm-config-error`
- `npm-git-reference-not-found`
- `npm-missing-script`
- `npm-network-error`
- `npm-notarget`
- `npm-tlog-entry-error`
- `nvim-test-run-fail`
- `octokit-request-error`
- `opencv-build-warnings-counted`
- `openssl-configure-failed`
- `pacman-retrieve-failed`
- `php-fatal-error`
- `php-fatal-error-prefixed`
- `php-fatal-out-of-memory`
- `php-heap-init-failed`
- `phpstan-invalid-configuration`
- `phpunit-compact-error-entry`
- `phpunit-fatal-error-during-test`
- `phpunit-php-version-mismatch`
- `pip-install-error`
- `pkgin-could-not-fetch`
- `pkgin-download-error`
- `playwright-assert-failed`
- `playwright-missing-browser-deps`
- `plenary-test-fail`
- `plenary-tests-failed`
- `pnpm-audit-vulnerability`
- `pnpm-error-code-bracketed`
- `pnpm-install-error-box`
- `podman-image-copy-failed`
- `powershell-cim-object-not-found`
- `powershell-concise-view-error`
- `powershell-concise-view-exception-head`
- `powershell-error-record`
- `powershell-fully-qualified-error-id`
- `powershell-method-invocation-exception`
- `proselint-finding`
- `puppeteer-browser-download-failed`
- `pyanalyze-error-findings`
- `pyright-error-summary`
- `pyright-type-error`
- `pyspelling-check-failed`
- `pytest-timeout-dump`
- `python-argparse-expected-argument`
- `python-argparse-missing-required-args`
- `python-fatal-error`
- `python-logging-critical-message`
- `python-traceback-warning-as-error`
- `qunit-failed-summary`
- `qunit-headless-chrome-failed`
- `qunit-test-error`
- `redis-cli-could-not-connect`
- `rsync-error`
- `ruby-errno-exception`
- `ruby-name-error`
- `ruby-uncaught-exception`
- `rubygems-ext-build-exit-code`
- `rubygems-extconf-failed`
- `rubygems-native-ext-build-error`
- `rubygems-repush-not-allowed`
- `rust-panic-abort-nonunwinding`
- `rustup-download-failed`
- `scorecard-action-signing-error`
- `sde-execve-failed`
- `sdkmanager-package-prepare-failed`
- `semgrep-findings`
- `semgrep-invalid-api-key`
- `semgrep-scan-start-failed`
- `shell-argument-list-too-long`
- `shell-bash-unbound-variable`
- `shell-bus-error`
- `shell-cp-usage-error`
- `shell-segmentation-fault`
- `shell-syntax-error`
- `shellcheck-finding`
- `signtool-error`
- `simple-token-service-request-failed`
- `sorbet-error`
- `sphinx-linkcheck-broken-link`
- `sphinx-lint-finding`
- `sst-concurrent-lock`
- `sst-unexpected-error`
- `stack-http-exception-request`
- `swift-api-digester-breaking-change`
- `swift-benchmark-regression`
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
- `utoo-dependency-resolution-failed`
- `utoo-install-download-failed`
- `uv-require-hashes-unpinned`
- `vale-alert-line`
- `valgrind-suppression-template`
- `vite-plus-runtime-download-failed`
- `wait-on-check-never-run`
- `warp-out-of-credits`
- `webpack-hook-error`
- `winget-releaser-token-invalid`
- `xcodebuild-build-failed`
- `xcodebuild-command-failed`
- `xmllint-parser-error`
- `xunit-assert-failure`
- `yarn-berry-error`
- `yum-repo-unavailable`
- `zig-build-command-failed`
- `zizmor-audit-error`
- `zizmor-fatal-no-audit`
- `zizmor-findings-summary`

总命中口径 = signal fragment ∪ noise 剔除区块, 全样本域 (liveness)。
</details>
