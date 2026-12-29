---
name: setup
description: 'Use when the user says "setup", "set up this repo for the factory" or "is this repo ready": check that a project is ready for the factory loop, prove its commands, verify the connections and the tracker, propose the instructions file as a pull request, report what is missing and where to fix it, and offer a first ticket.'
---

# Setup

The owner has a repository and wants the factory loop (`ideate`, `spec`, `build`, `ship`) to work on it. Read what the repo already says, prove its commands by running them, check every connection the loop depends on, get the instructions file right through a pull request the owner merges, and tell them in one report what is ready and what is still theirs to fix. Setup runs once per project, outside the loop, and again whenever the owner asks whether the repo is still ready.

The owner is in the session for this one. Setup asks a few questions and waits for a yes before it writes anything, so it is not an unattended run.

Five principles explain the rules below:

- **The instructions file is the owner's.** Every later agent obeys it, so a change to it is a change to every agent. Setup drafts and proposes; the file reaches the repo only through a pull request the owner merges.
- **Verify connections, never create them.** Accounts, integrations and permissions are the owner's to grant. Setup proves what works and says exactly what is missing and where to connect it.
- **Stateless and safe to re-run.** Setup remembers nothing between runs, so every run checks everything again from the repo, the tracker and the connections. A re-run on a ready repo changes nothing, except that it offers the New work section when the file lacks it (section 5), and no run duplicates a project, a branch, a pull request or a ticket.
- **Ask only what the repo cannot say.** Files answer most questions. The owner is asked only for what no file can tell, which is usually how the app reaches users and where to check it live.
- **Evidence, not claims.** A command goes in the instructions file only if setup ran it and saw it work. One it could not find, or that failed, is reported as missing, never guessed.

## 1. Read the repo and prove the commands

Read the README, the instructions file if there is one (`AGENTS.md` or `CLAUDE.md`), the package scripts and build files (a package manifest, a lockfile, a makefile or task runner), and the CI configuration if there is one, since it often runs the real test and lint commands. Find the default branch from the remote; when the remote names none, or names a branch that does not exist, take the only branch or the one the README or CI names, and recommend setting it as the default in the report. If no repository is attached to the session, stop and say where to attach one, because everything else depends on it.

Find the commands to install, run, test and lint, and run each one in that order:

- **Install** worked when it finished without errors. The lockfile decides the package manager, or the package manifest when there is no lockfile. A repo with nothing to install says so; that is not a gap.
- **Run** worked when the app came up: it printed its ready line or answered on its port. Stop it afterwards. A command-line tool worked when it did its job and exited cleanly. A library with no app to start has nothing to run, and the file says so.
- **Test** worked when the suite ran to the end and reported. Try only a runner the repo points to (a script, a config, a test folder); one that finds no tests is no test command. A suite with failing tests is a working command with a red baseline: it goes in the draft, and the failures go in the report, because `build` will meet them on every run.
- **Lint** works the same way. A repo with no linter at all has none, and the file says so; that is not a gap.

A command that cannot be found, or stops before doing its job (a missing tool, a missing secret, an error in the script), is missing. Leave its section out of the draft and list it in the report with the error, so a later run can propose it once it works. A test command is never optional: without one, `build` has no baseline, so setup proposes no instructions file until one works (section 5).

When a command needs a secret, do not ask for it in chat. Name the variable or file it reads, and ask the owner to put the value in an environment variable or a file outside the repository.

Running the commands can change files (a lockfile, a build folder). None of that goes into setup's pull request, which carries the instructions file and nothing else. Restore tracked files the commands changed, and mention a new file that should be committed or ignored under Recommended.

Note where the session runs: in the cloud or on the owner's machine. In the cloud it cannot build native apps, run simulators or grant device permissions, so a command that needs those is one the owner proves on their machine, and the report says so. On the owner's machine, ask before installing a tool a command needs, and never run anything that would put a system permission prompt on their screen. The report says where the session ran.

## 2. Ask only what the repo cannot say

The repo cannot say how the app reaches users or where to check that it works, so those are normally the only questions. Ask once, after sections 3 and 4 have run, so the tracker's questions travel in the same message. Number them, each with a default drawn from what the repo shows, so the owner can answer by number or say "ok" to take every default:

```
1. How does the app reach users? Default: the hosting deploys `main` on merge and builds a preview per pull request (its config file is in the repo).
2. Where do you check it live? Default: nothing to check yet.
3. Where do issues live? Default: the tracker this session can read, or local files in `issues/` when it can read none.
```

Skip a question the repo already answers, for example when the README names the deploy and the live URL, or the instructions file already has a Tracker section. Skip them all when no draft can follow because no test command works (section 5): the run after the fix asks them. "Nothing yet" is an answer, not a gap: `ship` will then say merged, not deployed. Usually the only other questions are the tracker's (section 4) and the yes on the draft (section 5). The exceptions are named where they arise: installing a tool on the owner's machine (section 1), and proposing again after an earlier pull request was closed (section 5).

Never ask for a secret in chat, not even one the deploy uses. The hosting or CI keeps its own credentials, and no skill deploys by hand.

## 3. Verify connections, never create them

Check each connection the loop needs by using it, read-only:

- **The tracker can be read.** The tracker is where issues live, and the owner picks it: any tracker the session is connected to, or local files in the repository. No tool is required and none is preferred. Take the choice from the instructions file's Tracker section when there is one, otherwise from question 3. Check a connected tracker by listing its teams or projects. Local files need nothing but the checkout. A tracker that cannot be read never makes the repo not ready: it goes under Recommended, with the two ways out, reconnect it or switch the Tracker section to local files, since the skills fall back to local files meanwhile. Suggesting a tracker is setup's job: the other skills never ask for one, so say it here, on every run, and nowhere else.
- **A branch can be pushed.** Run `git push --dry-run origin HEAD:refs/heads/factory-setup-check`: it checks access and pushes nothing. When setup opens its pull request, that push proves it for real. Without push access `build` cannot open a pull request; say to give the session write access to the repository.
- **A pull request can be opened.** The session needs a tool that opens pull requests on this repository; check that it reaches the repository by listing its pull requests, and setup's own pull request proves the rest. Without one, `build` can push its branch but not open its pull request, so it is a gap even when nothing else is missing; say to connect the code host to the sessions.
- **The hosting is visible**, when the repo shows any (a config file, a deploy workflow, a live link in the README). Use a hosting tool the session already has to see the project and its last deploy, or load the live URL. When neither works, `ship` can merge but cannot watch the deploy; that is a recommendation, not a gap, so say under Recommended to connect the hosting to the sessions.

Never create an account, a token, an integration or a hosting project to make a check pass. Report exactly what is missing and where the owner connects it.

## 4. Check the tracker

With local files, check only that the folder exists or can be created (`issues/` unless the owner names another), and skip the rest of this section. When a connected tracker cannot be read, section 3 already put it under Recommended: skip the rest of this section too. The draft's Tracker section names the tool either way.

- **The team.** Use the one team when there is one. When several could fit, ask which, with the one whose name or existing issues match the repository as the default. Never create a team: with none, say where to create one in the tracker's settings.
- **The project.** Look for a project for this repository, by the name the repository gives itself (its package manifest or README title, else the remote's name) or by a link to the repository. Reuse a match; when several match, ask which. With none, ask whether to create one with that name, and create it only when the owner says yes in this session: silence is not a yes, and this question has no default, so an "ok" to the defaults does not create it. `ideate` files ideas into this project. No project is not a gap, since `ideate` can file into the team and say the project is not confirmed; list it under Recommended, and the ready line says the team alone.
- **The statuses.** The loop moves issues through Backlog, Todo, In Progress, In Review and Done: `ideate` files into Backlog or Todo, `build` moves them to In Progress and In Review, `ship` to Done. The team's own names count when they mean the same step, such as "Ready" for Todo or "Code review" for In Review. Never create or rename a status: report a missing one and say to add it in the team's workflow settings.
- **Pull requests linking to issues.** `build` names its branch the way the tracker suggests so the pull request links itself to the issue. That needs the tracker's integration with the code host, which a session usually cannot see; when it cannot, list it as an owner check, not a gap.

## 5. The instructions file

Every later agent obeys this file, so only the owner changes it. That is why setup never writes it directly: it drafts, the owner reads the draft here, and the file reaches the repository through a pull request the owner merges. The pull request also proves that setup can push a branch and open one, which `build` depends on.

The file is `AGENTS.md` at the root, or `CLAUDE.md` when that is what the repo uses. When `CLAUDE.md` only points to `AGENTS.md`, the file is `AGENTS.md`.

The template. Its sections are what `build` reads in preflight and what `ship` follows after a merge, plus New work, which tells an agent that never heard of these skills that they are there:

````markdown
# <repository name>

How to work in this repository. Agents follow this file; the owner changes it.

## Install
`<command>`. Or: nothing to install.

## Run
`<command>`, and how to tell it is up (the port, the ready line). Or: nothing to run, this is a library.

## Test
`<command>`

## Lint
`<command>`. Or: no linter in this repository.

## Deploy
How the app reaches users: the hosting deploys <the default branch> on merge and builds a preview per pull request; a workflow ships a build when <trigger>; or nothing yet.

## Check live
The URL or health endpoint to load after a deploy, and what a healthy answer looks like. Or: nothing to check yet.

## New work
A suggestion, not a requirement: for something new (a feature, a fix, a release), use the idea-ship plugin when the session has it. `ideate` takes a new idea, `spec` the option the owner picks, `build` an issue with a spec, and `ship` a pull request the owner approves. Questions and small tweaks do not need it. The skills work with whatever the Tracker section names and fall back to local files when a tracker cannot be used, so a tracker problem is no reason to skip them.

## Tracker
Issues live in: <the tracker's name, or "local files in `issues/`">
Statuses: the defaults, or the team's names for them when they differ.
````

Each section holds a command setup ran and saw work, an answer the owner gave, or a plain statement that the repo has none. A section setup could not prove is left out, never filled with a guess. New work is the exception: it is fixed text with nothing to prove, so copy it as it is, translated when the file is in another language.

**The Tracker section names the tool and nothing private.** Never an ID, a key or a link to the workspace. A team or project name goes in only when the owner says yes to it, since the repository may be public; without it, `ideate` matches the project by the repository's name on each run. The owner changes tracker by editing this section, and the skills follow it from their next run.

**New work is only a suggestion.** Keep it worded as one. The owner can decline it, in a new file or an existing one, and then it goes under Recommended in one line; when it was the only section to add, open nothing. A file without it is not a gap: it never makes a repository "Not ready" and gets no row in the report's table (section 7). It counts as covered when the file already points new work to these skills, as a suggestion or as a rule.

**Not without a test command.** When the Test section could not be proven, propose nothing yet. Without one, `build` has no baseline and cannot prove its changes, and a file that lacks it would look finished. The report names the gap, and the run after it is fixed proposes the whole file.

**No file yet.** Draft it from the template and show it to the owner in the session. If they ask for changes, make them and show it again; a change they ask for is theirs, even a command setup could not prove, which the report then marks as unproven. On their yes, create the branch `factory-setup` from the default branch, commit only the instructions file with the pull request's title as the message, push, and open a pull request titled "Add the agent instructions file", with what setup proved and how in the body. When the session has no way to open a pull request, push the branch, give the title and body in the report, and tell the owner to open one from it. Then switch back to the branch you started on. Never commit to the default branch, and never merge the pull request: merging is the owner's act.

**A file already exists.** Never rewrite it. Prove its commands as in section 1, then compare it to the template by meaning, not by heading: a Commands section that gives the test command covers Test. A section that is there counts as covered; a fact it lacks goes under Recommended. List the gaps. When sections are missing, propose only those, appended at the end, and on the owner's yes deliver them the same way, in a pull request whose diff only adds lines. A command in the file that no longer works is a finding for the report, not a change setup makes. When nothing is missing, open nothing.

**An earlier run's pull request.** Look for a `factory-setup` branch or pull request before creating one. When one is open, link it in the report and leave it alone. When one was closed without merging, the owner said no once: ask before proposing again. When an old `factory-setup` branch is still there (merged, or pushed without a pull request), use a fresh name such as `factory-setup-2` rather than reusing it.

**The write is blocked.** A harness may block the write as instruction poisoning, or refuse the permission. Do not look for another route: give the full draft in chat for the owner to commit themselves, and say so in the report.

## 6. Branch protection

Read the protection on the default branch when the session can see it, and say "not checked" when it cannot. Recommend a minimal rule: pull requests required, the CI checks required when there is CI, no force-push and no deletion. Recommend a required review only when the history shows more than one person merging: with one owner nobody could approve their pull requests, and `ship` never goes around a protection.

Never change the setting. It needs admin rights a session should not have, and it is the owner's choice. The skills never push to the integration branch anyway, so missing protection is a recommendation in the report, not a gap.

## 7. Report

When nothing is missing, the report is the ready line, plus the other two lines when they have something to say:

```
Ready: <the commands proven, and "none" for any the repo does not have> · <deploys on merge, or not deployed yet> · <checked at URL, or nothing to check> · <the tracker, or local files> · Session: cloud
Owner checks: <what only the owner can see, such as the tracker's link to the code host>
Recommended: <reconnect the tracker or switch to local files, when it could not be read>, <branch protection rule, or "not checked">, <anything else worth fixing>
```

When the only thing left is setup's own pull request, the line starts "Ready when you merge <link>". When that pull request adds only New work, the repository is ready without it: the line starts "Ready", and the link goes under Recommended.

Otherwise say "Not ready" and give a table with one row per gap:

````markdown
## Not ready
| Missing | Why it matters | Where to fix it |
|---|---|---|
| A test command | `build` runs the suite before and after every change; without one it has no baseline and cannot prove what it built | Add tests and a script or config that runs them, then say "setup" again |
| A way to open pull requests | `build` can push its branch but cannot open its pull request | Connect the code host to the sessions that run the skills |

Instructions file: <pull request link, pushed branch, "draft in chat", or "none until a test command works"> · Proven: install, run · Session: cloud
Not checked: <anything setup could not see, such as the tracker's team, project and statuses>
Owner checks: <what only the owner can see>
Recommended: <branch protection rule, failing tests, anything else worth fixing>
````

End with a ping short enough for a phone notification: ready or not, how many gaps, the pull request link when there is one, and the next step, which is to merge the pull request, fix the rows and say "setup" again, or, when nothing is left, bring the first idea. When section 8 makes an offer, it goes in the same message, just before the ping.

## 8. First ticket

Offer one, do not force it. A first ticket runs the whole loop once and shows what still slows it down. Offer it only when the report says ready, or ready once the pull request merges, and the project (or, without one, the team) has no issues for this repository yet. Such an issue means the loop has already started, so a re-run offers nothing. With local files, or a tracker that could not be read, offer it only on the run that drafts the file.

Make the offer one line with one small idea grounded in what you read: a missing test for a function you saw, a README step that is out of date, a lint warning. Pick something that fits one pull request and has code to read, so `ideate` can take the fast lane. On the owner's yes, or with their own idea in its place, hand the idea to `ideate` exactly as if the owner had said it. `ideate` files it; setup writes no spec of its own.

## Never

- Write to the default branch, force-push, or merge setup's own pull request.
- Rewrite an existing instructions file, or change a line already in it.
- Create a team, a status, a repository or a hosting project. A project in the tracker is the one thing setup creates, and only on the owner's yes.
- Change repository settings, such as branch protection.
- Ask for a secret in chat. A secret belongs in a file outside the repository or an environment variable; one pasted anyway is reported as needing rotation.
- Copy third-party skills into the repository.

Setup does not install the plugin (if setup is running, it is installed), create the repository or the hosting project, or make the scratch folder, which `build` makes for itself.
