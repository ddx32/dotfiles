---
name: standup
description: Summarize my Slack conversations and Claude Code sessions for given day(s) into a daily standup report. Use when the user says "standup", "/standup", or asks what they did on a day.
---

Args: one or more dates (YYYY-MM-DD, "yesterday", "friday"…). Default: the previous working day (Monday → Friday). Resolve to absolute dates first.

For each date:

1. **Claude sessions**: run
   ```
   jq -r --arg d DATE 'select((.timestamp/1000|strflocaltime("%Y-%m-%d"))==$d) | "\(.project)\t\(.display[0:300]|gsub("\n";" "))"' ~/.claude/history.jsonl
   ```
   Group the prompts by project (the worktree/branch name in the path is usually the ticket or feature). If a project's intent is unclear, read the tail of the newest matching `~/.claude/projects/<path-with-dashes>/*.jsonl` to see how it ended (merged, pushed, still blocked).

2. **Slack**: use the Slack MCP tools (authenticate first if needed). Search `from:@me on:DATE` to find every channel, DM and thread I posted in, then read those threads/conversations for context. Skip one-word replies and emoji-only chatter.

3. **GitHub** (`gh`): event times are UTC, so also check the evening before for late local work.
   ```
   gh api --paginate "users/$(gh api user --jq .login)/events?per_page=100" --jq '.[] | select(.created_at|startswith("DATE")) | [.created_at[11:16], .type, .repo.name, (.payload.action // ""), (.payload.ref // ""), ((.payload.number // .payload.pull_request.number // .payload.issue.number // "")|tostring)] | @tsv'
   ```
   Payloads are trimmed, so get titles with `gh pr view N -R REPO --json title,state,url` and commit messages with `gh search commits --author=@me --committer-date=DATE --json repository,commit`.

   **GitLab** (`glab`): `after`/`before` are exclusive, so pass the day before and the day after:
   ```
   glab api "events?after=DATE-1&before=DATE+1&per_page=100" | jq -r '.[] | [.action_name, .project_id, (.target_type // ""), (.target_iid // "" | tostring), (.target_title // .push_data.commit_title // ""), (.push_data.ref // "")] | @tsv'
   ```
   Resolve project names with `glab api projects/ID | jq -r .path_with_namespace` (only for projects that appear).

4. **Write the report**, merging all sources by topic (not by source):
   - **Done**: shipped/merged/resolved items, one line each
   - **In progress**: what's still open and the next step
   - **Blockers / waiting on**: people or decisions I'm waiting for
   Terse bullets, ticket IDs/PR links where known, no filler. Ready to paste into Slack.
