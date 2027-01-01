# ClawBuntu

> **Where this is meant to go:** one long-term aim is a private foundation under
> German law, called **Serenity** — meant to hold not only this project but
> everything in my own repositories, public and private alike. The name
> **Serenity Lightning** is already a registered word mark. None of it exists yet
> — no entity, no paperwork, no money — so read it as an intention, not a promise.

> **Supporters wanted — many of them.**
> This cannot be built by one person. **We need many supporters who take part:**
> with ideas, with criticism, with testing, with words, with code — with any kind
> of help at all. You do not need a finished patch, a title or a job in IT to be
> useful here. If the idea is right, it will only ship as a shared effort.
>
> **→ [Who I need](#who-i-need)**

> **Is this wanted? Is it needed?**
> This repository is a question, not a product. It exists to find out whether an
> operating system built on **Kubuntu**, **OpenClaw**, **opencode** and **Obsidian**
> is something people actually want to install — or whether the idea only sounds
> good on paper.
>
> **Discuss it → [Discussion #1](https://github.com/svensons001/ClawBuntu/discussions/1)**

> **Language: English.**
> Discussions, issues, pull requests and commit messages are written in English,
> so that everyone can follow along. An idea posted in another language is fine
> and welcome — the answer will be in English.

---

## The idea

ClawBuntu would be one installable system instead of four things you assemble
yourself: boot the installer, land on a normal Kubuntu desktop, and the agent is
already there, the terminal agent is already there, and your notes already have
a home in plain Markdown.

No account, no cloud round trip, nothing that only works while a subscription
runs.

## The four parts

- **Kubuntu** — the base system: Ubuntu with KDE Plasma, `apt`, Snap, Flatpak,
  drivers and normal Ubuntu updates. Nothing exotic, nothing self-built.
- **OpenClaw** — the agent platform: agents, plugins and skills, running as user
  services that start with the session.
- **opencode** — the terminal and coding agent beside it, so work happens where
  the files are: shell, git, builds, edits.
- **Obsidian** — an app on top of a plain Markdown vault that holds notes and
  memory. The vault is usable with or without the app; the files stay readable
  in any editor.

## What already exists

Nothing here has to be invented first. Everything below already runs on my own
machine and is public. What is missing is not the parts. What is missing is the
decision to ship them as one system, and the people to do it.

**Everything goes in — eventually.** Not just the list below: everything we build
and keep in our own repositories, the public ones and the private ones alike, is
meant to end up in ClawBuntu, so that one system carries all of it instead of a
pile of separate projects that each need their own setup. The list that follows
is what is ready today. It is not the limit.

- An agent platform with agents, plugins and skills, running as user services
  that start with the session — including a fork with a native voice pass
- A desktop chat and work surface beside the terminal agent, so one workspace
  has two ways in: `opencode` in the shell, a GUI on the same files
- An agent editor in the settings: model, mode, step budget, instructions and
  permission rules per agent, plus a small utility model for titles, summaries
  and compaction
- A local model served by Ollama, with a 1M-token context kit and a LoRA that
  gives a small local model a personal writing voice
- Live context accounting: how full the window is, and when compaction hits
- MCP bridges between the agent platform and the desktop over SSH — no open
  ports to expose
- A plain-Markdown vault for notes and memory, and the tooling around it
- Optional companions: a phone bridge to a messenger app, encrypted
  agent-to-agent chat between two installations

Not all of it belongs in an ISO. Some of it is lab, some is a side project.
**Which parts go in is exactly the kind of decision I would like to make with
the people who would actually use it.**

## What it would look like

- Kubuntu LTS base, KDE Plasma, English UI, normal Ubuntu updates
- OpenClaw installed and running as a user service from first boot
- opencode installed and ready in the terminal, with the same workspace as the
  agent platform — one set of files, two ways to work on them
- A local model served by Ollama, so all of this works offline out of the box
- A Markdown vault for notes and memory, shipped ready for Obsidian but not
  dependent on it
- Workspace, skills and identity files already in place after setup
- A small system settings page for the agent: on/off, which model, which memory
- Everything else stays plain Ubuntu: `apt`, Snap, Flatpak, drivers, printers
- No telemetry, no mandatory cloud account

## What it would not be

- Not a new distribution. A curated layer on top of Kubuntu, the way Ubuntu
  Studio is a layer on top of Ubuntu.
- Not a cloud product and not a lock-in. The notes are Markdown files, the agent
  packages can be removed, and what is left is a normal Kubuntu.
- Not a replacement for a desktop. It is a desktop with an agent in it.
- Not an official Ubuntu, KDE, OpenClaw, opencode or Obsidian project — it is an
  independent idea and would say so on every download page.

## The question

So: **should this exist?**

- Would you install an agent-native desktop, or is an agent platform on any
  distribution enough for you?
- Do you want OpenClaw *and* opencode in the same system, or is one of them
  enough?
- Do your notes belong in a portable Markdown vault you can open in Obsidian, or
  do you keep them somewhere else entirely?
- Which matters more: everything working fully offline, or the smallest possible
  install?
- Would you rather have an ISO, a post-install script for an existing Kubuntu,
  or a preconfigured VM image?
- Which base: current Kubuntu LTS, or whatever is newest?

Answer in [Discussion #1](https://github.com/svensons001/ClawBuntu/discussions/1),
open an issue, or tell me directly — in English, please. A clear "no, not needed"
is a useful answer too; then this repository stays a sketch and nothing more.

## Who I need

Right now this is one person's idea, and one person cannot build an operating
system. **If this is wanted, I need many more people** — for the work and for the
thinking. Wherever you can help, you are welcome:

- **Implementation** — people who actually build it: ISO remixing, packaging,
  the installer and first-boot setup, KDE integration, the settings page,
  testing on real hardware, and saying honestly when something does not work.
- **Ideas and criticism** — people who say what is missing, what is wrong and
  what should be left out. A well-argued "don't do this" is worth as much as a
  patch.
- **Other distributions and derivatives** — if you want to take the idea and
  ship your own spin, remix or fork, do it. Nothing here is meant to stay the
  only version, and I would rather see five honest attempts than one perfect
  ISO that never ships.

Translations, documentation, design and testing on hardware I do not own are
just as welcome. You do not have to be a developer to be useful here — an
opinion from someone who would actually use this counts.

## Status

Idea stage. No ISO, no packages, no build pipeline, no CI.

If the answer turns out to be "yes, needed", the next steps would be small and
verifiable: a remix script that adds the four parts to a stock Kubuntu ISO, one
test VM, one documented install, one honest list of what breaks.

## Contributing

- Discussions, issues, pull requests and commits: **English**, please.
- Small, verifiable steps beat big plans.
- Say what you tried and what broke. That is more useful than a polished
  description of what should work.

## License

MIT — see [LICENSE](LICENSE).

MIT, © 2026 Sven Hotzkow
