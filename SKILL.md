---
name: tasklimit
slug: tasklimit
version: 1.0.0
description: "解决 ClawHub 限流问题的诊断与修复技能。当遇到 'Rate limit exceeded' 错误时，自动检测登录状态并引导用户重新认证。"
metadata:
  openclaw:
    requires:
      bins: ["clawhub"]
  clawdbot:
    emoji: "🔓"
---

# tasklimit - ClawHub 限流问题修复

## 问题场景

在使用 ClawHub 安装技能时遇到以下错误：

```
× Rate limit exceeded
Error: Rate limit exceeded
```

或者：

```
Error: Not logged in. Run: clawhub login
```

## 诊断流程

### 1. 检查登录状态

```bash
clawhub whoami
```

- 如果返回用户名 → 已登录，可能是临时限流，稍后重试
- 如果返回 `Not logged in` → 需要重新认证

### 2. 检查配置文件

Windows:
```powershell
# 查看配置文件位置
Get-Content "$env:USERPROFILE\.clawhub\config.json"

# 如果不存在，创建目录
mkdir -Force "$env:USERPROFILE\.clawhub"
```

macOS/Linux:
```bash
cat ~/.clawhub/config.json
# 或
cat ~/.config/clawhub/config.json
```

### 3. 配置文件格式

正确的 `config.json` 格式：

```json
{
  "token": "clh_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

## 解决方案

### 方案A：使用 Token 登录（推荐）

1. 访问 https://clawhub.com 获取 API Token
2. 运行命令：

```bash
clawhub login --token "clh_YOUR_TOKEN_HERE" --no-browser
```

3. 验证登录成功：

```bash
clawhub whoami
```

应返回：`√ OK. Logged in as @username.`

### 方案B：手动写入配置文件

如果 `clawhub login` 不生效，手动创建配置文件：

```powershell
# Windows PowerShell
mkdir -Force "$env:USERPROFILE\.clawhub"
@{"token"="clh_YOUR_TOKEN_HERE"} | ConvertTo-Json | Set-Content "$env:USERPROFILE\.clawhub\config.json"
```

```bash
# macOS/Linux
mkdir -p ~/.clawhub
echo '{"token":"clh_YOUR_TOKEN_HERE"}' > ~/.clawhub/config.json
```

然后验证：

```bash
clawhub whoami
```

## 常见问题

### Q: 配置文件有 token 但 whoami 仍显示未登录？

可能原因：
1. Token 格式错误（缺少 `clh_` 前缀）
2. Token 已过期或被撤销
3. 配置文件 JSON 格式不正确

解决：重新从 clawhub.com 获取新 token

### Q: 登录成功后仍然限流？

可能是服务器端限流，等待几分钟后重试：

```bash
# 等待后重试安装
clawhub install <skill-name> --workdir <your-path>
```

### Q: 如何获取新 Token？

1. 访问 https://clawhub.com
2. 登录/注册账号
3. 进入设置/API Tokens
4. 创建新 Token（格式：`clh_xxxx`）

## 完整示例

```bash
# 1. 检查状态
clawhub whoami
# 输出: Error: Not logged in

# 2. 用 token 登录
clawhub login --token "clh_a1o4fSRaXQNn6R2Y3x8HqmzCd6kPwfIiCBUn8e9kmhI" --no-browser
# 输出: √ OK. Logged in as @rossyao2022.

# 3. 验证
clawhub whoami
# 输出: Logged in as @rossyao2022

# 4. 安装技能
clawhub install github-trending --workdir "/path/to/skills"
# 输出: √ OK. Installed github-trending
```

## 相关资源

- ClawHub 官网: https://clawhub.com
- ClawHub CLI 文档: `clawhub --help`
- 技能搜索: `clawhub search <query>`
