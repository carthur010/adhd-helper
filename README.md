# ADHD Helper

An ADHD-friendly coach plugin for Claude. It breaks big tasks into tiny steps, builds a realistic day from Gmail and Google Calendar, rescues the emails you've been avoiding, and runs 15-minute focus blocks.

**Site:** see the GitHub Pages link in this repo's About section.

## Install

**Claude app:** download [`downloads/adhd-helper.plugin`](downloads/adhd-helper.plugin) and add it from the plugin menu.

**Claude Code:**

```
/plugin marketplace add carthur010/adhd-helper
/plugin install adhd-helper@adhd-helper
```

## Skills

| Skill | What it does | Try saying |
|-------|--------------|------------|
| Break It Down | Turns big, vague tasks into tiny steps with an easy first move | "I don't know where to start on this application" |
| Plan My Day | Reads your calendar and inbox, picks a Top 3, fits them into real open time | "Plan my day" |
| Inbox Rescue | Finds emails waiting on you and drafts short replies as Gmail drafts | "Who do I owe a reply?" |
| Focus Block | Runs 15-minute work sessions with a check-in and wrap-up | "Let's do a 15-minute block" |

## Works with

Gmail and Google Calendar. Nothing gets sent, scheduled, or deleted without an explicit yes.

## Repo layout

```
index.html                     GitHub Pages landing page
.claude-plugin/marketplace.json  Marketplace listing for Claude Code
plugins/adhd-helper/           The plugin source
downloads/adhd-helper.plugin   Packaged plugin for the Claude app
```

Built by Charles Arthur.
