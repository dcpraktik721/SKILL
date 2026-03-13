# Advanced Reference

Load this file only when the task needs behavior beyond the default managed-browser workflow in `SKILL.md`.

## Table of Contents

1. Custom browser executable
2. Headed debugging
3. CDP and existing browser sessions
4. Cookies and web storage
5. Downloads and local files
6. Slow pages and timing issues
7. Troubleshooting startup failures

## 1. Custom Browser Executable

Use a custom executable only when the task explicitly requires a specific browser engine, extension set, or enterprise-managed browser behavior.

Example:

```bash
export AGENT_BROWSER_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
export AGENT_BROWSER_SESSION='custom-browser-test'
agent-browser open 'https://example.com'
```

Use this mode for:
- reproducing Chrome-only behavior
- validating Chromium differences
- using a browser that already has required OS-level capabilities

Avoid this mode if the managed browser already works.

## 2. Headed Debugging

Use headed mode when the task requires visual confirmation of animation, dialogs, or brittle interactions.

Common pattern:

```bash
export AGENT_BROWSER_SESSION='headed-debug'
agent-browser --headed open 'https://example.com'
agent-browser wait 3000
agent-browser snapshot -i -c
```

Useful companion commands:

```bash
agent-browser highlight @e3
agent-browser screenshot /tmp/headed-debug.png
agent-browser console
agent-browser errors
```

Prefer headed mode only for debugging or demonstrations. For automation reliability, return to the default managed-browser mode when possible.

## 3. CDP and Existing Browser Sessions

Use CDP only if the task explicitly requires an already running browser session, existing tabs, or a browser that was launched outside `agent-browser`.

Examples:

```bash
agent-browser connect 9222
agent-browser snapshot -i -c
```

or:

```bash
agent-browser connect 'http://127.0.0.1:9222'
agent-browser get url
```

Use this mode for:
- inspecting an already authenticated browser
- reusing a human-opened session
- attaching to a debugging browser instance

Do not default to CDP when a normal `agent-browser open` flow is sufficient.

## 4. Cookies and Web Storage

Use cookies or storage operations when the task needs session reuse, auth bootstrapping, or state inspection.

Examples:

```bash
agent-browser cookies get
agent-browser storage local get
agent-browser storage session get
```

Clear state only when required by the task:

```bash
agent-browser cookies clear
agent-browser storage local clear
agent-browser storage session clear
```

Rules:
- never dump secrets into notes or commits
- only inspect or export state when it is necessary for the task
- prefer named sessions over manual cookie handling when possible

## 5. Downloads and Local Files

For download flows:

```bash
agent-browser download @e5 /tmp/export.xlsx
```

For local file inspection:

```bash
agent-browser open 'file:///tmp/report.html'
agent-browser snapshot -i -c
```

Use local-file mode for:
- checking exported HTML
- validating generated reports
- opening static browser artifacts

## 6. Slow Pages and Timing Issues

If a page loads but does not become interactable quickly:

```bash
agent-browser wait 5000
agent-browser get url
agent-browser snapshot -i -c
```

If an interaction seems to trigger navigation:

```bash
agent-browser click @e3
agent-browser wait 5000
agent-browser get url
agent-browser snapshot -i -c
```

Guidelines:
- do not trust stale refs after page transitions
- prefer repeated verification over adding very long waits
- use shorter loops of click -> wait -> verify -> snapshot

## 7. Troubleshooting Startup Failures

If browser startup is unstable:

1. Reinstall the managed browser:

```bash
agent-browser install
```

2. Remove custom browser overrides:

```bash
unset AGENT_BROWSER_EXECUTABLE_PATH
```

3. Use a fresh session:

```bash
export AGENT_BROWSER_SESSION='fresh-start'
agent-browser open 'https://example.com'
```

4. Check whether failure is at browser start or page interaction:

```bash
agent-browser get url
agent-browser get title
agent-browser snapshot -i -c
```

5. Only then escalate to custom-browser or CDP debugging.

Typical causes:
- system Chrome profile locks
- enterprise browser policies
- existing tabs or extensions interfering with startup
- stale session state
