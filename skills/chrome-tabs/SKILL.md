---
name: chrome-tabs
description: List, find, and close tabs in the user's real authenticated Chrome on macOS via AppleScript. Use when the user asks to inspect, search, focus, or close Chrome tabs. Do NOT use Playwright/Chrome DevTools MCPs for this — those drive separate browser instances, not the user's logged-in Chrome.
---

# chrome-tabs

Drive the user's running Chrome via AppleScript (`osascript`). macOS only.

## Why this and not the MCPs

- **Playwright MCP** launches its own Chromium with no login state.
- **Chrome DevTools MCP** needs Chrome started with `--remote-debugging-port` — not the standard launch.
- **AppleScript** talks to the actual Chrome the user is using, with all their tabs and sessions intact.

## Hard limitations

- **Tab groups are invisible.** Chrome's AppleScript dictionary exposes only `URL`, `name`, `loading`, `class`, `id` per tab. No group ID, name, or color. If the user asks to manage tab groups, say so and stop — don't fake it with UI scripting unless they explicitly ask.
- **Per-tab `id` is stable across the session but not across Chrome restarts.** Don't persist tab IDs.
- **Tab indices drift constantly** as the user opens/closes tabs. Never use an index from a listing more than a few seconds old.

## Core rules (don't violate these)

1. **Match by URL or URL pattern, never by index.** Tab indices drift; URLs are stable per page.
2. **Re-list immediately before any destructive op.** Don't trust a listing from earlier in the conversation.
3. **Reverse-iterate when closing.** Forward iteration skips entries as deletes shift indices.
4. **Confirm before closing.** Show the user the URLs that will be closed, get a yes, then act.
5. **Tell the user `Cmd+Shift+T` reopens closed tabs in LIFO order.** Always mention this near a close op.
6. **Handle dupes explicitly.** Decide up-front whether to close all matches or keep one — never assume.

## Operations

### List all tabs in the frontmost window

```bash
osascript <<'EOF'
tell application "Google Chrome"
    set output to ""
    set tabIdx to 1
    repeat with t in tabs of window 1
        set output to output & tabIdx & " | " & (URL of t) & " | " & (title of t) & linefeed
        set tabIdx to tabIdx + 1
    end repeat
    return output
end tell
EOF
```

For multi-window setups, swap `window 1` for an iteration over `every window`.

### Find tabs by URL substring

```bash
osascript <<EOF
tell application "Google Chrome"
    set output to ""
    set tabIdx to 1
    repeat with t in tabs of window 1
        if (URL of t) contains "$PATTERN" then
            set output to output & tabIdx & " | " & (URL of t) & linefeed
        end if
        set tabIdx to tabIdx + 1
    end repeat
    return output
end tell
EOF
```

For regex matching, fetch all tabs via the list script above and filter in Bash with `grep -E`.

### Close tabs matching a URL pattern (safe template)

This template encodes all the rules: reverse iteration, substring match, `keep-one` flag for dupes.

```bash
osascript <<'EOF'
tell application "Google Chrome"
    tell window 1
        set closedCount to 0
        set keptOnce to false
        set tabCount to count of tabs
        repeat with i from tabCount to 1 by -1
            set tURL to URL of tab i
            set shouldClose to false

            -- Replace this branch with your match rules.
            -- Examples:
            --   if tURL contains "SUBSTRING" then set shouldClose to true
            --   if tURL starts with "PREFIX" then set shouldClose to true
            --   if tURL is "EXACT_URL" then ...

            -- Optional keep-one pattern for exact-URL dupes:
            -- if tURL is "EXACT_URL" then
            --     if keptOnce then
            --         set shouldClose to true
            --     else
            --         set keptOnce to true
            --     end if
            -- end if

            if shouldClose then
                close tab i
                set closedCount to closedCount + 1
            end if
        end repeat
        return (closedCount as string) & " tabs closed"
    end tell
end tell
EOF
```

### Focus a tab by URL pattern

```bash
osascript <<EOF
tell application "Google Chrome"
    set targetIdx to 0
    set tabIdx to 1
    repeat with t in tabs of window 1
        if (URL of t) contains "$PATTERN" then
            set targetIdx to tabIdx
            exit repeat
        end if
        set tabIdx to tabIdx + 1
    end repeat
    if targetIdx > 0 then
        set active tab index of window 1 to targetIdx
        activate
        return "focused tab " & targetIdx
    else
        return "no match"
    end if
end tell
EOF
```

### Open a new tab

```bash
osascript -e "tell application \"Google Chrome\" to tell window 1 to make new tab with properties {URL:\"$URL\"}"
```

## Standard close workflow

When the user asks to close tabs:

1. Run the list-all script. Get fresh URLs.
2. Build the set of URL patterns matching what the user wants closed.
3. **Present the list to the user.** Show "I will close these N tabs: [URLs]" and wait for confirmation.
4. On `yes`, run the close template with the agreed patterns.
5. Verify with a follow-up tab count or re-list.
6. Tell the user `Cmd+Shift+T` restores closed tabs in LIFO order.

## Failure modes the author has hit

- Closing by index after waiting for user reply → user opened new tabs → indices shifted → wrong tabs closed. **Cure:** always re-list and match by URL right before close.
- Closing all matches of a duplicated URL when user only wanted one closed. **Cure:** use the `keep-one` flag pattern.
- Asking Chrome about tab groups → returns nothing → silently proceeds as if no group existed. **Cure:** detect group-related asks and tell the user upfront the limitation.

## Permissions

First invocation will prompt the user for **System Settings → Privacy & Security → Automation → grant Terminal (or your shell host) permission to control Google Chrome.** If `osascript` returns `(-1743) Not authorized to send Apple events`, that's the cause.
