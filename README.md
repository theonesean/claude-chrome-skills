# claude-chrome-skills

Two [Claude Code](https://claude.com/claude-code) skills for managing your real, authenticated Chrome on macOS via AppleScript.

## Why AppleScript and not Playwright/Chrome DevTools MCP?

- **Playwright MCP** launches a separate Chromium with no session state.
- **Chrome DevTools MCP** needs Chrome started with `--remote-debugging-port`, which the standard launch doesn't have.
- **AppleScript** talks to the actual Chrome you're using, with all your logged-in sessions and tabs intact.

If you want to triage *your* tabs — the ones already open with your Gmail signed in and your six dashboards loaded — AppleScript is the only path that works without restarting Chrome under debug.

## The skills

### `chrome-tabs`

The toolkit. AppleScript primitives for listing, finding, focusing, and closing tabs. Encodes drift-proof patterns:

- Match by URL pattern, never by tab index
- Reverse-iterate when closing
- Re-list immediately before destructive ops
- `keep-one` flag for duplicate URLs
- Confirm before closing

### `clean-tabs`

The workflow. Uses `chrome-tabs` to audit your tabs and recommend what to close. Heuristics include:

- Exact-URL duplicates
- Observability tabs with frozen time windows (Datadog/Grafana log explorers)
- `?fromCreation=true` flash URLs
- CI run pages for already-merged commits
- Bot-authored PRs
- Google search pages whose destinations are already open
- Closed/merged PRs

## Install

```bash
mkdir -p ~/.claude/skills
cp -r skills/chrome-tabs ~/.claude/skills/
cp -r skills/clean-tabs ~/.claude/skills/
```

Or clone and symlink:

```bash
git clone https://github.com/theonesean/claude-chrome-skills.git
ln -s "$(pwd)/claude-chrome-skills/skills/chrome-tabs" ~/.claude/skills/chrome-tabs
ln -s "$(pwd)/claude-chrome-skills/skills/clean-tabs" ~/.claude/skills/clean-tabs
```

Restart Claude Code (or start a new session). The skills are then discoverable when you ask things like:

- "list my chrome tabs"
- "what tabs should I close"
- "close any Datadog log tabs"
- "focus the PR #285 tab"

## First-run permission

The first AppleScript call will trigger macOS's automation consent prompt: **System Settings → Privacy & Security → Automation → grant your terminal (or Claude Code's host process) permission to control Google Chrome.** If you see `(-1743) Not authorized to send Apple events`, that's the cause.

## Known limitations

- **macOS only.** Linux/Windows would need a different transport (DBus on Linux, COM on Windows).
- **Chrome only.** Brave/Edge expose similar AppleScript dictionaries and *probably* work with a name swap, but untested. Arc has its own dictionary. Firefox has none.
- **Tab groups are invisible to AppleScript.** Chrome's dictionary doesn't expose tab-group properties. If you ask "close everything in my X group," the skill will tell you it can't see groups and offer URL-based alternatives.

## Attribution

These skills were extracted from a working session with [Claude Code](https://claude.com/claude-code) where the author was managing too many open tabs. The first attempt closed the wrong ones because tab indices drifted between listing and closing — every "core rule" in `chrome-tabs/SKILL.md` is a lesson from that miss.

## License

[Hippocratic License 3.0](LICENSE). An ethical-source license — see the [Ethical Source Movement](https://ethicalsource.dev/) for context.
