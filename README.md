### Hi, I'm Jacob.

I'm a builder and a CS student. I run my work, my classes and my life through one system I built: **NeoCortex**, a personal operating system for me and my AI coding agents. It is made of plain files.

## NeoCortex

Most AI setups forget everything when the chat ends. Mine doesn't, because the memory is just folders.

- **Folders are the brain.** One root folder. One folder for each business or part of my life. The same rooms inside each one, so an agent can find anything without being told where to look.
- **One loop.** Before an agent acts, it looks up what I already know. After it acts, it files what it learned as a dated note in the folder that owns it.
- **Rules that check themselves.** A checker with no AI in it runs every night and flags anything filed in the wrong place. Guards stop an agent from texting or emailing anyone on its own.
- **A knowledge graph on top.** It indexes everything I've filed, so any chat can ask "what do we know about this?" before it starts.
- **Works with more than one agent.** Plain Markdown, shell scripts and git. Any agent CLI that reads a rules file can run it.

Lots of agents work in it at once, every day. The kit below is the same system with my stuff taken out.

## The kit (public)

**[neocortex-kit](https://github.com/jacobwillard903/neocortex-kit)** is NeoCortex in a box. Hand your agent one document and it asks you a few questions, builds your folders, moves in what you already have and explains why every piece is there.

It comes with **62 skills**: jobs you start by typing `/` and a name. A few of them:

- a structure keeper and a brain dump (`/offload`) that gets what's in your head onto disk
- handoffs and closeouts so a long job survives a new chat
- a business doctor that finds the one thing holding a company back
- a security scan for apps you built with AI
- a copy reviewer, content tools, a tutor, mail and calendar
- helpers for running many chats at once
- a video set for launch clips

Full list: [skills/README.md](https://github.com/jacobwillard903/neocortex-kit/blob/main/skills/README.md). Why it's built this way: [reading/](https://github.com/jacobwillard903/neocortex-kit/tree/main/reading), ten minutes for all six docs.

## The other pieces

These ship with the full package. Two live in the kit. The three Mac apps are invite-only for now.

| Piece | What it does |
|-------|--------------|
| **NeoVault** | One password vault on your own Mac. Agents sign in to websites for you and never see a password. ([in the kit](https://github.com/jacobwillard903/neocortex-kit/tree/main/neovault)) |
| **Neo Browser** | A real Chrome window your agents use for website jobs, signed in as you. Every agent gets a background tab. It never takes your screen. ([in the kit](https://github.com/jacobwillard903/neocortex-kit/tree/main/neo-browser)) |
| **Neo Router** | A Mac app that holds all your AI plan logins in one place, so every chat uses them and you see how much of each plan is left. |
| **NeoSpeak** | A menu bar dictation app. Hold a key, talk, let go, and the words land where you're typing. It also records and transcribes calls. Everything runs on your Mac. |
| **NeoTracker** | Shows what every chat is doing, which ones need you and what your AI use costs. |

## How I work

I keep my work in files, not in my head. If it isn't written down in the right folder, it didn't happen. Anyone could build a setup like this. This one is mine, and it's open.
