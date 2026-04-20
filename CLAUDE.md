# Project CLAUDE.md

**Purpose:** Store Claude Code configuration, Superpowers plugin, and memory files for seamless environment inheritance.

---

## 1. Simplicity First

**Only store what's necessary for environment inheritance.**

- Store configuration files, not large session logs
- Store memory files (MEMORY.md, reference docs), not full conversation history
- Use .gitignore to exclude large .jsonl files

## 2. Verification After Setup

**After restoring configuration, verify everything works.**

Run the verification commands in README.md to confirm:
- settings.json is valid JSON
- Superpowers plugin loads correctly
- Memory files are accessible

## 3. Security Awareness

**Be careful with sensitive data.**

- settings.json may contain API tokens
- Consider using environment variables instead of hardcoding tokens
- Never commit .jsonl session files containing sensitive conversations

## 4. Documentation

**Keep README.md updated when adding new files.**

- Document any new configuration options
- Update the directory structure if changed
- Keep the installation instructions current

---

## 文件说明

| 文件 | 是否应提交 | 原因 |
|------|-----------|------|
| settings.json | ✅ | 主配置，必须 |
| settings.local.json | ✅ | 本地配置 |
| superpowers-main/ | ✅ | 插件源码 |
| memory/ | ✅ | 记忆文件 |
| *.jsonl | ❌ | 会话日志，太大 |
| *.log | ❌ | 临时日志 |

---

## CLAUDE.md 适用于本仓库

This file guides how to maintain this configuration repository.
