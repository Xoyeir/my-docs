# 实践 06：Pi Agent 现有功能分析与需求设计

## 1. 基线与真实场景

- 课程版基线提交：`1e0fe20497ede31346957636d1ee38a2e61f69d0`
- 场景：一个会话持续较长后，用户想快速回顾最近问过什么，但不想打开完整会话树，也不想加载整段对话。

## 2. 原版行为

| 用户想完成什么 | 原版如何操作、实际结果 | 目前缺少什么 |
|---|---|---|
| 查看当前会话概况 | `/session` 显示会话文件、ID、总消息数、用户/助手消息数、工具调用数、Token 和费用 | 只能看到数量，看不到最近提示词内容 |
| 定位历史节点 | `/tree` 打开会话树，可选择节点继续 | 信息层级较重，不是快速预览 |
| 恢复会话 | `-c` 或 `/resume` 恢复历史 | 恢复后仍需自己寻找“刚才在做什么” |
| 复制最后回复 | `/copy` 复制最近一条助手消息 | 不能快速回顾用户最近提出的多个要求 |

相关源码：

- `/session`：`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `handleSessionCommand()`。
- 会话统计：`packages/coding-agent/src/core/agent-session.ts` 的 `getSessionStats()`。
- 会话树和恢复：`packages/coding-agent/src/core/session-manager.ts`。

原版 `/session` 的代码会显示消息数量、Token 和费用，但不会列出最近提示词文本。

## 3. 需求定义

新增扩展命令：

```text
/recent [1-10]
```

行为：

1. 默认显示最近 3 条用户提示。
2. 最新提示排在最前。
3. 每条提示压缩为单行，最多显示约 100 个字符。
4. 空会话显示 `No user prompts in this session`。
5. 参数不是 1–10 的整数时显示用法提示。
6. 不修改会话、不请求模型、不调用文件工具。

## 4. 实现范围

采用扩展实现，不修改核心 TUI：

- 文件：`packages/coding-agent/examples/extensions/recent-prompts.ts`
- 测试：`packages/coding-agent/test/recent-prompts.test.ts`
- 命令来源显示为 `path`，通过 `pi -e <文件>` 或放入 `.pi/extensions/` 加载。

选择扩展而不是修改核心的原因：

- 需求独立，不涉及 Agent 循环。
- 不需要引入新的内部依赖。
- 后续可直接作为 Pi Package 分发。
- 对核心 `/session`、`/tree`、`/copy` 零侵入。

## 5. 验收条件

### 正常使用

1. 会话中有至少 3 条用户消息。
2. 输入 `/recent`。
3. 默认列出最新 3 条，最新一条在最前。

### 边界情况

1. 空会话输入 `/recent`，显示 `No user prompts in this session`。
2. 输入 `/recent 0` 或 `/recent 11`，显示用法提示。
3. 输入 `/recent 5`，最多显示 5 条。

### 回归验证

1. `/session` 仍显示完整统计。
2. `/tree` 仍能打开会话树。
3. 普通用户提示仍能正常进入 Agent。

## 6. 当前验证结果

- 单元测试：3/3 通过。
- 实际 Pi 启动：`[Extensions]` 中显示 `recent-prompts.ts`。
- 空会话实际输出：`No user prompts in this session`。
- 有 1 条用户消息时，实际输出 `Recent user prompts (1)` 和对应内容。

## 7. 截图

![扩展加载与正常输出](images/06-extension-loaded.png)

![空会话与非法参数](images/06-recent-empty.png)
