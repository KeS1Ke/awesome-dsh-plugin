<h1 align="center">Awesome DeepSeek Harness Plugins</h1>

<p align="center">
  <strong>Browse DeepSeek Harness plugins by task, then check the source before installing.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DSH-505eca" alt="DSH" />
  <img src="https://img.shields.io/badge/23%20categories-29805a" alt="23 categories" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/CC0--1.0-555" alt="CC0-1.0" /></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">Simplified Chinese</a>
</p>

<p align="center">
  <a href="#starting-points">Starting points</a> · <a href="#categories">Categories</a> · <a href="#browse-in-dsh">Browse in DSH</a> · <a href="#faq">FAQ</a>
</p>

<p align="center"><a href="https://awesome-dsh-plugin.com/">Search online</a> · <a href="CATALOG.md">Full catalog</a> · <a href="contributing.md">Submission guide</a></p>

## Starting points

Browse inside DSH, search from a conversation or get an alert when a task finishes. Each link opens the project's source and installation instructions.

- [dsh-market](https://github.com/dsh-market/dsh-market) adds a marketplace to Settings for browsing plugins by category.
- [dsh-find-plugin](https://github.com/awesome-dsh-plugin/dsh-find-plugin) lets an agent search this directory by keyword or category from a conversation.
- [reminder-dsh](https://github.com/KeS1Ke/reminder-dsh) delivers task completion and approval notifications on Windows x64 while you work elsewhere.

## Categories

These links open the live directory by category. Start with themes for colors and layout, or explore sessions and memory to revisit earlier work.

**Workspace**

[UI Enhancements](https://awesome-dsh-plugin.com/ui/) · [Themes & Appearance](https://awesome-dsh-plugin.com/theme/) · [Sessions & Messages](https://awesome-dsh-plugin.com/session/) · [Memory](https://awesome-dsh-plugin.com/memory/)

**Accounts and alerts**

[Usage & Billing](https://awesome-dsh-plugin.com/usage/) · [Models & Providers](https://awesome-dsh-plugin.com/model/) · [Identity & Communication](https://awesome-dsh-plugin.com/identity/) · [Notifications & Integrations](https://awesome-dsh-plugin.com/notify/)

**Runtime**

[Tools & Capabilities](https://awesome-dsh-plugin.com/tools/) · [WSL & Windows Interop](https://awesome-dsh-plugin.com/wsl/) · [Browser & Web](https://awesome-dsh-plugin.com/browser/) · [Development & Runtime](https://awesome-dsh-plugin.com/dev/)

**Media**

[Vision & Multimodal](https://awesome-dsh-plugin.com/vision/) · [Voice & Audio](https://awesome-dsh-plugin.com/voice/) · [Docs & Rendering](https://awesome-dsh-plugin.com/docs/)

**Development**

[Skills](https://awesome-dsh-plugin.com/skill/) · [Workflow & Automation](https://awesome-dsh-plugin.com/workflow/) · [Git & Code Review](https://awesome-dsh-plugin.com/git/) · [Security & Permissions](https://awesome-dsh-plugin.com/security/)

**Explore**

[AGI Architecture Exploration](https://awesome-dsh-plugin.com/agi/) · [Remote & Mobile](https://awesome-dsh-plugin.com/remote/) · [Plugin Markets & Managers](https://awesome-dsh-plugin.com/market/) · [Just for Fun](https://awesome-dsh-plugin.com/fun/)

## Browse in DSH

1. In DSH 0.2.1 or later, open **Plugins → Discover → Index sources**.
2. Add the URL below and return to Discover to search by name.
3. Check the source repository for supported clients, permissions and installation instructions.

```text
https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
```

> Plugins run third-party code with your permissions. Review the source and maintenance history, especially file access, network requests and command execution.

## FAQ

<details>
<summary><strong>Why is a catalog entry missing from Discover?</strong></summary>

The client index covers npm packages with known versions. For GitHub-only plugins, follow the repository's installation instructions. The web directory and this snapshot can also update at different times.

</details>

<details>
<summary><strong>How do I submit a plugin?</strong></summary>

Declare `dsh.bundle` in `package.json` and add the `dsh-plugin` repository topic. The catalog is generated from plugin records. Submit one YAML file per plugin using the [submission guide](contributing.md).

</details>

---

[License](LICENSE)
