# Palect: rules for coding agents

A native design tool for people and agents, in Rust, for Windows and macOS. Nothing is built yet.

## Enforced, not asked

1. No tool attribution anywhere: no co-author trailer or "generated with" line in a commit, pull request, issue or comment, no session link, no tool's name in a branch, no bot as author.
2. A pull request title is a Conventional Commit with a lower-case subject: `feat: window frame`.
3. A pull request closes one issue: its description starts with `Closes #n`.

The commit hook and `.claude/hooks/guard.js` enforce the first on your machine. The required check `conventions` enforces all three. Do not work around them.

## Commands

| Command | Does |
|---|---|
| `git config core.hooksPath .githooks` | Switches on the commit hook |
| `bash scripts/repo/apply-settings.sh --check` | Compares the live GitHub settings with the files here |

- Cost of the hook: run its command once in each clone, and have Node 22 or newer. Forgotten, only `conventions` catches a bad message.
- Build, lint and test commands join this table with the parts that bring them.

## Where things are

| Path | Holds |
|---|---|
| `scripts/attribution/` | The guard: `patterns.txt` is the one list, `check.mjs` reads it |
| `scripts/repo/apply-settings.sh` | GitHub settings, labels and milestones |
| `.github/rulesets/` | The rules of `main` and of Actions |
| `.github/workflows/conventions.yml` | The required check |

A change to the repository's rules is a pull request to these files. The owner runs the script after the merge.

## From issue to merge

1. Take one issue. It holds one part, code only. Its title is in plain words, and it says when it is done.
2. Branch `<type>/<issue>-<slug>` from `main`.
3. Build only what the issue lists. Above about 800 hand-written lines, stop and split it.
4. Open one pull request: `Closes #n`, then up to three lines on what changed.
5. When the required checks pass: `gh pr merge <n> --squash --auto`.

- Milestones are S0 to S11, in order. S0 to S7 are the first scope.
- `conventions` is the only required check now. The part that builds the check `ci` (format, lint, tests, build) also adds it to `.github/rulesets/main.json`.

## Tests

- One group, one command.
- Unit tests stand beside the code.
- The other groups are folders in `tests/`: `image/`, `structure/`, `input/`, `swarm/`, `merge/`, and `fixtures/` for shared files. Each folder comes with the part that first fills it. No empty folders.
- A test asserts a behavior the issue lists.

## Smallest diff that passes

- Only what the issue lists. Nothing public without a caller.
- A comment is one sentence that says why.
- A new dependency needs a reason in the pull request and a license that fits ours. Code copied from others gets an entry in `NOTICE`.

## Writing

For README, docs, issues, pull requests, comments and chat answers:

- Bare-bone. Answer first, then only what the reader needs. No intro, recap or filler.
- Short sentences, small words. Fragments are fine. A needed technical term stays.
- One idea per bullet. Headings only when they help to find things. A table to compare.
- Same word for the same thing, same shape for the same kind of text.
- American English: color, license, behavior. Dates month first: Dec 28.
- No text that repeats what a label already shows.
- Short never drops a fact, a warning or an error. Code, quotes and legal text stay exact.
- Never guess. No source: say unknown, or ask.

## Private and public

- Issues, pull requests and code are public. No secret, real name, address or account number in any of them, fixtures included.
- Private planning notes exist outside the repository, in the folder named by `PALECT_PLAN` in the git-ignored `.claude/settings.local.json`. Nothing from them goes into code, commits, issues or pull requests, unless the owner says so.
- No `PALECT_PLAN`, as in a cloud session: work from the issue alone.
