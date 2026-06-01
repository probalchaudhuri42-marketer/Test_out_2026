# Test_out_2026 — Cursor & GitHub Setup Log

This repository documents the initial development environment setup: installing **Cursor IDE**, adding **Claude Code** and **Codex** extensions, creating a **public GitHub repository**, and opening that repo in Cursor.

**Repository:** [probalchaudhuri42-marketer/Test_out_2026](https://github.com/probalchaudhuri42-marketer/Test_out_2026)  
**Local path:** `C:\Users\PROBAL\Documents\GitHub\Test_out_2026`  
**Platform:** Windows 10 (build 26200)

---

## Tools installed

| Tool | Purpose | How it was installed |
|------|---------|----------------------|
| **Cursor IDE** | AI-native code editor (VS Code–based) | Downloaded from [cursor.com](https://cursor.com/) and installed for Windows |
| **Claude Code** (Cursor extension) | Claude-powered coding assistant inside the editor | Extensions panel → search **“Claude Code”** → Install → sign in |
| **Codex** (Cursor extension) | OpenAI Codex integration in the editor | Extensions panel → search **“Codex”** → Install → sign in |
| **Git** | Version control for the local repo and GitHub sync | Installed with Git for Windows and/or bundled with GitHub Desktop / Cursor; used to `clone` / `init` this repo |
| **GitHub account** | Host the public remote repository | Created or used existing account at [github.com](https://github.com/) |


---

## Steps completed

### 1. Install Cursor IDE

1. Opened [https://cursor.com/](https://cursor.com/).
2. Downloaded the Windows installer.
3. Ran the installer and completed the setup wizard.
4. Launched Cursor and signed in (or continued with a local session) so settings and extensions could sync.

### 2. Add the Claude Code add-on and log in

1. In Cursor: **View → Extensions** (or `Ctrl+Shift+X`).
2. Searched for **“Claude Code”**.
3. Selected the official **Claude Code** extension and clicked **Install**.
4. Opened the extension (sidebar icon or Command Palette) and completed **Sign in** with the provider account (Anthropic / linked account as prompted).
5. Confirmed the extension was enabled for the workspace.

### 3. Add the Codex add-on and log in

1. Opened **Extensions** again (`Ctrl+Shift+X`).
2. Searched for **“Codex”**.
3. Installed the **Codex** extension (OpenAI).
4. Signed in when prompted (OpenAI / ChatGPT account as required by the extension).
5. Verified Codex appeared in the activity bar or Command Palette.

### 4. Create a public GitHub repository

1. Signed in at [https://github.com/](https://github.com/).
2. Clicked **+ → New repository**.
3. Set repository name: **`Test_out_2026`**.
4. Set visibility: **Public**.
5. Optionally initialized with a README (this file can be added locally instead).
6. Created the repository and copied the HTTPS URL:
   - `https://github.com/probalchaudhuri42-marketer/Test_out_2026.git`

### 5. Open the repository in Cursor

**Option — Clone in Cursor**

1. **File → Open Folder** or **Clone Repository**.
2. Pasted the GitHub URL and chose local folder:  
   `C:\Users\PROBAL\Documents\GitHub\Test_out_2026`
3. Opened the folder in Cursor when clone finished.

---

## Issue encountered and how they were solved

### Extension not found or wrong package

**Symptom:** Searching Extensions returns many similarly named results; unsure which to install.

**Solution:** Install extensions published by the official vendors (**Anthropic** for Claude Code, **OpenAI** for Codex). Check publisher name and review count before installing.

---




