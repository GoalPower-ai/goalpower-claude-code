# GoalPower for Claude Code

Work on your job search with GoalPower, from Claude Code. Claude reads your plan and where you stand in it, works
through your next step with you, keeps what you tell it, and writes résumés and cover letters tailored to a job as
files on your computer.

You need a GoalPower account: [goalpower.ai](https://goalpower.ai).

## Install

From Anthropic's plugin directory: type `/plugin directory` in Claude Code and find
GoalPower. Or straight from this repository:

```
/plugin install goalpower --marketplace GoalPower-ai/goalpower-claude-code
```

Then type `/mcp`, choose **goalpower**, and sign in.

In the Claude Code panel of VS Code or another editor, typed `/plugin` commands with more after them don't run.
Type `/plugin` on its own instead, add `GoalPower-ai/goalpower-claude-code` on the **Marketplaces** tab, then install
**goalpower** and choose **Install for you**.

GoalPower's guidance and tools load in every Claude Code session where the plugin is on. To keep it out of a project,
turn it off there with `/plugin`.

## How to connect

1. Install the plugin.
2. In Claude Code, type `/mcp` and choose **goalpower**.
3. A browser tab opens. Sign in with Google, the same way you sign in to GoalPower, and choose **Allow**.
   Signing in with a work or school Google account? You'll see one warning first. After it, go back to Claude Code,
   type `/mcp` and choose goalpower again.
4. Type `/goalpower:goalpower`.

## What it reads

Your plan and its steps, and where you stand in it; the records you keep in your lists, such as applications,
companies and stories from your work; the people on your list; your meetings and what's happened along the way.

On your computer, Claude is told to read only a file you name or point to, such as your CV or a job post you saved.

## What it can change

Finish a step, bring one back, or mark it not needed, and close a plan you've met. Keep, change, move and link your
records. Keep the meetings and events you tell it about. Answer GoalPower's questions about you with what you tell it,
and keep or set aside a goal when you choose. Change how your lists are set out.

It can remove a record, an event or a meeting it kept, or forget a need it noted, and we ask it to check with you
first.

It can't delete your account, change Settings or see billing.

Want it only to read? In GoalPower, open **Settings → Connected chats** and turn off **Can change things too**
beside it.

## Files it writes

When you ask for a résumé or a cover letter for a job, Claude saves it as a file in a folder you choose, and is told
never to overwrite a file. Those files stay on your computer. If you say yes, it also keeps the tailored résumé's text
with the job in GoalPower.

## What it sends, and where

- To GoalPower (app.goalpower.ai): its requests to read and save your plan and records, signed in as you.
- To job sites, when you ask it to look for jobs: Claude opens the pages of job sites GoalPower lists as open to it,
  searching for the job titles you're looking for. It works from your job-alert emails for every other site, if you've
  connected your email to Claude.
- To the AI company behind your Claude Code (Anthropic, if you use Claude Code with a Claude account): everything
  Claude reads, from GoalPower and from your files, under your own agreement with them, not under GoalPower's.
  Whether it's used for training depends on your plan and settings with them.
- What Claude Code reads is also kept in its files on your computer, and stays there after you disconnect. GoalPower
  can't delete those copies.

The plugin itself collects nothing. GoalPower's privacy policy: [goalpower.ai/privacy](https://goalpower.ai/privacy).

## How to disconnect

In GoalPower, open **Settings → Connected chats** and choose **Disconnect**. That stops that connection straight away.
If you connected from more than one computer, each one is listed. Disconnect each.

Logging out in Claude Code (`/mcp` → **goalpower** → **Clear authentication**) also ends the connection: it disappears
from Settings → Connected chats.

## Help

[goalpower.ai/help](https://goalpower.ai/help)

## Licence

MIT. See [LICENSE](LICENSE).
