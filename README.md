# ClawBuntu

> **Is this wanted? Is it needed?**
> This repository is a question, not a product. It exists to find out whether an
> operating system built on **Kubuntu**, **OpenClaw**, **opencode** and **Obsidian**
> is something people actually want to install — or whether the idea only sounds
> good on paper.
>
> **Discuss it → [Discussion #1](https://github.com/svensons001/ClawBuntu/discussions/1)**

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
open an issue, or tell me directly. A clear "no, not needed" is a useful answer
too — then this repository stays a sketch and nothing more.

## Status

Idea stage. No ISO, no packages, no build pipeline, no CI.

If the answer turns out to be "yes, needed", the next steps would be small and
verifiable: a remix script that adds the four parts to a stock Kubuntu ISO, one
test VM, one documented install, one honest list of what breaks.

## License

MIT — see [LICENSE](LICENSE).

MIT, © 2026 Sven Hotzkow
# ClawBuntu

> **Is this wanted? Is it needed?**
> This repository is a question, not a product. It exists to find out whether an
> operating system built on **Kubuntu** and **OpenClaw** is something people
> actually want to install — or whether the idea only sounds good on paper.
>
> **Discuss it → [Discussion #1](https://github.com/svensons001/ClawBuntu/discussions/1)**

---

## The idea

**Kubuntu** is a familiar, solid Ubuntu desktop with KDE Plasma and the usual
Ubuntu tooling. **OpenClaw** is an agent platform that runs agents, plugins and
skills locally, next to the person using the machine.

ClawBuntu would be both in one installable system: boot the installer, and land
on a normal Kubuntu desktop where a local agent is already there — configured,
running as a user service, able to work with the files on that machine, with no
account and no cloud round trip required.

## What it would look like

- Kubuntu LTS base, KDE Plasma, English UI, normal Ubuntu updates
- OpenClaw installed and running as a user service from first boot
- A local model served by Ollama, so the agent works offline out of the box
- Workspace, skills and identity files already in place after setup
- A small system settings page for the agent: on/off, which model, which memory
- Everything else stays plain Ubuntu: `apt`, Snap, Flatpak, drivers, printers
- No telemetry, no mandatory cloud account

## What it would not be

- Not a new distribution. A curated layer on top of Kubuntu, the way Ubuntu
  Studio is a layer on top of Ubuntu.
- Not a cloud product and not a lock-in. Pull the agent packages out and it is
  still a normal Kubuntu.
- Not a replacement for a desktop. It is a desktop with an agent in it.
- Not an official Ubuntu, KDE or OpenClaw project — it is an independent idea
  and would say so on every download page.

## The question

So: **should this exist?**

- Would you install an agent-native desktop, or is an agent platform on any
  distribution enough for you?
- Which matters more: the agent working fully offline, or the smallest possible
  install?
- Would you rather have an ISO, a post-install script for an existing Kubuntu,
  or a preconfigured VM image?
- Which base: current Kubuntu LTS, or whatever is newest?

Answer in [Discussion #1](https://github.com/svensons001/ClawBuntu/discussions/1),
open an issue, or tell me directly. A clear "no, not needed" is a useful answer
too — then this repository stays a sketch and nothing more.

## Status

Idea stage. No ISO, no packages, no build pipeline, no CI.

If the answer turns out to be "yes, needed", the next steps would be small and
verifiable: a remix script that adds the agent to a stock Kubuntu ISO, one test
VM, one documented install, one honest list of what breaks.

## License

MIT — see [LICENSE](LICENSE).

MIT, © 2026 Sven Hotzkow
