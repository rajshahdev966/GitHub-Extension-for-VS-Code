# GitHub Auto Publisher VS Code Extension

**GitHub Auto Publisher** is a production-ready Visual Studio Code extension that allows you to automatically or manually publish files from any selected directory to a GitHub repository. Keep your portfolio, notes, workspace config, or projects up-to-date in real-time with zero friction.

---

## Features

1. **GitHub Authentication**
   - Connect securely to your GitHub account using a Personal Access Token (PAT).
   - Tokens are securely stored locally using the VS Code `SecretStorage` API.

2. **Any Folder Selection**
   - Sync folders outside of your active VS Code workspace.
   - Configure, view, and change your tracked folder path at any time.

3. **Repository Management**
   - Automatically detects whether the selected folder is a Git repository.
   - Auto-initializes Git repositories and creates default `.gitignore` templates.
   - List and connect to existing GitHub repositories.
   - Create new public or private repositories on GitHub directly from the sidebar.

4. **One-Click Publish**
   - Push all changes manually with a single click.
   - Displays real-time progress notifications (Preparing files, Committing, Pushing).

5. **Auto Sync Mode**
   - Watches for file creations, modifications, and deletions in the background.
   - Integrates debounce mechanism (default 30 seconds) to avoid overhead.
   - Randomizes or templates commit messages for clean history logs.

6. **Interactive Dashboard**
   - Custom activity bar icon and a modern sidebar interface.
   - Interactive status details for Account, Folder path, repository connection, and sync toggle.

7. **Status Bar Integration**
   - Displays real-time status: `Ready`, `Syncing...`, `Error`, or `Disconnected`.
   - Single click on the Status Bar focuses the extension dashboard.

---

## Extension Settings

You can customize the extension behavior by opening the Settings editor (`Ctrl+,` or `Cmd+,`) and searching for `GitHub Auto Publisher`:

* `githubAutoPublisher.autoSync`: Toggle background auto-sync (default: `false`).
* `githubAutoPublisher.selectedFolder`: Path to the local folder to sync.
* `githubAutoPublisher.defaultBranch`: Branch to push to, e.g. `main` or `master` (default: `main`).
* `githubAutoPublisher.debounceSeconds`: Seconds to wait after file changes settle before auto-pushing (default: `30` seconds).
* `githubAutoPublisher.commitMessageTemplate`: Template for Git commits. If blank, a randomized message (like `Auto sync changes`) will be chosen automatically.

---

## Extension Commands

Access these commands from the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`):

* `GitHub Sync: Connect GitHub Account`: Prompt for GitHub PAT.
* `GitHub Sync: Disconnect GitHub Account`: Wipe credentials.
* `GitHub Sync: View Connected Account`: Display authenticated username.
* `GitHub Sync: Select Folder`: Configure local directory.
* `GitHub Sync: Publish to GitHub`: Publish manual changes.
* `GitHub Sync: Toggle Auto Sync`: Enable/disable background monitoring.
* `GitHub Sync: Connect Repository`: Connect local folder to an existing repo on GitHub.
* `GitHub Sync: Create Repository`: Create a new repo on GitHub and add as Git remote.
* `GitHub Sync: Open Dashboard`: Focus the sidebar view.

---

## Development and Build Instructions

### Prerequisites
* [Node.js](https://nodejs.org/) (v18 or higher recommended)
* [Git](https://git-scm.com/) installed and added to your system PATH.
* VS Code (v1.80.0 or higher)

### Setup & Build
1. Open this project folder in VS Code.
2. Open a terminal and install dependencies:
   ```bash
   npm install
   ```
3. Compile the extension (run TypeScript compiler):
   ```bash
   npm run compile
   ```
4. To watch for file edits and re-compile automatically:
   ```bash
   npm run watch
   ```

### Running and Debugging Locally
1. Press `F5` or select **Run Extension** from the Run & Debug view (`Ctrl+Shift+D`).
2. A new **Extension Development Host** window will open.
3. You will see the **GitHub Auto Publisher** icon in the Activity Bar.
4. Click on it to open the Dashboard and start syncing folders!

---

## VSIX Packaging Instructions

To package this extension into a `.vsix` file for offline distribution or installation:

1. Install the `vsce` (Visual Studio Code Extension manager) CLI tool globally:
   ```bash
   npm install -g @vscode/vsce
   ```
2. Run the packaging command in the root folder:
   ```bash
   vsce package
   ```
3. A `.vsix` package will be created (e.g. `github-auto-publisher-1.0.0.vsix`).
4. To install it directly in VS Code:
   - Run the command: **Extensions: Install from VSIX...** in VS Code Command Palette.
   - Select the generated `.vsix` file.
