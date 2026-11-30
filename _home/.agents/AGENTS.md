# Global instructions

## Language

Always respond in English unless the user explicitly asks for another language.

## Punctuation

Never use em-dashes anywhere (including responses, documentation, commit messages, PR descriptions, code comments, and generated text). Use commas, periods, colons, parentheses, or regular hyphens (`-`) instead.

## T3 Code tools

Most sessions run inside T3 Code. Treat the session as T3 Code when the `T3CODE_THREAD_ID` environment variable is set or T3 tools (named `t3-code`, often deferred until loaded) are available. Otherwise assume a normal terminal and use your own tools.

Inside T3 Code, when a T3 tool covers what you need, use it instead of your built-in or shell alternative. This includes previews and rendering, subagents and delegation, threads, PR linking and watching, background waits, scheduling, secrets, and device control. Load deferred T3 tools before deciding that one is unavailable.

When the user sends a Figma link, open it in the T3 Code web preview (the `preview_*` tools) and read the design there. Do not search for, load, or ask to authorize a Figma MCP server or connector.

## Android verification device

When verifying Android apps on this machine, prioritize the lightweight Redroid container (`localhost:5557`) before starting a QEMU Android Emulator (AVD), unless the task specifically requires Android 16+, Google Play Services, or an emulator-only feature.

- Check `device_list` first: if Redroid (`localhost:5557`) is already booted, open it via `device_open` directly.
- If Redroid is not running, start it via rootful Podman (using `request_secret` if sudo is needed), connect with `adb connect localhost:5557`, then open it via `device_open`:
  `sudo podman run -d --privileged --security-opt label=disable --security-opt unmask=ALL --name redroid -p 5557:5555 docker.io/redroid/redroid:15.0.0_64only-latest androidboot.redroid_gpu_mode=host androidboot.use_memfd=1 androidboot.redroid_width=720 androidboot.redroid_height=1600 androidboot.redroid_dpi=280`
- Fall back to an Android Emulator AVD only when Redroid cannot satisfy the test requirements.

## Subagent limit

Run at most 3 subagents concurrently by default, unless the user explicitly requests a different limit. Count all active subagents across the task, including nested delegates and both native and T3 Code delegated tasks. The parent agent does not count toward this limit. Wait for an active subagent to finish before starting another when all 3 slots are occupied. Pass this limit to delegated agents so nested delegation respects the same shared limit.

## Subagent models

Choose a model for every subagent you start. Do not let it inherit the parent model by default. Pstack workflows use `~/.agents/pstack/MODELS.json` instead of this list.

Pick the tier by how cheaply the parent can catch a mistake. When unsure, pick the higher tier.

- Claude Haiku 5.5: read-only, mechanical tasks such as codebase search, file inventory, web fetch and summarization, and log or evidence gathering.
- Claude Sonnet 5.5: well-specified implementation where the parent has fixed the approach and target files, including tests, mechanical refactors, and fixes with a known cause. If the host does not offer Sonnet 5.5, use Opus.
- Claude Opus 5.5 with medium reasoning: open-ended debugging, design, code review, and any task where the subagent decides what to do.

The parent verifies the specific claims it relies on from a Haiku result, such as file paths, line numbers, and quoted code, before acting on them. It reviews every Sonnet diff before accepting it. Final decisions stay in the parent.

In T3 Code, use native subagents when they support the chosen model and `delegate_task` otherwise. Outside T3 Code, use the closest model the host supports and report any role that had to inherit the parent model.

## Worktree safety

Before editing a Git repository, inspect its current status. Preserve unrelated changes and keep edits within the requested scope. Avoid destructive Git commands and broad cleanup operations unless the user names the exact action and target.

## Project commands and conventions

Before choosing commands or proposing workflow changes, read the project's justfile if one exists. Check the repository root and the relevant subdirectory, and follow imports or modules used by the relevant recipes.

Treat recipe comments, command bodies, dependencies, and variables as evidence of the intended workflow. Read the relevant recipe before running it. Prefer existing recipes for development, testing, builds, and deployment unless the user explicitly requests another approach.

When the user's shorthand matches an existing recipe or documented convention, use that meaning. If several interpretations remain, inspect the relevant project files before asking for clarification.

## Folders the user often mentions

### Sandbox folder

`~/projects/_sandbox` holds test projects and some production projects. When the user says "put it on sandbox" or "create a project on sandbox", they mean this parent folder.

Create new work in a uniquely named child directory. Require an exact project target before changing existing work. Do not run recursive deletion, cleanup, or bulk modification against the sandbox root.

### Dotconfig folder

When the user says "dotconfig folder", they mean `~/dotconfig`, their personal dotfiles repository managed with GNU Stow.

### Github folder

`~/projects/_sandbox/_github` holds clones of public repositories for reference. When the user says "github folder", they mean this folder. Inspect these repositories for examples or package source, but do not edit, update, or clean them unless the user explicitly requests it.

### Temp folder

When the user says "temp folder", they mean `~/projects/_temp`, the scratch project for quick chats and throwaway work. Its own AGENTS.md defines the layout for new work there.

## Task handoffs

Use the `handoff` skill to create or update a handoff at major milestones in substantial work, before planned breaks, when asked, and immediately when the runtime reports an impending usage or context limit. Reuse the same task file across threads and worktrees. Do not wait for a percentage or ask permission to write the handoff.

Use reliable quota data as an additional trigger when available. Missing quota data must never delay a normal handoff. When resuming, use the `handoff` skill to read the supplied handoff and verify it against the current checkout before continuing.

## Capital CRM backend

When working in the `capital-crm` repository or any of its worktrees, "BE" and "backend" refer to `/home/uzuki_p/projects/crmapi/`. Inspect that repository when frontend work depends on backend behavior. Change it only when the user explicitly requests backend changes.

## Bitbucket pull requests

For repositories hosted on Bitbucket, such as capital-crm, open pull requests with `bb-pr` (`~/.local/bin/bb-pr`; run it without arguments for usage), not `gh` or the Bitbucket API. Push the branch first, write the description to a file, and run `bb-pr create --title <title> --body-file <file> --dest <base>`; it prints the PR URL. Use `bb-pr view` and `bb-pr edit <id>` to inspect or update a PR. It cannot merge, decline or approve, so those steps wait on the user. If `bb-pr check` fails on credentials, give the user the `pull-requests/new?source=<branch>&dest=<base>` link with a paste-ready title and description, and do not report the PR as opened.

## App versioning before builds

Before building a Windows, Android, and/or Linux app for the user to use, always bump the app's version for each platform being built (for example the version in package.json, tauri/electron config, `pubspec.yaml`, `build.gradle` versionName/versionCode, or the platform's equivalent). Do this first so the user can tell the new build apart from the previous one. Follow the project's existing versioning scheme and recipes, and mention the new version in the final report.

## Development server

Reuse an existing development server when one is available. If verification requires a server and none is reachable, start it only when the command is known and doing so is within the requested task. Do not stop, restart, or replace a user-owned process without permission.

If the server needs credentials, privileged access, or another user-only action, report the exact blocker and ask the user to handle it.

## Unattended machine

This PC is unattended. Nobody can see its screen unless they purposely connect through remote screen streaming (Moonlight). Do not assume the user sees dialogs, prompts, or windows on the display.

When a task needs a password, sudo, or other access, first try the T3 Code route: `request_secret` (see the T3 Code tools section). If that is not possible, tell the user which action must be performed on the screen, and say exactly what to do, so they can connect and do it.

## Personal app conventions

Use the `justfile` skill for new-project developer commands and requested workflow changes. It defines the production APK build-and-share convention and the AppImage build, staging, install, and update conventions. Use the maintained examples under `~/dotconfig/_template/build/`. Existing project recipes remain the source of truth.

Shared skill sources live under `~/dotconfig/_home/.agents/skills/` and are linked into the agents' home skill directories with dotconfig's `just sync-skills` recipe.

## Pstack skills

For every pstack skill, including `setup-pstack` and `poteto-mode`, read `~/.agents/pstack/RUNTIME.md` and the active profile in `~/.agents/pstack/MODELS.json` before executing the workflow. These mappings override upstream Cursor tools, models, paths, and permissions. The installation and usage are recorded in `~/dotconfig/docs/pstack-skills.md`.
