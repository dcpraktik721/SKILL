---
name: agent-browser Claude
description: Use for real browser automation through the local `agent-browser` CLI: open websites, log in, fill forms, click through pages, inspect JS-rendered apps, extract page data, and capture screenshots. Prefer the managed compatible browser by default; use a custom browser executable only when the task explicitly requires it.
compatibility: Claude Code with shell access and local `agent-browser` installed
---

# Agent Browser Claude

Use this skill when the task requires a real browser rather than plain HTTP requests or static HTML parsing.

Typical triggers:
- open a website
- log into a web app
- click through a page
- fill or submit a form
- inspect a JS-rendered app
- extract visible text
- take screenshots
- debug an authenticated browser flow

## Quick Deploy

Place the `agent-browser-claude/` folder into your Claude Code skills directory.

The package is intentionally minimal:
- `SKILL.md` for the default workflow
- `references/advanced.md` for CDP, headed debugging, cookies, downloads, and custom-browser scenarios

## Default Browser Mode

Prefer `agent-browser` with its managed compatible browser.

Default rule:
- do not set `AGENT_BROWSER_EXECUTABLE_PATH`

Use a custom browser executable only when the task explicitly requires:
- system Chrome or Chromium
- an existing browser profile
- a browser-specific reproduction
- an extension or enterprise policy only available in the system browser

Why this default is preferred:
- it avoids active-profile conflicts
- it is more stable than attaching to a user's live browser
- it produces more repeatable automation across sessions

## Core Workflow

Every browser task should follow this loop:

1. Open the page.
2. Wait until the page becomes interactable.
3. Capture a snapshot of interactive elements.
4. Interact using refs from the latest snapshot.
5. Re-snapshot after navigation or DOM changes.
6. Verify the result using URL, title, text, or screenshot.

Basic pattern:

```bash
agent-browser open 'https://example.com'
agent-browser wait 3000
agent-browser snapshot -i -c
```

Then interact using refs such as `@e1`, `@e2`, `@e3`:

```bash
agent-browser fill @e1 'user@example.com'
agent-browser fill @e2 'secret'
agent-browser click @e3
agent-browser wait 5000
agent-browser get url
agent-browser snapshot -i -c
```

## Session Rules

Use named sessions for repeatable work and to avoid collisions with other tasks.

```bash
export AGENT_BROWSER_SESSION='my-task'
```

Guidelines:
- reuse the same session across steps of one task
- use a different session name for unrelated tasks
- do not assume refs survive navigation
- take a new snapshot after meaningful page changes
- close the session when cleanup matters

Useful commands:

```bash
agent-browser session
agent-browser session list
agent-browser close
```

## Authentication Rules

For login flows:
- prefer credentials from environment variables
- never write secrets into the skill
- never echo secrets into notes or artifacts
- verify login by checking URL, title, and post-login structure

Example:

```bash
export AGENT_BROWSER_SESSION='app-login'
agent-browser open 'https://example.com/login'
agent-browser wait 3000
agent-browser snapshot -i -c
agent-browser fill @e1 "$APP_LOGIN"
agent-browser fill @e2 "$APP_PASSWORD"
agent-browser click @e3
agent-browser wait 5000
agent-browser get url
agent-browser get title
agent-browser snapshot -i -c
```

## Stability Rules

Prefer explicit verification over assumptions.

Always:
- use the managed compatible browser first
- wait explicitly before snapshotting heavy pages
- re-run `snapshot -i -c` after navigation or DOM mutation
- verify success with `get url`, `get title`, `get text`, or `screenshot`
- use refs from the latest snapshot instead of guessing selectors when possible

If a page is slow or unstable:
- wait a fixed interval first, for example `agent-browser wait 3000` or `agent-browser wait 5000`
- check the current URL with `agent-browser get url`
- take a fresh snapshot before interacting again
- prefer short incremental steps over long opaque chains while debugging

## Common Commands

Navigation:

```bash
agent-browser open <url>
agent-browser back
agent-browser forward
agent-browser reload
agent-browser close
```

Discovery:

```bash
agent-browser snapshot -i -c
agent-browser get url
agent-browser get title
agent-browser get text <selector-or-ref>
```

Interaction:

```bash
agent-browser click <ref>
agent-browser fill <ref> <text>
agent-browser type <ref> <text>
agent-browser select <ref> <value>
agent-browser check <ref>
agent-browser press Enter
```

Capture:

```bash
agent-browser screenshot
agent-browser screenshot /tmp/page.png
agent-browser pdf /tmp/page.pdf
```

## Recommended Patterns

### Open and Inspect a Page

```bash
export AGENT_BROWSER_SESSION='inspect-page'
agent-browser open 'https://example.com'
agent-browser wait 3000
agent-browser get url
agent-browser get title
agent-browser snapshot -i -c
```

### Login Flow

```bash
export AGENT_BROWSER_SESSION='site-login'
agent-browser open 'https://example.com/login'
agent-browser wait 3000
agent-browser snapshot -i -c
agent-browser fill @e1 "$SITE_LOGIN"
agent-browser fill @e2 "$SITE_PASSWORD"
agent-browser click @e3
agent-browser wait 5000
agent-browser get url
agent-browser snapshot -i -c
```

### Enter a Dashboard Section

```bash
agent-browser snapshot -i -c
agent-browser click @e7
agent-browser wait 3000
agent-browser get url
agent-browser snapshot -i -c
```

### Save an Artifact

```bash
agent-browser screenshot '/tmp/result.png'
```

## When to Read Advanced Reference

Read `references/advanced.md` only when the task needs:
- custom browser executables
- headed debugging
- connecting to an existing browser over CDP
- cookies or web storage reuse
- downloads or file handling
- troubleshooting unstable browser startup

## Failure Triage

If automation fails:

1. Confirm the browser is installed:

```bash
agent-browser install
```

2. Retry with the managed browser and no custom executable:

```bash
unset AGENT_BROWSER_EXECUTABLE_PATH
```

3. Re-open the page in a clean named session:

```bash
export AGENT_BROWSER_SESSION='retry-task'
agent-browser open 'https://example.com'
```

4. Verify where the flow stopped:

```bash
agent-browser get url
agent-browser get title
agent-browser snapshot -i -c
```

5. Only after that, switch to custom-browser or advanced-debug modes.

## Operating Principles

- real browser first, scraping second
- latest snapshot wins
- verify after every meaningful step
- managed browser is the default
- credentials stay in environment variables
- short deterministic command sequences are better than opaque long chains
