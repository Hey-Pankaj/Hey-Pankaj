<!-- ========================================================================= -->
<!-- HEY-PANKAJ · DAILY QUEST SYSTEM LOG (INTERACTIVE MISSION CONSOLE)         -->
<!-- ========================================================================= -->

<div align="center">

<p align="left">
  <a href="README.md">
    <img src="https://img.shields.io/badge/%E2%86%90_Back_to-Shadow_Monarch_Profile-38BDF8?style=for-the-badge&labelColor=080808" alt="Back to Shadow Monarch Profile"/>
  </a>
</p>

<p align="center">
  <img src="svgs/daily-quest-banner.svg" width="860" alt="System Notification — Daily Quest Directive"/>
</p>

<h1>TODAY'S DAILY QUEST — CHROME EXTENSION AWAKENING</h1>

<p align="center">
  <img src="svgs/rank-badge-e-daily.svg" width="286" alt="E-RANK Daily Quest Active"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Date-02_Dec_2026-475569?style=for-the-badge&labelColor=080808" alt="Quest Date: 02 December 2026"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Category-Web_Development-0284C7?style=for-the-badge&labelColor=080808" alt="Category: Web Development"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Rank-E--Rank_(Beginner)-6D28D9?style=for-the-badge&labelColor=080808" alt="Assigned Rank: E-Rank (Beginner)"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Status-ACTIVE-10B981?style=for-the-badge&labelColor=080808" alt="Status: ACTIVE"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Duration-2%E2%80%933_Hours-7C3AED?style=for-the-badge&labelColor=080808" alt="Estimated Duration: 2–3 Hours"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Reward-%2B100_XP-A855F7?style=for-the-badge&labelColor=080808" alt="XP Reward: +100 XP"/>
</p>

</div>

---

## `[ 01 ] · MISSION BRIEFING & PARAMETERS`

<table align="center" width="100%">
<tr>
<td width="50%" valign="top">

- **Quest Name:** Chrome Extension Awakening
- **Date:** 02 December 2026
- **Category:** Web Development
- **Primary Objective:** Learn how to develop Google Chrome Extensions using Manifest V3.

</td>
<td width="50%" valign="top">

- **Assigned Rank:** `E-Rank` (`Beginner`)
- **Status:** `ACTIVE`
- **Estimated Duration:** `2–3 Hours`
- **XP Reward:** `+100 XP`

</td>
</tr>
</table>

> **Rank Progression Protocol:** Today's Chrome Extension learning quest is classified as **`E-Rank`** *(Beginner learning quest)*. Hunter Rank reflects demonstrated technical difficulty and implementation depth (`E` → `D` → `C` → `B` → `A` → `S`), never raw XP accumulation.

---

## `[ 02 ] · QUEST OBJECTIVES CHECKLIST & INTERACTIVE LAUNCHERS`

<p>
  Use the interactive modules below while executing each stage, or launch a live clickable GitHub tracker / web editor to check off completed objectives in real time:
</p>

<p align="center">
  <a href="https://github.com/Hey-Pankaj/Hey-Pankaj/issues/new?title=%5BE-Rank%20Daily%20Quest%5D%20Chrome%20Extension%20Awakening%20(02%20Dec%202026)&body=%23%23%20Daily%20Quest%20Tracker%20%E2%80%94%2002%20December%202026%0A-%20**Rank%3A**%20E-Rank%20(Beginner)%0A-%20**Reward%3A**%20%2B100%20XP%0A-%20**Duration%3A**%202%E2%80%933%20Hours%0A%0A%23%23%23%20Objectives%0A-%20%5B%20%5D%20Understand%20Chrome%20Extension%20architecture.%0A-%20%5B%20%5D%20Learn%20Manifest%20V3%20and%20configure%20manifest.json.%0A-%20%5B%20%5D%20Understand%20popup%20UI%2C%20background%20service%20workers%20and%20content%20scripts.%0A-%20%5B%20%5D%20Build%20a%20basic%20functional%20Chrome%20Extension.%0A-%20%5B%20%5D%20Load%2C%20test%20and%20debug%20the%20extension%20in%20Google%20Chrome." target="_blank">
    <img src="https://img.shields.io/badge/Launch-Live_Clickable_Quest_Tracker-7C3AED?style=for-the-badge&logo=github&logoColor=white&labelColor=080808" alt="Launch Live Clickable Quest Issue Tracker"/>
  </a>
  &nbsp;
  <a href="https://github.com/Hey-Pankaj/Hey-Pankaj/edit/main/DAILY_QUEST.md" target="_blank">
    <img src="https://img.shields.io/badge/Edit-Check_Off_%26_Commit_Progress-0284C7?style=for-the-badge&logo=git&logoColor=white&labelColor=080808" alt="Edit and Check Off Progress on GitHub"/>
  </a>
</p>

### Master Mission Checklist

- [ ] Understand Chrome Extension architecture.
- [ ] Learn Manifest V3 and configure `manifest.json`.
- [ ] Understand popup UI, background service workers and content scripts.
- [ ] Build a basic functional Chrome Extension.
- [ ] Load, test and debug the extension in Google Chrome.

---

## `[ 03 ] · INTERACTIVE QUEST TRAINING MODULES (CLICK EACH TO EXPAND)`

<details>
<summary><b>▸ MODULE 01 — Understand Chrome Extension Architecture</b> <i>(Click to expand briefing)</i></summary>

- **Core Concept**: Understand the isolated execution contexts of a Chrome Extension:
  1. **Manifest (`manifest.json`)**: Metadata, permissions, and entry points.
  2. **Extension Pages (`popup.html` / `options.html`)**: Standard HTML/CSS/JS running in the extension origin.
  3. **Service Worker (`background.js`)**: Event-driven background script replacing MV2 persistent background pages.
  4. **Content Scripts (`content.js`)**: Isolated JS/CSS injected into matching host web pages with DOM access.
- **Verification Check**: Can you explain message passing (`chrome.runtime.sendMessage` / `onMessage`) between content scripts, popup UI, and the background service worker?

</details>

<details>
<summary><b>▸ MODULE 02 — Learn Manifest V3 &amp; Configure <code>manifest.json</code></b> <i>(Click to expand config template)</i></summary>

Minimum valid **Manifest V3** starter structure:

```json
{
  "manifest_version": 3,
  "name": "Shadow Quest Extension",
  "version": "1.0.0",
  "description": "First Manifest V3 Chrome Extension",
  "action": {
    "default_popup": "popup.html",
    "default_title": "Open Quest Popup"
  },
  "permissions": ["storage", "activeTab"],
  "background": {
    "service_worker": "background.js"
  },
  "content_scripts": [
    {
      "matches": ["https://*/*"],
      "js": ["content.js"]
    }
  ]
}
```

- **Key MV3 Shifts**: Uses `"manifest_version": 3`, `"action"` instead of `"browser_action"`, event-driven `"service_worker"`, and host permissions separated into `"host_permissions"`.

</details>

<details>
<summary><b>▸ MODULE 03 — Popup UI, Background Service Workers &amp; Content Scripts</b> <i>(Click to expand wiring guide)</i></summary>

- **Popup UI (`popup.html` + `popup.js`)**: Lightweight interactive menu triggered from the toolbar icon (`chrome.action`); ideal for user toggles, inputs, and displaying extension state.
- **Background Service Worker (`background.js`)**: Ephemeral lifecycle—wakes on `chrome.runtime.onInstalled`, tab events, or alarms (`chrome.alarms`), then suspends when idle. Always persist state in `chrome.storage.local` rather than global variables.
- **Content Script (`content.js`)**: Reads/modifies the active webpage DOM safely without colliding with page scripts, communicating via `chrome.runtime.sendMessage`.

</details>

<details>
<summary><b>▸ MODULE 04 — Build a Basic Functional Chrome Extension</b> <i>(Click to expand mini-build checklist)</i></summary>

Recommended minimal folder layout:

```text
chrome-extension-awakening/
├── manifest.json
├── popup.html
├── popup.css
├── popup.js
├── background.js
└── content.js
```

- **Target Deliverable**: A working unpacked extension where clicking the toolbar popup reads or modifies the active tab or persists a counter/note via `chrome.storage.local`.

</details>

<details>
<summary><b>▸ MODULE 05 — Load, Test &amp; Debug in Google Chrome</b> <i>(Click to expand debugging steps)</i></summary>

1. Open `chrome://extensions` in Google Chrome.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select your extension project directory.
4. Inspect each execution context independently:
   - **Popup**: Right-click extension popup → **Inspect**
   - **Service Worker**: Click **Inspect views: service worker** on the extension card
   - **Content Script**: Open regular tab **DevTools → Console** and switch context dropdown to your extension name
5. Click the **Reload (`↻`)** icon on the extension card after edits and verify zero warnings/errors in the **Errors** panel.

</details>

---

## `[ 04 ] · HUNTER RANK ASSESSMENT MATRIX`

| Rank | Quest Tier | Meaning |
|---|---|---|
| **`E-Rank`** *(Active Today)* | Beginner Learning | Core architecture understanding & first guided prototype |
| **`D-Rank`** | Practical Build | Basic working implementation shipped independently |
| **`C-Rank`** | Standalone Project | Complete self-built tool or utility project |
| **`B-Rank`** | Engineering Challenge | Full-stack / vision integration with persistent DB & auth |
| **`A-Rank`** | Production System | Real-world deployment, transactions, reliability & UX polish |
| **`S-Rank`** | Advanced Systems | High-concurrency distributed architectures & scalable infra |

---

<div align="center">

<p>
  <a href="README.md">
    <img src="https://img.shields.io/badge/%E2%86%90_Return_to-Hey--Pankaj_Profile-7C3AED?style=for-the-badge&logo=github&logoColor=white&labelColor=080808" alt="Return to Hey-Pankaj Profile"/>
  </a>
</p>

<sub><i>Daily Quest Log · Shadow Monarch System · Ready for Easy Future Updates</i></sub>

</div>
