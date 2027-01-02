# 规则健康档案 (每轮 sweep 自动刷新)

- 诊断覆盖率: **1019/1118 = 91.14%** — 含 ≥1 诊断规则失败块的失败族样本占比
- 分级: trivial (原 restating) 1 / diagnostic 220 / boundary 3 (共 224 条触发规则; 死规则见 job summary)

## 怎么读

- **a / b**: 失败族 / 成功样本命中数 (样本级)
- **PPV (lo95)**: P(失败|触发) 及 Wilson 95% 下界 — 触发推出失败的可靠度; b=0 时 PPV=1.0, 下界随样本量增长
- **lift**: PPV / 失败基率 — 与结论的相关性 (1.0 = 独立; info 常数规则应 ≈1.0)
- **spec**: -log2(a/N_f) 比特 — 触发携带的样本信息量 (选择性; 0 = 处处触发零信息)
- **分级**: trivial (原 restating) = 触发由结论决定 (安全网, 不计覆盖); diagnostic = 内容决定 (计覆盖); boundary = 断裂带/异常 (人工审, 暂计覆盖)

## 全规则健康表 (spec 降序)

| 规则 | intent | a | b | PPV (lo95) | lift | spec | 分级 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [`aws-s3-transfer-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/aws/aws-s3-transfer-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`bitcoin-lint-check-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bitcoin/bitcoin-lint-check-failure.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`black-would-reformat`](https://github.com/luochen1990/log-skimmer-rules/blob/master/black/black-would-reformat.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`bun-uncaught-error-footer`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-uncaught-error-footer.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`cabal-testsuite-unexpected-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-testsuite-unexpected-fail.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`cargo-version-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-version-conflict.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`commit-lint-msg-overlong-line`](https://github.com/luochen1990/log-skimmer-rules/blob/master/commit-lint/commit-lint-msg-overlong-line.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`copilot-harness-attempt-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/copilot/copilot-harness-attempt-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`docker-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-build-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`dotnet-unhandled-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dotnet/dotnet-unhandled-exception.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`dpkg-error-processing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dpkg/dpkg-error-processing.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`flake8-violation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/flake8/flake8-violation.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`gh-api-http-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-http-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`git-am-apply-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-am-apply-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`git-checkout-start-point-not-commit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-checkout-start-point-not-commit.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`git-http-access-denied`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-http-access-denied.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`git-http-connect-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-http-connect-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`git-merge-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-merge-conflict.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`git-pkgs-lookup-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git-pkgs/git-pkgs-lookup-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`github-actions-checkout-ref-mismatch`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-checkout-ref-mismatch.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`go-runtime-panic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-runtime-panic.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`gradle-wrapper-download-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-wrapper-download-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`ld-so-shared-object-load-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld-so/ld-so-shared-object-load-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`linkinator-broken-links`](https://github.com/luochen1990/log-skimmer-rules/blob/master/linkinator/linkinator-broken-links.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`logrus-fatal`](https://github.com/luochen1990/log-skimmer-rules/blob/master/logrus/logrus-fatal.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`maven-wrapper-main-missing`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-wrapper-main-missing.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`mdl-finding`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mdl/mdl-finding.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`msvc-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msvc/msvc-linker-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`nix-activation-conflict`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-activation-conflict.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`nix-download-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-download-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`npm-invalid-dist-tag`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm/npm-invalid-dist-tag.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`npm-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm/npm-not-found.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`opencv-dnn-test-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/opencv/opencv-dnn-test-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`oxlint-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/oxlint/oxlint-found-errors.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`playwright-failed-test-header`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-failed-test-header.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`prettier-check-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/prettier/prettier-check-drift.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`redis-server-bugreport`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-server/redis-server-bugreport.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`rustc-doc-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-doc-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`rustc-nested-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-nested-error-tree.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`sccache-server-startup-timeout`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sccache/sccache-server-startup-timeout.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`scorecard-action-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/scorecard-action/scorecard-action-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`sphinx-build-traceback`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sphinx/sphinx-build-traceback.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`swift-build-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift-build/swift-build-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`swift-docc-compile-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-docc-compile-failed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`swift-fatal-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-fatal-error.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`swift-testing-runner-crash`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swift/swift-testing-runner-crash.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`unzip-cannot-find-zipfile-directory`](https://github.com/luochen1990/log-skimmer-rules/blob/master/unzip/unzip-cannot-find-zipfile-directory.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`verify-pr-title-invalid`](https://github.com/luochen1990/log-skimmer-rules/blob/master/verify-pr-title/verify-pr-title-invalid.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`wait-on-check-conclusion-not-allowed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/wait-on-check/wait-on-check-conclusion-not-allowed.yaml) | failure | 1 | 0 | 1 (0.207) | 1.399 | 10.13b | diagnostic |
| [`apt-error-package-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-error-package-not-found.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`apt-unable-to-locate-package`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-unable-to-locate-package.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`bazel-bazelisk-download-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-bazelisk-download-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`cargo-build-script-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-build-script-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`coverage-fail-under`](https://github.com/luochen1990/log-skimmer-rules/blob/master/coverage/coverage-fail-under.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`docker-failed-to-copy`](https://github.com/luochen1990/log-skimmer-rules/blob/master/docker/docker-failed-to-copy.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`duckdb-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duckdb/duckdb-test-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`fileutils-bsd-illegal-option`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-bsd-illegal-option.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`fileutils-cannot-access`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fileutils/fileutils-cannot-access.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`forgejo-actions-job-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/forgejo-actions/forgejo-actions-job-failed.yaml) | failure | 2 | 1 | 0.667 (0.208) | 0.933 | 9.13b | diagnostic |
| [`gh-api-validation-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-validation-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`gh-cli-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-cli-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`git-fetch-ref-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-fetch-ref-not-found.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`gitleaks-leaks-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gitleaks/gitleaks-leaks-found.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`go-toolchain-mismatch`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-toolchain-mismatch.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`hawk-finding-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/hawk/hawk-finding-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`just-recipe-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/just/just-recipe-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`make-jom-target-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-jom-target-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`make-no-rule-target`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-no-rule-target.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`nix-undefined-variable-inline`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-undefined-variable-inline.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`node-exec-command-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-exec-command-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`node-test-snapshot-assert-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-snapshot-assert-fail.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`node-uncaught-source-excerpt`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-uncaught-source-excerpt.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`npm-run-all-failed-tasks`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm-run-all/npm-run-all-failed-tasks.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`ovsx-publish-publisher-agreement`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ovsx/ovsx-publish-publisher-agreement.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`php-cs-fixer-dry-run-fixable-files`](https://github.com/luochen1990/log-skimmer-rules/blob/master/php-cs-fixer/php-cs-fixer-dry-run-fixable-files.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`phpunit-compact-failure-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-compact-failure-entry.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`pip-build-metadata-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pip/pip-build-metadata-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`redis-cli-cluster-node-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-cli/redis-cli-cluster-node-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`redis-test-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-test/redis-test-exception.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`rubocop-self-lint-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rubocop/rubocop-self-lint-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`sphinx-build-problems`](https://github.com/luochen1990/log-skimmer-rules/blob/master/sphinx/sphinx-build-problems.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`stack-hackage-verification-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-hackage-verification-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`stack-subprocess-exit-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-subprocess-exit-failure.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`typos-correction-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/typos/typos-correction-error.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`xctest-assert-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xctest/xctest-assert-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`xctest-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/xctest/xctest-test-case-failed.yaml) | failure | 2 | 0 | 1 (0.342) | 1.399 | 9.13b | diagnostic |
| [`bazel-test-target-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-test-target-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`cabal-changelog-yaml-parse-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-changelog-yaml-parse-exception.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`csc-diagnostic-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/csc/csc-diagnostic-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`ctest-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ctest/ctest-test-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`deno-ts-diagnostic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-ts-diagnostic.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`fastlane-exit-status`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fastlane/fastlane-exit-status.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`gh-api-http-reason-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-api-http-reason-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`gh-graphql-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gh/gh-graphql-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`gofmt-diff-wrapped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gofmt/gofmt-diff-wrapped.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`html-proofer-found-failures`](https://github.com/luochen1990/log-skimmer-rules/blob/master/html-proofer/html-proofer-found-failures.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`mix-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mix/mix-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`msvc-compiler-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msvc/msvc-compiler-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`node-command-failed-exit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-command-failed-exit.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`node-test-fail-plain`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node-test/node-test-fail-plain.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`nvim-test-assertion-detail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-assertion-detail.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`openssl-test-assertion-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/openssl/openssl-test-assertion-failed.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`pytest-conftest-import-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-conftest-import-error.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`python-unittest-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-unittest/python-unittest-fail.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`rust-error-timestamped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-error-timestamped.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`rust-test-panic-timestamped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-test-panic-timestamped.yaml) | warning | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`symfony-console-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/symfony-console/symfony-console-exception.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`tap-harness-summary-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tap/tap-harness-summary-fail.yaml) | failure | 3 | 0 | 1 (0.438) | 1.399 | 8.54b | diagnostic |
| [`antora-fatal`](https://github.com/luochen1990/log-skimmer-rules/blob/master/antora/antora-fatal.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`apt-fetch-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-fetch-failed.yaml) | failure | 4 | 1 | 0.8 (0.376) | 1.119 | 8.13b | diagnostic |
| [`bazel-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bazel/bazel-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`cmake-configure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cmake/cmake-configure-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`cmd-path-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cmd/cmd-path-not-found.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`composer-script-returned-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/composer/composer-script-returned-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`ctest-tests-failed-list`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ctest/ctest-tests-failed-list.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`curl-runtests-test-part-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/curl-runtests/curl-runtests-test-part-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`curl-runtests-testfail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/curl-runtests/curl-runtests-testfail.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`deno-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/deno/deno-test-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`eslint-stylish-offense`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-stylish-offense.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`eslint-stylish-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-stylish-summary.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`exunit-failed-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/exunit/exunit-failed-summary.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`ghc-source-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ghc/ghc-source-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`git-push-rejected`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-push-rejected.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`kotlinc-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/kotlinc/kotlinc-compile-error.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`nix-eval-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-eval-error-tree.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`nixfmt-fail-on-change`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nixfmt/nixfmt-fail-on-change.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`node-module-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/node/node-module-not-found.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`phpstan-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpstan/phpstan-found-errors.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`phpunit-failures-banner`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failures-banner.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`podman-build-step-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/podman/podman-build-step-failed.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`size-limit-exceeded`](https://github.com/luochen1990/log-skimmer-rules/blob/master/size-limit/size-limit-exceeded.yaml) | failure | 4 | 0 | 1 (0.51) | 1.399 | 8.13b | diagnostic |
| [`commit-lint-violation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/commit-lint/commit-lint-violation.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`curl-cli-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/curl/curl-cli-error.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`exunit-failure-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/exunit/exunit-failure-entry.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`fastlane-finished-with-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/fastlane/fastlane-finished-with-errors.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`go-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-compile-error.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`ld-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld/ld-linker-error.yaml) | failure | 5 | 2 | 0.714 (0.359) | 0.999 | 7.8b | diagnostic |
| [`phpstan-error-table`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpstan/phpstan-error-table.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`rust-io-no-such-file`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-io-no-such-file.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`tsc-diagnostic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tsc/tsc-diagnostic.yaml) | failure | 5 | 0 | 1 (0.566) | 1.399 | 7.8b | diagnostic |
| [`bundler-incompatible-ruby-version`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bundler/bundler-incompatible-ruby-version.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`check-spelling-unrecognized-words`](https://github.com/luochen1990/log-skimmer-rules/blob/master/check-spelling/check-spelling-unrecognized-words.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`jest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/jest/jest-run-summary.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`jest-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/jest/jest-test-fail.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`mypy-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mypy/mypy-found-errors.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`npm-audit-unresolved`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm/npm-audit-unresolved.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`npm-run-all-task-exit-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/npm-run-all/npm-run-all-task-exit-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`phpunit-failed-asserting`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failed-asserting.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`phpunit-failure-list-header`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phpunit/phpunit-failure-list-header.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`pnpm-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-error-tree.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`stack-structured-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/stack/stack-structured-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`treefmt-fail-on-change`](https://github.com/luochen1990/log-skimmer-rules/blob/master/treefmt/treefmt-fail-on-change.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`zig-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-compile-error.yaml) | failure | 6 | 0 | 1 (0.61) | 1.399 | 7.54b | diagnostic |
| [`actionlint-generate-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/actionlint/actionlint-generate-drift.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`codeql-action-job-status-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/codeql-action/codeql-action-job-status-failure.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`gcc-clang-diagnostic-error-winpath`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-diagnostic-error-winpath.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`msbuild-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/msbuild/msbuild-build-failed.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`playwright-no-report-files`](https://github.com/luochen1990/log-skimmer-rules/blob/master/playwright/playwright-no-report-files.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`praktika-job-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/praktika/praktika-job-fail.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`praktika-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/praktika/praktika-run-failed.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`redis-test-err`](https://github.com/luochen1990/log-skimmer-rules/blob/master/redis-test/redis-test-err.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`rspec-failure-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-failure-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`swiftc-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/swiftc/swiftc-compile-error.yaml) | failure | 7 | 0 | 1 (0.646) | 1.399 | 7.32b | diagnostic |
| [`cocoon-wait-for-tests-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cocoon/cocoon-wait-for-tests-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`duel-regression`](https://github.com/luochen1990/log-skimmer-rules/blob/master/duel/duel-regression.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`gotestsum-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gotestsum/gotestsum-run-summary.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`javac-compile-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/javac/javac-compile-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`mypy-type-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/mypy/mypy-type-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`nix-cannot-build-drv`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-cannot-build-drv.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`tap-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tap/tap-test-failed.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`tar-unrecoverable-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tar/tar-unrecoverable-error.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`zizmor-gate-severity-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zizmor/zizmor-gate-severity-fail.yaml) | failure | 8 | 0 | 1 (0.676) | 1.399 | 7.13b | diagnostic |
| [`bun-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-test-fail.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`cargo-nextest-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-nextest-run-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`eslint-ecosystem-plugin-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/eslint/eslint-ecosystem-plugin-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`gradle-test-case-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-case-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`ruff-found-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ruff/ruff-found-errors.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`rustfmt-diff-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustfmt/rustfmt-diff-drift.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`vitest-run-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/vitest/vitest-run-summary.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`zig-build-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/zig/zig-build-summary-failed.yaml) | failure | 9 | 0 | 1 (0.701) | 1.399 | 6.96b | diagnostic |
| [`gradle-test-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-test-summary-failed.yaml) | failure | 10 | 0 | 1 (0.722) | 1.399 | 6.8b | diagnostic |
| [`maven-surefire-failures-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-surefire-failures-summary.yaml) | failure | 10 | 0 | 1 (0.722) | 1.399 | 6.8b | diagnostic |
| [`maven-surefire-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-surefire-test-failed.yaml) | failure | 10 | 0 | 1 (0.722) | 1.399 | 6.8b | diagnostic |
| [`phing-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/phing/phing-build-failed.yaml) | failure | 10 | 0 | 1 (0.722) | 1.399 | 6.8b | diagnostic |
| [`rspec-rerun-command`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rspec/rspec-rerun-command.yaml) | failure | 10 | 0 | 1 (0.722) | 1.399 | 6.8b | diagnostic |
| [`shell-command-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/shell/shell-command-not-found.yaml) | failure | 10 | 2 | 0.833 (0.552) | 1.166 | 6.8b | diagnostic |
| [`cabal-structured-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cabal/cabal-structured-error.yaml) | failure | 11 | 0 | 1 (0.741) | 1.399 | 6.67b | diagnostic |
| [`go-http-request-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-http-request-failed.yaml) | failure | 11 | 0 | 1 (0.741) | 1.399 | 6.67b | diagnostic |
| [`golangci-lint-issues-summary`](https://github.com/luochen1990/log-skimmer-rules/blob/master/golangci-lint/golangci-lint-issues-summary.yaml) | failure | 11 | 0 | 1 (0.741) | 1.399 | 6.67b | diagnostic |
| [`nvim-test-failure-list-entry`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nvim-test/nvim-test-failure-list-entry.yaml) | failure | 11 | 0 | 1 (0.741) | 1.399 | 6.67b | diagnostic |
| [`vitest-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/vitest/vitest-test-fail.yaml) | failure | 11 | 0 | 1 (0.741) | 1.399 | 6.67b | diagnostic |
| [`bun-script-exit-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/bun/bun-script-exit-fail.yaml) | failure | 12 | 0 | 1 (0.758) | 1.399 | 6.54b | diagnostic |
| [`make-prefixed-target-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-prefixed-target-error.yaml) | failure | 12 | 0 | 1 (0.758) | 1.399 | 6.54b | diagnostic |
| [`gcc-clang-driver-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-driver-error.yaml) | failure | 13 | 0 | 1 (0.772) | 1.399 | 6.43b | diagnostic |
| [`tox-env-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/tox/tox-env-fail.yaml) | failure | 14 | 0 | 1 (0.785) | 1.399 | 6.32b | diagnostic |
| [`turbo-run-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/turbo/turbo-run-failed.yaml) | failure | 14 | 0 | 1 (0.785) | 1.399 | 6.32b | diagnostic |
| [`pytest-test-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-test-failed.yaml) | failure | 19 | 0 | 1 (0.832) | 1.399 | 5.88b | diagnostic |
| [`pre-commit-hook-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pre-commit/pre-commit-hook-failed.yaml) | failure | 21 | 0 | 1 (0.845) | 1.399 | 5.73b | diagnostic |
| [`maven-goal-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/maven/maven-goal-failed.yaml) | failure | 23 | 0 | 1 (0.857) | 1.399 | 5.6b | diagnostic |
| [`ninja-build-stopped`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-build-stopped.yaml) | failure | 23 | 0 | 1 (0.857) | 1.399 | 5.6b | diagnostic |
| [`ninja-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ninja/ninja-failed.yaml) | failure | 23 | 0 | 1 (0.857) | 1.399 | 5.6b | diagnostic |
| [`git-unified-diff-drift`](https://github.com/luochen1990/log-skimmer-rules/blob/master/git/git-unified-diff-drift.yaml) | failure | 24 | 0 | 1 (0.862) | 1.399 | 5.54b | diagnostic |
| [`github-actions-workflow-gate-echo`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-workflow-gate-echo.yaml) | failure | 24 | 0 | 1 (0.862) | 1.399 | 5.54b | diagnostic |
| [`cargo-test-failed-rerun`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-test-failed-rerun.yaml) | failure | 25 | 0 | 1 (0.867) | 1.399 | 5.48b | diagnostic |
| [`rustc-error-tree`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rustc/rustc-error-tree.yaml) | failure | 27 | 0 | 1 (0.875) | 1.399 | 5.37b | diagnostic |
| [`go-test-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-test-fail.yaml) | failure | 29 | 0 | 1 (0.883) | 1.399 | 5.27b | diagnostic |
| [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml) | failure | 30 | 7 | 0.811 (0.658) | 1.134 | 5.22b | diagnostic |
| [`gradle-build-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-build-failed.yaml) | failure | 31 | 0 | 1 (0.89) | 1.399 | 5.17b | diagnostic |
| [`rust-test-panic`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-test-panic.yaml) | warning | 31 | 0 | 1 (0.89) | 1.399 | 5.17b | diagnostic |
| [`gradle-task-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gradle/gradle-task-failed.yaml) | failure | 32 | 0 | 1 (0.893) | 1.399 | 5.13b | diagnostic |
| [`rust-libtest-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-libtest-failed.yaml) | failure | 32 | 0 | 1 (0.893) | 1.399 | 5.13b | diagnostic |
| [`rust-libtest-summary-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/rust/rust-libtest-summary-failed.yaml) | failure | 32 | 0 | 1 (0.893) | 1.399 | 5.13b | diagnostic |
| [`pytest-failures-section`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pytest/pytest-failures-section.yaml) | failure | 35 | 0 | 1 (0.901) | 1.399 | 5.0b | diagnostic |
| [`cargo-could-not-compile`](https://github.com/luochen1990/log-skimmer-rules/blob/master/cargo/cargo-could-not-compile.yaml) | failure | 37 | 0 | 1 (0.906) | 1.399 | 4.92b | diagnostic |
| [`pnpm-elifecycle-exit`](https://github.com/luochen1990/log-skimmer-rules/blob/master/pnpm/pnpm-elifecycle-exit.yaml) | failure | 39 | 0 | 1 (0.91) | 1.399 | 4.84b | diagnostic |
| [`go-test-pkg-fail`](https://github.com/luochen1990/log-skimmer-rules/blob/master/go/go-test-pkg-fail.yaml) | failure | 43 | 0 | 1 (0.918) | 1.399 | 4.7b | diagnostic |
| [`gcc-clang-diagnostic-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/gcc-clang/gcc-clang-diagnostic-error.yaml) | failure | 44 | 0 | 1 (0.92) | 1.399 | 4.67b | diagnostic |
| [`make-target-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/make/make-target-error.yaml) | failure | 64 | 0 | 1 (0.943) | 1.399 | 4.13b | diagnostic |
| [`github-actions-end-action-failure`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-end-action-failure.yaml) | failure | 66 | 0 | 1 (0.945) | 1.399 | 4.08b | diagnostic |
| [`dependabot-update-errors`](https://github.com/luochen1990/log-skimmer-rules/blob/master/dependabot/dependabot-update-errors.yaml) | failure | 72 | 0 | 1 (0.949) | 1.399 | 3.96b | diagnostic |
| [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml) | failure | 351 | 9 | 0.975 (0.953) | 1.364 | 1.67b | boundary |
| [`github-actions-error-annotation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-error-annotation.yaml) | failure | 1112 | 10 | 0.991 (0.984) | 1.387 | 0.01b | trivial |
| [`github-actions-runner-version-info`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-runner-version-info.yaml) | info | 1117 | 446 | 0.715 (0.692) | 1 | 0.0b | boundary |
| [`nix-deprecation-warning`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-deprecation-warning.yaml) | warning | 0 | 2 | 0 (0) | 0 | 0.0b | boundary |

## boundary / 异常 (人工审)

断裂带规则 (P_f ∈ (0.2, 0.8)) 或纯成功触发 (FP 形态) — 分布中不应存在, 出现即审:
- [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml): a/b=351/9 ppv=0.975 lift=1.364 — intent=failure 声明
- [`github-actions-runner-version-info`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-runner-version-info.yaml): a/b=1117/446 ppv=0.715 lift=1 — intent=info 声明
- [`nix-deprecation-warning`](https://github.com/luochen1990/log-skimmer-rules/blob/master/nix/nix-deprecation-warning.yaml): a/b=0/2 ppv=0 lift=0 — intent=warning 声明

## 腐化预警

failure 规则的个体腐化快照 (连续性视角见下节):
- 0.8 < lift < 1.2 且 a+b ≥ 20 — 与结论解相关 (failure 规则应与失败正相关; lift≈1 = 常数化, 锚退化成了背景噪音; info 规则本应 lift≈1 故不在列):
  - [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml): a/b=30/7 ppv=0.811 (lo 0.658) lift=1.134

## 死规则连续性

连续 ≥3 轮零命中 (per_rule_hits==0 连续在场; 锚随上游形态漂移失效, 候选重锚/退役):
- `forgejo-actions-poll-noise`: 连续 185 轮零命中
- `forgejo-actions-runner-version-info`: 连续 185 轮零命中
- `nim-segv`: 连续 185 轮零命中
- `nix-fetch-input-noise`: 连续 185 轮零命中
- `nix-option-conflict`: 连续 185 轮零命中
- `trufflehog-secret-found`: 连续 185 轮零命中
- `trufflehog-unverified-secret`: 连续 185 轮零命中
- `codeowners-validator-checks-failed`: 连续 176 轮零命中
- `bun-error-json`: 连续 169 轮零命中
- `escript-exception`: 连续 165 轮零命中
- `gotestfmt-test-fail`: 连续 163 轮零命中
- `homebrew-portable-ruby-failed`: 连续 156 轮零命中
- `pyanalyze-error-findings`: 连续 156 轮零命中
- `qunit-headless-chrome-failed`: 连续 156 轮零命中
- `signtool-error`: 连续 156 轮零命中
- `uv-require-hashes-unpinned`: 连续 156 轮零命中
- `nix-buildenv-collision`: 连续 153 轮零命中
- `nix-eval-missing-store-path`: 连续 153 轮零命中
- `nix-experimental-feature-disabled`: 连续 153 轮零命中
- `nix-flake-attr-not-derivation`: 连续 153 轮零命中
- `nix-getting-status-missing`: 连续 153 轮零命中
- `nix-lockfile-missing-node`: 连续 153 轮零命中
- `nix-path-not-exist`: 连续 153 轮零命中
- `nix-pure-eval-restriction`: 连续 153 轮零命中
- `nix-remote-store-connection-failed`: 连续 153 轮零命中
- `nix-stack-overflow-recursion`: 连续 153 轮零命中
- `nix-syntax-error`: 连续 153 轮零命中
- `golangci-lint-config-invalid`: 连续 152 轮零命中
- `vite-plus-runtime-download-failed`: 连续 151 轮零命中
- `docusaurus-bundle-error`: 连续 143 轮零命中
- `erlang-signal-stack-failed`: 连续 139 轮零命中
- `fastlane-itms-probe-failed`: 连续 139 轮零命中
- `webpack-hook-error`: 连续 138 轮零命中
- `semgrep-invalid-api-key`: 连续 136 轮零命中
- `cabal-build-failed`: 连续 135 轮零命中
- `npm-config-error`: 连续 131 轮零命中
- `infra-disk-quota-exceeded`: 连续 130 轮零命中
- `esbuild-js-api-tests-failed`: 连续 129 轮零命中
- `proselint-finding`: 连续 129 轮零命中
- `mastodon-github-action-post-error`: 连续 128 轮零命中
- `homebrew-update-locked`: 连续 124 轮零命中
- `bun-install-download-fail`: 连续 123 轮零命中
- `bundler-lockfile-missing-frozen`: 连续 123 轮零命中
- `cloudflare-wrangler-strict-abort`: 连续 123 轮零命中
- `fileutils-cp-usage-error`: 连续 123 轮零命中
- `python-argparse-missing-required-args`: 连续 123 轮零命中
- `shell-cp-usage-error`: 连续 123 轮零命中
- `sst-unexpected-error`: 连续 123 轮零命中
- `copilot-session-transcript-missing`: 连续 119 轮零命中
- `python-argparse-expected-argument`: 连续 119 轮零命中
- `plenary-test-fail`: 连续 118 轮零命中
- `plenary-tests-failed`: 连续 118 轮零命中
- `python-logging-critical-message`: 连续 118 轮零命中
- `swift-testing-test-failed`: 连续 117 轮零命中
- `apt-held-broken-packages`: 连续 115 轮零命中
- `phpunit-fatal-error-during-test`: 连续 115 轮零命中
- `composer-repo-download-fail`: 连续 113 轮零命中
- `sst-concurrent-lock`: 连续 113 轮零命中
- `warp-out-of-credits`: 连续 113 轮零命中
- `freebsd-rtld-shared-object-missing`: 连续 112 轮零命中
- `bitcoin-qa-assets-download-failed`: 连续 111 轮零命中
- `git-fatal-invalid-commit-name`: 连续 110 轮零命中
- `cloudflare-api-error`: 连续 106 轮零命中
- `infra-runner-file-command-eacces`: 连续 106 轮零命中
- `emmylua-diagnostic`: 连续 100 轮零命中
- `ghc-commit-buffer-encoding-error`: 连续 100 轮零命中
- `go-mod-parse-error`: 连续 100 轮零命中
- `notarytool-agreement-expired`: 连续 100 轮零命中
- `php-fatal-out-of-memory`: 连续 99 轮零命中
- `insta-unreferenced-snapshots`: 连续 97 轮零命中
- `rubygems-repush-not-allowed`: 连续 94 轮零命中
- `playwright-missing-browser-deps`: 连续 93 轮零命中
- `bun-errno-fatal`: 连续 92 轮零命中
- `tar-exiting-failure-status`: 连续 86 轮零命中
- `zizmor-findings-summary`: 连续 85 轮零命中
- `bazel-undeclared-target-option`: 连续 84 轮零命中
- `cmake-dev-warning-error`: 连续 84 轮零命中
- `go-test-compile-error`: 连续 83 轮零命中
- `utoo-dependency-resolution-failed`: 连续 83 轮零命中
- `cmakelint-violation`: 连续 82 轮零命中
- `infra-fallocate-enospc`: 连续 82 轮零命中
- `powershell-cim-object-not-found`: 连续 82 轮零命中
- `go-mod-gosum-missing`: 连续 81 轮零命中
- `copilot-cli-no-platform-package`: 连续 80 轮零命中
- `pkgin-download-error`: 连续 80 轮零命中
- `shell-bash-unbound-variable`: 连续 80 轮零命中
- `copilot-review-worker-verification-failed`: 连续 78 轮零命中
- `mage-drift-gate-echo`: 连续 76 轮零命中
- `octokit-request-error`: 连续 75 轮零命中
- `xunit-assert-failure`: 连续 74 轮零命中
- `copilot-quota-exhausted`: 连续 73 轮零命中
- `mport-fetch-error`: 连续 73 轮零命中
- `phpunit-compact-error-entry`: 连续 72 轮零命中
- `cargo-llvm-cov-error`: 连续 71 轮零命中
- `hdiutil-cmd-failed`: 连续 71 轮零命中
- `ld-so-glibc-version-not-found`: 连续 70 轮零命中
- `go-mod-updates-needed`: 连续 69 轮零命中
- `yum-repo-unavailable`: 连续 69 轮零命中
- `semgrep-scan-start-failed`: 连续 68 轮零命中
- `swift-tools-version-mismatch`: 连续 68 轮零命中
- `clang-format-lint-diff`: 连续 67 轮零命中
- `actionlint-shellcheck-issue`: 连续 66 轮零命中
- `cargo-dist-missing-requirement`: 连续 66 轮零命中
- `eslint-cli-fatal-error`: 连续 66 轮零命中
- `copilot-session-model-rate-limit`: 连续 65 轮零命中
- `tap-render-fail`: 连续 65 轮零命中
- `npm-notarget`: 连续 63 轮零命中
- `sde-execve-failed`: 连续 63 轮零命中
- `cargo-publish-prepare-failed`: 连续 62 轮零命中
- `box-requirements-not-ready`: 连续 60 轮零命中
- `node-network-error`: 连续 59 轮零命中
- `rust-panic-abort-nonunwinding`: 连续 59 轮零命中
- `duel-regressed-summary`: 连续 58 轮零命中
- `busted-htest-error-entry`: 连续 55 轮零命中
- `busted-htest-failed-test-entry`: 连续 55 轮零命中
- `changesets-exited-error`: 连续 54 轮零命中
- `copilot-harness-model-alias-failed`: 连续 53 轮零命中
- `codecov-upload-failed`: 连续 52 轮零命中
- `gh-api-non-200-status`: 连续 52 轮零命中
- `go-mod-verify-failed`: 连续 52 轮零命中
- `nix-flake-attr-missing`: 连续 52 轮零命中
- `npm-tlog-entry-error`: 连续 52 轮零命中
- `scorecard-action-signing-error`: 连续 52 轮零命中
- `wait-on-check-never-run`: 连续 52 轮零命中
- `docker-failed-request`: 连续 51 轮零命中
- `dotnet-nuget-restore-error`: 连续 51 轮零命中
- `eslint-offense-line`: 连续 51 轮零命中
- `gha-mjolnir-issue-close-failed`: 连续 51 轮零命中
- `nix-build-failed`: 连续 51 轮零命中
- `pacman-retrieve-failed`: 连续 51 轮零命中
- `tombi-lint-failed`: 连续 51 轮零命中
- `apt-subprocess-error`: 连续 49 轮零命中
- `dpkg-unrecoverable-fatal-error`: 连续 49 轮零命中
- `python-traceback-warning-as-error`: 连续 49 轮零命中
- `apt-error-fetch-failed`: 连续 48 轮零命中
- `cargo-locked-lockfile-drift`: 连续 48 轮零命中
- `gh-release-verify-tag-missing`: 连续 48 轮零命中
- `go-fix-diff`: 连续 48 轮零命中
- `node-error-errno-bracket`: 连续 48 轮零命中
- `puppeteer-browser-download-failed`: 连续 48 轮零命中
- `bitcoin-fuzz-target-failure`: 连续 47 轮零命中
- `cargo-publish-failed`: 连续 47 轮零命中
- `cargo-verify-manifest-failed`: 连续 47 轮零命中
- `gh-api-http-server-error`: 连续 47 轮零命中
- `gotmplfmt-diff`: 连续 47 轮零命中
- `meson-subproject-not-buildable`: 连续 47 轮零命中
- `mordant-findings-over-baseline`: 连续 47 轮零命中
- `phpstan-invalid-configuration`: 连续 47 轮零命中
- `shell-bus-error`: 连续 47 轮零命中
- `composer-missing-composer-json`: 连续 46 轮零命中
- `gh-attestation-remote-image-fetch-failed`: 连续 46 轮零命中
- `git-checkout-local-changes`: 连续 46 轮零命中
- `openssl-configure-failed`: 连续 46 轮零命中
- `swift-api-digester-breaking-change`: 连续 46 轮零命中
- `busted-htest-failure-banner`: 连续 44 轮零命中
- `nvim-test-run-fail`: 连续 44 轮零命中
- `cargo-machete-unused-deps`: 连续 43 轮零命中
- `cspell-issues-found`: 连续 42 轮零命中
- `go-mod-fetch-error`: 连续 42 轮零命中
- `knip-unused-section`: 连续 42 轮零命中
- `apt-package-unavailable`: 连续 41 轮零命中
- `gh-pr-create-already-exists`: 连续 41 轮零命中
- `npm-auth-error`: 连续 41 轮零命中
- `phpunit-php-version-mismatch`: 连续 41 轮零命中
- `sorbet-error`: 连续 41 轮零命中
- `gh-api-empty-json-response`: 连续 40 轮零命中
- `cabal-changelog-parse-failed`: 连续 39 轮零命中
- `cargo-deny-cargo-invocation-failed`: 连续 38 轮零命中
- `cargo-git-checkout-failed`: 连续 38 轮零命中
- `cargo-no-matching-package`: 连续 38 轮零命中
- `gh-api-non-json-response`: 连续 38 轮零命中
- `pip-install-error`: 连续 38 轮零命中
- `powershell-concise-view-error`: 连续 38 轮零命中
- `sdkmanager-package-prepare-failed`: 连续 38 轮零命中
- `npm-missing-script`: 连续 37 轮零命中
- `taplo-fmt-check-not-formatted`: 连续 36 轮零命中
- `cargo-deny-check-summary`: 连续 35 轮零命中
- `credo-result-diff-issue`: 连续 35 轮零命中
- `zizmor-fatal-no-audit`: 连续 35 轮零命中
- `cloudflare-wrangler-error-box`: 连续 34 轮零命中
- `git-ssh-remote-read-failed`: 连续 32 轮零命中
- `node-unhandled-error-event`: 连续 32 轮零命中
- `npm-git-reference-not-found`: 连续 32 轮零命中
- `valgrind-suppression-template`: 连续 32 轮零命中
- `ghc-gcc-phase-failure`: 连续 31 轮零命中
- `go-mod-tidy-diff`: 连续 31 轮零命中
- `opencv-build-warnings-counted`: 连续 31 轮零命中
- `tmt-usage-error`: 连续 31 轮零命中
- `simple-token-service-request-failed`: 连续 30 轮零命中
- `trivy-misconf-failures`: 连续 30 轮零命中
- `docker-daemon-connect-failed`: 连续 28 轮零命中
- `fnm-download-failed`: 连续 28 轮零命中
- `pyspelling-check-failed`: 连续 28 轮零命中
- `redis-cli-could-not-connect`: 连续 28 轮零命中
- `cargo-cooldowns-violation`: 连续 27 轮零命中
- `copilot-cli-error`: 连续 27 轮零命中
- `corepack-fetch-http-error`: 连续 27 轮零命中
- `bazel-loading-phase-error`: 连续 26 轮零命中
- `git-push-auth-failed`: 连续 26 轮零命中
- `npm-network-error`: 连续 26 轮零命中
- `php-fatal-error`: 连续 26 轮零命中
- `php-heap-init-failed`: 连续 26 轮零命中
- `powershell-concise-view-exception-head`: 连续 26 轮零命中
- `rustup-download-failed`: 连续 26 轮零命中
- `cargo-dep-source-load-failed`: 连续 25 轮零命中
- `gh-actions-lock-verify-drift`: 连续 25 轮零命中
- `gh-api-integration-error`: 连续 25 轮零命中
- `sphinx-lint-finding`: 连续 24 轮零命中
- `utoo-install-download-failed`: 连续 24 轮零命中
- `autoconf-configure-error`: 连续 23 轮零命中
- `gh-actions-lock-token-not-found`: 连续 23 轮零命中
- `rsync-error`: 连续 23 轮零命中
- `ruby-name-error`: 连续 23 轮零命中
- `cargo-build-warnings-denied`: 连续 21 轮零命中
- `ecosystem-analyzer-new-project-failures`: 连续 21 轮零命中
- `xcodebuild-command-failed`: 连续 21 轮零命中
- `go-install-toolchain-mismatch`: 连续 20 轮零命中
- `grafana-backport-failed`: 连续 20 轮零命中
- `xmllint-parser-error`: 连续 20 轮零命中
- `rubygems-extconf-failed`: 连续 19 轮零命中
- `docker-registry-pull-failed`: 连续 18 轮零命中
- `jq-error`: 连续 17 轮零命中
- `mkdocs-strict-mode-abort`: 连续 17 轮零命中
- `ghcup-install-and-set-failed`: 连续 16 轮零命中
- `homebrew-master-branch-unsupported`: 连续 15 轮零命中
- `podman-image-copy-failed`: 连续 15 轮零命中
- `bundler-gem-install-failed`: 连续 14 轮零命中
- `dotnet-nuget-push-timeout`: 连续 14 轮零命中
- `fileutils-checksum-no-such-file`: 连续 14 轮零命中
- `rubygems-ext-build-exit-code`: 连续 14 轮零命中
- `rubygems-native-ext-build-error`: 连续 14 轮零命中
- `shell-syntax-error`: 连续 14 轮零命中
- `checksrc-failed`: 连续 13 轮零命中
- `goreleaser-release-failed`: 连续 12 轮零命中
- `pytest-timeout-dump`: 连续 12 轮零命中
- `sphinx-linkcheck-broken-link`: 连续 12 轮零命中
- `eleventy-fatal-error`: 连续 11 轮零命中
- `pnpm-error-code-bracketed`: 连续 11 轮零命中
- `pnpm-install-error-box`: 连续 11 轮零命中
- `qunit-failed-summary`: 连续 11 轮零命中
- `qunit-test-error`: 连续 11 轮零命中
- `xcodebuild-build-failed`: 连续 11 轮零命中
- `yarn-berry-error`: 连续 11 轮零命中
- `cargo-workspace-lints-errors`: 连续 10 轮零命中
- `duckdb-binary-size-regression`: 连续 10 轮零命中
- `git-remote-hung-up`: 连续 10 轮零命中
- `goreleaser-pipe-timeout`: 连续 10 轮零命中
- `copilot-cca-job-fetch-failed`: 连续 9 轮零命中
- `docker-push-unknown-blob`: 连续 9 轮零命中
- `ecosystem-analyzer-clone-failed`: 连续 9 轮零命中
- `ecosystem-analyzer-pull-failed`: 连续 9 轮零命中
- `esbuild-build-failed`: 连续 9 轮零命中
- `git-http-transport-failed`: 连续 9 轮零命中
- `powershell-fully-qualified-error-id`: 连续 9 轮零命中
- `powershell-method-invocation-exception`: 连续 9 轮零命中
- `duckdb-batch-retries-exhausted`: 连续 8 轮零命中
- `duckdb-ran-tests-incomplete`: 连续 8 轮零命中
- `go-inconsistent-vendoring`: 连续 7 轮零命中
- `govulncheck-loading-packages-err`: 连续 7 轮零命中
- `minitest-failure-report`: 连续 7 轮零命中
- `minitest-run-summary`: 连续 7 轮零命中
- `pyright-error-summary`: 连续 7 轮零命中
- `pyright-type-error`: 连续 7 轮零命中
- `vale-alert-line`: 连续 7 轮零命中
- `api-extractor-semantic-error`: 连续 6 轮零命中
- `cabal-update-unexpected-response`: 连续 6 轮零命中
- `cargo-msrv-unsupported`: 连续 6 轮零命中
- `checkstyle-error`: 连续 6 轮零命中
- `swift-benchmark-regression`: 连续 6 轮零命中
- `systemd-ci-unit-fail`: 连续 6 轮零命中
- `trivy-vuln-found`: 连续 6 轮零命中
- `flutter-bots-command-failed`: 连续 5 轮零命中
- `flutter-bots-error-box`: 连续 5 轮零命中
- `gh-api-json-decode-invalid-char`: 连续 5 轮零命中
- `gofmt-diff`: 连续 5 轮零命中
- `nix-hash-mismatch-fod`: 连续 5 轮零命中
- `node-test-fail`: 连续 5 轮零命中
- `php-fatal-error-prefixed`: 连续 5 轮零命中
- `pkgin-could-not-fetch`: 连续 5 轮零命中
- `python-fatal-error`: 连续 5 轮零命中
- `ruby-errno-exception`: 连续 5 轮零命中
- `stack-http-exception-request`: 连续 5 轮零命中
- `cargo-deny-lint-error`: 连续 4 轮零命中
- `cargo-manifest-load-failed`: 连续 4 轮零命中
- `lintcommit-invalid-message`: 连续 4 轮零命中
- `pnpm-audit-vulnerability`: 连续 4 轮零命中
- `shell-segmentation-fault`: 连续 4 轮零命中
- `shellcheck-finding`: 连续 4 轮零命中
- `zizmor-audit-error`: 连续 4 轮零命中
- `cabal-changelog-validation-failed`: 连续 3 轮零命中
- `fileutils-find-no-such-file`: 连续 3 轮零命中
- `mocha-test-fail`: 连续 3 轮零命中
- `node-uncaught-assertion-error`: 连续 3 轮零命中
- `winget-releaser-token-invalid`: 连续 3 轮零命中

## intent 声明 vs 统计核对

- info 规则应 lift ≈ 1.0 (触发与结论独立); 偏离 >20% 列出:
- (全部 info 规则独立性与声明相符)
- failure 规则 b>0 (成功样本触发) = FP 形态/容忍子失败边界:
- [`apt-fetch-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/apt/apt-fetch-failed.yaml): b=1, ppv=0.8
- [`forgejo-actions-job-failed`](https://github.com/luochen1990/log-skimmer-rules/blob/master/forgejo-actions/forgejo-actions-job-failed.yaml): b=1, ppv=0.667
- [`github-actions-annotation-substantive`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-annotation-substantive.yaml): b=9, ppv=0.975
- [`github-actions-error-annotation`](https://github.com/luochen1990/log-skimmer-rules/blob/master/github-actions/github-actions-error-annotation.yaml): b=10, ppv=0.991
- [`ld-linker-error`](https://github.com/luochen1990/log-skimmer-rules/blob/master/ld/ld-linker-error.yaml): b=2, ppv=0.714
- [`python-traceback-uncaught-exception`](https://github.com/luochen1990/log-skimmer-rules/blob/master/python-traceback/python-traceback-uncaught-exception.yaml): b=7, ppv=0.811
- [`shell-command-not-found`](https://github.com/luochen1990/log-skimmer-rules/blob/master/shell/shell-command-not-found.yaml): b=2, ppv=0.833
