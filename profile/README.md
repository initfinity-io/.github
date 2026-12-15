# ♾️ Initfinity

[![Launch Initfinity](https://img.shields.io/badge/launch-initfinity-blue?style=for-the-badge)](https://initfinity.io)

[![Site Status](https://img.shields.io/website?url=https%3A%2F%2Finitfinity.io)](https://initfinity.io)
[![Reddit](https://img.shields.io/reddit/subreddit-subscribers/initfinity?style=flat&logo=reddit&logoColor=white&label=r/initfinity)](https://www.reddit.com/r/initfinity)

> Operated by Universal Syntax, LLC

Automation you can see, run, and ship.

Initfinity is a local-first workspace for building, running, and shipping automations, visually or as code, by you or your AI agents. Connect blocks, add code when you need it. There are many workflow builders, but Initfinity is built to be more geared toward power users and developers.

> **Free & browser-based.** No installation, no account required — just open [initfinity.io](https://initfinity.io) and start building. Your workflows, files, and credentials all live locally in your browser. Optional cloud features like AI generation and chat, Hosted Flows, and AI Agents require a free account.

---

## What Can You Do With Initfinity?

Initfinity is built for anyone who wants to automate tasks, process data, or build intelligent workflows - all through a visual, drag-and-drop interface. Whether you're automating repetitive work, integrating with AI, or processing data from the web, Initfinity gives you the tools to do it without writing a single line of code. If you need more power, you're able to use both Javascript and Python code directly in the browser for custom nodes.

---

## Key Features

### Drag-and-Drop Workflow Builder

Design workflows visually by placing and connecting nodes on an infinite canvas. See your data flow in real-time as you build.

Customize the look of your canvas with **Decorators**: place text labels, emojis, images, pins, shapes, and dividers directly on the canvas to annotate and organize your workflow visually. Each decorator is resizable and independently styled.

### AI-Powered Flow Generation & Editing

Don't know where to start? Describe what you want to build in plain language and let AI generate the entire workflow for you. You can also ask AI to modify or extend an existing flow, making iteration fast and intuitive.

### Fast, Parallel Execution

Initfinity runs independent nodes at the same time, in Web Workers, so heavy work does not freeze the editor.

### 100+ Built-In Nodes

Choose from a large library of pre-built building blocks:

- **Logic & Control:** Make decisions, set conditions, loop through data, and trigger actions on a schedule.
- **Data Processing:** Filter arrays, merge objects, parse CSV files, and navigate complex JSON data.
- **Web & Storage:** Fetch data from any website or API, read/write files, and interact with your browser's local storage.
- **AI Integration:** Connect directly to LLM models for intelligent, AI-powered workflows.
- **Utilities:** Work with text, numbers, images, regex, and more.

### Built-In File System

Save, organize, and manage your workflows (`.flow` files) and custom nodes (`.node` files) directly within the app with no external tools needed. Create folders, rename files, and switch between projects without ever leaving Initfinity. Every save is backed by a built-in **git repository**, giving you a full version history of your work so you can always roll back to an earlier state.

### Credential Manager

Store API keys and sensitive credentials securely in the built-in Credential Manager, secured with Passkeys. Reference them in your workflows without exposing secrets in your flow files.

### P2P Collaboration

Work with others in real time using Initfinity's peer-to-peer collaboration features. Share your canvas with teammates and build together with no account or server setup required.

### 3D Mode

Switch to 3D mode for a stunning spatial view of your workflow graph. Explore your flows from new angles and get a fresh perspective on complex node structures.

### Notes

Keep your ideas close with the built-in **Notes** panel: a full markdown note editor with tagging, search, and version history. Jot down requirements, document your workflows, or keep a scratchpad, all without leaving the app.

### Jukebox

Set the mood while you build. The built-in Jukebox lets you play background music directly within the app, so you can stay in the zone without switching windows. Choose from ambient scenes, internet radio, or a custom URL.

### Hosted Flows

Take your workflows beyond the browser. **Hosted Flows** let you deploy any flow to Initfinity's cloud backend so it runs on demand — no browser tab required. Each hosted flow gets a unique webhook URL you can call from any external service, script, or scheduler. You can also trigger by **Label** for specific sub-flows. Execution history is recorded so you can audit every run, inspect inputs and outputs, and debug failures after the fact. Credentials promoted to hosted storage are re-encrypted at rest on the server, so your secrets never travel in plaintext.

### AI Agents

Build multi-step autonomous agents directly inside your flows. The **Agent Run** node sends a message to a server-side AI agent that can reason across multiple steps, call tools, and return structured results — all without leaving your workflow. Agents support persistent **thread IDs** so you can continue conversations across runs. If an agent needs human input mid-task, it can pause and emit an **Interrupt** that your flow can catch, respond to with the **Agent Resume** node, and continue from where it left off. The **Agent Status** node lets you poll a running thread at any time for non-blocking pipelines.

### Customizable

Choose the theme that works best for you, with a sleek design that looks great on any screen. Customize the canvas background and sound effects for an even more bespoke experience.

---

## Debug & Troubleshoot

Initfinity includes a built-in **Debug Panel** with node execution logs, state inspection, and more so you can see exactly what's happening at every step of your workflow. A built-in **terminal** gives advanced users direct access to the underlying environment for deeper inspection and control.

---

## How to Get Started

1. Visit [Initfinity](https://initfinity.io) in your browser with no installation required.
2. Select nodes from the toolbar to add to the canvas.
3. Connect node outputs to inputs to define your data flow.
4. Configure each node using its settings panel.
5. Press **Run** and watch your workflow execute.

---

## Node Categories at a Glance

| Category | What It Does |
| :--- | :--- |
| **Basic** | Input text, numbers, toggles, and notes |
| **Logic** | Compare values, branch on conditions, gate signals |
| **Looping** | Repeat actions, run on intervals, count iterations |
| **Data** | Transform and filter JSON, arrays, objects, and CSV |
| **Web & IO** | Fetch URLs, read/write files, use clipboard and local storage |
| **AI** | Generate text with LLM models |
| **Advanced** | Run custom JavaScript, store key-value pairs, execute JSON path queries |

---

## Privacy & Data

Your workflows run entirely in your browser. No data is sent to any server unless your workflow explicitly fetches a URL or calls an external API (like OpenAI). Your files are stored locally in your browser.

---

## License

Initfinity is free to use at [initfinity.io](https://initfinity.io) but is proprietary software owned by Magos Holdings, LLC and operated under license by Universal Syntax, LLC; all rights reserved. See [LICENSE](LICENSE) and the [Terms of Service](https://initfinity.io/terms). Third-party component licenses are listed in [THIRDPARTY-NOTICES.txt](THIRDPARTY-NOTICES.txt).
