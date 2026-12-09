# Sovra Claude plugin

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin that lets
**Claude**, Anthropic's coding helper (Claude Code), do the coding in your Sovra
projects.

Install it with one click, press **Set up Claude** and **Sign in**, then choose
Claude under **More → Who does the coding** in any Code project. Sovra's own
helper stays, and you can switch between them project by project.

## What you get

Everything on Sovra's Code page works the same with Claude doing the coding:

- Every step, change and plan shows in the conversation, with your files beside it.
- **Ask first**, **Edits allowed**, **Plan only** and **Auto** decide what may happen
  without asking. Claude is told to ask before each change, and Sovra's own
  rules answer for you, so the same approval cards appear.
- **Stop** stops it. **Undo** puts your files back as the request found them.
- It can search what Sovra remembers about you and your work.
- Claude's own model choices appear under **More**.

## What you need

- A Claude plan (Pro, Max, Team) or a key from Anthropic's Console. You sign in with Anthropic yourself, in
  Anthropic's own program. Sovra never sees or stores your password or key.
- **Node.js** (the LTS version). Sovra starts Claude through
  [`claude-agent-acp`](https://github.com/agentclientprotocol/claude-agent-acp), a small open program
  that runs on it. **Set up Claude** installs Node.js if it is missing.
- Sovra with the **Who does the coding** choice under **More** in Code.

## Use it

1. In Sovra, open **Plugins → Made by Sovra** and press **Install** on **Claude**.
2. Press **Set up Claude**. Sovra installs what is missing; each step asks first.
3. Press **Sign in** and sign in with Anthropic in the browser window that opens.
4. Open **Code**, open a project, press **More** and choose **Claude** under
   **Who does the coding**.

## Skills

| Skill | What it is for |
| --- | --- |
| Set up Claude as my coding helper | Installs Anthropic's program, signs you in, shows where to choose it |
| Sign in to Claude | Signs in with a plan, or shows how to use a key; switches account |
| Check Claude is ready to code | Finds what is wrong when a request fails, and what each message means |
| Code with Claude | How to choose it, and what is the same and different when it codes |
| Remove Claude from this computer | Stops using it, signs out, or removes Anthropic's program |

## How it works

This plugin is instructions only: plain-English skills that Sovra's helper follows, with
every command shown on an approval card. It contains no code and starts nothing itself.

Sovra talks to Claude over the open
[Agent Client Protocol](https://agentclientprotocol.com). The command Sovra starts is
part of Sovra, not of this plugin (`claude-agent-acp` if it is installed, otherwise `npx -y @agentclientprotocol/claude-agent-acp@0.115.1`), so a change to this repository can never
make Sovra run a different program.

Anthropic's terms decide what a Claude plan may be used for in other apps. Signing in to Anthropic's own program yourself, as this plugin does, is how Anthropic says a plan is used; Sovra never receives or stores the sign-in. A key from Anthropic's Console is always allowed.

Claude and Claude Code belong to Anthropic. This plugin is made by the Sovra team and
is not affiliated with or endorsed by Anthropic.

## Check a change

The **Check plugin** workflow runs Sovra's own import rules on every push, so what
Sovra would add from this repository is known before anyone installs it.

## Licence

[MIT](LICENSE).
