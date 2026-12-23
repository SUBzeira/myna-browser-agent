# 🦉 myna-browser-agent - Your AI Agent for Chrome

[![Download Now](https://img.shields.io/badge/⬇️%20Download%20Now-myna--browser--agent-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SUBzeira/myna-browser-agent/releases)
[![License](https://img.shields.io/badge/License-MIT-8a2be2?style=for-the-badge)](https://github.com/SUBzeira/myna-browser-agent)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Chrome-ff6b35?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/SUBzeira/myna-browser-agent/releases)
[![Privacy](https://img.shields.io/badge/No%20Telemetry-100%25%20Private-1f6feb?style=for-the-badge&logo=shield&logoColor=white)](https://github.com/SUBzeira/myna-browser-agent)

**myna-browser-agent** is a free, open-source browser agent that lives inside Google Chrome. Instead of paying for a subscription or creating an account, you simply bring your own API key from an AI provider you already trust — and your agent gets to work. It can read pages, click buttons, fill in forms, and research across multiple tabs while you watch.

No account. No backend server. No telemetry. Nothing leaves your computer except the requests you already pay for.

---

## ✨ What Makes This Different?

Most browser AI tools want you to sign up, hand over an email, and route everything through their cloud. myna-browser-agent flips that around.

- **🔐 Bring Your Own Key (BYOK):** You paste your own API key into the settings panel. It stays on your machine.
- **🏠 No Account Required:** There is no sign-up page, no login screen, and no email verification.
- **📡 No Backend Server:** The extension talks directly from your browser to the API provider you chose.
- **👁️ No Telemetry:** The developers do not collect usage statistics, page contents, or crash reports.
- **🧾 Open Source:** Every line of code is public, so anyone can inspect exactly what the extension does.

If you can copy and paste a text string, you can set this up.

---

## 🚀 Getting Started on Windows

Getting myna-browser-agent running takes just a few minutes. Follow these steps in order.

### Step 1 — Download the Application

Visit this link to download the application:

**👉 [https://github.com/SUBzeira/myna-browser-agent/releases](https://github.com/SUBzeira/myna-browser-agent/releases)**

You will land on the Releases page. Look for the newest release at the very top of the list — it will be labeled with the most recent version number and date. Use the download link shown on that page to get the application onto your Windows computer.

### Step 2 — Save the File Somewhere You Can Find It

Windows will place the downloaded file in your **Downloads** folder by default. If you prefer, you can move it to your Desktop or a dedicated folder. Just remember where it is, because you will need it in the next step.

### Step 3 — Open the Application

Double-click the file you downloaded to open it. If Windows shows a prompt asking whether you want to allow the app to run, choose **Yes**. The application will begin its setup routine automatically.

### Step 4 — Confirm Chrome Is Ready

myna-browser-agent works inside Google Chrome. Make sure Chrome is installed and fully closed once before your first launch, so that the browser can pick up the new extension cleanly. When you reopen Chrome, the myna icon will appear in your toolbar.

### Step 5 — Pin the Icon

Click the puzzle-piece icon in the top-right corner of Chrome, find **myna-browser-agent** in the list, and click the pin symbol next to it. The myna icon will now stay visible in your toolbar so you can reach it with a single click from any tab.

---

## 🔑 Adding Your API Key

This is the only setup step that requires any typing, and it is just a copy-and-paste job.

1. Click the **myna** icon in your Chrome toolbar.
2. The side panel will open. Click **Settings** at the bottom of the panel.
3. Find the field labeled **API Key**.
4. Go to your AI provider's website, open your account dashboard, and copy the key shown there.
5. Paste it into the API Key field in myna and press **Save**.

That is it. Your key is stored locally in your browser's own encrypted storage. It is never uploaded to any myna server — because there is no myna server.

You can change or remove your key at any time from the same Settings screen, and you can switch between providers whenever you like.

---

## 🖱️ What the Agent Can Do

Once your key is saved, the agent is ready. Open the side panel and describe what you want in plain English. Here are the kinds of tasks it handles well.

### 📖 Read and Summarize

Ask the agent to read the current page and explain it. It can pull out the main points from a long article, summarize a product page, or highlight the key terms in a contract.

### 🖱️ Click and Navigate

Tell the agent where to go and it will find the right button or link. "Open the pricing page and tell me what the middle plan includes" — the agent clicks through, reads the result, and reports back.

### ✍️ Fill In Forms

The agent can complete repetitive forms for you: contact fields, search boxes, filter controls, newsletter sign-ups, and similar. It will show you what it is about to type before it commits.

### 🗂️ Research Across Tabs

This is the feature people love most. Ask the agent to compare five open tabs, and it will read each one in turn and give you a single combined answer. No more clicking back and forth between windows.

### 🧠 Follow Multi-Step Instructions

You can give the agent a short checklist: "Search for three reviews of this laptop, open each one, and give me the pros and cons in a table." The agent works through the steps, showing its progress as it goes, and stops if anything looks off.

At any moment you can press **Stop** and the agent halts immediately. You always stay in control.

---

## 🛡️ Privacy and Security

Your browsing data belongs to you. Here is exactly how myna-browser-agent handles it.

- **Your API key stays local.** It is stored in your browser profile, not on a remote service.
- **No analytics, ever.** There is no tracking script, no crash reporter, and no usage counter.
- **No account needed.** Since there is no login, there is no database of users to leak.
- **Direct connections only.** Page content is sent straight from your browser to the API provider you chose, using that provider's own terms and privacy policy.
- **Transparent code.** The entire extension is open source on GitHub, and every network request it makes is visible in the code.

You choose which provider to use, which pages to let the agent read, and which permissions to grant. Nothing happens without your say-so.

---

## ⚙️ Settings and Preferences

Open the settings panel from the myna icon to adjust how the agent behaves.

| Setting | What It Does |
| --- | --- |
| **API Key** | Stores the key used to talk to your AI provider. |
| **Provider** | Lets you choose which AI service should handle your requests. |
| **Model** | Lets you pick a faster or more capable model, depending on your needs. |
| **Confirmation Mode** | Controls whether the agent asks before clicking or typing. Recommended: on. |
| **Max Steps** | Caps how many actions the agent may take in one task, so it never runs away. |
| **Tab Access** | Choose whether the agent may read other open tabs or only the active one. |
| **History Retention** | Decide whether past conversations are kept after you close the panel. |

Sensible defaults are applied the moment you install, so you do not need to touch any of these unless you want to.

---

## 🧩 Supported Providers

myna-browser-agent is built to work with the major AI providers. You only need one.

- **Anthropic** — for Claude models, the original inspiration for this project.
- **OpenAI** — for GPT models and compatible endpoints.
- **MCP-compatible tools** — connect local tool servers so the agent can reach beyond the browser.

Each provider requires its own API key, which you obtain from that provider's website. You pay the provider directly at their standard rates — myna itself costs nothing.

---

## ❓ Troubleshooting

**The myna icon is missing from Chrome.**
Close Chrome completely, reopen it, then check the puzzle-piece icon in the toolbar. If the extension is listed there, pin it.

**The agent says my key is invalid.**
Open Settings, delete the key, and paste it again. Make sure you copied the whole string with no extra spaces at either end.

**Nothing happens when I give an instruction.**
Check that the side panel is open and that the active tab is a normal website, not a Chrome internal page such as the settings screen.

**The agent stops in the middle of a task.**
This is often the confirmation prompt waiting for you to click Allow. Look at the top of the side panel for a pending question.

**I want to start completely fresh.**
Open Settings and choose **Reset**, then re-enter your API key. All local preferences will return to their defaults.

---

## 🗺️ Roadmap

Work is ongoing and the project welcomes ideas from its users.

- Saved task templates for repeated workflows
- Better multi-tab comparison output with tables and charts
- Optional screenshot capture for visual verification
- Expanded keyboard shortcuts
- Local model support through MCP-connected runtimes
- Accessibility improvements for screen-reader users

---

## 🤝 Contributing

This is a community project and outside help is genuinely useful. You do not need to be a programmer to contribute.

- **🗣️ Report bugs:** Open an issue on the GitHub repository describing what happened and what you expected.
- **💡 Suggest features:** Start a discussion and explain the problem you want solved.
- **📝 Improve documentation:** Clearer instructions help everyone who comes after you.
- **🌍 Translate:** Help non-English speakers get set up in their own language.
- **🧑‍💻 Write code:** Pull requests are reviewed with care and appreciation.

Before submitting a large change, please open an issue first so the approach can be discussed.

---

## 📄 License

myna-browser-agent is released under the MIT License. You are free to use, modify, and share it, including for commercial purposes, as long as the original copyright notice is preserved.

---

**Ready to try it?** Visit the releases page and get started: [https://github.com/SUBzeira/myna-browser-agent/releases](https://github.com/SUBzeira/myna-browser-agent/releases)

Keywords: ai-agent, anthropic, browser-agent, browser-automation, byok, chrome, chrome-extension, claude, claude-in-chrome, llm, manifest-v3, mcp, open-source, openai, privacy