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
