# 规则健康档案 (每轮 sweep 自动刷新)

- 诊断覆盖率: **1019/1153 = 88.38%** — 含 ≥1 诊断规则失败块的失败族样本占比
- 分级: trivial (原 restating) 1 / diagnostic 214 / boundary 4 (共 219 条触发规则; 死规则见 job summary)

## 怎么读

- **a / b**: 失败族 / 成功样本命中数 (样本级)
- **PPV (lo95)**: P(失败|触发) 及 Wilson 95% 下界 — 触发推出失败的可靠度; b=0 时 PPV=1.0, 下界随样本量增长
- **lift**: PPV / 失败基率 — 与结论的相关性 (1.0 = 独立; info 常数规则应 ≈1.0)
- **spec**: -log2(a/N_f) 比特 — 触发携带的样本信息量 (选择性; 0 = 处处触发零信息)
- **分级**: trivial (原 restating) = 触发由结论决定 (安全网, 不计覆盖); diagnostic = 内容决定 (计覆盖); boundary = 断裂带/异常 (人工审, 暂计覆盖)

## 全规则健康表 (spec 降序)

| 规则 | intent | a | b | PPV (lo95) | lift | spec | 分级 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [`bitcoin-lint-check-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bitcoin/bitcoin-lint-check-failure.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`black-would-reformat`](https://github.com/luochen1990/log-skimmer-rules/blob/master/black/black-would-reformat.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`busted-htest-failure-banner`](https://github.com/luochen1990/log-skimmer-rules/blob/master/busted-htest/busted-htest-failure-banner.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`cabal-update-unexpected-response`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-update-unexpected-response.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`cloudflare-apierror-box`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cloudflare/cloudflare-apierror-box.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`codecov-upload-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/codecov/codecov-upload-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`composer-missing-composer-json`](https://github.com/luochen1990/log-skimmer-rules/blob/master/composer/composer-missing-composer-json.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`copilot-harness-attempt-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/copilot/copilot-harness-attempt-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`credo-strict-suggestions`](https://github.com/luochen1990/log-skimmer-rules/blob/master/credo/credo-strict-suggestions.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`ctest-tests-failed-list`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ctest/ctest-tests-failed-list.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`curl-runtests-test-part-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/curl-runtests/curl-runtests-test-part-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`deno-ts-diagnostic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-ts-diagnostic.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`docker-failed-request`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-failed-request.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`docker-failed-to-copy`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-failed-to-copy.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`docker-registry-pull-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-registry-pull-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`dotnet-unhandled-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dotnet/dotnet-unhandled-exception.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`duckdb-batch-retries-exhausted`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duckdb/duckdb-batch-retries-exhausted.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`gh-api-integration-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-integration-error.yaml) | failure | 1 | 1 | 0.5 (0.095) | 0.696 | 10.17b | diagnostic |
| [`gh-attestation-remote-image-fetch-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-attestation-remote-image-fetch-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`gh-graphql-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-graphql-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`gh-release-verify-tag-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-release-verify-tag-missing.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`gha-mjolnir-issue-close-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gha-mjolnir/gha-mjolnir-issue-close-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`git-http-access-denied`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-http-access-denied.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`go-fix-diff`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-fix-diff.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`go-inconsistent-vendoring`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-inconsistent-vendoring.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`go-toolchain-mismatch`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-toolchain-mismatch.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`gotmplfmt-diff`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gotmplfmt/gotmplfmt-diff.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`just-recipe-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/just/just-recipe-fail.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`linkinator-broken-links`](https://github.com/luochen1990/log-skimmer-rules/blob/master/linkinator/linkinator-broken-links.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`logrus-fatal`](https://github.com/luochen1990/log-skimmer-rules/blob/master/logrus/logrus-fatal.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`maven-wrapper-main-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-wrapper-main-missing.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`meson-subproject-not-buildable`](https://github.com/luochen1990/log-skimmer-rules/blob/master/meson/meson-subproject-not-buildable.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`mocha-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mocha/mocha-test-fail.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`muffet-link-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/muffet/muffet-link-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`nix-activation-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-activation-conflict.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`node-unhandled-error-event`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-unhandled-error-event.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`npm-tlog-entry-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm/npm-tlog-entry-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`oxlint-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/oxlint/oxlint-found-errors.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`php-fatal-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/php/php-fatal-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`python-traceback-warning-as-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-warning-as-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`python-unittest-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-unittest/python-unittest-fail.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`rsync-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rsync/rsync-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`rustup-download-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustup/rustup-download-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`scorecard-action-signing-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/scorecard-action/scorecard-action-signing-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`sphinx-linkcheck-broken-link`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sphinx/sphinx-linkcheck-broken-link.yaml) | warning | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`swift-docc-compile-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-docc-compile-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`swift-fatal-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-fatal-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`typos-correction-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/typos/typos-correction-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`wait-on-check-never-run`](https://github.com/luochen1990/log-skimmer-rules/blob/master/wait-on-check/wait-on-check-never-run.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`zig-build-command-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-build-command-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.392 | 10.17b | diagnostic |
| [`cabal-changelog-yaml-parse-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-changelog-yaml-parse-exception.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`cargo-build-script-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-build-script-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`cargo-manifest-load-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-manifest-load-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`coverage-fail-under`](https://github.com/luochen1990/log-skimmer-rules/blob/master/coverage/coverage-fail-under.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`credo-result-diff-issue`](https://github.com/luochen1990/log-skimmer-rules/blob/master/credo/credo-result-diff-issue.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`deno-fmt-not-formatted`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-fmt-not-formatted.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`deno-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-test-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`duel-regression`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duel/duel-regression.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`fastlane-exit-status`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fastlane/fastlane-exit-status.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`fastlane-finished-with-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fastlane/fastlane-finished-with-errors.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`gh-api-non-200-status`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-non-200-status.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`git-fetch-ref-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-fetch-ref-not-found.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`git-push-rejected`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-push-rejected.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`goreleaser-pipe-timeout`](https://github.com/luochen1990/log-skimmer-rules/blob/master/goreleaser/goreleaser-pipe-timeout.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`jest-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/jest/jest-test-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`kotlinc-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/kotlinc/kotlinc-compile-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`msvc-compiler-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msvc/msvc-compiler-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`nix-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-build-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`node-test-snapshot-assert-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-snapshot-assert-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`npm-network-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm/npm-network-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`pip-build-metadata-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pip/pip-build-metadata-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`pnpm-error-code-bracketed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-error-code-bracketed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`rustc-doc-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-doc-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`size-limit-exceeded`](https://github.com/luochen1990/log-skimmer-rules/blob/master/size-limit/size-limit-exceeded.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`sphinx-build-problems`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sphinx/sphinx-build-problems.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`swift-build-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift-build/swift-build-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`xctest-assert-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xctest/xctest-assert-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.392 | 9.17b | diagnostic |
| [`apt-error-package-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-error-package-not-found.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`bazel-bazelisk-download-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-bazelisk-download-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`bazel-loading-phase-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-loading-phase-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`copilot-cli-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/copilot/copilot-cli-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`dotnet-nuget-restore-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dotnet/dotnet-nuget-restore-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`duckdb-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duckdb/duckdb-test-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`eslint-stylish-offense`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-stylish-offense.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`eslint-stylish-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-stylish-summary.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`exunit-failed-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/exunit/exunit-failed-summary.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`exunit-failure-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/exunit/exunit-failure-entry.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`gh-api-non-json-response`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-non-json-response.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`node-command-failed-exit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-command-failed-exit.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`node-test-fail-plain`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-fail-plain.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`nvim-test-assertion-detail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-assertion-detail.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`playwright-no-report-files`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-no-report-files.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`prettier-check-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/prettier/prettier-check-drift.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`rspec-failure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-failure-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`ruby-errno-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ruby/ruby-errno-exception.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`ruby-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ruby/ruby-uncaught-exception.yaml) | failure | 3 | 1 | 0.75 (0.301) | 1.044 | 8.59b | diagnostic |
| [`rust-io-no-such-file`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-io-no-such-file.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`sccache-server-startup-timeout`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sccache/sccache-server-startup-timeout.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`shell-segmentation-fault`](https://github.com/luochen1990/log-skimmer-rules/blob/master/shell/shell-segmentation-fault.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`wait-on-check-conclusion-not-allowed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/wait-on-check/wait-on-check-conclusion-not-allowed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`xctest-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xctest/xctest-test-case-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`zig-build-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-build-summary-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.392 | 8.59b | diagnostic |
| [`apt-unable-to-locate-package`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-unable-to-locate-package.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`cargo-deny-check-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo-deny/cargo-deny-check-summary.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`fileutils-checksum-no-such-file`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-checksum-no-such-file.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`forgejo-actions-job-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/forgejo-actions/forgejo-actions-job-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`ghc-gcc-phase-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ghc/ghc-gcc-phase-failure.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`ghcup-install-and-set-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ghcup/ghcup-install-and-set-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`git-am-apply-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-am-apply-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`git-merge-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-merge-conflict.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`mix-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mix/mix-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`msbuild-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msbuild/msbuild-build-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`nix-eval-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-eval-error-tree.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`npm-run-all-failed-tasks`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm-run-all/npm-run-all-failed-tasks.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`phpunit-failures-banner`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failures-banner.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`powershell-error-record`](https://github.com/luochen1990/log-skimmer-rules/blob/master/powershell/powershell-error-record.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`pytest-conftest-import-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-conftest-import-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`stack-http-exception-request`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-http-exception-request.yaml) | failure | 4 | 0 | 1 (0.51) | 1.392 | 8.17b | diagnostic |
| [`codeql-action-job-status-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/codeql-action/codeql-action-job-status-failure.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`docker-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-build-failed.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`eslint-ecosystem-plugin-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-ecosystem-plugin-failed.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`flutter-bots-command-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/flutter-bots/flutter-bots-command-failed.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`flutter-bots-error-box`](https://github.com/luochen1990/log-skimmer-rules/blob/master/flutter-bots/flutter-bots-error-box.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`minitest-failure-report`](https://github.com/luochen1990/log-skimmer-rules/blob/master/minitest/minitest-failure-report.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`minitest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/minitest/minitest-run-summary.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`node-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-uncaught-exception.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`nvim-test-run-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-run-fail.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`phpstan-error-table`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpstan/phpstan-error-table.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`phpstan-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpstan/phpstan-found-errors.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`playwright-failed-test-header`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-failed-test-header.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`praktika-job-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/praktika/praktika-job-fail.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`praktika-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/praktika/praktika-run-failed.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`rspec-rerun-command`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-rerun-command.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`swift-benchmark-regression`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-benchmark-regression.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`trivy-vuln-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/trivy/trivy-vuln-found.yaml) | failure | 5 | 0 | 1 (0.566) | 1.392 | 7.85b | diagnostic |
| [`actionlint-generate-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/actionlint/actionlint-generate-drift.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`cargo-deny-lint-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo-deny/cargo-deny-lint-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`cargo-nextest-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-nextest-run-failed.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`check-spelling-unrecognized-words`](https://github.com/luochen1990/log-skimmer-rules/blob/master/check-spelling/check-spelling-unrecognized-words.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`jest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/jest/jest-run-summary.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`mypy-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mypy/mypy-found-errors.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`node-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-fail.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`node-uncaught-source-excerpt`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-uncaught-source-excerpt.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`playwright-assert-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-assert-failed.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`swiftc-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swiftc/swiftc-compile-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`tar-unrecoverable-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tar/tar-unrecoverable-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`zizmor-audit-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zizmor/zizmor-audit-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.392 | 7.59b | diagnostic |
| [`bazel-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.36b | diagnostic |
| [`cmake-configure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cmake/cmake-configure-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.36b | diagnostic |
| [`ghc-source-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ghc/ghc-source-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.36b | diagnostic |
| [`mypy-type-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mypy/mypy-type-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.36b | diagnostic |
| [`redis-test-err`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-test/redis-test-err.yaml) | failure | 7 | 0 | 1 (0.646) | 1.392 | 7.36b | diagnostic |
| [`apt-fetch-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-fetch-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`bun-script-exit-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-script-exit-fail.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`commit-lint-violation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/commit-lint/commit-lint-violation.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`go-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-compile-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`phpunit-failed-asserting`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failed-asserting.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`rubocop-self-lint-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rubocop/rubocop-self-lint-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`rustfmt-diff-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustfmt/rustfmt-diff-drift.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`stack-structured-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-structured-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`tsc-diagnostic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tsc/tsc-diagnostic.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`zig-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-compile-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.392 | 7.17b | diagnostic |
| [`cargo-msrv-unsupported`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-msrv-unsupported.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 7.0b | diagnostic |
| [`curl-cli-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/curl/curl-cli-error.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 7.0b | diagnostic |
| [`go-http-request-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-http-request-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 7.0b | diagnostic |
| [`maven-surefire-failures-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-surefire-failures-summary.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 7.0b | diagnostic |
| [`maven-surefire-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-surefire-test-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 7.0b | diagnostic |
| [`tap-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tap/tap-test-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.392 | 7.0b | diagnostic |
| [`gotestsum-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gotestsum/gotestsum-run-summary.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.85b | diagnostic |
| [`javac-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/javac/javac-compile-error.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.85b | diagnostic |
| [`npm-run-all-task-exit-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm-run-all/npm-run-all-task-exit-error.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.85b | diagnostic |
| [`pnpm-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-error-tree.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.85b | diagnostic |
| [`shell-command-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/shell/shell-command-not-found.yaml) | failure | 10 | 0 | 1 (0.722) | 1.392 | 6.85b | diagnostic |
| [`bun-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-test-fail.yaml) | failure | 11 | 0 | 1 (0.741) | 1.392 | 6.71b | diagnostic |
| [`cabal-structured-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-structured-error.yaml) | failure | 11 | 0 | 1 (0.741) | 1.392 | 6.71b | diagnostic |
| [`github-actions-workflow-gate-echo`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-workflow-gate-echo.yaml) | failure | 11 | 0 | 1 (0.741) | 1.392 | 6.71b | diagnostic |
| [`zizmor-gate-severity-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zizmor/zizmor-gate-severity-fail.yaml) | failure | 11 | 0 | 1 (0.741) | 1.392 | 6.71b | diagnostic |
| [`ld-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld/ld-linker-error.yaml) | failure | 12 | 2 | 0.857 (0.601) | 1.193 | 6.59b | diagnostic |
| [`nixfmt-fail-on-change`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nixfmt/nixfmt-fail-on-change.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.59b | diagnostic |
| [`nvim-test-failure-list-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-failure-list-entry.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.59b | diagnostic |
| [`treefmt-fail-on-change`](https://github.com/luochen1990/log-skimmer-rules/blob/master/treefmt/treefmt-fail-on-change.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.59b | diagnostic |
| [`turbo-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/turbo/turbo-run-failed.yaml) | failure | 12 | 0 | 1 (0.758) | 1.392 | 6.59b | diagnostic |
| [`phpunit-failure-list-header`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failure-list-header.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.47b | diagnostic |
| [`pytest-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-test-failed.yaml) | failure | 13 | 0 | 1 (0.772) | 1.392 | 6.47b | diagnostic |
| [`gcc-clang-driver-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-driver-error.yaml) | failure | 14 | 2 | 0.875 (0.64) | 1.218 | 6.36b | diagnostic |
| [`golangci-lint-issues-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/golangci-lint/golangci-lint-issues-summary.yaml) | failure | 14 | 0 | 1 (0.785) | 1.392 | 6.36b | diagnostic |
| [`pre-commit-hook-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pre-commit/pre-commit-hook-failed.yaml) | failure | 14 | 0 | 1 (0.785) | 1.392 | 6.36b | diagnostic |
| [`tox-env-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tox/tox-env-fail.yaml) | failure | 14 | 0 | 1 (0.785) | 1.392 | 6.36b | diagnostic |
| [`fileutils-cannot-access`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-cannot-access.yaml) | failure | 15 | 0 | 1 (0.796) | 1.392 | 6.26b | diagnostic |
| [`gradle-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-case-failed.yaml) | failure | 15 | 1 | 0.938 (0.717) | 1.305 | 6.26b | diagnostic |
| [`gradle-test-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-summary-failed.yaml) | failure | 15 | 1 | 0.938 (0.717) | 1.305 | 6.26b | diagnostic |
| [`vitest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/vitest/vitest-run-summary.yaml) | failure | 17 | 0 | 1 (0.816) | 1.392 | 6.08b | diagnostic |
| [`vitest-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/vitest/vitest-test-fail.yaml) | failure | 17 | 0 | 1 (0.816) | 1.392 | 6.08b | diagnostic |
| [`go-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-test-fail.yaml) | failure | 18 | 0 | 1 (0.824) | 1.392 | 6.0b | diagnostic |
| [`maven-goal-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-goal-failed.yaml) | failure | 21 | 0 | 1 (0.845) | 1.392 | 5.78b | diagnostic |
| [`ninja-build-stopped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-build-stopped.yaml) | failure | 22 | 1 | 0.957 (0.79) | 1.332 | 5.71b | diagnostic |
| [`go-test-pkg-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-test-pkg-fail.yaml) | failure | 23 | 0 | 1 (0.857) | 1.392 | 5.65b | diagnostic |
| [`ninja-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-failed.yaml) | failure | 23 | 1 | 0.958 (0.798) | 1.334 | 5.65b | diagnostic |
| [`git-unified-diff-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-unified-diff-drift.yaml) | failure | 26 | 0 | 1 (0.871) | 1.392 | 5.47b | diagnostic |
| [`rustc-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-error-tree.yaml) | failure | 26 | 0 | 1 (0.871) | 1.392 | 5.47b | diagnostic |
| [`cargo-test-failed-rerun`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-test-failed-rerun.yaml) | failure | 28 | 0 | 1 (0.879) | 1.392 | 5.36b | diagnostic |
| [`rust-test-panic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-test-panic.yaml) | warning | 31 | 0 | 1 (0.89) | 1.392 | 5.22b | diagnostic |
| [`pytest-failures-section`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-failures-section.yaml) | failure | 33 | 0 | 1 (0.896) | 1.392 | 5.13b | diagnostic |
| [`gcc-clang-diagnostic-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-diagnostic-error.yaml) | failure | 35 | 1 | 0.972 (0.858) | 1.353 | 5.04b | diagnostic |
| [`gradle-task-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-task-failed.yaml) | failure | 35 | 0 | 1 (0.901) | 1.392 | 5.04b | diagnostic |
| [`cargo-could-not-compile`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-could-not-compile.yaml) | failure | 36 | 0 | 1 (0.904) | 1.392 | 5.0b | diagnostic |
| [`rust-libtest-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-libtest-failed.yaml) | failure | 37 | 0 | 1 (0.906) | 1.392 | 4.96b | diagnostic |
| [`rust-libtest-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-libtest-summary-failed.yaml) | failure | 37 | 0 | 1 (0.906) | 1.392 | 4.96b | diagnostic |
| [`dependabot-update-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dependabot/dependabot-update-errors.yaml) | failure | 38 | 0 | 1 (0.908) | 1.392 | 4.92b | diagnostic |
| [`gradle-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-build-failed.yaml) | failure | 39 | 0 | 1 (0.91) | 1.392 | 4.89b | diagnostic |
| [`pnpm-elifecycle-exit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-elifecycle-exit.yaml) | failure | 39 | 0 | 1 (0.91) | 1.392 | 4.89b | diagnostic |
| [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml) | failure | 53 | 7 | 0.883 (0.778) | 1.23 | 4.44b | diagnostic |
| [`make-target-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-target-error.yaml) | failure | 66 | 0 | 1 (0.945) | 1.392 | 4.13b | diagnostic |
| [`github-actions-end-action-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-end-action-failure.yaml) | failure | 71 | 0 | 1 (0.949) | 1.392 | 4.02b | diagnostic |
| [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml) | failure | 344 | 5 | 0.986 (0.967) | 1.372 | 1.74b | boundary |
| [`github-actions-error-annotation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-error-annotation.yaml) | failure | 1143 | 5 | 0.996 (0.99) | 1.386 | 0.01b | trivial |
| [`github-actions-runner-version-info`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-runner-version-info.yaml) | info | 1151 | 452 | 0.718 (0.696) | 1 | 0.0b | boundary |
| [`nix-deprecation-warning`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-deprecation-warning.yaml) | warning | 0 | 5 | 0 (0) | 0 | 0.0b | boundary |
| [`nix-flake-attr-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-flake-attr-missing.yaml) | failure | 0 | 1 | 0 (0) | 0 | 0.0b | boundary |

## boundary / 异常 (人工审)

断裂带规则 (P_f ∈ (0.2, 0.8)) 或纯成功触发 (FP 形态) — 分布中不应存在, 出现即审:
- [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml): a/b=344/5 ppv=0.986 lift=1.372 — intent=failure 声明
- [`github-actions-runner-version-info`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-runner-version-info.yaml): a/b=1151/452 ppv=0.718 lift=1 — intent=info 声明
- [`nix-deprecation-warning`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-deprecation-warning.yaml): a/b=0/5 ppv=0 lift=0 — intent=warning 声明
- [`nix-flake-attr-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-flake-attr-missing.yaml): a/b=0/1 ppv=0 lift=0 — intent=failure 声明

## 腐化预警

failure 规则的个体腐化快照 (连续性视角见下节):
无 — 个体健全。

## 死规则连续性

连续 ≥3 轮零命中 (per_rule_hits==0 连续在场; 锚随上游形态漂移失效, 候选重锚/退役):
- `forgejo-actions-poll-noise`: 连续 133 轮零命中
- `forgejo-actions-runner-version-info`: 连续 133 轮零命中
- `nim-segv`: 连续 133 轮零命中
- `nix-fetch-input-noise`: 连续 133 轮零命中
- `nix-option-conflict`: 连续 133 轮零命中
- `trufflehog-secret-found`: 连续 133 轮零命中
- `trufflehog-unverified-secret`: 连续 133 轮零命中
- `codeowners-validator-checks-failed`: 连续 124 轮零命中
- `bun-error-json`: 连续 117 轮零命中
- `escript-exception`: 连续 113 轮零命中
- `gotestfmt-test-fail`: 连续 111 轮零命中
- `scorecard-action-error`: 连续 108 轮零命中
- `api-extractor-semantic-error`: 连续 104 轮零命中
- `homebrew-portable-ruby-failed`: 连续 104 轮零命中
- `phpunit-php-version-mismatch`: 连续 104 轮零命中
- `pyanalyze-error-findings`: 连续 104 轮零命中
- `qunit-headless-chrome-failed`: 连续 104 轮零命中
- `signtool-error`: 连续 104 轮零命中
- `uv-require-hashes-unpinned`: 连续 104 轮零命中
- `nix-buildenv-collision`: 连续 101 轮零命中
- `nix-eval-missing-store-path`: 连续 101 轮零命中
- `nix-experimental-feature-disabled`: 连续 101 轮零命中
- `nix-flake-attr-not-derivation`: 连续 101 轮零命中
- `nix-getting-status-missing`: 连续 101 轮零命中
- `nix-hash-mismatch-fod`: 连续 101 轮零命中
- `nix-lockfile-missing-node`: 连续 101 轮零命中
- `nix-path-not-exist`: 连续 101 轮零命中
- `nix-pure-eval-restriction`: 连续 101 轮零命中
- `nix-remote-store-connection-failed`: 连续 101 轮零命中
- `nix-stack-overflow-recursion`: 连续 101 轮零命中
- `nix-syntax-error`: 连续 101 轮零命中
- `golangci-lint-config-invalid`: 连续 100 轮零命中
- `vite-plus-runtime-download-failed`: 连续 99 轮零命中
- `pip-install-error`: 连续 93 轮零命中
- `docusaurus-bundle-error`: 连续 91 轮零命中
- `erlang-signal-stack-failed`: 连续 87 轮零命中
- `fastlane-itms-probe-failed`: 连续 87 轮零命中
- `webpack-hook-error`: 连续 86 轮零命中
- `semgrep-invalid-api-key`: 连续 84 轮零命中
- `cabal-build-failed`: 连续 83 轮零命中
- `npm-missing-script`: 连续 82 轮零命中
- `npm-config-error`: 连续 79 轮零命中
- `infra-disk-quota-exceeded`: 连续 78 轮零命中
- `esbuild-js-api-tests-failed`: 连续 77 轮零命中
- `proselint-finding`: 连续 77 轮零命中
- `mastodon-github-action-post-error`: 连续 76 轮零命中
- `homebrew-update-locked`: 连续 72 轮零命中
- `bun-install-download-fail`: 连续 71 轮零命中
- `bundler-lockfile-missing-frozen`: 连续 71 轮零命中
- `cloudflare-wrangler-strict-abort`: 连续 71 轮零命中
- `fileutils-cp-usage-error`: 连续 71 轮零命中
- `python-argparse-missing-required-args`: 连续 71 轮零命中
- `shell-cp-usage-error`: 连续 71 轮零命中
- `sst-unexpected-error`: 连续 71 轮零命中
- `github-actions-checkout-ref-mismatch`: 连续 69 轮零命中
- `copilot-session-transcript-missing`: 连续 67 轮零命中
- `python-argparse-expected-argument`: 连续 67 轮零命中
- `plenary-test-fail`: 连续 66 轮零命中
- `plenary-tests-failed`: 连续 66 轮零命中
- `python-logging-critical-message`: 连续 66 轮零命中
- `swift-testing-test-failed`: 连续 65 轮零命中
- `apt-held-broken-packages`: 连续 63 轮零命中
- `phpunit-fatal-error-during-test`: 连续 63 轮零命中
- `composer-repo-download-fail`: 连续 61 轮零命中
- `gh-api-http-error`: 连续 61 轮零命中
- `nix-download-failed`: 连续 61 轮零命中
- `sst-concurrent-lock`: 连续 61 轮零命中
- `warp-out-of-credits`: 连续 61 轮零命中
- `autoconf-configure-error`: 连续 60 轮零命中
- `freebsd-rtld-shared-object-missing`: 连续 60 轮零命中
- `bitcoin-qa-assets-download-failed`: 连续 59 轮零命中
- `git-fatal-invalid-commit-name`: 连续 58 轮零命中
- `cloudflare-api-error`: 连续 54 轮零命中
- `infra-runner-file-command-eacces`: 连续 54 轮零命中
- `emmylua-diagnostic`: 连续 48 轮零命中
- `ghc-commit-buffer-encoding-error`: 连续 48 轮零命中
- `go-mod-parse-error`: 连续 48 轮零命中
- `notarytool-agreement-expired`: 连续 48 轮零命中
- `cargo-publish-failed`: 连续 47 轮零命中
- `ld-so-shared-object-load-error`: 连续 47 轮零命中
- `php-fatal-out-of-memory`: 连续 47 轮零命中
- `insta-unreferenced-snapshots`: 连续 45 轮零命中
- `dpkg-error-processing`: 连续 43 轮零命中
- `rubygems-repush-not-allowed`: 连续 42 轮零命中
- `playwright-missing-browser-deps`: 连续 41 轮零命中
- `bun-errno-fatal`: 连续 40 轮零命中
- `pkgin-could-not-fetch`: 连续 38 轮零命中
- `tar-exiting-failure-status`: 连续 34 轮零命中
- `zizmor-findings-summary`: 连续 33 轮零命中
- `bazel-undeclared-target-option`: 连续 32 轮零命中
- `cmake-dev-warning-error`: 连续 32 轮零命中
- `go-mod-tidy-diff`: 连续 31 轮零命中
- `go-test-compile-error`: 连续 31 轮零命中
- `mkdocs-strict-mode-abort`: 连续 31 轮零命中
- `utoo-dependency-resolution-failed`: 连续 31 轮零命中
- `utoo-install-download-failed`: 连续 31 轮零命中
- `cmakelint-violation`: 连续 30 轮零命中
- `ecosystem-analyzer-new-project-failures`: 连续 30 轮零命中
- `infra-fallocate-enospc`: 连续 30 轮零命中
- `powershell-cim-object-not-found`: 连续 30 轮零命中
- `go-mod-gosum-missing`: 连续 29 轮零命中
- `copilot-cli-no-platform-package`: 连续 28 轮零命中
- `gitleaks-leaks-found`: 连续 28 轮零命中
- `pkgin-download-error`: 连续 28 轮零命中
- `sdkmanager-package-prepare-failed`: 连续 28 轮零命中
- `shell-bash-unbound-variable`: 连续 28 轮零命中
- `cabal-changelog-validation-failed`: 连续 27 轮零命中
- `cargo-locked-lockfile-drift`: 连续 27 轮零命中
- `gh-api-empty-json-response`: 连续 27 轮零命中
- `copilot-review-worker-verification-failed`: 连续 26 轮零命中
- `git-pkgs-lookup-error`: 连续 26 轮零命中
- `mdl-finding`: 连续 25 轮零命中
- `html-proofer-found-failures`: 连续 24 轮零命中
- `mage-drift-gate-echo`: 连续 24 轮零命中
- `octokit-request-error`: 连续 23 轮零命中
- `xunit-assert-failure`: 连续 22 轮零命中
- `copilot-quota-exhausted`: 连续 21 轮零命中
- `cspell-issues-found`: 连续 21 轮零命中
- `mport-fetch-error`: 连续 21 轮零命中
- `taplo-fmt-check-not-formatted`: 连续 21 轮零命中
- `cargo-machete-unused-deps`: 连续 20 轮零命中
- `git-checkout-local-changes`: 连续 20 轮零命中
- `knip-unused-section`: 连续 20 轮零命中
- `phpunit-compact-error-entry`: 连续 20 轮零命中
- `powershell-method-invocation-exception`: 连续 20 轮零命中
- `cargo-cooldowns-violation`: 连续 19 轮零命中
- `cargo-llvm-cov-error`: 连续 19 轮零命中
- `gh-api-validation-failed`: 连续 19 轮零命中
- `hdiutil-cmd-failed`: 连续 19 轮零命中
- `stack-hackage-verification-error`: 连续 19 轮零命中
- `cargo-version-conflict`: 连续 18 轮零命中
- `ld-so-glibc-version-not-found`: 连续 18 轮零命中
- `trivy-misconf-failures`: 连续 18 轮零命中
- `git-ssh-remote-read-failed`: 连续 17 轮零命中
- `go-mod-updates-needed`: 连续 17 轮零命中
- `goreleaser-release-failed`: 连续 17 轮零命中
- `openssl-configure-failed`: 连续 17 轮零命中
- `yum-repo-unavailable`: 连续 17 轮零命中
- `dotnet-nuget-push-timeout`: 连续 16 轮零命中
- `semgrep-scan-start-failed`: 连续 16 轮零命中
- `swift-tools-version-mismatch`: 连续 16 轮零命中
- `clang-format-lint-diff`: 连续 15 轮零命中
- `cloudflare-wrangler-error-box`: 连续 15 轮零命中
- `podman-image-copy-failed`: 连续 15 轮零命中
- `ruby-name-error`: 连续 15 轮零命中
- `unzip-cannot-find-zipfile-directory`: 连续 15 轮零命中
- `actionlint-shellcheck-issue`: 连续 14 轮零命中
- `cargo-dist-missing-requirement`: 连续 14 轮零命中
- `eslint-cli-fatal-error`: 连续 14 轮零命中
- `gh-api-http-reason-error`: 连续 14 轮零命中
- `systemd-ci-unit-fail`: 连续 14 轮零命中
- `copilot-session-model-rate-limit`: 连续 13 轮零命中
- `redis-server-bugreport`: 连续 13 轮零命中
- `redis-test-exception`: 连续 13 轮零命中
- `tap-render-fail`: 连续 13 轮零命中
- `npm-notarget`: 连续 11 轮零命中
- `sde-execve-failed`: 连续 11 轮零命中
- `cabal-changelog-parse-failed`: 连续 10 轮零命中
- `cargo-publish-prepare-failed`: 连续 10 轮零命中
- `github-actions-raw-error-command`: 连续 10 轮零命中
- `rust-test-panic-timestamped`: 连续 10 轮零命中
- `xmllint-parser-error`: 连续 10 轮零命中
- `gh-pr-create-already-exists`: 连续 9 轮零命中
- `box-requirements-not-ready`: 连续 8 轮零命中
- `cargo-verify-manifest-failed`: 连续 8 轮零命中
- `curl-linkcheck-missing-url`: 连续 8 轮零命中
- `node-error-errno-bracket`: 连续 8 轮零命中
- `pacman-retrieve-failed`: 连续 8 轮零命中
- `pyspelling-check-failed`: 连续 8 轮零命中
- `checkstyle-error`: 连续 7 轮零命中
- `esbuild-build-failed`: 连续 7 轮零命中
- `git-http-connect-failed`: 连续 7 轮零命中
- `node-network-error`: 连续 7 轮零命中
- `pnpm-audit-vulnerability`: 连续 7 轮零命中
- `redis-cli-could-not-connect`: 连续 7 轮零命中
- `rust-panic-abort-nonunwinding`: 连续 7 轮零命中
- `verify-pr-title-invalid`: 连续 7 轮零命中
- `antora-fatal`: 连续 6 轮零命中
- `duel-regressed-summary`: 连续 6 轮零命中
- `github-actions-cache-not-found`: 连续 6 轮零命中
- `go-mod-fetch-error`: 连续 6 轮零命中
- `gofmt-diff`: 连续 6 轮零命中
- `npm-auth-error`: 连续 6 轮零命中
- `powershell-fully-qualified-error-id`: 连续 6 轮零命中
- `redis-cli-cluster-node-error`: 连续 6 轮零命中
- `yarn-berry-error`: 连续 6 轮零命中
- `cargo-build-warnings-denied`: 连续 5 轮零命中
- `csc-diagnostic-error`: 连续 5 轮零命中
- `grafana-backport-failed`: 连续 5 轮零命中
- `chocolatey-install-failed`: 连续 4 轮零命中
- `git-push-auth-failed`: 连续 4 轮零命中
- `shellcheck-finding`: 连续 4 轮零命中
- `bitcoin-fuzz-target-failure`: 连续 3 轮零命中
- `busted-htest-error-entry`: 连续 3 轮零命中
- `busted-htest-failed-test-entry`: 连续 3 轮零命中
- `cargo-deny-cargo-invocation-failed`: 连续 3 轮零命中
- `cargo-dep-source-load-failed`: 连续 3 轮零命中
- `flake8-violation`: 连续 3 轮零命中
- `msvc-linker-error`: 连续 3 轮零命中
- `nix-undefined-variable-inline`: 连续 3 轮零命中
- `npm-not-found`: 连续 3 轮零命中
- `opencv-dnn-test-error`: 连续 3 轮零命中

## intent 声明 vs 统计核对

- info 规则应 lift ≈ 1.0 (触发与结论独立); 偏离 >20% 列出:
- (全部 info 规则独立性与声明相符)
- failure 规则 b>0 (成功样本触发) = FP 形态/容忍子失败边界:
- [`gcc-clang-diagnostic-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-diagnostic-error.yaml): b=1, ppv=0.972
- [`gcc-clang-driver-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-driver-error.yaml): b=2, ppv=0.875
- [`gh-api-integration-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-integration-error.yaml): b=1, ppv=0.5
- [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml): b=5, ppv=0.986
- [`github-actions-error-annotation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-error-annotation.yaml): b=5, ppv=0.996
- [`gradle-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-case-failed.yaml): b=1, ppv=0.938
- [`gradle-test-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-summary-failed.yaml): b=1, ppv=0.938
- [`ld-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld/ld-linker-error.yaml): b=2, ppv=0.857
- [`ninja-build-stopped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-build-stopped.yaml): b=1, ppv=0.957
- [`ninja-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-failed.yaml): b=1, ppv=0.958
- [`nix-flake-attr-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-flake-attr-missing.yaml): b=1, ppv=0
- [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml): b=7, ppv=0.883
- [`ruby-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ruby/ruby-uncaught-exception.yaml): b=1, ppv=0.75
