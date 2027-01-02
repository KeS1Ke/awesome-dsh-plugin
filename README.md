# Awesome DeepSeek Harness Plugins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** · [Simplified Chinese](README.zh-CN.md)

> Community plugins for DeepSeek Harness, from interface customization and session management to developer tools and automation.

**[Search plugins](https://awesome-dsh-plugin.com/)** · [Full catalog](CATALOG.md) · [Submission guide](contributing.md)

## Where to start

| Goal | Categories to explore |
| --- | --- |
| Change the sidebar, layout, or colors | UI Enhancements, Themes & Appearance |
| Navigate long conversations and retain context | Sessions & Messages, Memory |
| Review branches or automate repeated tasks | Git & Code Review, Workflow & Automation |
| Monitor quotas and get completion alerts | Usage & Billing, Notifications & Integrations |
| Inspect permissions and runtime behavior | Security & Permissions, Development & Runtime |

The catalog has 23 categories. Use the web directory for search or open the full catalog for the snapshot stored in this repository.

## Browse in DeepSeek Harness

In DSH 0.2.1 or later, open **Plugins → Discover → Index sources** and add this URL.

```text
https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json
```

The index covers npm packages with known versions. For GitHub-only entries, open the repository from the full catalog and follow the author’s installation instructions.

## Submit a plugin

Declare `dsh.bundle` in `package.json` and add the `dsh-plugin` repository topic. Submit one YAML file per plugin using the [submission guide](contributing.md).

> Plugins run third-party code with your permissions. Review the source and permissions before installing.

[License](LICENSE)
