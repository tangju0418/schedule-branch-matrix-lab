# schedule-branch-matrix-lab

一个最小的 GitHub Actions 测试仓库, 用于验证 `schedule` 触发后并行执行 `main` 和 `develop` 两个分支。

## 目标

- 验证默认分支上的 `schedule` 是否正常触发
- 验证单次 workflow run 是否可以通过 matrix 同时 checkout `main` 和 `develop`
- 通过日志确认当前 job 实际检出的目标分支

## 说明

- 默认分支为 `main`
- 定时表达式默认使用 `*/5 * * * *`
- `workflow_dispatch` 保留为手动验证入口, 但不会展开多分支
