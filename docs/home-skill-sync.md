# Home skill synchronization

The source for shared user skills is `_home/.agents/skills/`. On 2026-10-01, moved `chrome-extensions` into this directory and linked its home installation to the repository. Its two instructions that required the deleted `modern-web-guidance` skill now point to official Chrome documentation.

Run `just sync-skills` after adding or removing a source skill. Existing skill edits appear through the links immediately. Run `just validate-skills` to check for drift without writing files. `setup.sh` also runs the synchronization. These commands never download skills.

The synchronization covers these home directories:

- `~/.agents/skills`
- `~/.claude/skills`
- `~/.gemini/config/skills` (Antigravity global skills, also linked by T3 Code's Antigravity provider, added 2026-11-23)
- `~/.zcode/skills`
- `~/.openwiki/skills`
- `~/.config/opencode/skills`

Since 2026-10-30, `~/.codex/skills` is no longer synchronized because Codex is no longer used. Its existing links were left in place and no longer receive new skills.

On 2026-12-02, the second Claude Code profile (`~/.claude-work`) was retired: the work account now signs in to the default `~/.claude` profile. `~/.claude-work/skills` is no longer synchronized, and the `_home/.claude-work` Stow package was removed.

On 2026-11-03, removed `~/.config/goose` because the Goose agent is not installed; it held only skill links, an empty config, and empty hints. The backup is at `/home/uzuki_p/.local/share/agent-skill-backups/20261103-114512-remove-goose`. `~/go/bin/goose` is the pressly/goose database migration tool and was kept. The same day, `~/.claude-work/CLAUDE.md` was linked to the shared `_home/.codex/AGENTS.md`, so the work profile reads the same global instructions as the other agents.

On 2026-11-24, added Antigravity global instruction links to the shared `_home/.codex/AGENTS.md` via `_home/.gemini/GEMINI.md` and the `_home/.gemini/config/plugins/global-instructions/` plugin (`rules/AGENTS.md`), and linked `plugins` into T3 Code's Antigravity provider config directory so both standalone `agy` and T3 Code sessions load the same global instructions.

Every source skill has a link in every listed directory. The script removes obsolete links owned by this shared installation and prunes installation-lock entries whose skills no longer exist in the source. It refuses to overwrite independent directories or unrecognized links. Move a newly installed standalone skill into the source directory before running synchronization.

Codex's `.system`, Claude's `synced`, bundled application skills such as PostHog's and Gemini's, plugin caches, and Codex memories remain application-managed. Private Poteto principle references remain in `_home/.agents/pstack/skills/`.

## Deleted skill protection

`modern-web-guidance` is absent from the source and the installation lock. Its dangling Claude link was removed. The synchronization explicitly rejects that skill if it reappears in the source. Stow cannot restore it from this checkout because the source has no such entry.

The lock still records `GoogleChrome/modern-web-guidance` as the upstream repository for `chrome-extensions`. That is provenance for the retained extension skill, not an installed skill named `modern-web-guidance`. An explicit future installation from that upstream repository can add skills independently of this synchronization.

## Verification and recovery

On 2026-10-01, validated all 26 skills across the eight directories, with no dangling user skill links or remaining `modern-web-guidance` link. A second synchronization made no changes. Just parsing and Git whitespace checks passed.

Original extension files and records of changed home links are backed up under `~/.local/share/agent-skill-backups/`. The synchronization writes a recovery record before changing links or pruning lock entries.

A full `_home` Stow dry run reported existing conflicts outside the skill folders. Those files were left untouched. The skill synchronization does not depend on a successful full Stow run.
