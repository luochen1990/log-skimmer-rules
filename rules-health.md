# 规则健康档案 (每轮 sweep 自动刷新)

- 诊断覆盖率: **1037/1138 = 91.12%** — 含 ≥1 诊断规则失败块的失败族样本占比
- 分级: trivial (原 restating) 1 / diagnostic 221 / boundary 5 (共 227 条触发规则; 死规则见 job summary)

## 怎么读

- **a / b**: 失败族 / 成功样本命中数 (样本级)
- **PPV (lo95)**: P(失败|触发) 及 Wilson 95% 下界 — 触发推出失败的可靠度; b=0 时 PPV=1.0, 下界随样本量增长
- **lift**: PPV / 失败基率 — 与结论的相关性 (1.0 = 独立; info 常数规则应 ≈1.0)
- **spec**: -log2(a/N_f) 比特 — 触发携带的样本信息量 (选择性; 0 = 处处触发零信息)
- **分级**: trivial (原 restating) = 触发由结论决定 (安全网, 不计覆盖); diagnostic = 内容决定 (计覆盖); boundary = 断裂带/异常 (人工审, 暂计覆盖)

## 全规则健康表 (spec 降序)

| 规则 | intent | a | b | PPV (lo95) | lift | spec | 分级 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [`apt-unable-to-locate-package`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-unable-to-locate-package.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`cabal-update-unexpected-response`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-update-unexpected-response.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`cargo-build-script-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-build-script-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`cargo-workspace-lints-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-workspace-lints-errors.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`chocolatey-install-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/chocolatey/chocolatey-install-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`commit-lint-msg-overlong-line`](https://github.com/luochen1990/log-skimmer-rules/blob/master/commit-lint/commit-lint-msg-overlong-line.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`credo-strict-suggestions`](https://github.com/luochen1990/log-skimmer-rules/blob/master/credo/credo-strict-suggestions.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`csc-diagnostic-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/csc/csc-diagnostic-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`docker-failed-to-copy`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-failed-to-copy.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`docker-push-unknown-blob`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-push-unknown-blob.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`docker-registry-pull-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-registry-pull-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`dotnet-nuget-push-timeout`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dotnet/dotnet-nuget-push-timeout.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`duckdb-binary-size-regression`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duckdb/duckdb-binary-size-regression.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`fileutils-checksum-no-such-file`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-checksum-no-such-file.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`ghcup-install-and-set-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ghcup/ghcup-install-and-set-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`git-checkout-start-point-not-commit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-checkout-start-point-not-commit.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`git-fetch-ref-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-fetch-ref-not-found.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`git-http-connect-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-http-connect-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`github-actions-checkout-ref-mismatch`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-checkout-ref-mismatch.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`goreleaser-release-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/goreleaser/goreleaser-release-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`govulncheck-loading-packages-err`](https://github.com/luochen1990/log-skimmer-rules/blob/master/govulncheck/govulncheck-loading-packages-err.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`homebrew-master-branch-unsupported`](https://github.com/luochen1990/log-skimmer-rules/blob/master/homebrew/homebrew-master-branch-unsupported.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`kotlinc-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/kotlinc/kotlinc-compile-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`linkinator-broken-links`](https://github.com/luochen1990/log-skimmer-rules/blob/master/linkinator/linkinator-broken-links.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`minitest-failure-report`](https://github.com/luochen1990/log-skimmer-rules/blob/master/minitest/minitest-failure-report.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`minitest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/minitest/minitest-run-summary.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`msvc-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msvc/msvc-linker-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`nix-hash-mismatch-fod`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-hash-mismatch-fod.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`node-exec-command-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-exec-command-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`npm-invalid-dist-tag`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm/npm-invalid-dist-tag.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`pip-build-metadata-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pip/pip-build-metadata-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`pnpm-install-error-box`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-install-error-box.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`redis-server-bugreport`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-server/redis-server-bugreport.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`rust-error-timestamped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-error-timestamped.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`rustc-doc-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-doc-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`scorecard-action-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/scorecard-action/scorecard-action-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`shellcheck-finding`](https://github.com/luochen1990/log-skimmer-rules/blob/master/shellcheck/shellcheck-finding.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`size-limit-exceeded`](https://github.com/luochen1990/log-skimmer-rules/blob/master/size-limit/size-limit-exceeded.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`stack-http-exception-request`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-http-exception-request.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`swift-benchmark-regression`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-benchmark-regression.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`swift-docc-compile-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-docc-compile-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`swift-fatal-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-fatal-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`swift-testing-runner-crash`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-testing-runner-crash.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`winget-releaser-token-invalid`](https://github.com/luochen1990/log-skimmer-rules/blob/master/winget/winget-releaser-token-invalid.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`xcodebuild-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xcodebuild/xcodebuild-build-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.15b | diagnostic |
| [`apt-error-package-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-error-package-not-found.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`bazel-bazelisk-download-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-bazelisk-download-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`bitcoin-lint-check-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bitcoin/bitcoin-lint-check-failure.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`cabal-testsuite-unexpected-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-testsuite-unexpected-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`cargo-msrv-unsupported`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-msrv-unsupported.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`coverage-fail-under`](https://github.com/luochen1990/log-skimmer-rules/blob/master/coverage/coverage-fail-under.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`deno-fmt-not-formatted`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-fmt-not-formatted.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`deno-ts-diagnostic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-ts-diagnostic.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`docker-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-build-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`duel-regression`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duel/duel-regression.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`esbuild-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/esbuild/esbuild-build-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`eslint-ecosystem-plugin-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-ecosystem-plugin-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`fastlane-exit-status`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fastlane/fastlane-exit-status.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`fileutils-bsd-illegal-option`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-bsd-illegal-option.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`fileutils-find-no-such-file`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-find-no-such-file.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`gh-api-validation-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-validation-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`gh-graphql-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-graphql-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`git-am-apply-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-am-apply-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`git-merge-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-merge-conflict.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`go-runtime-panic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-runtime-panic.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`goreleaser-pipe-timeout`](https://github.com/luochen1990/log-skimmer-rules/blob/master/goreleaser/goreleaser-pipe-timeout.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`hawk-finding-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/hawk/hawk-finding-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`just-recipe-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/just/just-recipe-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`ld-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld/ld-linker-error.yaml) | failure | 2 | 2 | 0.5 (0.15) | 0.696 | 9.15b | diagnostic |
| [`maven-wrapper-main-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-wrapper-main-missing.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`mix-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mix/mix-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`msvc-compiler-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msvc/msvc-compiler-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`mypy-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mypy/mypy-found-errors.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`mypy-type-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mypy/mypy-type-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`node-test-fail-plain`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-fail-plain.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`node-test-snapshot-assert-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-snapshot-assert-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`phing-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phing/phing-build-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`php-fatal-error-prefixed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/php/php-fatal-error-prefixed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`playwright-no-report-files`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-no-report-files.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`pnpm-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-error-tree.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`powershell-error-record`](https://github.com/luochen1990/log-skimmer-rules/blob/master/powershell/powershell-error-record.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`powershell-fully-qualified-error-id`](https://github.com/luochen1990/log-skimmer-rules/blob/master/powershell/powershell-fully-qualified-error-id.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`powershell-method-invocation-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/powershell/powershell-method-invocation-exception.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`pyright-error-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pyright/pyright-error-summary.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`pyright-type-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pyright/pyright-type-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`pytest-timeout-dump`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest-timeout/pytest-timeout-dump.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`python-unittest-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-unittest/python-unittest-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`redis-test-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-test/redis-test-exception.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`ruby-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ruby/ruby-uncaught-exception.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`sccache-server-startup-timeout`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sccache/sccache-server-startup-timeout.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`stack-hackage-verification-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-hackage-verification-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`stack-subprocess-exit-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-subprocess-exit-failure.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`verify-pr-title-invalid`](https://github.com/luochen1990/log-skimmer-rules/blob/master/verify-pr-title/verify-pr-title-invalid.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`xctest-assert-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xctest/xctest-assert-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`xctest-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xctest/xctest-test-case-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.15b | diagnostic |
| [`antora-fatal`](https://github.com/luochen1990/log-skimmer-rules/blob/master/antora/antora-fatal.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`bazel-test-target-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-test-target-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`deno-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-test-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`duckdb-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duckdb/duckdb-test-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`flake8-violation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/flake8/flake8-violation.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`forgejo-actions-job-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/forgejo-actions/forgejo-actions-job-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`gh-api-http-reason-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-http-reason-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`go-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-compile-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`go-inconsistent-vendoring`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-inconsistent-vendoring.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`gofmt-diff-wrapped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gofmt/gofmt-diff-wrapped.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`nix-eval-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-eval-error-tree.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`node-command-failed-exit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-command-failed-exit.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`npm-run-all-failed-tasks`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm-run-all/npm-run-all-failed-tasks.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`nvim-test-assertion-detail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-assertion-detail.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`phpunit-compact-failure-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-compact-failure-entry.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`pnpm-error-code-bracketed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-error-code-bracketed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`rust-io-no-such-file`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-io-no-such-file.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`sphinx-build-problems`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sphinx/sphinx-build-problems.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`wait-on-check-conclusion-not-allowed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/wait-on-check/wait-on-check-conclusion-not-allowed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.57b | diagnostic |
| [`cmd-path-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cmd/cmd-path-not-found.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`composer-script-returned-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/composer/composer-script-returned-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`copilot-harness-attempt-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/copilot/copilot-harness-attempt-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`eslint-stylish-offense`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-stylish-offense.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`exunit-failed-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/exunit/exunit-failed-summary.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`exunit-failure-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/exunit/exunit-failure-entry.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`fastlane-finished-with-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fastlane/fastlane-finished-with-errors.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`ghc-source-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ghc/ghc-source-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`javac-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/javac/javac-compile-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`nix-activation-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-activation-conflict.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`phpstan-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpstan/phpstan-found-errors.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`podman-build-step-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/podman/podman-build-step-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`rspec-rerun-command`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-rerun-command.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`rubocop-self-lint-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rubocop/rubocop-self-lint-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`ruff-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ruff/ruff-found-errors.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`swift-build-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift-build/swift-build-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`zig-build-command-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-build-command-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`zig-build-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-build-summary-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.15b | diagnostic |
| [`apt-fetch-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-fetch-failed.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`commit-lint-violation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/commit-lint/commit-lint-violation.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`gotestsum-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gotestsum/gotestsum-run-summary.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`gradle-test-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-summary-failed.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`mocha-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mocha/mocha-test-fail.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`playwright-failed-test-header`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-failed-test-header.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`pytest-conftest-import-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-conftest-import-error.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`rustfmt-diff-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustfmt/rustfmt-diff-drift.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`stack-structured-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-structured-error.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`zizmor-gate-severity-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zizmor/zizmor-gate-severity-fail.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.83b | diagnostic |
| [`bazel-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`check-spelling-unrecognized-words`](https://github.com/luochen1990/log-skimmer-rules/blob/master/check-spelling/check-spelling-unrecognized-words.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`ctest-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ctest/ctest-test-failed.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`gradle-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-case-failed.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`msbuild-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msbuild/msbuild-build-failed.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`node-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-fail.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`phpstan-error-table`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpstan/phpstan-error-table.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`prettier-check-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/prettier/prettier-check-drift.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`shell-command-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/shell/shell-command-not-found.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`zig-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-compile-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.57b | diagnostic |
| [`actionlint-generate-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/actionlint/actionlint-generate-drift.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`codeql-action-job-status-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/codeql-action/codeql-action-job-status-failure.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`eslint-stylish-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-stylish-summary.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`fileutils-cannot-access`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-cannot-access.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`gcc-clang-diagnostic-error-winpath`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-diagnostic-error-winpath.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`nix-cannot-build-drv`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-cannot-build-drv.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`phpunit-failed-asserting`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failed-asserting.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`phpunit-failures-banner`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failures-banner.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`podman-image-copy-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/podman/podman-image-copy-failed.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`redis-test-err`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-test/redis-test-err.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`rspec-failure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-failure-error.yaml) | failure | 7 | 1 | 0.875 (0.529) | 1.218 | 7.34b | diagnostic |
| [`swiftc-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swiftc/swiftc-compile-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.34b | diagnostic |
| [`cocoon-wait-for-tests-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cocoon/cocoon-wait-for-tests-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`go-http-request-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-http-request-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`make-prefixed-target-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-prefixed-target-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`playwright-assert-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-assert-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`praktika-job-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/praktika/praktika-job-fail.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`praktika-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/praktika/praktika-run-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`tap-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tap/tap-test-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.15b | diagnostic |
| [`cargo-nextest-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-nextest-run-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 6.98b | diagnostic |
| [`ctest-tests-failed-list`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ctest/ctest-tests-failed-list.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 6.98b | diagnostic |
| [`gcc-clang-driver-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-driver-error.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 6.98b | diagnostic |
| [`jest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/jest/jest-run-summary.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 6.98b | diagnostic |
| [`jest-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/jest/jest-test-fail.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 6.98b | diagnostic |
| [`curl-cli-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/curl/curl-cli-error.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.83b | diagnostic |
| [`maven-surefire-failures-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-surefire-failures-summary.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.83b | diagnostic |
| [`maven-surefire-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-surefire-test-failed.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.83b | diagnostic |
| [`tsc-diagnostic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tsc/tsc-diagnostic.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.83b | diagnostic |
| [`golangci-lint-issues-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/golangci-lint/golangci-lint-issues-summary.yaml) | failure | 11 | 0 | 1 (0.741) | 1.392 | 6.69b | diagnostic |
| [`npm-run-all-task-exit-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm-run-all/npm-run-all-task-exit-error.yaml) | failure | 11 | 0 | 1 (0.741) | 1.392 | 6.69b | diagnostic |
| [`bun-script-exit-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-script-exit-fail.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.57b | diagnostic |
| [`cabal-structured-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-structured-error.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.57b | diagnostic |
| [`node-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-uncaught-exception.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.57b | diagnostic |
| [`tox-env-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tox/tox-env-fail.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.57b | diagnostic |
| [`cmake-configure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cmake/cmake-configure-error.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.45b | diagnostic |
| [`nixfmt-fail-on-change`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nixfmt/nixfmt-fail-on-change.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.45b | diagnostic |
| [`node-uncaught-source-excerpt`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-uncaught-source-excerpt.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.45b | diagnostic |
| [`nvim-test-failure-list-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-failure-list-entry.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.45b | diagnostic |
| [`tar-unrecoverable-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tar/tar-unrecoverable-error.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.45b | diagnostic |
| [`bun-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-test-fail.yaml) | failure | 14 | 0 | 1 (0.785) | 1.392 | 6.34b | diagnostic |
| [`pre-commit-hook-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pre-commit/pre-commit-hook-failed.yaml) | failure | 14 | 0 | 1 (0.785) | 1.392 | 6.34b | diagnostic |
| [`vitest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/vitest/vitest-run-summary.yaml) | failure | 14 | 0 | 1 (0.785) | 1.392 | 6.34b | diagnostic |
| [`treefmt-fail-on-change`](https://github.com/luochen1990/log-skimmer-rules/blob/master/treefmt/treefmt-fail-on-change.yaml) | failure | 15 | 0 | 1 (0.796) | 1.392 | 6.25b | diagnostic |
| [`vitest-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/vitest/vitest-test-fail.yaml) | failure | 15 | 0 | 1 (0.796) | 1.392 | 6.25b | diagnostic |
| [`phpunit-failure-list-header`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failure-list-header.yaml) | failure | 16 | 0 | 1 (0.806) | 1.392 | 6.15b | diagnostic |
| [`maven-goal-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-goal-failed.yaml) | failure | 18 | 0 | 1 (0.824) | 1.392 | 5.98b | diagnostic |
| [`turbo-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/turbo/turbo-run-failed.yaml) | failure | 19 | 0 | 1 (0.832) | 1.392 | 5.9b | diagnostic |
| [`cargo-test-failed-rerun`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-test-failed-rerun.yaml) | failure | 24 | 0 | 1 (0.862) | 1.392 | 5.57b | diagnostic |
| [`pytest-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-test-failed.yaml) | failure | 26 | 0 | 1 (0.871) | 1.392 | 5.45b | diagnostic |
| [`rust-test-panic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-test-panic.yaml) | warning | 26 | 0 | 1 (0.871) | 1.392 | 5.45b | diagnostic |
| [`gradle-task-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-task-failed.yaml) | failure | 27 | 0 | 1 (0.875) | 1.392 | 5.4b | diagnostic |
| [`go-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-test-fail.yaml) | failure | 28 | 0 | 1 (0.879) | 1.392 | 5.34b | diagnostic |
| [`gradle-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-build-failed.yaml) | failure | 28 | 0 | 1 (0.879) | 1.392 | 5.34b | diagnostic |
| [`git-unified-diff-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-unified-diff-drift.yaml) | failure | 29 | 0 | 1 (0.883) | 1.392 | 5.29b | diagnostic |
| [`ninja-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-failed.yaml) | failure | 30 | 0 | 1 (0.886) | 1.392 | 5.25b | diagnostic |
| [`rustc-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-error-tree.yaml) | failure | 30 | 0 | 1 (0.886) | 1.392 | 5.25b | diagnostic |
| [`github-actions-workflow-gate-echo`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-workflow-gate-echo.yaml) | failure | 32 | 0 | 1 (0.893) | 1.392 | 5.15b | diagnostic |
| [`go-test-pkg-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-test-pkg-fail.yaml) | failure | 32 | 0 | 1 (0.893) | 1.392 | 5.15b | diagnostic |
| [`rust-libtest-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-libtest-failed.yaml) | failure | 32 | 0 | 1 (0.893) | 1.392 | 5.15b | diagnostic |
| [`rust-libtest-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-libtest-summary-failed.yaml) | failure | 32 | 0 | 1 (0.893) | 1.392 | 5.15b | diagnostic |
| [`ninja-build-stopped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-build-stopped.yaml) | failure | 33 | 0 | 1 (0.896) | 1.392 | 5.11b | diagnostic |
| [`pnpm-elifecycle-exit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-elifecycle-exit.yaml) | failure | 34 | 0 | 1 (0.898) | 1.392 | 5.06b | diagnostic |
| [`gcc-clang-diagnostic-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-diagnostic-error.yaml) | failure | 38 | 0 | 1 (0.908) | 1.392 | 4.9b | diagnostic |
| [`pytest-failures-section`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-failures-section.yaml) | failure | 38 | 0 | 1 (0.908) | 1.392 | 4.9b | diagnostic |
| [`cargo-could-not-compile`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-could-not-compile.yaml) | failure | 41 | 0 | 1 (0.914) | 1.392 | 4.79b | diagnostic |
| [`dependabot-update-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dependabot/dependabot-update-errors.yaml) | failure | 47 | 0 | 1 (0.924) | 1.392 | 4.6b | diagnostic |
| [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml) | failure | 53 | 2 | 0.964 (0.877) | 1.341 | 4.42b | diagnostic |
| [`make-target-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-target-error.yaml) | failure | 74 | 0 | 1 (0.951) | 1.392 | 3.94b | diagnostic |
| [`github-actions-end-action-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-end-action-failure.yaml) | failure | 77 | 0 | 1 (0.952) | 1.392 | 3.89b | diagnostic |
| [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml) | failure | 347 | 14 | 0.961 (0.936) | 1.338 | 1.71b | boundary |
| [`github-actions-cache-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-cache-not-found.yaml) | failure | 0 | 1 | 0 (0) | 0 | 0.0b | boundary |
| [`github-actions-error-annotation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-error-annotation.yaml) | failure | 1135 | 14 | 0.988 (0.98) | 1.375 | 0.0b | trivial |
| [`github-actions-runner-version-info`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-runner-version-info.yaml) | info | 1136 | 446 | 0.718 (0.695) | 1 | 0.0b | boundary |
| [`nix-deprecation-warning`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-deprecation-warning.yaml) | warning | 0 | 4 | 0 (0) | 0 | 0.0b | boundary |
| [`semgrep-findings`](https://github.com/luochen1990/log-skimmer-rules/blob/master/semgrep/semgrep-findings.yaml) | failure | 0 | 1 | 0 (0) | 0 | 0.0b | boundary |

## boundary / 异常 (人工审)

断裂带规则 (P_f ∈ (0.2, 0.8)) 或纯成功触发 (FP 形态) — 分布中不应存在, 出现即审:
- [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml): a/b=347/14 ppv=0.961 lift=1.338 — intent=failure 声明
- [`github-actions-cache-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-cache-not-found.yaml): a/b=0/1 ppv=0 lift=0 — intent=failure 声明
- [`github-actions-runner-version-info`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-runner-version-info.yaml): a/b=1136/446 ppv=0.718 lift=1 — intent=info 声明
- [`nix-deprecation-warning`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-deprecation-warning.yaml): a/b=0/4 ppv=0 lift=0 — intent=warning 声明
- [`semgrep-findings`](https://github.com/luochen1990/log-skimmer-rules/blob/master/semgrep/semgrep-findings.yaml): a/b=0/1 ppv=0 lift=0 — intent=failure 声明

## 腐化预警

failure 规则的个体腐化快照 (连续性视角见下节):
无 — 个体健全。

## 死规则连续性

连续 ≥3 轮零命中 (per_rule_hits==0 连续在场; 锚随上游形态漂移失效, 候选重锚/退役):
- `forgejo-actions-poll-noise`: 连续 167 轮零命中
- `forgejo-actions-runner-version-info`: 连续 167 轮零命中
- `nim-segv`: 连续 167 轮零命中
- `nix-fetch-input-noise`: 连续 167 轮零命中
- `nix-option-conflict`: 连续 167 轮零命中
- `trufflehog-secret-found`: 连续 167 轮零命中
- `trufflehog-unverified-secret`: 连续 167 轮零命中
- `codeowners-validator-checks-failed`: 连续 158 轮零命中
- `bun-error-json`: 连续 151 轮零命中
- `escript-exception`: 连续 147 轮零命中
- `gotestfmt-test-fail`: 连续 145 轮零命中
- `homebrew-portable-ruby-failed`: 连续 138 轮零命中
- `pyanalyze-error-findings`: 连续 138 轮零命中
- `qunit-headless-chrome-failed`: 连续 138 轮零命中
- `signtool-error`: 连续 138 轮零命中
- `uv-require-hashes-unpinned`: 连续 138 轮零命中
- `nix-buildenv-collision`: 连续 135 轮零命中
- `nix-eval-missing-store-path`: 连续 135 轮零命中
- `nix-experimental-feature-disabled`: 连续 135 轮零命中
- `nix-flake-attr-not-derivation`: 连续 135 轮零命中
- `nix-getting-status-missing`: 连续 135 轮零命中
- `nix-lockfile-missing-node`: 连续 135 轮零命中
- `nix-path-not-exist`: 连续 135 轮零命中
- `nix-pure-eval-restriction`: 连续 135 轮零命中
- `nix-remote-store-connection-failed`: 连续 135 轮零命中
- `nix-stack-overflow-recursion`: 连续 135 轮零命中
- `nix-syntax-error`: 连续 135 轮零命中
- `golangci-lint-config-invalid`: 连续 134 轮零命中
- `vite-plus-runtime-download-failed`: 连续 133 轮零命中
- `docusaurus-bundle-error`: 连续 125 轮零命中
- `erlang-signal-stack-failed`: 连续 121 轮零命中
- `fastlane-itms-probe-failed`: 连续 121 轮零命中
- `webpack-hook-error`: 连续 120 轮零命中
- `semgrep-invalid-api-key`: 连续 118 轮零命中
- `cabal-build-failed`: 连续 117 轮零命中
- `npm-config-error`: 连续 113 轮零命中
- `infra-disk-quota-exceeded`: 连续 112 轮零命中
- `esbuild-js-api-tests-failed`: 连续 111 轮零命中
- `proselint-finding`: 连续 111 轮零命中
- `mastodon-github-action-post-error`: 连续 110 轮零命中
- `homebrew-update-locked`: 连续 106 轮零命中
- `bun-install-download-fail`: 连续 105 轮零命中
- `bundler-lockfile-missing-frozen`: 连续 105 轮零命中
- `cloudflare-wrangler-strict-abort`: 连续 105 轮零命中
- `fileutils-cp-usage-error`: 连续 105 轮零命中
- `python-argparse-missing-required-args`: 连续 105 轮零命中
- `shell-cp-usage-error`: 连续 105 轮零命中
- `sst-unexpected-error`: 连续 105 轮零命中
- `copilot-session-transcript-missing`: 连续 101 轮零命中
- `python-argparse-expected-argument`: 连续 101 轮零命中
- `plenary-test-fail`: 连续 100 轮零命中
- `plenary-tests-failed`: 连续 100 轮零命中
- `python-logging-critical-message`: 连续 100 轮零命中
- `swift-testing-test-failed`: 连续 99 轮零命中
- `apt-held-broken-packages`: 连续 97 轮零命中
- `phpunit-fatal-error-during-test`: 连续 97 轮零命中
- `composer-repo-download-fail`: 连续 95 轮零命中
- `gh-api-http-error`: 连续 95 轮零命中
- `nix-download-failed`: 连续 95 轮零命中
- `sst-concurrent-lock`: 连续 95 轮零命中
- `warp-out-of-credits`: 连续 95 轮零命中
- `freebsd-rtld-shared-object-missing`: 连续 94 轮零命中
- `bitcoin-qa-assets-download-failed`: 连续 93 轮零命中
- `git-fatal-invalid-commit-name`: 连续 92 轮零命中
- `cloudflare-api-error`: 连续 88 轮零命中
- `infra-runner-file-command-eacces`: 连续 88 轮零命中
- `emmylua-diagnostic`: 连续 82 轮零命中
- `ghc-commit-buffer-encoding-error`: 连续 82 轮零命中
- `go-mod-parse-error`: 连续 82 轮零命中
- `notarytool-agreement-expired`: 连续 82 轮零命中
- `ld-so-shared-object-load-error`: 连续 81 轮零命中
- `php-fatal-out-of-memory`: 连续 81 轮零命中
- `insta-unreferenced-snapshots`: 连续 79 轮零命中
- `dpkg-error-processing`: 连续 77 轮零命中
- `rubygems-repush-not-allowed`: 连续 76 轮零命中
- `playwright-missing-browser-deps`: 连续 75 轮零命中
- `bun-errno-fatal`: 连续 74 轮零命中
- `pkgin-could-not-fetch`: 连续 72 轮零命中
- `tar-exiting-failure-status`: 连续 68 轮零命中
- `zizmor-findings-summary`: 连续 67 轮零命中
- `bazel-undeclared-target-option`: 连续 66 轮零命中
- `cmake-dev-warning-error`: 连续 66 轮零命中
- `go-test-compile-error`: 连续 65 轮零命中
- `mkdocs-strict-mode-abort`: 连续 65 轮零命中
- `utoo-dependency-resolution-failed`: 连续 65 轮零命中
- `cmakelint-violation`: 连续 64 轮零命中
- `infra-fallocate-enospc`: 连续 64 轮零命中
- `powershell-cim-object-not-found`: 连续 64 轮零命中
- `go-mod-gosum-missing`: 连续 63 轮零命中
- `copilot-cli-no-platform-package`: 连续 62 轮零命中
- `gitleaks-leaks-found`: 连续 62 轮零命中
- `pkgin-download-error`: 连续 62 轮零命中
- `shell-bash-unbound-variable`: 连续 62 轮零命中
- `copilot-review-worker-verification-failed`: 连续 60 轮零命中
- `git-pkgs-lookup-error`: 连续 60 轮零命中
- `html-proofer-found-failures`: 连续 58 轮零命中
- `mage-drift-gate-echo`: 连续 58 轮零命中
- `octokit-request-error`: 连续 57 轮零命中
- `xunit-assert-failure`: 连续 56 轮零命中
- `copilot-quota-exhausted`: 连续 55 轮零命中
- `mport-fetch-error`: 连续 55 轮零命中
- `phpunit-compact-error-entry`: 连续 54 轮零命中
- `cargo-llvm-cov-error`: 连续 53 轮零命中
- `hdiutil-cmd-failed`: 连续 53 轮零命中
- `cargo-version-conflict`: 连续 52 轮零命中
- `ld-so-glibc-version-not-found`: 连续 52 轮零命中
- `go-mod-updates-needed`: 连续 51 轮零命中
- `yum-repo-unavailable`: 连续 51 轮零命中
- `semgrep-scan-start-failed`: 连续 50 轮零命中
- `swift-tools-version-mismatch`: 连续 50 轮零命中
- `clang-format-lint-diff`: 连续 49 轮零命中
- `actionlint-shellcheck-issue`: 连续 48 轮零命中
- `cargo-dist-missing-requirement`: 连续 48 轮零命中
- `eslint-cli-fatal-error`: 连续 48 轮零命中
- `copilot-session-model-rate-limit`: 连续 47 轮零命中
- `tap-render-fail`: 连续 47 轮零命中
- `npm-notarget`: 连续 45 轮零命中
- `sde-execve-failed`: 连续 45 轮零命中
- `cargo-publish-prepare-failed`: 连续 44 轮零命中
- `github-actions-raw-error-command`: 连续 44 轮零命中
- `box-requirements-not-ready`: 连续 42 轮零命中
- `checkstyle-error`: 连续 41 轮零命中
- `node-network-error`: 连续 41 轮零命中
- `rust-panic-abort-nonunwinding`: 连续 41 轮零命中
- `duel-regressed-summary`: 连续 40 轮零命中
- `busted-htest-error-entry`: 连续 37 轮零命中
- `busted-htest-failed-test-entry`: 连续 37 轮零命中
- `nix-undefined-variable-inline`: 连续 37 轮零命中
- `opencv-dnn-test-error`: 连续 37 轮零命中
- `changesets-exited-error`: 连续 36 轮零命中
- `copilot-harness-model-alias-failed`: 连续 35 轮零命中
- `html-proofer-external-link-failed`: 连续 35 轮零命中
- `codecov-upload-failed`: 连续 34 轮零命中
- `dotnet-unhandled-exception`: 连续 34 轮零命中
- `gh-api-non-200-status`: 连续 34 轮零命中
- `go-mod-verify-failed`: 连续 34 轮零命中
- `nix-flake-attr-missing`: 连续 34 轮零命中
- `npm-tlog-entry-error`: 连续 34 轮零命中
- `scorecard-action-signing-error`: 连续 34 轮零命中
- `wait-on-check-never-run`: 连续 34 轮零命中
- `cabal-changelog-yaml-parse-exception`: 连续 33 轮零命中
- `docker-failed-request`: 连续 33 轮零命中
- `dotnet-nuget-restore-error`: 连续 33 轮零命中
- `eslint-offense-line`: 连续 33 轮零命中
- `gha-mjolnir-issue-close-failed`: 连续 33 轮零命中
- `nix-build-failed`: 连续 33 轮零命中
- `pacman-retrieve-failed`: 连续 33 轮零命中
- `tombi-lint-failed`: 连续 33 轮零命中
- `apt-subprocess-error`: 连续 31 轮零命中
- `dpkg-unrecoverable-fatal-error`: 连续 31 轮零命中
- `python-traceback-warning-as-error`: 连续 31 轮零命中
- `apt-error-fetch-failed`: 连续 30 轮零命中
- `cargo-locked-lockfile-drift`: 连续 30 轮零命中
- `gh-release-verify-tag-missing`: 连续 30 轮零命中
- `go-fix-diff`: 连续 30 轮零命中
- `node-error-errno-bracket`: 连续 30 轮零命中
- `puppeteer-browser-download-failed`: 连续 30 轮零命中
- `vale-alert-line`: 连续 30 轮零命中
- `api-extractor-semantic-error`: 连续 29 轮零命中
- `bitcoin-fuzz-target-failure`: 连续 29 轮零命中
- `cargo-publish-failed`: 连续 29 轮零命中
- `cargo-verify-manifest-failed`: 连续 29 轮零命中
- `gh-api-http-server-error`: 连续 29 轮零命中
- `gotmplfmt-diff`: 连续 29 轮零命中
- `meson-subproject-not-buildable`: 连续 29 轮零命中
- `mordant-findings-over-baseline`: 连续 29 轮零命中
- `phpstan-invalid-configuration`: 连续 29 轮零命中
- `shell-bus-error`: 连续 29 轮零命中
- `composer-missing-composer-json`: 连续 28 轮零命中
- `gh-attestation-remote-image-fetch-failed`: 连续 28 轮零命中
- `git-checkout-local-changes`: 连续 28 轮零命中
- `openssl-configure-failed`: 连续 28 轮零命中
- `swift-api-digester-breaking-change`: 连续 28 轮零命中
- `busted-htest-failure-banner`: 连续 26 轮零命中
- `cloudflare-apierror-box`: 连续 26 轮零命中
- `npm-not-found`: 连续 26 轮零命中
- `nvim-test-run-fail`: 连续 26 轮零命中
- `rust-test-panic-timestamped`: 连续 26 轮零命中
- `cargo-machete-unused-deps`: 连续 25 轮零命中
- `cspell-issues-found`: 连续 24 轮零命中
- `go-mod-fetch-error`: 连续 24 轮零命中
- `knip-unused-section`: 连续 24 轮零命中
- `apt-package-unavailable`: 连续 23 轮零命中
- `checksrc-failed`: 连续 23 轮零命中
- `gh-pr-create-already-exists`: 连续 23 轮零命中
- `npm-auth-error`: 连续 23 轮零命中
- `phpunit-php-version-mismatch`: 连续 23 轮零命中
- `sorbet-error`: 连续 23 轮零命中
- `gh-api-empty-json-response`: 连续 22 轮零命中
- `redis-cli-cluster-node-error`: 连续 22 轮零命中
- `cabal-changelog-parse-failed`: 连续 21 轮零命中
- `cargo-deny-cargo-invocation-failed`: 连续 20 轮零命中
- `cargo-git-checkout-failed`: 连续 20 轮零命中
- `cargo-no-matching-package`: 连续 20 轮零命中
- `gh-api-non-json-response`: 连续 20 轮零命中
- `gofmt-diff`: 连续 20 轮零命中
- `pip-install-error`: 连续 20 轮零命中
- `powershell-concise-view-error`: 连续 20 轮零命中
- `sdkmanager-package-prepare-failed`: 连续 20 轮零命中
- `mdl-finding`: 连续 19 轮零命中
- `npm-missing-script`: 连续 19 轮零命中
- `ecosystem-analyzer-clone-failed`: 连续 18 轮零命中
- `taplo-fmt-check-not-formatted`: 连续 18 轮零命中
- `cargo-deny-check-summary`: 连续 17 轮零命中
- `credo-result-diff-issue`: 连续 17 轮零命中
- `flutter-bots-command-failed`: 连续 17 轮零命中
- `zizmor-fatal-no-audit`: 连续 17 轮零命中
- `cloudflare-wrangler-error-box`: 连续 16 轮零命中
- `systemd-ci-unit-fail`: 连续 16 轮零命中
- `pnpm-audit-vulnerability`: 连续 15 轮零命中
- `git-ssh-remote-read-failed`: 连续 14 轮零命中
- `node-unhandled-error-event`: 连续 14 轮零命中
- `npm-git-reference-not-found`: 连续 14 轮零命中
- `valgrind-suppression-template`: 连续 14 轮零命中
- `yarn-berry-error`: 连续 14 轮零命中
- `adb-device-not-found`: 连续 13 轮零命中
- `ghc-gcc-phase-failure`: 连续 13 轮零命中
- `go-mod-tidy-diff`: 连续 13 轮零命中
- `opencv-build-warnings-counted`: 连续 13 轮零命中
- `shell-segmentation-fault`: 连续 13 轮零命中
- `tmt-usage-error`: 连续 13 轮零命中
- `curl-linkcheck-missing-url`: 连续 12 轮零命中
- `simple-token-service-request-failed`: 连续 12 轮零命中
- `sphinx-build-traceback`: 连续 12 轮零命中
- `sphinx-linkcheck-broken-link`: 连续 12 轮零命中
- `trivy-misconf-failures`: 连续 12 轮零命中
- `docker-daemon-connect-failed`: 连续 10 轮零命中
- `duckdb-plan-cost-regression`: 连续 10 轮零命中
- `fnm-download-failed`: 连续 10 轮零命中
- `pyspelling-check-failed`: 连续 10 轮零命中
- `redis-cli-could-not-connect`: 连续 10 轮零命中
- `cargo-cooldowns-violation`: 连续 9 轮零命中
- `copilot-cli-error`: 连续 9 轮零命中
- `corepack-fetch-http-error`: 连续 9 轮零命中
- `bazel-loading-phase-error`: 连续 8 轮零命中
- `git-http-transport-failed`: 连续 8 轮零命中
- `git-push-auth-failed`: 连续 8 轮零命中
- `logrus-fatal`: 连续 8 轮零命中
- `muffet-link-error`: 连续 8 轮零命中
- `npm-network-error`: 连续 8 轮零命中
- `php-fatal-error`: 连续 8 轮零命中
- `php-heap-init-failed`: 连续 8 轮零命中
- `powershell-concise-view-exception-head`: 连续 8 轮零命中
- `rustup-download-failed`: 连续 8 轮零命中
- `cargo-dep-source-load-failed`: 连续 7 轮零命中
- `flutter-bots-error-box`: 连续 7 轮零命中
- `gh-actions-lock-verify-drift`: 连续 7 轮零命中
- `gh-api-integration-error`: 连续 7 轮零命中
- `gh-api-json-decode-invalid-char`: 连续 7 轮零命中
- `git-push-rejected`: 连续 7 轮零命中
- `unzip-cannot-find-zipfile-directory`: 连续 7 轮零命中
- `cargo-manifest-load-failed`: 连续 6 轮零命中
- `oxlint-found-errors`: 连续 6 轮零命中
- `sphinx-lint-finding`: 连续 6 轮零命中
- `utoo-install-download-failed`: 连续 6 轮零命中
- `autoconf-configure-error`: 连续 5 轮零命中
- `cargo-deny-lint-error`: 连续 5 轮零命中
- `gh-actions-lock-token-not-found`: 连续 5 轮零命中
- `git-http-access-denied`: 连续 5 轮零命中
- `go-toolchain-mismatch`: 连续 5 轮零命中
- `rsync-error`: 连续 5 轮零命中
- `ruby-errno-exception`: 连续 5 轮零命中
- `ruby-name-error`: 连续 5 轮零命中
- `trivy-vuln-found`: 连续 5 轮零命中
- `zizmor-audit-error`: 连续 5 轮零命中
- `cabal-changelog-validation-failed`: 连续 4 轮零命中
- `playwright-progress-noise`: 连续 4 轮零命中
- `cargo-build-warnings-denied`: 连续 3 轮零命中
- `ecosystem-analyzer-new-project-failures`: 连续 3 轮零命中
- `jq-error`: 连续 3 轮零命中
- `npm-audit-unresolved`: 连续 3 轮零命中
- `typos-correction-error`: 连续 3 轮零命中
- `xcodebuild-command-failed`: 连续 3 轮零命中

## intent 声明 vs 统计核对

- info 规则应 lift ≈ 1.0 (触发与结论独立); 偏离 >20% 列出:
- (全部 info 规则独立性与声明相符)
- failure 规则 b>0 (成功样本触发) = FP 形态/容忍子失败边界:
- [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml): b=14, ppv=0.961
- [`github-actions-cache-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-cache-not-found.yaml): b=1, ppv=0
- [`github-actions-error-annotation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-error-annotation.yaml): b=14, ppv=0.988
- [`ld-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld/ld-linker-error.yaml): b=2, ppv=0.5
- [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml): b=2, ppv=0.964
- [`rspec-failure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-failure-error.yaml): b=1, ppv=0.875
- [`semgrep-findings`](https://github.com/luochen1990/log-skimmer-rules/blob/master/semgrep/semgrep-findings.yaml): b=1, ppv=0
