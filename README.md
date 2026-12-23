# Nodefusion Dev Team Codespaces

## GitHub Repository Structure - How It Works — Automatic Setup

### postCreateCommand

Runs **once** on first Codespace creation. Takes 5–10 minutes.

- Installs Claude CLI
- Generates HTTPS dev certificate
- Installs Playwright CLI and Chromium browser

### postStartCommand

Runs on **every start**. Takes 2–5 minutes.

- Waits for ADO auth helper to be ready
- Clones ADO repositories into /workspaces/ only if they are not already there. Existing repositories are skipped (no pull, no changes to local work or branches). This runs here and not in postCreateCommand because ADO sign-in is not available during creation
- Copies secrets.json into projects
- Runs dotnet restore for all projects
- Copies Claude permissions and claude-run.sh script

Repositories cloned automatically:

- NodefusionITOps — ITOps project
- Aexum — Aexum project
- NodefusionPortal — Nodefusion Portal (WebApi + Blazor WebAssembly)
- Mock.IDP — Mock IDP for testing
- Agents.Skills — Claude config and scripts

### Secrets

Secrets are stored as **Codespaces repository secrets** (repo Settings → Secrets and variables → Codespaces) and are written to disk on every start:

- `SECRETS_JSON` → `/workspaces/NodefusionITOps/src/Nodefusion.NodefusionITOps/secrets.json`
- `SECRETS_JSON_AEXUM` → `/workspaces/Aexum/src/Nodefusion.Aexum.WebApi/secrets.json`
- `SECRETS_JSON_NFNPORTAL` → `/workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.WebApi/secrets.json`
- To change a secret: edit it in GitHub Codespaces secrets, then Stop → Start the Codespace (no rebuild needed)

## Source Control — Branch, Commit, Push

Each project is a separate git repository. Use the VS Code Source Control panel in the left sidebar (branch icon).

- **Change branch** — click the branch name in the bottom-left status bar or in the Source Control panel
- **Commit** — enter commit message → click Commit
- **Push** — click ... → Push
- **Create new branch** — click branch name in status bar → Create new branch

Switch branch before starting work:

```console
cd /workspaces/NodefusionITOps
git checkout develop
# or new branch
git checkout -b feature/my-feature
```

- Check the active branch in the bottom-left status bar, an asterisk (develop\*) means there are uncommitted changes
- Verify that appsettings.Development.json on your branch contains correct values before running the project

## Run Projects

### From Terminal

NodefusionITOps:

```console
cd /workspaces/NodefusionITOps/src/Nodefusion.NodefusionITOps
dotnet run
```

Aexum WebApi:

```console
cd /workspaces/Aexum/src/Nodefusion.Aexum.WebApi
dotnet run
```

NodefusionPortal — start WebApi and WebAssembly in two separate terminals.

Portal WebApi (https://localhost:44322, http://localhost:5083):

```console
cd /workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.WebApi
dotnet run --launch-profile https
```

Portal WebAssembly (https://localhost:44351):

```console
cd /workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.WebAssembly
dotnet run --launch-profile Nodefusion.NodefusionPortal.Portal
```

Verify Portal WebApi is running:

```console
curl -k https://localhost:44322/api/swagger.json
```

- WebAssembly calls WebApi at `https://localhost:44322` and B2C redirects to `https://localhost:44351`; this works when the Codespace is opened in VS Code desktop (ports forwarded to your machine's localhost). In the browser version of Codespaces the `*.app.github.dev` URLs are not registered as redirect URIs — see Troubleshooting

NodefusionPortal in mocking mode (offline, no Azure — uses Mock.IDP and the Downstream mock, four terminals):

```console
cd /workspaces/Nodefusion.Mock.Idp/src/Nodefusion.Mock.Idp && dotnet run
cd /workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.Downstream && dotnet run
cd /workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.WebApi && dotnet run --launch-profile mocking-cli
cd /workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.WebAssembly && dotnet run -c Mocking --launch-profile mocking-cli
```

- `-c Mocking` is required for WebAssembly — the build configuration (not ASPNETCORE_ENVIRONMENT) selects the mocking appsettings

Mock.IDP:

```console
cd /workspaces/Nodefusion.Mock.Idp/src/Nodefusion.Mock.Idp
dotnet run
```

Verify Mock.IDP is running:

```console
curl -k https://localhost:5099/.well-known/openid-configuration
```

### Playwright Tests

```console
cd /workspaces/NodefusionITOps
npx playwright test
# or if tests are in .NET project
dotnet test --filter "Category=Playwright"
```

- Start Mock.IDP in a separate terminal before running Playwright tests if the tests depend on it

### Ports

View forwarded ports in the **Ports panel** in the bottom right. Ports marked public:

- 5114 — ITOps HTTP
- 7246 — ITOps HTTPS
- 44377 — Aexum WebAssembly
- 44363 — Aexum WebApi HTTPS
- 5246 — Aexum WebApi HTTP
- 44351 — Portal WebAssembly HTTPS
- 44322 — Portal WebApi HTTPS
- 5083 — Portal WebApi HTTP

Private (container only):

- 5099 — Mock.IDP
- 5098 — Portal Downstream mock

- The port used for login (e.g. 7246, 44363 or 44351) must be added as a redirect URI in the ADO/Entra/B2C app registration. Contact admin on first setup

## Claude CLI — Permissions

- Claude is configured with global permissions allowing all actions without confirmation prompts
- Configuration is in `~/.claude/settings.json`
- Source is `Nodefusion.Agents.Skills/config/claude/settings.json`

## claude-run.sh — How It Works

```console
/workspaces/claude-run.sh "your task"
```

`/workspaces/claude-run.sh` runs Claude in autonomous mode and automatically shuts down the Codespace when Claude finishes the task or on timeout.

Timeout rules:

- **16 h** — hard limit, shuts down regardless
- **45 min** — inactivity timeout, no output

## Troubleshooting

### Terminal fails to launch

- **Symptom**: The terminal process failed to launch: Starting directory (cwd) does not exist
- **Cause**: ADO repositories not yet cloned when the terminal tried to open
- **Fix**:
  * Ctrl+Shift+P → Terminal: Create New Terminal in Editor Area
  * Manually run `external-git clone && external-git config`

### Push / Publish Branch asks for username and password

- **Symptom**: Source Control → Publish Branch (or `git push`) asks for a username/password for dev.azure.com, then `fatal: Authentication failed`
- **Cause**: the repository was cloned after `external-git config` ran, so git in that repository is not set up to use the ADO auth helper (typical for a repository newly added to `cloneUrl`)
- **Fix**:
  1. Cancel the username/password prompt — there is no password to enter
  2. In a terminal run `external-git config`
  3. Run Publish Branch / Push again from Source Control
- postStartCommand now runs `external-git config` again after `external-git clone`, so newly added repositories are configured automatically on the next start

### NodefusionPortal folder missing after devcontainer update

- **Symptom**: /workspaces/NodefusionPortal does not exist
- **Cause**: the Codespace was created before NodefusionPortal was added to `cloneUrl`
- **Fix**: Ctrl+Shift+P → **Codespaces: Rebuild Container** (or create a new Codespace)

### Portal secrets.json missing or empty

- **Cause**: `SECRETS_JSON_NFNPORTAL` is not set or is empty for this repository's Codespaces secrets
- **Fix**:
  1. Check the secret exists: `echo "$SECRETS_JSON_NFNPORTAL" | head -c 50`
  2. Check the file: `cat /workspaces/NodefusionPortal/src/Nodefusion.NodefusionPortal.WebApi/secrets.json`
  3. If the secret was just added, Stop → Start the Codespace so it is injected

### Recovery Mode

- **Symptom**: screen shows "Your codespace is in recovery mode"
- **Cause**: postStartCommand or postCreateCommand failed
- **Fix**:
  1. Click View Creation Log and check the last error
  2. Open terminal in recovery mode
  3. Contact admin with the log output

### Run and Debug fails — Project file does not exist

- **Symptom**: MSBUILD : error MSB1009: Project file does not exist
- **Cause**: launch.json or tasks.json has an incorrect path, missing `src/`
- **Fix**: verify `.vscode/launch.json` and `.vscode/tasks.json` use `${workspaceFolder}/src/...` in all paths

### claude-run.sh not available

```console
# copy the script again and make it executable
cp /workspaces/Nodefusion.Agents.Skills/scripts/claude-run.sh /workspaces/claude-run.sh
chmod +x /workspaces/claude-run.sh
```

### dotnet not available

```console
export PATH=$PATH:/usr/share/dotnet
echo 'export PATH=$PATH:/usr/share/dotnet' >> ~/.bashrc
source ~/.bashrc
```

### Claude permissions prompt appearing

```console
# verify settings.json is in place
cat ~/.claude/settings.json
# if missing or empty
cp /workspaces/Nodefusion.Agents.Skills/config/claude/settings.json ~/.claude/settings.json
```

### Project loads wrong config (e.g. prod clientId)

- **Symptom**: project runs from develop branch but uses production values
- **Cause**: appsettings.Development.json not committed on that branch or missing values
- **Fix**:
  1. Check active branch in the bottom-left status bar
  2. Verify appsettings.Development.json content in the project
  3. If development values are missing, add and commit appsettings.Development.json on the branch

### Login fails on first Codespace creation

- **Cause**: Codespace redirect URI not registered in the ADO app registration
- **Fix**: Contact admin — the redirect URI needs to be added

### Rebuild Codespace

- Required only when devcontainer.json changes
- Ctrl+Shift+P → **Codespaces: Rebuild Container**
- Rebuild takes 10–15 minutes, filesystem resets but all committed code remains

## Notes

- **Billing** — charged only while the Codespace is running; a stopped Codespace incurs storage cost only
- **Inactivity timeout** — GitHub automatically stops the Codespace after 30 minutes of inactivity, per organization settings
- **Rebuild vs Stop/Start** — rebuild is only needed when devcontainer.json changes; normal Stop → Start preserves all installed tools and ADO login
- **Secrets** — never commit secrets.json to git; it is automatically generated from repository Codespace secrets on every start
- **Branch awareness** — Codespace loads main by default for all repositories; always verify the active branch in the status bar before starting work
- **ASPNETCORE\_ENVIRONMENT** — automatically set to Development for all processes in the Codespace; no manual configuration needed
- **Mock.IDP** — internal only, accessible only within the container, no external exposure needed
