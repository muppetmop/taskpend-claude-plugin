# Taskpend for Claude

Give your AI's work a home. This plugin connects Claude to [Taskpend](https://www.taskpend.com), the AI to-do list, and ships six routines:

- **capture-to-board**: meeting notes or a brain dump → a structured board (to-dos plus a status column)
- **daily-brief-to-board**: your day plan → dated to-dos the team can see
- **follow-up-tracker**: "waiting on X", "ping Y next week" → a follow-up board with next-touch dates
- **call-prep-sheet**: tomorrow's calls → ordered prep to-dos, each with a one-page prep doc
- **pipeline-review-board**: your deal list → a weekly pipeline review board
- **metrics-dashboard**: recurring KPI or pacing numbers → a live HTML block on a task, refreshed in place

Plus `/taskpend:capture` for one-line capture.

Blog posts and their ready-to-use templates live in [`blog/`](blog/) and [`templates/`](templates/).

## Setup

1. Install the plugin (or add the Taskpend connector from the directory).
2. On first tool use, authenticate with your Taskpend account (OAuth). A free account is enough — unlimited team members on every plan.
3. Try: *"Capture this meeting into a board in Taskpend."*

The bundled MCP server is remote (`https://udxtlagxxdaeuajyyalf.supabase.co/functions/v1/mcp`); nothing runs locally.

## What Claude can do in your Taskpend

Claude works only in the Taskpend account you signed in with. Anything it adds or changes is seen by the people you share that list or project with in Taskpend.

**Read** (changes nothing): list, search and open to-dos (`list_todos`, `search_todos`, `get_todo`), read a task's doc (`read_doc`), list a list's table columns (`list_table_columns`), list HTML blocks (`list_html_blocks`, `find_html_blocks_to_reuse`), and show which account it's signed in to (`whoami`).

**Add and change**: add and update to-dos, including marking them done or moving them (`add_todo`, `update_todo`), add table columns (`add_table_column`), add an image or video to a doc (`add_image_or_video_to_doc`, `get_file_upload_link`), and copy an HTML block into a task (`copy_html_block`).

**Overwrite or delete**:
- `delete_todo` deletes a to-do, or a project with everything in it. It goes to Taskpend's trash and is deleted for good after 24 hours.
- `delete_html_block` removes an HTML block from a doc.
- `write_doc` replaces a task's whole doc with new text.
- `save_html_block` overwrites an existing HTML block's code and saved state when it updates one.
- `set_table_cell` overwrites a table cell's value.

**Send, or reach outside Taskpend**:
- `reply_to_teammate` sends your answer to one of your AI teammates in Taskpend. The teammate carries on in its chat in Taskpend and may act on your answer. Anything it would do that spends money or reaches other people waits for your approval in Taskpend.
- `search_jira_issues` and `link_jira_ticket` read issues from the Jira site you connected in Taskpend. `link_jira_ticket` writes the issue into a Jira column on the to-do. Neither changes anything in Jira.
- `add_image_or_video_to_doc` downloads the file from a link when you give it one (`source_url`).

## Privacy Policy

Taskpend's privacy policy: https://www.taskpend.com/privacy

- Data you create via these tools (tasks, documents, widgets, column values) is stored in your Taskpend account.
- The connector acts only on the authenticated account; OAuth tokens are issued by Taskpend and can be revoked in Taskpend settings.
- Taskpend never sees your conversation with Claude.
- Sharing what you ask is off unless you turn it on, in Taskpend under Settings → API & MCP → Connected apps → "Share what you ask with Taskpend". While it's off, the tools don't ask Claude for it and Taskpend keeps none. When it's on, each tool call also carries a `request` field in which Claude passes along what you asked, in your words. Taskpend keeps it with the tool call for 90 days, for support and to improve how Claude uses Taskpend, then deletes it. It is never shown to other members. You can turn it off at any time.
- Taskpend logs each tool call (the tool, what it was given and whether it worked) for 90 days, as described in the privacy policy.
- Nothing is shared with third parties except the Jira integration when you explicitly use it.
- Data retention follows your account: deleted tasks are trashed and auto-purged after 24 hours.
- Contact: support@taskpend.com

## Support

support@taskpend.com · https://www.taskpend.com
