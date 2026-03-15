# 💎 obclaw — AI-Powered Obsidian Note Assistant

<p align="center">
  <strong>更垂直的 OpenClaw，专为 Obsidian AI 笔记场景打造</strong>
</p>

<p align="center">
  <a href="https://github.com/freestylefly/obclaw/releases"><img src="https://img.shields.io/github/v/release/freestylefly/obclaw?include_prereleases&style=for-the-badge" alt="GitHub release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="MIT License"></a>
</p>

**obclaw** 是基于 [OpenClaw](https://github.com/openclaw/openclaw) 的二次开发项目，专注于 **Obsidian AI 笔记** 场景。通过连接微信、飞书、Discord、Telegram 等平台，让你随时随地发送消息，obclaw 自动将内容分类整理成 Obsidian 笔记。

[官网](https://3qvv6l79.mule.page/) · [GitHub](https://github.com/freestylefly/obclaw)

## 核心功能

### 🧠 智能分类整理
发消息给 obclaw，自动根据内容分类，生成 Obsidian 格式的 Markdown 文件，自动打标签并归档到指定目录。灵感、待办、阅读笔记，一条消息搞定。

### 📚 知识收藏夹
收藏任意平台的知识内容——文章链接、语音笔记、图片——一键同步到 Obsidian Vault，自动提炼摘要。

### 🌐 多平台连接
支持微信、飞书、Discord、Telegram 等平台 Bot 接入，随时随地发送，无需打开电脑。

### 🏷️ AI 标签与关联
智能识别内容主题，自动生成标签和双向链接 `[[wikilinks]]`，构建你的知识图谱。

### 🧬 持续记忆与进化
学习你的笔记风格和分类习惯，越用越懂你。你的专属 AI 笔记助手，持续成长。

## 三步上手

1. **连接平台** — 绑定微信、飞书、Discord 或 Telegram Bot，与你的 Obsidian Vault 关联
2. **发送消息** — 随时随地发送灵感、文章链接、语音笔记，像聊天一样简单
3. **自动整理** — obclaw 智能分类，生成 Obsidian 格式笔记，自动打标签并归档到对应目录

## 使用场景

| 场景 | 描述 |
|------|------|
| 💡 灵感捕捉 | 微信发送灵感，自动分类到 Obsidian |
| 📚 知识收藏 | 收藏文章/链接，自动提炼摘要存入 vault |
| 🏷️ 智能标签 | 自动识别内容打标签，建立关联 |
| 📁 目录管理 | 按项目/主题自动归类到对应目录 |
| 🔗 双向链接 | 自动发现笔记间关联，生成 wiki-style 链接 |
| 📊 知识图谱 | 可视化你的知识网络，发现隐藏关联 |

## 安装

运行环境：**Node ≥22**

```bash
npm install -g obclaw@latest

obclaw onboard --install-daemon
```

## 快速开始

```bash
obclaw onboard --install-daemon

obclaw gateway --port 18789 --verbose

# 通过微信发送消息，obclaw 自动整理为 Obsidian 笔记
obclaw agent --message "记录一下今天的产品会议要点" --thinking high
```

## 支持的平台

微信 · 飞书 · Discord · Telegram · Slack · WhatsApp · Signal · iMessage · Google Chat · IRC · Microsoft Teams · Matrix · LINE · Mattermost 等 23+ 平台

## 技术栈

- 基于 [OpenClaw](https://github.com/openclaw/openclaw) 二次开发
- TypeScript (ESM) 全栈
- 支持 macOS / Linux / Windows (WSL2)
- 内置多模型支持（OpenAI、本地模型等）

## 致谢

本项目基于 [OpenClaw](https://github.com/openclaw/openclaw) 开源项目开发，感谢 OpenClaw 社区的贡献。

## License

[MIT](LICENSE)
