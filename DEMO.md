# ShapeMate Firmware — Memfault MCP Demo

This repo contains fake firmware for the "ShapeMate" fitness tracker. It has three real bugs that produce real issues in Memfault. This guide walks through demoing how Claude Code can use the Memfault MCP server to investigate crashes and fix them directly in the codebase.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed (`npm install -g @anthropic-ai/claude-code`)
- A GitHub account with push access
- Access to the ShapeMate Memfault project

## Setup

### 1. Fork and clone the repo

Fork this repo on GitHub, then clone your fork:

```bash
git clone https://github.com/nRFCloud/shapemate-wearable.git
cd shapemate-wearable
```

### 2. Configure the Memfault MCP server

```bash
claude mcp add memfault \
--transport http https://demo-api.memfault.com/api/v0/organizations/acme-inc/projects/shapemate/mcp \
--header "Authorization: Basic <YOUR_MEMFAULT_API_KEY>"
```

Replace `<YOUR_MEMFAULT_API_KEY>` with a Basic Auth User API Key. You can find this by logging into [Demo](https://demo.memfault.com/login-sales) with the [`francois` account in 1password](https://start.1password.com/open/i?a=RVHYDAXE4NADPPTY6PYY3E63WM&v=q5w73gekq5fvrcl42qouqruw5q&i=ochvre5krrcj7mgxfqvm453uuq&h=my.1password.com), then navigating to [Profile Settings](https://demo.memfault.com/organizations/acme-inc/projects/shapemate/profile) to copy the API key.

❗❗❗ Enable developer mode (command+shift+d) to show "Copy as Basic Auth Token" ❗❗❗

<img width="3284" height="1906" alt="image" src="https://github.com/user-attachments/assets/586ddfdb-73c5-405a-a5ab-18e117067abf" />


### 3. Look up the current issue IDs

Issue IDs may change between demo data refreshes. Find the issues for `gatt_send_next_pkt`, `send_fitness_data_to_companion` and `check_shortcut` and copy their IDs from the URL. For instance

## The Demo

### Flow 1: Investigate and fix a single issue

Start Claude Code in the repo:

```bash
claude
```

**Prompt:**

> "Memfault issue <ISSUE_ID> is causing crashes on our ShapeMate devices. Can you investigate the root cause and open a PR with a fix?"

**What happens:** Claude will:
1. Call the Memfault MCP to fetch the issue details and trace data
2. Read the stacktrace and logs from the crash
3. Find the corresponding source files in the repo
4. Identify the bug and write a fix
5. Create a branch and open a PR on GitHub

### Flow 2: Find and fix the most impactful issue

**Prompt:**

> "Tell me about the most impactful issue and open a PR with a fix."

**What happens:** Claude will:
1. List all open issues from Memfault, sorted by trace count
2. Identify the highest-impact issue based on trace count and affected devices
3. Fetch traces and stacktraces to understand the root cause
4. Find the corresponding source files and write a fix
5. Create a branch and open a PR on GitHub

**Why this is cool:** The developer doesn't need to know any issue IDs or even look at the Memfault dashboard. Claude autonomously finds the most impactful crash across the entire fleet and fixes it.

### Flow 3: Triage multiple issues at once

**Prompt:**

> "We have three open Memfault issues: <ID_1>, <ID_2>, and <ID_3>. Can you investigate all of them, tell me which is the most critical, and fix the highest-priority one first?"

**What happens:** Claude will:
1. Fetch all three issues in parallel via the MCP
2. Compare severity (device count, trace count, fault type)
3. Rank them and explain the reasoning
4. Fix the most critical one and open a PR

## Talking Points

- **No context-switching**: The developer never leaves their terminal. Crash data from Memfault flows directly into the coding workflow.
- **Real crash data, real fixes**: Claude isn't guessing — it reads actual stacktraces, register dumps, and device logs from production devices to pinpoint bugs.
- **Parallel investigation**: Multiple issues can be triaged simultaneously, something that would take a human engineer much longer to context-switch between.
- **End-to-end**: From "we have a crash" to "here's a PR with the fix" in a single conversation.

## Resetting the Demo

Main is protected — PRs cannot be merged. To reset after a demo, close the open PRs and delete their branches:

```bash
gh pr list --state open
gh pr close <PR_NUMBER> --delete-branch
```
