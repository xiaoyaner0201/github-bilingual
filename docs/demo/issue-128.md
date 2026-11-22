## Summary

`retry()` gives up after the first timeout when `maxAttempts` is set in the config file instead of in code. The CLI flag works; the config key is read but never passed to the worker.

## Steps to reproduce

1. Add `maxAttempts: 5` to `queue.config.yml`
2. Run `pocketq run jobs/flaky.js`
3. The job fails after **1** attempt instead of 5

## Proposed fix

Pass `config.maxAttempts` through `createWorker()` and add a test for the config path. Happy to open a PR.

<details>
<summary>中文说明</summary>

## 概述

在配置文件里设置 `maxAttempts`（而不是写在代码里）时，`retry()` 第一次超时就放弃了。命令行参数是好的；配置项被读到了，但没有传给 worker。

## 复现步骤

1. 在 `queue.config.yml` 里加上 `maxAttempts: 5`
2. 运行 `pocketq run jobs/flaky.js`
3. 任务只试了 **1** 次就失败，而不是 5 次

## 建议修法

在 `createWorker()` 里把 `config.maxAttempts` 传下去，并为配置文件这条路径补一个测试。我可以来提 PR。

</details>
