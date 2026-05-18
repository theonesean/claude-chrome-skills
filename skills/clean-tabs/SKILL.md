---
name: clean-tabs
description: Audit the user's open Chrome tabs and propose which to close based on staleness heuristics. Use when the user asks for tab cleanup, "what should I close", or general tab triage. Depends on the chrome-tabs skill for the underlying AppleScript operations.
---

# clean-tabs

A curated workflow on top of `chrome-tabs`: list → categorize → recommend → confirm → close.

## Flow

1. **List tabs** via the `chrome-tabs` list operation. Pull title + URL for every tab.
2. **Categorize** each tab using the heuristics below.
3. **Present** three buckets to the user: *high-confidence kill*, *optional kill*, *keep* (don't enumerate keeps — just the kill list).
4. **Confirm** the kill list. Ask "close all N? just the high-confidence ones? specific ones?"
5. **Close** by URL pattern using the `chrome-tabs` close template (reverse iteration, drift-proof).
6. **Mention `Cmd+Shift+T`** as the recovery escape hatch.

## High-confidence kill heuristics

Match these patterns and recommend closing without hesitation:

- **Exact-URL duplicates.** Two or more tabs with the identical URL. Recommend closing all but one.
- **Observability tabs with frozen time windows.** Datadog/Grafana/Honeycomb log or trace explorers where the URL pins a past time range (e.g. Datadog `from_ts=…&to_ts=…` with timestamps in the past, Grafana `from=` / `to=` with absolute Unix ms, etc.). The captured window is stale.
- **"Just created" flash URLs.** URLs containing `?fromCreation=true`, `?onboarding=…`, or `?welcome=…` — one-shot redirect landings.
- **CI run pages for already-merged commits.** GitHub Actions URLs matching `github.com/<org>/<repo>/actions/runs/\d+`, CircleCI run pages, Jenkins build pages. Cross-check with `gh` if available.
- **Bot-authored auto-merge PRs.** PRs by `dependabot[bot]`, `renovate[bot]`, `github-actions[bot]`, or org-specific CI bots — usually auto-merge with no human action.
- **Search-result pages whose destinations are already open.** Pattern: tab is a `google.com/search?q=...` AND at least one other open tab matches a domain from typical first-page results for that query.
- **Auto-redirect landing pages.** `meet.google.com/landing`, OAuth start pages, anything that's clearly a hop and not the destination.
- **Closed/merged PRs.** Cross-check via `gh pr view <num> --json state,merged` if `gh` is available.

## Optional kill (mention but don't auto-include)

- Open PRs the user authored — leave unless they confirm.
- News articles, blog posts, leisure reading.
- Google Doc/Sheet/Slide tabs that haven't been recently active (no way to detect "recently active" via AppleScript — just flag if the URL pattern suggests reading rather than editing).
- Single Google search results page that doesn't have obvious destination tabs open.

## Always keep (don't suggest closing)

- Gmail/Calendar tabs (often dual-account; leave both).
- Active sheets/docs (`/edit` URLs).
- Live dashboards: Argo CD, Datadog dashboards (no frozen ts), Grafana, Sentry, Vercel, Cloudflare.
- Cloud-console pages with specific resource context (AWS, GCP, Azure).
- Auth/identity-provider dashboards (Auth0, Okta, Clerk).
- Open PR tabs assigned to the user for review.
- Anything in a tab group named by the user. **CAVEAT:** AppleScript can't see groups — see the chrome-tabs `Hard limitations` section. If unsure, ask.
- Project tracker boards (Jira, Linear, GitHub Projects) with a `selectedIssue=` that resolves to an unfinished ticket. Check with `jira issue view` or equivalent if available.

## Output format

Present the recommendation like this:

```
N tabs found. Recommend closing:

High-confidence (M):
- [tab title] — [url] — reason: [why]
- ...

Optional (K):
- [tab title] — [url] — reason: [why]
- ...

Want me to close: (1) high-confidence only, (2) all M+K, (3) specific ones?
```

Don't list the "keep" bucket. The user doesn't need a wall of text confirming their dashboards are dashboards.

## Failure mode to avoid

**Don't trust the listing across user turns.** Always re-list right before issuing closes — the user may have opened, closed, or rearranged tabs since the recommendation. Re-fetch URLs, match by pattern, then close.

If the user asks to close tabs from a group (e.g., "close everything in *TEST*"), stop and tell them: AppleScript can't see tab groups. Offer to close by URL pattern instead if they list what's in the group, or to focus the group's tabs one-by-one via Cmd+1..9 while they confirm.
