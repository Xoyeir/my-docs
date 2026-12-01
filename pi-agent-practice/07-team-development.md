# 实践 07：GitHub Projects 协作开发记录

## 1. 远程仓库当前状态

读取时间：2026-12-02。

- 小组仓库：`Learning-Rate-LR/pi-hunnu-2026`
- Open Issues：0
- Organizations Projects：0 个 open，0 个 closed
- Open PR：`#1`（hhyt28）、`#2`（jiaqitang-1）
- 两个 PR 都尚未合并。

因此 Project 看板和实践 06 的需求 Issue 还未建立，不能伪造协作状态。

## 2. 建议的任务拆分

| 任务 | 负责人 | 交付物 | 状态 |
|---|---|---|---|
| 需求 Issue 与验收条件 | 组长/需求负责人 | 实践 06 Issue | 待 GitHub 创建 |
| 实现 `/recent` 扩展 | chenlingxiang | `recent-prompts.ts` | 本地完成 |
| 单元测试 | chenlingxiang | `recent-prompts.test.ts` | 本地通过 |
| 交叉评审 | 另一名组员 | PR review | 待 PR |
| 边界与回归复验 | 非实现者 | 验收记录 | 待交付版本 |
| Project 看板流转 | 全组 | Todo / In progress / In review / Done | 待 Project 创建 |

GitHub 当前关闭仓库 Issues，因此需求 Issue 和任务 Issue 都无法创建。个人已在
`Xoyeir/my-docs` 保存两份正文草案，等组长启用 Issues 后即可粘贴创建。

## 3. 当前分支

```text
homework/chenlingxiang
```

基线：

```text
1e0fe20497ede31346957636d1ee38a2e61f69d0
```

本地个人提交：

```text
cf9ceed
```

本地修改：

- `packages/ai/src/providers/opencode-go.ts`
- `packages/agent/src/agent-loop.ts`
- `packages/coding-agent/examples/extensions/recent-prompts.ts`
- `packages/coding-agent/test/recent-prompts.test.ts`
- `practice4.txt`
- `handoff.txt`

已推送分支：

```text
origin/homework/chenlingxiang
```

PR：

```text
https://github.com/Learning-Rate-LR/pi-hunnu-2026/pull/3
```

评审请求已发送给 `Jing-Zhan`。
PR 负责人已设为 `Xoyeir`。

![PR #3 与评审请求](images/07-pr-3.png)

## 4. 测试记录

```text
Test Files  1 passed (1)
Tests       3 passed (3)
TEST_EXIT_CODE=0
```

实际 Pi 启动后，`[Extensions]` 显示：

```text
path
  packages/coding-agent/examples/extensions/recent-prompts.ts
```

空会话：

```text
Warning: No user prompts in this session
```

有 1 条用户消息：

```text
Recent user prompts (1):
1. 第一条测试消息：记录最近提示词功能。
```

![扩展测试通过](images/07-recent-test.png)

## 5. PR 草案

标题：

```text
实践课7：[任务] 增加 /recent 快速回顾最近用户提示
```

正文应包含：

- 关联需求 Issue：`Refs #<需求编号>`
- 变更说明：新增独立扩展，不修改核心。
- 复现步骤：启动 `pi -e packages/coding-agent/examples/extensions/recent-prompts.ts`。
- 测试结果：3 个单元测试通过。
- 边界结果：空会话和非法参数。
- 截图：扩展加载、正常输出、空会话输出。

## 6. 待办

1. 组长创建实践 06 需求 Issue。
2. 创建 Organization Project，加入需求卡和任务卡。
3. 把任务指派给 chenlingxiang 并移到 `In progress`。
4. 提交分支和 PR，移到 `In review`。
5. 另一名组员复验并留言。
6. 合并后移到 `Done`。
