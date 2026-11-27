<p align="center">
  <img src="build/icon.png" alt="AiderDesk" width="160" />
</p>
<h1 align="center">AiderDesk</h1>
<p align="center">
  <strong>Transparent, Steerable AI Orchestration for Professional Software Engineers.</strong>
</p>

<p align="center">
  <a href="https://aiderdesk.dev/docs"><img src="https://img.shields.io/badge/Docs-blue?logo=ReadTheDocs&logoColor=white" alt="Documentation" /></a>
  <a href="https://discord.com/invite/dyM3G9nTe4"><img src="https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/sponsors/magiksoft"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&logoColor=white" alt="Sponsor AiderDesk" /></a>
  <a href="https://deepwiki.com/magiksoft/aider-desk"><img src="https://img.shields.io/badge/Ask-DeepWiki-007ec6" alt="Ask DeepWiki" /></a>
  <a href="https://gitmcp.io/magiksoft/aider-desk"><img src="https://img.shields.io/endpoint?url=https://gitmcp.io/badge/magiksoft/aider-desk" alt="GitMCP" /></a>
</p>

<blockquote>
<p align="center">
  🤖 Not just a GUI for Aider — a complete orchestration layer.<br/>
  Steer AI behavior, review every change, isolate experiments, and extend everything.<br/>
  Your workflow. Your rules. Your codebase stays intact.
</p>
</blockquote>

---

## 🔭 Overview

AiderDesk is an open-source agentic platform that puts **you** back in the driver's seat of AI-assisted development.

Originally created as a graphical user interface for the powerful [Aider CLI](https://github.com/paul-gauthier/aider), it has evolved into a comprehensive orchestration layer — built for seasoned professionals who refuse to trade control for convenience.

**Three principles guide everything we build:**


| 🫧 Transparency                                                                                              | 🎛️ Control                                                                                                                                                              | 🤝 Flexibility                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| See every token, every context file, and every proposed change before it lands. Nothing happens in the dark. | The AI is a junior pair programmer, not an autopilot. Approve tools, authorize destructive actions, fork tasks, and surgically edit chat history to keep things on track. | Keep your IDE. Keep your terminal. Keep your Git workflow. AiderDesk slides in alongside your existing toolchain — no disruption, no lock-in. |

---

## 📥 Installation

1. Download the latest release for your OS from [Releases](https://github.com/magiksoft/aider-desk/releases).
2. Run the executable.

For additional installation options (npm, Docker, Homebrew, Scoop), see the [installation guide](https://aiderdesk.dev/docs).

---

## ✨ Key Features

- 📂 **Project & Task Management:** Manage multiple codebases simultaneously without losing your train of thought. AiderDesk organizes your environment into Projects (repositories) and breaks them down into individual Tasks (features/bugs). Switch between entirely different repositories and isolated workflows instantly from a unified dashboard.
- 🌳 **Git Worktrees:** Use isolated Git worktrees to work on multiple tasks simultaneously. Each task gets its own directory where the AI can experiment, refactor, and build without ever touching or breaking your active local branch. When ready, review the diffs and merge the worktree branch back into your main flow through AiderDesk's built-in merge workflow.
- 🔄 **Advanced Task & History Control:** Never let your AI get stuck in a bad context loop. Seamlessly **duplicate or fork tasks** to explore alternative implementation paths safely. Precisely curate the AI's memory by **deleting specific messages** from the chat history, ensuring the context window remains clean, relevant, and free of hallucinations.
- 🧠 **Smart Context & Memory Engine:** Powered by vector embeddings (LanceDB) and intelligent repository mapping, AiderDesk ensures the AI only loads the exact files it needs. Rely on semantic search across your codebase or explicitly pin documentation URLs and code symbols to force the AI's focus.
- 🔍 **Rich Review & Approval Gates:** Review every proposed change before it hits your disk. AiderDesk features a rich, compact diff viewer (side-by-side and unified modes) for line-by-line inspection. Configure strict tool approval gates requiring human authorization before the AI can execute shell commands or file operations.
- 🤖 **Subagents & Multi-Model Orchestration:** Delegate complex, multi-step problems to specialized subagents. Define Agent Profiles (e.g., "Strict Refactor Agent", "UI/UX Expert") with custom system prompts and boundaries. Seamlessly switch between OpenAI, Anthropic, Gemini, DeepSeek, Ollama, and 25+ other providers.

---

## 🧩 Extensibility: Make It Yours

AiderDesk is built to be deeply extended. We know that every enterprise and senior engineer has unique toolchains, build scripts, and workflows. The modular extension architecture allows you to inject custom logic directly into the AI's runtime and the platform's UI.

### Extensions

AiderDesk extensions go far beyond simple prompt tweaks. You can:

- **Hook into the Lifecycle:** Enforce project-specific linting or formatting by intercepting core events (`onTaskCreated`, `onPromptFinished`, `onToolCalled`, `onFileAdded`, and 30+ more).
- **Provide Custom Tools:** Write TypeScript functions (e.g., triggering an internal CI/CD pipeline) and expose them directly to the AI as callable tools.
- **Inject React Components:** Build custom UI widgets, sidebar panels, or inline live-preview renderers directly into the chat interface.

Browse [extension gallery](https://aiderdesk.dev/docs/extensions/extensions-gallery) or install via CLI:

```bash
npx @aiderdesk/extensions install
```

### Model Context Protocol (MCP)

Bring your own data. Connect AiderDesk to any standard MCP server to give your AI assistants secure, scoped access to external databases, enterprise APIs (Jira, Linear), or internal wikis. AiderDesk can also [expose itself as an MCP server](https://aiderdesk.dev/docs/integrations/aider-mcp-server) to other MCP-compatible clients like Claude Desktop or Cursor.

### Custom Commands & Skills

Inject your project-specific shell commands, linters, and test suites directly into the AI's toolkit, allowing it to autonomously verify its own work. Package reusable expertise into [Skills](https://aiderdesk.dev/docs/agent-mode/skills) that load on-demand with progressive disclosure — keeping token usage lean while giving the AI domain-specific knowledge when needed.

---

## 🛠️ Additional Capabilities

- **Integrated Terminal:** Run commands and view outputs directly within your task's isolated environment without leaving the app.
- **Cost & Usage Analytics:** Detailed, real-time dashboards tracking token consumption, model usage distribution, and cost breakdowns to prevent billing surprises.
- **Voice Control:** Native support for voice interactions using top-tier voice models for hands-free orchestration.
- **Local Data Privacy:** All chat history, task metadata, and settings are stored locally on your machine using a lightweight, fast local database — keeping your workspace data private and offline.
- **Customizable Aesthetics:** Built with React 19 and Tailwind CSS, featuring multiple beautiful dark and light themes.
- **REST API:** Integrate AiderDesk with external tools and workflows via a comprehensive REST API.
- **IDE Connector Plugins:** Sync context files automatically from [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/26313-aiderdesk-connector) or [VS Code](https://marketplace.visualstudio.com/items?itemName=hotovo-sk.aider-desk-connector).

> For the full list of capabilities, visit our [Documentation](https://aiderdesk.dev/docs).

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%" align="center"><img src="docs-site/docs/images/worktree-creation.gif" alt="Worktrees" /><br/>Git Worktrees</td>
    <td width="50%" align="center"><img src="docs-site/docs/images/diff-viewer-modes.gif" alt="Diff Review" /><br/>Advanced Task Management</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs-site/docs/images/model-library.png" alt="Model Library" /><br/>Model Library</td>
    <td width="50%" align="center"><img src="docs-site/docs/images/usage-dashboard-main.png" alt="Usage Dashboard" /><br/>Usage Dashboard</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs-site/docs/images/settings.gif" alt="Settings" /><br/>Settings</td>
    <td width="50%" align="center"><img src="docs-site/docs/images/extensions.gif" alt="Extensions" /><br/>Extensions</td>
  </tr>
</table>

---

## 🗺️ Feature Map

```mermaid
mindmap
  root((AiderDesk))
    Transparency
      Token Usage Dashboards
      Diff Review before apply
      Full message history control
      Local-first data storage
    Control
      Tool approval gates
      Duplicate & fork tasks
      Delete messages from history
      Custom agent profiles
    Flexibility
      Multi-project workspace
      Works alongside your IDE
      30+ LLM providers
      Keep your git workflow
    Intelligence
      Vector memory engine
      Semantic code search
      Skills on-demand loading
      Subagent delegation
    Extensibility
      MCP client & server
      React UI components
      Lifecycle hooks
      Custom shell commands
      35+ example extensions
```

---

## ❤️ Support AiderDesk

If AiderDesk makes your development workflow better, consider [sponsoring Magiksoft on GitHub](https://github.com/sponsors/magiksoft). Your support helps sustain ongoing development and maintenance.

Sponsorship is entirely optional. Reporting bugs, contributing code, sharing feedback, and spreading the word are valuable ways to support the project too.

---

## 🤝 Contributing

We welcome contributions from engineers who share our vision of transparent, steerable AI! Whether it's a bug fix, a new Extension, or a core feature enhancement, please check out our [Contributing Guidelines](CONTRIBUTING.md) to get started.

---

## ⭐ Star History

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs-site/static/img/star-history-dark.svg">
  <img src="docs-site/static/img/star-history-light.svg" alt="Star History Chart" />
</picture>

Thank you ❤️

---

## 📄 License

AiderDesk is released under the [Apache License 2.0](LICENSE).

## 最近更新






### 2026-11-28（24h 同步轮自动登记）

- **perf**（4 笔）：perf: add incremental settled-prefix scanning and Set allFiles lookup
- **chore**（3 笔）：chore: update extension install counts
- **feat**（2 笔）：feat: smart compact to a target below the threshold and fix JSON token estimation
- **fix**（2 笔）：fix: copy compaction checkpoints when forking or duplicating tasks
- **docs**（2 笔）：docs: updated star history
- 合计 13 笔提交（详见 git log --since='24 hours ago'）

### 2026-11-11

- chore: 自动同步更新 - 20261111 (huangzhouzixuan, 2 分钟前)
- chore: 自动同步更新 - 20261111 (huangzhouzixuan, 3 分钟前)
- chore: 自动同步更新 - 20261111 (huangzhouzixuan, 4 分钟前)
- docs: updated star history (github-actions[bot], 6 小时前)
- chore: added eslint-disable for react-compiler directive in SidebarGroupTree (wladimiiir, 16 小时前)
- style: updated undo context change button to primary color (wladimiiir, 16 小时前)
- feat: added copy branch name action to Git branch menus (wladimiiir, 16 小时前)
- chore: updated CHANGELOG (wladimiiir, 16 小时前)
- chore: moved OpenLLM provider entry to 0.92.0 release notes (wladimiiir, 17 小时前)
- fix: strip trailing slashes from LANGFUSE_HOST for OpenTelemetry export (Haris Farooq, 17 小时前)
- fix: load German strings in the main process (Ting Zhang, 17 小时前)
- fix: included year in task sidebar date groups for non-current years (wladimiiir, 19 小时前)
- perf: improved app focus responsiveness by limiting Git refreshes (wladimiiir, 17 小时前)
- feat: added OpenLLM provider (Jonathan, 17 小时前)
- chore: update extension install counts (GitHub Action, 21 小时前)
- docs: updated star history (github-actions[bot], 29 小时前)
- chore: update extension install counts (GitHub Action, 30 小时前)
- 文件更新: CHANGELOG.md
- 文件更新: README.md
- 文件更新: docs-site/static/img/.star-history.sig
- 文件更新: docs-site/static/img/star-history-dark.svg
- 文件更新: docs-site/static/img/star-history-light.svg
- 文件更新: docs-site/static/img/star-history.png
- 文件更新: electron.vite.config.ts
- 文件更新: llms.txt
- 文件更新: package-lock.json
- 文件更新: package.json
- 文件更新: packages/app/package.json
- 文件更新: packages/common/src/locales/it.json
- 文件更新: packages/extensions/extensions.json
- 文件更新: packages/extensions/extensions/cursor-sdk/__tests__/task.test.ts
- 文件更新: packages/extensions/extensions/cursor-sdk/index.ts
- 文件更新: packages/extensions/extensions/cursor-sdk/task.ts
- 文件更新: src/main/git/__tests__/git-manager.commit.test.ts
- 文件更新: src/main/git/__tests__/git-manager.restoreFile.test.ts
- 文件更新: src/main/git/__tests__/git-manager.updated-files.test.ts
- 文件更新: src/main/git/git-manager.ts

