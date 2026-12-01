# 实践 07：[任务] 实现 /recent 命令

## 关联需求

待实践 06 的需求 Issue 建立后填写。

## 本任务要做什么

为 Pi 增加一个轻量扩展命令 `/recent [1-10]`，列出最近用户提示。

## 交付物

- `packages/coding-agent/examples/extensions/recent-prompts.ts`
- `packages/coding-agent/test/recent-prompts.test.ts`
- 启动与使用说明

## 验收办法

- [ ] 有消息时按最新优先显示。
- [ ] 空会话显示空状态。
- [ ] 非法参数显示用法。
- [ ] 不发起模型请求。
- [ ] `/session`、`/tree` 和普通提示无回归。
