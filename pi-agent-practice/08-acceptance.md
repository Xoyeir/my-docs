# 实践 08：集成验收与演示记录

## 1. 版本

- 课程版基线：`1e0fe20497ede31346957636d1ee38a2e61f69d0`
- 个人候选提交：`cf9ceed`
- 对应 PR：https://github.com/Learning-Rate-LR/pi-hunnu-2026/pull/3
- 小组交付版本：待 PR 合并后填写 tag 或完整提交号

## 2. 交付说明

### 环境

- Node.js `>=22.19.0`，本次验证使用 `v24.14.1`
- npm `11.11.0`
- Git `2.54.0.windows.1`

### 安装和构建

```powershell
npm install --ignore-scripts
npm run build
```

### 加载 `/recent` 扩展

```powershell
node .\packages\coding-agent\dist\bundle\cli.js `
  -e .\packages\coding-agent\examples\extensions\recent-prompts.ts
```

### 示例输入

```text
/recent
/recent 5
/recent 0
```

### 预期结果

- 有用户消息：列出最近提示，最新在前。
- 空会话：`No user prompts in this session`。
- `0` 或 `11`：显示用法提示。

## 3. 验收用例

| 用例 | 操作 | 预期 | 实际 |
|---|---|---|---|
| 正常使用 | 会话中至少有 3 条用户提示，执行 `/recent` | 显示最近 3 条 | 已用 1 条消息验证输出结构；3 条场景待最终版本复验 |
| 边界：空会话 | 新会话执行 `/recent` | `No user prompts in this session` | 通过 |
| 边界：非法参数 | 执行 `/recent 0`、`/recent 11` | 用法提示 | 单元测试通过，待界面截图 |
| 回归：会话统计 | 执行 `/session` | 原有统计正常 | `/session` 未修改；待最终界面复验 |
| 回归：普通输入 | 发送普通提示 | Agent 仍进入模型请求流程 | 已观察到 `[P4] Agent 即将请求模型`；模型因账号问题返回 403 |

## 4. 演示顺序

1. 展示长会话，执行 `/session`，说明只能看到消息数量。
2. 执行 `/recent`，展示最近提示列表。
3. 新会话执行 `/recent`，展示空状态。
4. 执行 `/recent 0`，展示非法参数。
5. 执行 `/session`，证明原统计命令无回归。
6. 展示需求 Issue、Project、PR 和交叉评审链接。

## 5. 结论

实现和本地测试已完成，正式验收仍需：

- 需求 Issue
- Organization Project
- 任务 Issue
- 非实现者复验留言
- PR 合并后的固定交付提交号或 tag
