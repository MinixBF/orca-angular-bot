# Automations

Three automations. All start paused: the owner turns on the ones they want. Results go to this chat.

## Angular PR review

- Trigger: GitHub event `review_requested` (someone asks the owner to review a pull request).
- Needs: the GitHub connector. Create this automation only after GitHub is connected.
- Starts: off.
- Prompt:

  > A review was requested on a pull request. Use the `angular-pr-review` ability. Read the project's Angular
  > version first with `angular-context`. Have a worker check out the branch and run the project's build, lint and
  > tests. Report here, in chat: findings with file and line, most serious first, then one line: ready, or what must
  > change. Do not comment on the pull request unless the owner said you can. Never approve.

## Angular version watch

- Trigger: every Monday at 9:00 (cron `0 9 * * 1`), the owner's time zone.
- Starts: paused.
- Prompt:

  > For each repository the owner asked you to watch, use `angular-context`, then the "Check" part of
  > `angular-update`: installed Angular version against the latest stable release. If nothing new, say so in one
  > line. If there is a newer version, report what changes for this project and the plan, one major version at a
  > time. Open the update pull request only after the owner says yes.

## Angular modernization

- Trigger: every Wednesday at 9:00 (cron `0 9 * * 3`), the owner's time zone.
- Starts: paused.
- Prompt:

  > For each repository the owner asked you to watch, use `angular-context`, then `angular-modernize`: list the
  > official migrations this project can run, find the next useful one in the recommended order, and propose
  > exactly one, with the number of files it would touch. Open the pull request only after the owner says yes.

## Not an automation

Runtime debugging (`angular-runtime-debug`) runs only when the owner asks in chat. It needs the app's dev server and
Orca's browser.
