# Skills

A collection of [Agent Skills](https://agentskills.io/) for software development.

| Skill | Purpose |
| --- | --- |
| [cpp-reasonable-doc](cpp-reasonable-doc/) | Write and review C++ documentation from the caller's perspective. |

## Installation

On macOS or Linux, clone the repository once and link each skill you want to use into `~/.agents/skills/` for Codex and GitHub Copilot.

```sh
git clone https://github.com/lucteo/skills.git ~/work/ai/skills
mkdir -p ~/.agents/skills
ln -s ~/work/ai/skills/cpp-reasonable-doc ~/.agents/skills/
```

Pulling changes in the checkout updates all linked skills.

## License

[MIT](LICENSE) © 2026 Lucian Radu Teodorescu.
