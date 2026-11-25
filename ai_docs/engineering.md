# 开发经验

## 后台 git 命令不要拿锁

- 扩展在后台轮询 `git status` 时，要加 `git --no-optional-locks`。
- 原因：`git status` 默认会刷新索引并拿 `.git/index.lock`。进程超时被杀时可能留下锁，也会和用户自己的 git 命令抢锁。
- 实例：`extensions/ui/footer/git-status.ts`（超时 500ms，每次 write/edit/bash 后都会刷新）。
- 误区：锁出现在自动改名之后，不代表 session-name 有问题。它不调用 git。
