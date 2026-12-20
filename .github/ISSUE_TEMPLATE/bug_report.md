---
name: 问题反馈 / Bug Report
about: 反馈安装、自检或转写报错（请勿包含个人隐私）
title: "[Bug] "
labels: bug
---

> **隐私提醒**：反馈只需提供**脱敏后的报错信息**，请**不要**粘贴私人聊天记录、平台 Cookie、账号信息或 API 密钥。

## 1. 环境信息

请运行 `.\.venv\Scripts\feed2llm doctor` 并粘贴脱敏后的结果（可隐藏用户名或代理端口）：

```text
（粘贴 doctor 输出）
```

## 2. 复现命令与卡点位置

- 安装命令（是否加了 `-Cpu` / `-Mirror` / `-Proxy`）：
- 执行的命令（例如 `.\.venv\Scripts\feed2llm examples\sample_demo.mp3 --model base --device cpu --lang zh`）：
- 卡在哪一步？最后是否生成了 Markdown 文件？

## 3. 脱敏报错日志

可加 `-v` 获取详细日志后脱敏粘贴：

```text
（粘贴报错信息）
```
