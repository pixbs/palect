# Contributing

Anyone can open an issue. For now only collaborators can open pull requests.

## Once in each clone

`git config core.hooksPath .githooks` switches on the commit hook. It needs Node 22 or newer.

## From issue to merge

1. Every change starts as an issue. It holds one part, code only, and says when it is done.
2. Branch from `main`: `<type>/<issue>-<slug>`, for example `feat/12-window-frame`.
3. Open one pull request per issue. Its title is a Conventional Commit with a lower-case subject: `feat: window frame`. Its description starts with `Closes #12`, then says in up to three lines what changed.
4. When the required checks pass, the pull request is squash-merged. The commit takes the pull request's title.

Above about 800 hand-written lines, split the issue.

## What the checks enforce

| Check | Enforces |
|---|---|
| `conventions` | No tool attribution in the title, the description, the branch name or any commit's message, author or committer. No bot as author. A Conventional Commit title. A linked issue. |

`main` takes squash merges of up-to-date branches only. Nobody bypasses that.

## No tool attribution

- Commits, pull requests, issues and comments carry no co-author line for a tool, no "generated with" footer and no session link. A branch carries no tool's name.
- The commit hook removes such lines and refuses the commit if any are left. `conventions` fails on what still gets through.

## Licence

A contribution comes under the licence named in [README.md](README.md).
