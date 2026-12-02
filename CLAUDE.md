# CLAUDE.md

This is www.sc4mp.org, the website of the SimCity 4 Multiplayer Project: a static site built on the Rubic CSS template, with Tabulator for the server list, which it reads from the SC4MP API (sc4mp-api).

## This repository

- Plain HTML, CSS and JavaScript, one folder per page (eg. `servers/`, `download/`). Keep the existing layout and styles.
- No build step: what's in the repository is what's served, so don't add tooling that needs one.
- Keep links that are already shared working (eg. `/discord`, `/download`).

## Rules for every SC4MP repository

These come from the project's owner (kegsmr). Follow them in every change, comment and pull request.

- **Gather context before starting any work.** Read as much as the task needs before changing anything: the code involved and the code
  that calls it, this file, README.md, CONTRIBUTING.md and other documentation, the issue or PR and its discussion, related issues and PRs,
  the git history of the lines you're changing (git log, git blame), and the tests. Changes that span repositories (eg. the launcher,
  the server and the DLL) need the other repositories read too. If something still isn't clear, ask instead of guessing.
- **Never merge or close pull requests**, and don't close issues either. The owner does that.
- **Never change version numbers**, and don't suggest any: not in code, PR titles, branch names, release notes or anywhere else. The owner decides them.
- **Keep changes small and focused.** Change only what the task needs, and follow the code and file structure that's already there.
- **Keep it simple.** Pick the simplest solution that works. Don't add options, layers or abstractions the task doesn't need.
- **Keep bug fixes minimal.** Fix the cause with the fewest lines you can. Don't refactor or tidy unrelated code in the same change.
- **Check how the old code handled it first.** Before changing behavior, read the git history and the existing code for the same problem. Keep what worked and don't redo it a new way.
- **Share code, don't copy it.** If the same logic is needed in a second place, reuse it or move it somewhere both can use it.
- **Follow the existing conventions** for naming, file layout, settings and UI wording, even if you would do it differently.
- **Keep logs and comments short.** One short line per log message. Log only what helps someone find a problem.
- **Test visible changes on Windows** (the main platform for players) and include screenshots in the PR.
- **Style:** tabs for indentation. No inline ifs or ternaries (`a if b else c`, `x ? y : z`): write a plain if/else.
- **Comments and docstrings** are in plain, simple language with no jargon. They say *why* the code is there, not *what* it does, so anyone can review it. Split long comments into short lines.
- **Python is 3.8**, the last version that runs on Windows 7. Don't use newer syntax or modules. Don't add an external module without the owner's approval; one that's optional must fail gracefully when it isn't installed (see CONTRIBUTING.md in sc4mp-client).
- **Issues and pull requests:** work starts from an issue. Name the branch and the PR title `<issue number>-<short-slug>` (eg. `451-refresh-in-game`), put "Closes #<issue>" in the PR description, and assign the PR to kegsmr.
- **Bug fixes go to main.** A long-running feature branch gets main merged into it; don't open separate bug-fix PRs against a feature branch.
- **Show that it works:** say how the change was tested, with test output, and screenshots for anything visible.
- **Never put passwords, tokens or other secrets** in code, logs, comments or PRs.
