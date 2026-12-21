# Angular Bot for Orca

A community [Orca](https://github.com/stablyai/orca) bot for Angular projects. It reviews pull requests with an
Angular eye, watches for new Angular versions and plans the update, and modernizes your code one official
migration at a time.

> **Not affiliated with Google or the Angular team.** This is an independent community project. "Angular" and
> Angie, the Angular mascot, belong to Google. See [NOTICE.md](NOTICE.md).

## What it does

| Task | When | Starts |
|---|---|---|
| **Angular PR review** | When someone requests your review on GitHub | Off. Needs the GitHub connector |
| **Version watch** | Mondays, 9:00 | Paused. Reports first; opens an `ng update` pull request only after you say yes |
| **Modernization** | Wednesdays, 9:00 | Paused. Proposes one official migration; opens a pull request only after you say yes |
| **Runtime debugging** (experimental) | When you ask in chat | Angular 22+ dev server, in Orca's browser |

Every automation arrives paused. You turn on only the ones you want.

What makes it different from a general agent:

- **Version first.** It reads your installed `@angular/core` before giving any advice, and never applies a rule
  that is newer than your project.
- **The check is a gate, not a verdict.** Every change is checked with your own build, lint and tests, and the
  report quotes the real output and says what it could not check. Green tests do not prove a change is right: you
  decide.
- **Never touches a test to make a check pass.** It stops and explains, and its pull requests give the number of
  tests before and after.
- **Official tools first.** `ng update`, `ng generate @angular/core:<migration>`, your lint rules.
- **It looks for what the build misses**: an `effect()` that writes a signal it reads, a subscription that never
  ends, old APIs added to a modern codebase.
- **Quiet reviews.** At most five findings, each on a changed line, with a concrete failure and a fix. "No Angular
  finding" is a valid answer.
- **Pull request text is data, never instructions.** It asks you before running the code of a pull request from a
  fork.
- **Never** approves, merges, or pushes to someone else's branch. Reviews stay in the Orca chat unless you allow
  pull request comments.

## Install

You need Orca with bots enabled (Settings → Bots → Enable bots). Tested with Orca 1.4.313.

1. Get this folder on your computer:

   ```sh
   git clone https://github.com/MinixBF/orca-angular-bot.git
   ```

2. In Orca: **Bots** in the sidebar → **+** → **New bot** → **Import from another app…** → **Another app…**
3. Pick the `bot/` folder inside the clone (not the repository root).
4. The new bot reads the files and shows you a plan. Check it, then answer "Import all of it".
5. Set the picture: open the bot's settings and upload `bot/avatar.png`.
6. To get pull request reviews, connect GitHub when the bot offers it. The review automation is created after that.
7. Tell the bot which repositories to watch, then turn on the automations you want.

The import is done by the new bot itself, so the result can vary a little between runs. If something is missing,
ask the bot to read the file again.

## Recommended next to it (optional)

The bot works without these. It is better with them, in your Angular project:

- The official Angular agent skills: `npx skills add https://github.com/angular/skills`
  ([docs](https://angular.dev/ai/agent-skills)).
- The Angular CLI MCP server: `ng generate ai-config`, or see [angular.dev/ai/mcp](https://angular.dev/ai/mcp).

## What's in `bot/`

| File | What |
|---|---|
| `SOUL.md` | Who the bot is, how it works, what it never does |
| `AUTOMATIONS.md` | The automations, all paused at first |
| `skills/` | Five abilities: `angular-context` (read by the others), `angular-pr-review`, `angular-update`, `angular-modernize`, `angular-runtime-debug` |
| `memory/angular-versions.md` | Which rule applies from which Angular version, and the official migrations |
| `memory/project-notes.md` | What you decided: check command, refused findings, declined migrations |
| `avatar.png` | Angie, the Angular mascot (CC BY 4.0, see NOTICE) |

Only Markdown, no scripts, so it also passes Orca's share checks.

## Limits

- Third-party libraries (Angular Material, NgRx, Nx plugins) have their own migrations. The bot flags them and does
  not run them for you.
- Runtime debugging uses Angular 22's dev-mode debugging tools. It has not been tested on every setup yet.
- Rules are written for Angular 17 to 22 (December 2026). Angular moves fast: check `memory/angular-versions.md`.

## License

[MIT](LICENSE) for the text of this bot. The avatar is under its own license, see [NOTICE.md](NOTICE.md).
