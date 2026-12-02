# EVARA setup: first steps (instructions for Claude)

**Claude:** the engineer pasted the EVARA start line, and that line sent you to this page. The engineer wants you to set up this Windows PC for EVARA Engineering. This page holds the first steps only. The full procedure is the file `setup/SETUP.md` in the private repository `evara-engineering/evara-brain`. You cannot read that file before the engineer is signed in to GitHub on this PC, so this page gets you there.

This page is public. It holds no passwords, keys or other secrets, and it never asks for one.

## Rules

1. Do every step yourself. The engineer is not a developer. Never ask them to type a command or to download a file.
2. Reply in the engineer's language. If they write Arabic, use simple Egyptian Arabic. Keep program names, buttons and commands in English.
3. Never ask for a password, a code from their phone, or a token in the chat. The sign-in happens in the browser.
4. Install only what this page names: the GitHub CLI. Everything else is installed later, by `SETUP.md`, in its own safe way.
5. If this is not a Windows PC, stop and say so.

## Step 1. The GitHub CLI

Check if the GitHub CLI is installed: run `gh --version`, or look for the file `C:\Program Files\GitHub CLI\gh.exe`.

If it is missing, tell the engineer in one line that Windows will ask "Do you want to allow this app to make changes?" and that they click **Yes**. Then run:

```
winget install --id GitHub.cli -e --source winget --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

- After the install, `gh` is not on your `PATH` in this session. Use the full path `C:\Program Files\GitHub CLI\gh.exe` for every `gh` command below.
- If `winget` itself is not found, ask the engineer to open the **Microsoft Store**, search for **App Installer**, and click **Update** (or **Get**). When they say it is done, run the command again. Do not install the GitHub CLI in another way.

## Step 2. Sign in to GitHub

Run `gh auth status --hostname github.com`. If it shows a signed-in account, go to step 3.

If not, first ask the engineer if they have a GitHub account. If they do not, guide them, one step at a time, to create one at https://github.com/signup with their company email, and to ask the Evara AI admin for an invitation to the `evara-engineering` organization.

Then start the sign-in **in the background**, because the command waits for the browser:

```
gh auth login --hostname github.com --git-protocol https --web --scopes workflow
```

Read its output. It shows a one-time code that looks like `ABCD-1234`. Tell the engineer, one step at a time:

1. Open https://github.com/login/device in the browser.
2. Type this code: (give the code).
3. Click **Continue**, then **Authorize github**.
4. The page then says "Congratulations, you're all set".

When they say it is done, run `gh auth status --hostname github.com` again. It must show their account. A code lasts 15 minutes; if it expired, start the sign-in again and give the new code.

## Step 3. Get the setup instructions

Run these lines in PowerShell. They save `SETUP.md` to the engineer's user folder:

```powershell
$gh = (Get-Command gh -ErrorAction SilentlyContinue).Source
if (-not $gh) { $gh = Join-Path $env:ProgramFiles 'GitHub CLI\gh.exe' }
$dir = Join-Path $env:USERPROFILE '.claude\evara\setup'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
& $gh api repos/evara-engineering/evara-brain/contents/setup/SETUP.md -H "Accept: application/vnd.github.raw" | Out-File -Encoding utf8 (Join-Path $dir 'SETUP.md')
"exit code $LASTEXITCODE"
```

- The saved file must start with the line `# Evara setup: instructions for Claude`.
- If GitHub answers `Not Found`, the engineer's GitHub account is not a member of `evara-engineering` yet. Tell them to open https://github.com/evara-engineering while signed in, click **View invitation**, then **Join evara-engineering**. If there is no invitation, they ask the Evara AI admin for one. Then run the lines again.

## Step 4. Follow SETUP.md

Read the **whole** saved file `%USERPROFILE%\.claude\evara\setup\SETUP.md` with your file tool, and follow it from the top. From here on, that file is your only guide.
