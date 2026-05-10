# Installation

Step-by-step setup for the Gmail MCP Server. One-time effort — after this, the server just runs.

> ## ⚠️ Read this before you start
>
> Google's OAuth **Testing mode revokes refresh tokens after 7 days**. If you skip the recommended step at the end of section 2.3, the MCP will work great for a week and then suddenly stop with auth errors.
>
> **Recommended:** after creating the OAuth app, switch the consent screen to **"In Production"** (one click, no Google verification needed for personal use). Then your tokens never expire. Details in [section 2.3](#23--configure-the-oauth-consent-screen) and [Token refresh](#token-refresh).

## Prerequisites

- **macOS** (uses the macOS Keychain for secure credential storage)
- **Node.js 18+** -- [download](https://nodejs.org/) or `brew install node`
- **A Google account** with access to [Google Cloud Console](https://console.cloud.google.com)

## Step 1 — Install dependencies

The convention used throughout this guide is to put the server under
`~/MCP/gmail-mcp/`. That's just where I keep my MCP servers — the location
is arbitrary. If you'd rather put it somewhere else (`~/Code/`, `~/Tools/`,
your Documents folder…), do so and adjust the paths in Step 4 accordingly.
You can also ask Claude Code to move it later — nothing else is hard-coded.

```bash
mkdir -p ~/MCP
cd ~/MCP
# unzip the distribution here so ~/MCP/gmail-mcp/ exists
cd gmail-mcp
npm install
```

> **Required.** `node_modules/` is intentionally not shipped in the zip. Without `npm install`, the server will not start.

## Step 2 — Google Cloud project

This is the only part with more than a couple of clicks. Once done, never again.

### 2.1 — Create the project
1. Open [console.cloud.google.com](https://console.cloud.google.com)
2. Click **Create or select project** in the top bar
   <img src="docs/screenshots/2.1-welcome-empty.png" width="600">
3. In the dialog click **"New Project"**
   <img src="docs/screenshots/2.1-new-project-button.png" width="600">
4. Name it, e.g., `gmail-mcp-private` — leave Organization as "No organization" — **Create**
   <img src="docs/screenshots/2.1-new-project-form.png" width="600">
5. Select the new project in the top bar
   <img src="docs/screenshots/2.1-project-created.png" width="600">

### 2.2 — Enable the Gmail API
1. Left sidebar → **APIs & Services → Library**
   <img src="docs/screenshots/2.2-sidebar-library.png" width="600">
2. Search for `gmail` → click **Gmail API**
   <img src="docs/screenshots/2.2-search-gmail.png" width="600">
   <img src="docs/screenshots/2.2-gmail-api-result.png" width="600">
3. Click **Enable**
   <img src="docs/screenshots/2.2-enable-button.png" width="600">
4. After enabling, Google shows the Gmail API details page with **Status: Enabled**. You can leave this page — the next step happens in the sidebar.
   <img src="docs/screenshots/2.2-gmail-api-enabled.png" width="600">

### 2.3 — Configure the OAuth consent screen
Google recently replaced the old "consent screen" page with a 4-step wizard on the **Google Auth Platform**.

1. Left sidebar → **OAuth consent screen** (or **Google Auth Platform → Overview**)
   <img src="docs/screenshots/2.3-sidebar-oauth-consent.png" width="600">
2. Click the blue **Get started** button. A 4-step wizard opens.
3. **Step 1 — App Information:** App name `Gmail MCP Private`, User support email = your Gmail → **Next**
   <img src="docs/screenshots/2.3-step1-app-info.png" width="600">
4. **Step 2 — Audience:** select **External** → **Next**
   <img src="docs/screenshots/2.3-step2-audience.png" width="600">
5. **Step 3 — Contact Information:** your email → **Next**
   <img src="docs/screenshots/2.3-step3-contact.png" width="600">
6. **Step 4 — Finish:** check "I agree to the Google API Services: User Data Policy" → **Continue** → **Create**
   <img src="docs/screenshots/2.3-step4-finish.png" width="600">
7. Now add yourself as a test user: left sidebar → **Audience** → scroll to **Test users** → **+ Add users**
   <img src="docs/screenshots/2.3-audience-add-users.png" width="600">
8. Enter your Gmail address → **Save**
   <img src="docs/screenshots/2.3-test-user-save.png" width="600">

> ## ⚠️ Strongly recommended: switch to "In Production" now
>
> By default, the consent screen stays in **Testing mode**. The side effect is severe: **your refresh token expires after 7 days** and you'll need to re-run `npm run setup` every week. The MCP will fail silently with auth errors until you do.
>
> **The fix takes 30 seconds and you'll never have to think about it again:**
>
> 1. Stay in the Google Auth Platform sidebar → click **Audience** (or **OAuth consent screen**)
> 2. Find the **Publishing status** section → click **"Publish App"** / **"Push to production"**
> 3. Confirm — **no Google verification is required** for personal use as long as you stay below 100 users (guaranteed for a private server).
>
> The "Google hasn't verified this app" warning during login stays the same; that's normal and fine for your own account. The only thing that changes: refresh tokens stop expiring.

### 2.4 — Create OAuth credentials
1. On the Google Auth Platform **Overview** page click **Create OAuth client** (or left sidebar → **Clients → + Create client**)
   <img src="docs/screenshots/2.4-create-oauth-client-button.png" width="600">
2. **Application type:** Desktop app — **required**. "Web application" will not work because `setup-auth.js` uses a dynamic `localhost` port that cannot be registered there.
   <img src="docs/screenshots/2.4-application-type-dropdown.png" width="600">
3. Name it, e.g., `gmail-mcp-desktop` → **Create**
   <img src="docs/screenshots/2.4-desktop-app-form.png" width="600">
4. In the popup click **DOWNLOAD JSON** — a file called `client_secret_…apps.googleusercontent.com.json` lands in your Downloads folder
   <img src="docs/screenshots/2.4-client-created-download-json.png" width="200">
5. **Leave the file in ~/Downloads/.** The setup script will find it automatically in the next step. No manual renaming or folder creation needed.

## Step 3 — Authenticate

```bash
cd ~/MCP/gmail-mcp
npm run setup
```

The setup script:
1. Finds the `client_secret_*.json` in your ~/Downloads/ folder automatically
2. Stores your OAuth client credentials in the **macOS Keychain** (no files on disk)
3. Opens your browser with the Google login
4. Sign in with the test user from step 2.3
5. Google will warn: **"Google hasn't verified this app"** -- `Advanced` -- `Go to gmail-mcp-private (unsafe)` -- this is expected because the app is in test mode and only you use it
6. Confirm the scope (read/write Gmail)
7. Browser shows **"Authentication successful!"** -- close the window
8. Your OAuth tokens are stored in the **macOS Keychain** as well

After setup you can delete the downloaded `client_secret_*.json` from ~/Downloads/ -- everything is in the Keychain now.

> **Tip:** Before deleting the downloaded file, consider storing it in a password manager (1Password, Bitwarden, etc.) as a secure backup. If you ever need to set up the server on a fresh machine or after a Keychain reset, you can drop the file back into ~/Downloads/ and run `npm run setup` again instead of going through the Google Cloud Console.

### What is stored on your machine and why it matters

After authentication, two entries are stored in your macOS Keychain under the service name `gmail-mcp`:

| Keychain entry | Contents | Risk |
|---|---|---|
| `credentials` | Your Google Cloud OAuth client ID and client secret. Identifies your app to Google. | Medium. Not enough to access your Gmail on its own, but should still be kept private. |
| `tokens` | Your OAuth refresh token and access token. | **High. Anyone who has this entry can read and send mail as you, without needing your Google password.** |

A file called `audit.log` may also appear in the project directory. It is a local log of MCP tool calls and contains no credentials.

**This is how OAuth works everywhere.** Every app that connects to Google, Microsoft, Slack, or any other OAuth provider stores tokens locally on your machine. Your browser does the same. There is no alternative that avoids local token storage while keeping the server fully local.

**What protects your credentials:**

- **macOS Keychain:** Credentials and tokens are stored in the system Keychain, the same secure storage that Safari, Mail, and other macOS apps use for passwords. The Keychain is encrypted with your login password and protected by macOS access controls. Other apps cannot read these entries without an explicit macOS permission prompt.
- **No files on disk:** Unlike file-based storage, there is no credentials folder that could be accidentally synced to cloud storage, included in a backup, or committed to git.
- **FileVault:** If FileVault is enabled (System Settings > Privacy & Security > FileVault), your entire disk is encrypted at rest, including the Keychain database. This is the strongest protection against physical theft.
- **Instant revocation:** If you suspect your tokens have been compromised, go to [myaccount.google.com/permissions](https://myaccount.google.com/permissions), find your app, and click **Remove access**. All tokens are invalidated immediately. Then run `npm run setup` to create new ones.

**Recommendations:**

- If your Mac is lost or stolen, revoke access immediately via the link above.
- Consider enabling FileVault if it is not already active.

## Step 4 — Wire into Claude Desktop

You need to add the server to Claude Desktop's config file. The fastest
way is from inside the app itself:

1. Open the **Claude** menu in the macOS menu bar → **Settings…**
2. Switch to the **Developer** tab
3. Click **Edit Config** — Claude opens
   `~/Library/Application Support/Claude/claude_desktop_config.json` in
   your default editor (creating it if it doesn't exist yet)
4. Add the `gmail` block inside `mcpServers`:

```json
{
  "mcpServers": {
    "gmail": {
      "command": "/usr/local/bin/node",
      "args": ["/Users/YOU/MCP/gmail-mcp/index.js"]
    }
  }
}
```

5. Save the file
6. **Quit Claude Desktop completely** (Cmd+Q — not just close the window) and reopen it. The Gmail tools appear in the tool picker.

**Important:**
- Replace `/Users/YOU/` with your actual home directory path
- Use absolute paths only (no `~`, no `./`)
- Use the **full path to `node`**. Find yours in the terminal with `which node` — usually `/opt/homebrew/bin/node` on Apple Silicon Macs or `/usr/local/bin/node` on Intel. Claude Desktop does **not** inherit your shell `PATH`, so a bare `"command": "node"` will fail silently.

If Claude doesn't see the tools after restart, open the Developer tab again — there's a log viewer that shows MCP server startup errors.

## Token refresh

**Symptoms** that your token has expired (typical after exactly 7 days in testing mode):

- Claude says it can't reach Gmail, or returns errors like `invalid_grant`
- Tool calls fail without obvious reason after the MCP worked fine for a week
- Server logs show OAuth errors

If you skipped the production-push in section 2.3 and your tokens expired after 7 days, you have two options:

### Permanent fix — switch to "In Production" (recommended)

1. Go to [Google Cloud Console → OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent)
2. Click **"Publish App"** / **"Push to production"**
3. Confirm — no Google verification needed for personal use (under 100 users)

After this, refresh tokens **never expire** and you don't need to repeat the setup.

### Temporary fix — re-run setup

> ⚠️ Replace `~/MCP/gmail-mcp` below with the **actual path** where you cloned the repo if it's somewhere else (e.g. `~/Projects/gmail-mcp`). Not sure where it is? Run `find ~ -name "gmail-mcp" -type d 2>/dev/null` in Terminal to locate it.

```bash
cd ~/MCP/gmail-mcp
npm run setup
```

Then quit Claude Desktop completely (⌘Q) and reopen. **You'll need to repeat this every 7 days** until you switch to production.

## Kill switch / revoking access

- **Immediate revocation:** [myaccount.google.com/permissions](https://myaccount.google.com/permissions) -- find your app -- **Remove access**. All existing tokens are invalidated instantly.
- **Full teardown:** Google Cloud Console -- delete the project (`IAM & Admin -- Settings -- Shut down project`).
- **Local:** Open Keychain Access, search for `gmail-mcp`, and delete both entries. The server will have no tokens left.

## Project structure

```
gmail-mcp/
├── auth.js          OAuth 2.0 token management (singleton, auto-refresh)
├── gmail.js         26 Gmail API functions (retry, quota, cache, batch)
├── index.js         MCP server, tool definitions, audit log, rate limits
├── setup-auth.js    One-time OAuth setup with local callback web server
├── package.json
├── package-lock.json
├── README.md
├── INSTALL.md
├── SECURITY.md
└── FEATURES.md
```

Credentials and tokens are stored in the macOS Keychain, not on disk.

---

## Optional — Advanced configuration

You don't need any of this for a normal setup. Skip unless you have a specific reason.

### Environment variables

You can tune behavior via the `env` block in the MCP config:

```json
{
  "mcpServers": {
    "gmail": {
      "command": "/usr/local/bin/node",
      "args": ["/Users/YOU/MCP/gmail-mcp/index.js"],
      "env": {
        "GMAIL_MCP_APPLE_MAIL_ACCOUNT": "you@example.com",
        "GMAIL_MCP_PROFILE": "admin",
        "GMAIL_MCP_ELICIT": "on"
      }
    }
  }
}
```

| Variable | Effect | Default |
|---|---|---|
| `GMAIL_MCP_APPLE_MAIL_ACCOUNT` | Required if you want `open_in_apple_mail`. Must match the **Description** of your Google account exactly as it appears in Apple Mail → Settings → Accounts (often the email address itself, e.g., `you@example.com`) | _(empty)_ |
| `GMAIL_MCP_APPLE_MAIL_MAILBOXES` | Comma-separated list of mailboxes that `open_in_apple_mail` searches in order | `INBOX,All Mail` |
| `GMAIL_MCP_PROFILE` | `read`, `write`, or `admin` — see Tool profiles below | `admin` |
| `GMAIL_MCP_ELICIT` | `off` disables the confirmation prompts (not recommended) | `on` |

### Tool profiles

| Profile | Tools | Description | Recommended OAuth scope |
|---|---:|---|---|
| `read` | 9 | Read-only tools | `gmail.readonly` |
| `write` | 22 | Read + reversible writes (send, draft, label, star, mark) | `gmail.modify` |
| `admin` (default) | 24 | Everything, including `move_to_trash`, `batch_modify`, and deletions | `gmail.modify` |

`gmail.readonly` blocks write operations **at Google's server side** — the strongest guarantee. If you want Claude to read only, set the profile to `read` **and** grant only `gmail.readonly` during OAuth setup.

> **Scope switch note:** The OAuth scope is hard-coded in `auth.js` line 9 (`SCOPES = ['https://www.googleapis.com/auth/gmail.modify']`). To use `gmail.readonly` you must edit that line once and then run `npm run setup` again so Google issues a new token with the reduced scope.
