# Qing Claude Code 配置仓库

**用途:** 存储 Claude Code 的配置、Superpowers 插件和个人记忆文件，确保在新环境中完美继承。

---

## 目录结构

```
Qing-Claude-cade/
├── settings.json           # Claude Code 主配置
├── settings.local.json     # 本地配置（可选）
├── superpowers-main/       # Superpowers 插件
├── memory/                 # 个人记忆文件
├── CLAUDE.md              # 本仓库使用说明
└── README.md             # 本文件
```

---

## 配置说明

### settings.json

Claude Code 的主配置文件，包含：
- 环境变量配置 (env)
- API 配置 (ANTHROPIC_*)
- 启用的插件 (enabledPlugins)
- 其他选项

### settings.local.json

本地覆盖配置，用于：
- 本地开发特殊配置
- 调试选项
- 临时配置

### superpowers-main/

Superpowers 插件完整源码，这是一个完整的软件开发生 workflow 插件。

**主要功能：**
- **brainstorming** - 写代码前的设计头脑风暴
- **writing-plans** - 详细的实施计划
- **test-driven-development** - TDD 红绿重构循环
- **systematic-debugging** - 系统化调试流程
- **subagent-driven-development** - 子代理驱动开发

**安装方式：**
```bash
# Claude Code
/plugin install superpowers@claude-plugins-official

# 或手动安装
/plugin install superpowers@obra/superpowers-marketplace
```

### memory/

个人记忆文件目录，包含：
- **MEMORY.md** - 记忆索引
- **v34_delivery_test_case.md** - V3.4 投递测试记录

---

## 使用说明

### 1. 恢复配置

将仓库克隆到本地后，复制文件到 Claude Code 配置目录：

```bash
# 克隆仓库
git clone https://github.com/Ching-W0121/Qing-Claude-cade.git ~/.claude-config

# 复制配置文件
cp ~/.claude-config/settings.json ~/.claude/settings.json
cp ~/.claude-config/settings.local.json ~/.claude/settings.local.json

# 复制 Superpowers 插件
cp -r ~/.claude-config/superpowers-main/* ~/.claude/superpowers-main/

# 复制记忆文件
cp -r ~/.claude-config/memory/* ~/.claude/projects/C--Users-<你的用户名>/memory/
```

**注意:** Windows 路径格式可能不同，请根据实际情况调整。

### 2. 验证安装

重启 Claude Code，执行以下命令验证：

```bash
# 检查 Superpowers 是否启用
/plugin list

# 测试 brainstorming skill
# 问 Claude: "帮我规划一个新功能"
```

### 3. 更新配置

在本地修改配置后，推送到仓库：

```bash
cd ~/.claude-config
git add .
git commit -m "更新配置"
git push
```

---

## Superpowers 技能说明

### 核心工作流

```
用户请求 → brainstorming → writing-plans → executing-plans → code-review → finishing
```

### 技能列表

| 技能 | 触发时机 | 说明 |
|------|----------|------|
| brainstorming | 写代码前 | Socratic 设计细化 |
| using-git-worktrees | 设计批准后 | 创建隔离工作空间 |
| writing-plans | 设计批准后 | 分解为可执行任务 |
| test-driven-development | 实现中 | 红绿重构循环 |
| systematic-debugging | 遇到 bug | 4 阶段根本原因分析 |
| verification-before-completion | 声称完成前 | 验证实际修复 |
| requesting-code-review | 任务间 | 计划合规性审查 |
| finishing-a-development-branch | 任务完成 | PR/合并决策 |

---

## 配置文件详解

### settings.json 示例

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "your-token",
    "ANTHROPIC_BASE_URL": "https://api.minimaxi.com/anthropic",
    "ANTHROPIC_MODEL": "MiniMax-M2.7",
    "API_TIMEOUT_MS": "3000000",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "enabledPlugins": {
    "superpowers@superpowers-dev": true
  }
}
```

### 关键环境变量

| 变量 | 说明 |
|------|------|
| ANTHROPIC_AUTH_TOKEN | API 认证令牌 |
| ANTHROPIC_BASE_URL | API 基础 URL |
| ANTHROPIC_MODEL | 默认模型 |
| API_TIMEOUT_MS | API 超时（毫秒） |
| CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC | 禁用非必要流量 |

---

## 常见问题

### Q: Superpowers 技能没有自动触发？
检查 `settings.json` 中的 `enabledPlugins` 是否正确配置。

### Q: 如何更新 Superpowers？
```bash
/plugin update superpowers
```

### Q: 如何查看所有可用技能？
在 Claude Code 中查看 `~/.claude/superpowers-main/skills/` 目录。

---

## 相关链接

- [Superpowers 官方仓库](https://github.com/obra/superpowers)
- [Superpowers 文档](https://github.com/obra/superpowers#readme)
- [Claude Code 文档](https://docs.claude.com/)

---

## License

MIT
