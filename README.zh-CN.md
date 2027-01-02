<h1 align="center">DeepSeek Harness 插件精选</h1>

<p align="center">
  <strong>从使用场景出发，找到适合你的 DSH 社区插件。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DSH-505eca" alt="DSH" />
  <img src="https://img.shields.io/badge/23%20%E4%B8%AA%E5%88%86%E7%B1%BB-29805a" alt="23 个分类" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/CC0--1.0-555" alt="CC0-1.0" /></a>
</p>

<p align="center">
  <a href="README.md">英文版</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#插件示例">插件示例</a> · <a href="#分类导航">分类导航</a> · <a href="#在客户端浏览">在客户端浏览</a> · <a href="#常见问题">常见问题</a>
</p>

<p align="center"><a href="https://awesome-dsh-plugin.com/zh/">在线搜索</a> · <a href="CATALOG.zh-CN.md">完整中文目录</a> · <a href="contributing.md">投稿指南</a></p>

## 插件示例

想在 DSH 内找插件、从对话里搜索，或在任务结束时收到提醒？下面是三种不同的入口。点击项目名即可查看源代码和安装说明。

- [dsh-market](https://github.com/dsh-market/dsh-market) 在设置里浏览插件市场，适合按分类发现新工具。
- [dsh-find-plugin](https://github.com/awesome-dsh-plugin/dsh-find-plugin) 让助手按关键词和分类搜索目录，适合已经知道自己需要什么的情况。
- [reminder-dsh](https://github.com/KeS1Ke/reminder-dsh) 在 Windows x64 上接收任务完成与审批通知，适合长时间后台任务。

## 分类导航

以下链接直接打开在线目录的对应分类。想改变聊天窗口的配色，从主题与外观开始；想回看对话或找回上下文，先看会话与消息。

**整理工作区**

[UI 增强](https://awesome-dsh-plugin.com/zh/ui/) · [主题与外观](https://awesome-dsh-plugin.com/zh/theme/) · [会话与消息](https://awesome-dsh-plugin.com/zh/session/) · [记忆](https://awesome-dsh-plugin.com/zh/memory/)

**账号与消息**

[用量与计费](https://awesome-dsh-plugin.com/zh/usage/) · [模型与账号接入](https://awesome-dsh-plugin.com/zh/model/) · [身份与通信](https://awesome-dsh-plugin.com/zh/identity/) · [通知与集成](https://awesome-dsh-plugin.com/zh/notify/)

**扩展运行环境**

[工具与能力](https://awesome-dsh-plugin.com/zh/tools/) · [WSL 与 Windows 互操作](https://awesome-dsh-plugin.com/zh/wsl/) · [浏览器与网页](https://awesome-dsh-plugin.com/zh/browser/) · [开发与运行时](https://awesome-dsh-plugin.com/zh/dev/)

**处理多媒体**

[视觉与多模态](https://awesome-dsh-plugin.com/zh/vision/) · [语音与音频](https://awesome-dsh-plugin.com/zh/voice/) · [文档与渲染](https://awesome-dsh-plugin.com/zh/docs/)

**开发与协作**

[技能包](https://awesome-dsh-plugin.com/zh/skill/) · [工作流与自动化](https://awesome-dsh-plugin.com/zh/workflow/) · [Git 与代码评审](https://awesome-dsh-plugin.com/zh/git/) · [安全与权限](https://awesome-dsh-plugin.com/zh/security/)

**更多场景**

[AGI 架构探索](https://awesome-dsh-plugin.com/zh/agi/) · [远程与移动端](https://awesome-dsh-plugin.com/zh/remote/) · [插件市场与管理](https://awesome-dsh-plugin.com/zh/market/) · [娱乐](https://awesome-dsh-plugin.com/zh/fun/)

## 在客户端浏览

1. 使用 DSH 0.2.1 或更高版本，打开 **插件 → 发现 → 索引源**。
2. 添加下面的索引地址，再回到发现页按名称搜索。
3. 对照插件仓库确认目标客户端、所需权限和安装方式。

```text
https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
```

> 插件会以你的权限运行第三方代码。安装前请检查源码和维护记录，尤其留意文件访问、网络请求和命令执行。

## 常见问题

<details>
<summary><strong>为什么完整目录里有，客户端却搜不到？</strong></summary>

客户端索引覆盖已知版本的 npm 包。只在 GitHub 上发布的项目，请打开对应仓库查看安装方式。网页目录和本仓库快照也可能在不同时间更新。

</details>

<details>
<summary><strong>如何提交新插件？</strong></summary>

在 `package.json` 中声明 `dsh.bundle`，给仓库添加 `dsh-plugin` 主题标签。目录从插件数据生成，每个插件提交一份 YAML 文件，详见[投稿指南](contributing.md)。

</details>

---

[许可协议](LICENSE)
