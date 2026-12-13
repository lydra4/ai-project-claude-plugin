# ai-project-claude-plugin

## Install

```bash
claude plugin marketplace add lydra4/ai-project-claude-plugin
claude plugin install ai-project@lydra4-plugins --scope project
```

Projects made from the template run both commands in `make setup`.

## Skills

| Skill | Use it to |
|---|---|
| `/ai-project:check-work` | Check your changes, add missing tests, and run `make test` and `make check` |
| `/ai-project:commit-message` | Get Conventional Commit messages for the current changes |
| `/ai-project:new-module` | Create a module in `src/` with a matching test |
| `/ai-project:systematic-debugging` | Find a bug's root cause before proposing a fix |
| `/ai-project:verification-before-completion` | Run checks and confirm the output before saying work is done |

## What a project needs

- A `CLAUDE.md` with a `## Layout` section that names the test path, for example `tests/test_<module>.py` or `tests/unit/<package>/test_<module>.py`. `check-work` and `new-module` read it.
- `make test` and `make check`, with the environment managed by uv or conda.

## License

`systematic-debugging` and `verification-before-completion` carry their own MIT License (Copyright (c) 2025 Jesse Vincent); see the `LICENSE` file in each folder.
