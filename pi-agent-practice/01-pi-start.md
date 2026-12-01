# 实践 01：Pi Agent 安装与使用

## 1. 安装

使用 Pi 官方安装脚本安装客户端：

```powershell
irm https://pi.dev/install.ps1 | iex
```

实际安装版本：

```text
1.7.0
```

安装位置：

```text
C:\Users\陈灵湘\.pi\agent\bin
```

官方安装器检测到已有 Git for Windows，并复用现有 Git Bash，避免重复下载 Portable Git。

## 2. S1：安装与启动

练习目录：

```text
D:\workshop\projects\my-docs\pi-test
```

启动命令：

```powershell
pi
```

启动界面已显示：

- Pi `v1.7.0`
- 当前目录 `pi-test`
- 当前模型和思考级别
- Context、Skills、Prompts、Extensions 加载区域

截图：待补 `images/01-install-start.png`。

![Pi 安装启动与工作目录](images/01-install-start.png)

## 3. S2：配置模型与一次会话

模型账号需要使用本人账户登录。当前 Codex 环境自带的 Anthropic 凭据返回 `403`，不能作为作业凭据。

登录方式：

```text
/login
```

选择 API Key 或账户登录后发送：

```text
你好。
```

截图：待登录后补 `images/01-session.png`。

## 4. S3：切换模型与思考级别

操作：

```text
/model
/thinking
```

计划选择两个支持思考和图片输入的可用模型，并分别发送短问题。

截图：待补 `images/01-model-switch.png`、`images/01-thinking.png`。

## 5. S4：使用 @ 引用文件

文件：

```python
def add(a, b):
    return a + b


print(add(2, 3))
```

提示词：

```text
请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。
```

预期回复应解释 `add` 函数并说明输出 `5`。

截图：待补 `images/01-at-file.png`。

## 6. S5：粘贴图片

测试图片：

![蓝色方块与数字 7](images/01-blue-square-7.png)

提示词：

```text
请描述图片中的颜色、形状和数字。
```

预期回复应包含“蓝色”“正方形”“7”。

截图：待补 `images/01-image-input.png`。

## 7. S6：安装插件

实际安装命令：

```powershell
pi install npm:pi-web-access
```

已安装并验证：

```text
User packages:
  npm:pi-web-access
    C:\Users\陈灵湘\.pi\agent\npm\node_modules\pi-web-access
```

重启 Pi 后，`[Extensions]` 显示：

```text
user
  npm:pi-web-access
```

插件功能试用需要模型登录，待补 `images/01-plugin-call.png`。

![插件安装和加载](images/01-plugin-loaded.png)

## 8. 选做 PPT Skill

本次先不安装。实践 01 的必做验收不要求 Skill；核心区别是 Skill 提供任务说明和资源，Package 可以包含扩展、Skill、主题和提示模板。
