# sadjow-plugins

Optional workflows for development, communication and web quality.

Choose one client and install the plugin you want. The examples install the first
plugin below. Replace its name before `@` to select another. Start a new session.

## Codex CLI

```sh
codex plugin marketplace add https://github.com/sadjow/agent-plugins.git
codex plugin add personal-context@sadjow-plugins
```

## Claude Code

```sh
claude plugin marketplace add https://github.com/sadjow/agent-plugins.git
claude plugin install personal-context@sadjow-plugins
```

For a client with ZIP import, download one [plugin archive](https://github.com/sadjow/agent-plugins/releases/latest).
Individual skills and the [selection](https://github.com/sadjow/skills/tree/978e3b9511092e255784c192901d4d204c53c6e0)
live in the source repository. Avoid installing the same skill twice.

Automatic skills can be selected by the client. Invoke manual skills explicitly.

## personal-context

Resume a session, coordinate a project's workstreams or understand a pull request at a high level.

- [next-step](plugins/personal-context/skills/next-step/SKILL.md) (auto)
- [project-workstream-coordination](plugins/personal-context/skills/project-workstream-coordination/SKILL.md) (auto)
- [explain-pr-at-high-level](plugins/personal-context/skills/explain-pr-at-high-level/SKILL.md) (auto)

## personal-writing

Ask explicitly for feedback on wording, explanations or leadership communication.

- [make-wording-precise](plugins/personal-writing/skills/make-wording-precise/SKILL.md) (manual)
- [explain-and-present](plugins/personal-writing/skills/explain-and-present/SKILL.md) (manual)
- [communicate-as-servant-leader](plugins/personal-writing/skills/communicate-as-servant-leader/SKILL.md) (manual)

## web-quality

Build and test accessible interfaces that stay usable during asynchronous updates.

- [accessible-web-interactions](plugins/web-quality/skills/accessible-web-interactions/SKILL.md) (auto)
- [web-interaction-resilience](plugins/web-quality/skills/web-interaction-resilience/SKILL.md) (auto)
- [playwright-reactive-ux-testing](plugins/web-quality/skills/playwright-reactive-ux-testing/SKILL.md) (auto)
