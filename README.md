<div align="center">

  <img src="https://img.shields.io/badge/Lif-Link%20Issue%20Finder-16A34A?style=for-the-badge&logo=leaf&logoColor=white" alt="Lif Badge" />
  <img src="https://img.shields.io/badge/Hosting-GitHub%20Pages-111111?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Pages" />
  <img src="https://img.shields.io/badge/Architecture-Zero--Backend%20Static-15803D?style=for-the-badge" alt="Zero Backend" />

  <h1>🌿 Lif — Link Issue Finder</h1>
  <p>
    <strong>An instant, zero-backend troubleshooting knowledge base &amp; live GitHub-synced Admin CMS built for customer support teams.</strong>
  </p>

  <p>
    <a href="#-key-features">Key Features</a> •
    <a href="#-project-structure">Project Structure</a> •
    <a href="#-quick-start--github-pages-setup">GitHub Pages Setup</a> •
    <a href="#-using-the-built-in-admin-panel">Admin Panel Guide</a> •
    <a href="#-keyboard-shortcuts">Shortcuts</a>
  </p>

</div>

---

## 📖 Overview

**Lif (Link Issue Finder)** is a fast, single-file web application designed to help support agents diagnose and resolve member issues in seconds—covering **Links & Browser errors**, **Mobile & Smart TV App issues**, and **Account, Attendance & Bot workflows**.

Built to run **100% statically on GitHub Pages**, Lif requires zero servers or databases while still providing a **full-page Admin Panel** that commits issue updates and screenshot uploads directly to your GitHub repository.

---

## ✨ Key Features

### ⚡ For Support Agents
* **Sub-Millisecond Instant Search:** Filter across issue titles, symptoms, error codes, and `/` shortcuts in real time with highlighted search matches.
* **One-Click `/` Shortcut Copying:** Tap any green `/` shortcut pill (e.g., `/DNS`, `/Clear cache`, `/Restricted Mode`, `/MI issue`, `/Cast icon issue`) to copy it immediately to your clipboard.
* **Multi-Option Resolution Tabs:** Clean left/right option tabs for multi-path issues (such as `/DNS` vs. `/Clear cache & /Site issue`).
* **Interactive Screenshot Lightbox:** View single or multi-image visual references with a built-in carousel and automatic fallback previews.
* **Agent SOP Handbook:** Quick-access modal containing the standard 6-step troubleshooting workflow and a clickable directory of all `/` shortcuts.
* **Mobile-First Responsive Design:** Adaptive split-pane workspace on desktop and smooth bottom-sheet modals on mobile devices.

### 🛠️ For Admins & Team Leads
* **Full-Page Admin CMS (`#admin`):** Add, edit, renumber, or delete issues in a visual interface matching the live page layout.
* **Direct Multi-Screenshot Upload:** Upload one or multiple screenshots directly from your device—filenames are automatically formatted to recommended naming conventions (while remaining editable) and pushed straight into `images/`.
* **1-Click Live GitHub Publishing:** Commits changes to `issues.json` and uploads new images via the official GitHub REST API.
* **Client-Side Credential Security:** GitHub credentials and Personal Access Tokens are stored strictly in the admin's local browser (`localStorage`) and are **never** written to any repository file.

---

## 📁 Project Structure

```text
├── index.html        # Complete Lif application (UI, search engine, modals & Admin CMS)
├── issues.json       # Live issue database (auto-created/updated when publishing from Admin)
├── images/           # Reference screenshots for issues (auto-populated via Admin uploads)
└── README.md         # Project documentation
```

---

## 🚀 Quick Start & GitHub Pages Setup

1. **Upload `index.html`:** Place `index.html` in the root directory of your GitHub repository.
2. **Enable GitHub Pages:**
   * Go to your repository **Settings → Pages**.
   * Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   * Select `main` (or `master`) and `/ (root)`, then click **Save**.
3. **Go Live:** Your site will be live within ~60 seconds at:
   ```text
   https://<your-username>.github.io/<your-repo-name>/
   ```

---

## 🔐 Using the Built-In Admin Panel

Lif includes a built-in Admin Panel accessible via the **Admin** button in the top-right header (or by appending `#admin` to your live URL).

### 1. Generate a Fine-Grained Personal Access Token (PAT)
To keep your account secure, generate a **Fine-Grained Token** on GitHub:
1. Navigate to **GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens**.
2. Click **Generate new token**.
3. Under **Repository access**, select **Only select repositories** and choose your Lif repository.
4. Under **Repository permissions**, set **Contents** to **Read and write** (leave all other permissions as *No access*).
5. Copy the generated token (`github_pat_...`).

### 2. First-Time Connection
1. Open the **Admin** panel on your live Lif webpage.
2. Enter your **GitHub Username**, **Repository Name**, and **Fine-Grained PAT**.
3. Click **Connect & Open Admin Panel**. Your browser verifies access and remembers your session for future visits.

### 3. Editing & Publishing Live
* Select any existing issue on the left to edit its steps, shortcuts, escalation rule, or screenshots—or click **+ Add New Issue**.
* Click **Save Changes** to update your draft, then click **Publish Live to GitHub** in the top bar to push `issues.json` and any uploaded images live.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `/` | Focus the search bar instantly from anywhere on the page |
| `Esc` | Close active screenshot lightbox, SOP modal, or mobile issue drawer |

---

## 🛠️ Tech Stack

* **HTML5 & Vanilla JavaScript (ES6+)** — Zero build steps, zero runtime dependencies
* **Tailwind CSS (CDN)** — Responsive utility styling
* **Inter & JetBrains Mono** — Clean UI typography and monospace `/` shortcut badges
* **GitHub REST API** — Static CMS persistence via `issues.json` and `images/`

---

<div align="center">
  <sub>Made with love by the <strong>Link &amp; Bug Team</strong></sub>
</div>