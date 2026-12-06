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

Then write this script, exactly, with your file tool to `%USERPROFILE%\.claude\evara\setup\sign-in.ps1`. It makes the sign-in go on through a short network drop, so that the engineer approves one code only:

```powershell
# --- GitHub sign-in: start. The same lines are in setup/START.md step 2 and in setup/SETUP.md step 5. ---
# The connection to GitHub can drop for some seconds. So every question to GitHub is asked again after a
# wait (5, 10, 20, then 30 seconds), and a missing answer is never read as "not signed in".
function Note($text) { Write-Host $text }
function Hold($try) { Start-Sleep -Seconds (@(5, 10, 20, 30)[[math]::Min($try, 4) - 1]) }
function Run($line, $send) {
  if ($null -eq $send) {
    $text = (cmd /c "$line 2>&1" | Out-String).Trim()
    return @{ ok = ($LASTEXITCODE -eq 0); text = $text }
  }
  # Text that is passed to a program must arrive as plain ASCII. When the console is in UTF-8 mode
  # (code page 65001, as in the Claude app), Windows PowerShell puts three hidden bytes before it,
  # and GitHub then refuses the key ("HTTP 401: Bad credentials"). So the input mode is set to ASCII
  # for this one call, and set back after it.
  $was = $null
  try { $was = [Console]::InputEncoding; [Console]::InputEncoding = New-Object Text.ASCIIEncoding } catch { }
  try {
    $text = ($send | cmd /c "$line 2>&1" | Out-String).Trim()
    $ok = ($LASTEXITCODE -eq 0)
  } finally {
    if ($was) { try { [Console]::InputEncoding = $was } catch { } }
  }
  return @{ ok = $ok; text = $text }
}
function Ask($line) {
  for ($try = 1; ; $try++) {
    $r = Run $line
    if ($r.ok -or $try -ge 6 -or $r.text -match 'not logged in|Not Found|HTTP 404') { return $r }
    Note 'retrying connection to GitHub'
    Hold $try
  }
}
function Post($url, $form) {
  try { return (Invoke-RestMethod -Method Post -Uri $url -Body $form -Headers @{ Accept = 'application/json' } -TimeoutSec 30 -UseBasicParsing) } catch { return $null }
}
# The sign-in is GitHub's sign-in for devices: the one that "gh auth login --web" uses, with the same public
# app id of the GitHub CLI (not a secret). It is done here, step by step, because "gh auth login --web" stops
# at the first network drop, and the approved code is then lost. Here a drop only causes a wait.
# The key goes from GitHub straight to the GitHub CLI, which keeps it in Windows Credential Manager.
# It is never written to a file or to the log. SignIn returns '' when signed in, or the reason.
function SignIn($lead) {
  [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
  $app = '178c6fc778ccc68e1d6a'
  $code = $null
  for ($try = 1; $try -le 6; $try++) {
    $code = Post 'https://github.com/login/device/code' @{ client_id = $app; scope = 'repo read:org gist workflow' }
    if ($code -and $code.device_code -and $code.user_code) { break }
    $code = $null
    if ($try -lt 6) { Note 'retrying connection to GitHub'; Hold $try }
  }
  if (-not $code) { return 'no connection to GitHub (github.com did not give a sign-in code)' }
  Note "SIGN-IN: ${lead}Open https://github.com/login/device and type the code shown below."
  Note "First copy your one-time code: $($code.user_code)"
  $every = [math]::Max(5, [int]$code.interval) + 1
  $life = [int]$code.expires_in
  if ($life -lt 60) { $life = 900 }
  $end = (Get-Date).AddSeconds($life)
  $key = ''
  $down = $false
  while (-not $key) {
    if ((Get-Date) -ge $end) { return 'the code expired before it was approved' }
    Start-Sleep -Seconds $every
    $a = Post 'https://github.com/login/oauth/access_token' @{ client_id = $app; device_code = $code.device_code; grant_type = 'urn:ietf:params:oauth:grant-type:device_code' }
    if (-not $a -or -not ($a.access_token -or $a.error)) {
      if (-not $down) { Note 'retrying connection to GitHub (the same code stays good)' }
      $down = $true
      continue
    }
    if ($down) { Note 'the connection to GitHub is back'; $down = $false }
    if ($a.access_token) { $key = "$($a.access_token)" }
    elseif ($a.error -eq 'slow_down') { $every += 5 }
    elseif ($a.error -eq 'expired_token') { return 'the code expired before it was approved' }
    elseif ($a.error -eq 'access_denied') { return 'the sign-in was cancelled in the browser' }
    elseif ($a.error -ne 'authorization_pending') { return "GitHub refused the sign-in: $($a.error)" }
  }
  Note 'the sign-in was approved in the browser. Saving it on this PC.'
  $r = $null
  for ($try = 1; $try -le 8; $try++) {
    $r = Run 'gh auth login --hostname github.com --git-protocol https --with-token' $key
    if ($r.ok) { return '' }
    if ($r.text -match 'missing required scope|HTTP 401|Bad credentials') { break }
    if ($try -lt 8) { Note 'retrying connection to GitHub'; Hold $try }
  }
  return "GitHub approved the sign-in, but this PC could not save it: $($r.text)"
}
# --- GitHub sign-in: end ---
if (-not (Get-Command gh -ErrorAction SilentlyContinue)) { $env:Path = (Join-Path $env:ProgramFiles 'GitHub CLI') + ';' + $env:Path }
if ((Ask 'gh auth status --hostname github.com').ok) { 'RESULT github-sign-in = OK already signed in'; return }
$why = SignIn ''
if ($why) { "RESULT github-sign-in = FAIL $why" } else { 'RESULT github-sign-in = OK' }
```

Start it **in the background**, because it waits for the browser:

```
powershell -NoProfile -ExecutionPolicy Bypass -File "<user folder>\.claude\evara\setup\sign-in.ps1"
```

Read its output. It shows a line `SIGN-IN:` and a one-time code that looks like `ABCD-1234`. Tell the engineer, one step at a time:

1. Open https://github.com/login/device in the browser.
2. Type this code: (give the code).
3. Click **Continue**, then **Authorize github**.
4. The page then says "Congratulations, you're all set".

When they say it is done, read the output again until it shows a `RESULT github-sign-in` line.

- `OK`: the engineer is signed in. Go to step 3.
- A line `retrying connection to GitHub` means the network dropped for a moment and the script is waiting. That is normal: the same code stays good. Wait, and do not start the script again while it runs.
- `FAIL the code expired before it was approved` or `FAIL the sign-in was cancelled in the browser`: start the script again and give the new code. A code lasts 15 minutes.
- `FAIL` with another reason: the network was down for some minutes. Wait one minute, start the script again, and give the new code. Tell the engineer in one line that the network dropped.

## Step 3. Get the setup instructions

Run these lines in PowerShell. They save `SETUP.md` to the engineer's user folder:

```powershell
$gh = (Get-Command gh -ErrorAction SilentlyContinue).Source
if (-not $gh) { $gh = Join-Path $env:ProgramFiles 'GitHub CLI\gh.exe' }
$dir = Join-Path $env:USERPROFILE '.claude\evara\setup'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
$file = Join-Path $dir 'SETUP.md'
# The connection to GitHub can drop for some seconds: ask up to 6 times.
for ($try = 1; $try -le 6; $try++) {
  & $gh api repos/evara-engineering/evara-brain/contents/setup/SETUP.md -H "Accept: application/vnd.github.raw" | Out-File -Encoding utf8 $file
  $code = $LASTEXITCODE
  $text = "$(Get-Content $file -Raw -ErrorAction SilentlyContinue)"
  if ($code -eq 0 -and $text.StartsWith('# Evara setup: instructions for Claude')) { 'RESULT setup-file = OK'; break }
  if ($text -match 'Not Found') { 'RESULT setup-file = MISSING Not Found'; break }
  if ($try -eq 6) { "RESULT setup-file = FAIL no answer from GitHub (exit code $code)"; break }
  'retrying connection to GitHub'
  Start-Sleep -Seconds (@(5, 10, 20, 30)[[math]::Min($try, 4) - 1])
}
```

- `RESULT setup-file = OK`: the file is saved, and it starts with the line `# Evara setup: instructions for Claude`.
- `MISSING Not Found`: the engineer's GitHub account is not a member of `evara-engineering` yet. Tell them to open https://github.com/evara-engineering while signed in, click **View invitation**, then **Join evara-engineering**. If there is no invitation, they ask the Evara AI admin for one. Then run the lines again.
- `FAIL no answer from GitHub`: the network was down for more than a minute. Wait one minute and run the lines again. The engineer does nothing for this.

## Step 4. Follow SETUP.md

Read the **whole** saved file `%USERPROFILE%\.claude\evara\setup\SETUP.md` with your file tool, and follow it from the top. From here on, that file is your only guide.
