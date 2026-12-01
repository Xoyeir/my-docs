# 实践 03：Pi Agent 源码获取、依赖安装与本地编译

## 1. 环境和源码

| 项目 | 实际结果 |
|---|---|
| Node.js | `v24.14.1` |
| npm | `11.11.0` |
| Git | `2.54.0.windows.1` |
| 源码目录 | `D:\workshop\projects\my-docs\pi-hunnu-2026` |
| 仓库 | `https://github.com/Learning-Rate-LR/pi-hunnu-2026.git` |
| 分支 | `main` |
| 基线提交 | `1e0fe20497ede31346957636d1ee38a2e61f69d0` |

Node.js 要求来自根 `package.json` 的 `engines.node`：

```json
"engines": {
  "node": ">=22.19.0"
}
```

实际版本高于最低要求，推荐使用 Node.js 24 LTS。

npm 用户缓存已改到：

```text
D:\workshop\projects\my-docs\.npm-cache
```

项目依赖位于：

```text
D:\workshop\projects\my-docs\pi-hunnu-2026\node_modules
```

因此依赖和缓存没有写入 C 盘项目目录。

![环境版本与 Node 要求](images/03-tool-versions.png)

## 2. 阅读构建配置

根 `package.json` 使用 npm workspaces：

```json
"workspaces": [
  "packages/*",
  "packages/session-backends/*",
  "packages/coding-agent/examples/extensions/with-deps",
  "packages/coding-agent/examples/extensions/custom-provider-anthropic",
  "packages/coding-agent/examples/extensions/custom-provider-gitlab-duo",
  "packages/coding-agent/examples/extensions/sandbox",
  "packages/coding-agent/examples/extensions/gondolin"
]
```

根 `scripts.build` 进入多个子包执行各自的 `npm run build`。`coding-agent` 的包入口为：

```json
"bin": {
  "pi": "dist/bundle/cli.js"
}
```

![仓库信息与 package.json 配置](images/03-git-info.png)

## 3. 安装项目依赖

执行：

```powershell
npm install --ignore-scripts
```

退出码为 `0`。安装输出中有一条 `EBADENGINE` 警告：

```text
package: autoevals@0.3.0
required npm: please-use-pnpm
current node: v24.14.1
current npm: 11.11.0
```

这是评测包声明要求 pnpm，不影响本次根项目构建。安装日志保留在源码仓库的
`practice-evidence/03-install.log`。

![依赖安装退出码与 EBADENGINE 警告](images/03-install-output.png)

## 4. 第一次构建与问题

首次执行：

```powershell
npm run build
```

在 `packages/ai` 阶段失败，退出码 `1`。错误为：

```text
src/providers/opencode-go.ts(14,3): error TS2322
Type '"google-generative-ai"' is not assignable to type
'"anthropic-messages" | "openai-completions" | "openai-responses"'
```

在线模型数据拉取到了 OpenCode Go 的 `gemini-4-argon`，它的 API 类型是 `google-generative-ai`，但当前 `opencode-go` provider 只声明了三种 API。

对照后发现，同仓库的 `opencode` provider 已经支持：

```text
anthropic-messages
google-generative-ai
openai-completions
openai-responses
```

因此判断是 `opencode-go` 的 API 映射遗漏。

![首次构建的 TypeScript 错误](images/03-build-error.png)

## 5. 修复方式

在 `packages/ai/src/providers/opencode-go.ts` 中增加 Google API：

```ts
import { googleGenerativeAIApi } from "../api/google-generative-ai.lazy.ts";
```

并把 provider 的 API 联合类型和 `api` 映射补成与 `opencode` 一致：

```ts
"anthropic-messages" | "google-generative-ai" | "openai-completions" | "openai-responses"
```

没有修改模型目录数据，也没有关闭类型检查。

## 6. 第二次完整构建

重新执行：

```powershell
npm run build
```

结果：

- 全仓构建成功。
- `BUILD_EXIT_CODE=0`。
- 最终输出：`Built packages\coding-agent\dist\bundle (56 files, 8.3 MiB)`。
- 完整日志：`practice-evidence/03-build-retry.log`。

![构建成功、产物存在和版本验证](images/03-build-success.png)

## 7. 构建产物验证

检查：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

实际结果：

```text
artifact_exists=True
0.86.1
EXIT_CODE=0
```

另外验证源码启动脚本：

```powershell
.\pi-test.bat --version
```

实际输出：

```text
0.86.1
EXIT_CODE=0
```

## 8. 源码入口与构建产物入口的区别

- `pi-test.bat` / `pi-test.ps1`：直接加载 `packages/coding-agent/src/cli.ts`，适合开发时验证最新源码。
- `packages/coding-agent/dist/bundle/cli.js`：先经过完整构建得到的发布产物，适合验证最终 CLI。
- 全局 `pi`：第一次实践安装的客户端，不能单独证明本次运行的是小组源码。

## 9. 截图

本报告已嵌入工具版本、仓库信息、构建错误和构建成功截图。完整安装日志位于
`evidence/03-install.log`。
