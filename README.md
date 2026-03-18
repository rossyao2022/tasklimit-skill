# tasklimit - ClawHub 限流问题修复技能

解决使用 ClawHub CLI 时遇到的 `Rate limit exceeded` 和 `Not logged in` 问题。

## 快速使用

```bash
# 检查登录状态
clawhub whoami

# 使用 token 登录
clawhub login --token "clh_YOUR_TOKEN" --no-browser

# 验证登录
clawhub whoami
```

## 问题诊断

| 错误信息 | 原因 | 解决方案 |
|---------|------|---------|
| `Rate limit exceeded` | 未登录 + 频繁请求 | 登录后重试 |
| `Not logged in` | Token 未存储或已过期 | 重新登录 |
| `config.json` 格式错误 | JSON 解析失败 | 手动修复配置文件 |

## 安装

```bash
clawhub install tasklimit
```

## 来源

此技能源于实际使用 ClawHub 时遇到的限流问题，记录了完整的诊断与解决流程。
