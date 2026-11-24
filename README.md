# Krisp for Cursor

Bring your Krisp meetings into Cursor. This plugin connects Cursor agents, including cloud agents and Grok Bot routines, to the hosted Krisp MCP server, so they can search meeting notes, transcripts and action items, keep meetings organized, and subscribe routines to Krisp meeting events.

The plugin contains one MCP server and nothing else: no rules, skills or commands.

| Server | Transport | URL |
|---|---|---|
| `krisp` | Streamable HTTP, OAuth 2.0 with PKCE | `https://mcp.krisp.ai/mcp` |

In tool approval prompts the server appears as `plugin-krisp-krisp`.

## Setup

1. **Install.** In Cursor, open **Customize**, search for **Krisp** and click **Install**, then pick a project or user scope. You can also click **Add to Cursor** on the plugin's Cursor Marketplace page.
2. **Sign in to Krisp.** When Cursor asks you to authenticate the `krisp` server, it opens the Krisp sign-in page in your browser. Sign in with your Krisp account.
3. **Allow.** Krisp shows "Cursor wants to access your Krisp account" with your email and workspace. Click **Allow** and return to Cursor.

To disconnect, turn the `krisp` server off in **Customize** or uninstall the plugin. You can also disconnect Cursor from **Settings > Integrations** in the Krisp app.

## Plan requirements

- Krisp MCP needs a paid Meeting Assistant plan (Core or Advanced) or an active trial. On a Free plan, signing in shows an upgrade screen instead of connecting.
- Agents see only what your Krisp account can see. Tools that change a meeting (tags, speakers, titles, action items) need edit access to that meeting.
- Subscribing to events needs a plan with webhooks (Core or Advanced), and your workspace admin must allow integrations.

## Tools

Document IDs are 32-character lowercase hex strings (a UUID without dashes). Search, action item and calendar results return them; pass them to `get_multiple_documents` for the full content.

### Search and read

| Tool | What it does |
|---|---|
| `search_meetings` | Search meetings by text or fetch them by ID. Filter by speaker, tag, duration, recurring status and whether a meeting has notes or action items. Returns metadata, summaries, key points and action items. |
| `search_meeting_content` | Full-text search inside transcripts, agendas and notes across every meeting you can access. Returns matching excerpts, one result per meeting. |
| `get_multiple_documents` | Fetch meetings, agendas or transcripts by ID. Pick parts with `include` (notes, transcript, summary, action items, tags, recording link) and choose markdown or JSON. |
| `list_upcoming_meetings` | Upcoming calendar meetings for the next 1 to 14 days, with agenda IDs. |
| `list_activities` | Activity Center items: notifications, action item assignments, meeting summaries and other updates. |

### Action items

| Tool | What it does |
|---|---|
| `list_action_items` | List action items from meetings, filtered by completion status and assignee. |
| `create_action_item` | Add an action item to a meeting or to your Personal list, with an optional assignee, due date and priority. |
| `update_action_item` | Change an action item's text, assignee, due date, priority or done state. |
| `complete_action_item` | Mark one action item done, or reopen it. |
| `complete_action_items` | Mark many action items done, or reopen them, in one call. |

### Meetings, speakers and tags

| Tool | What it does |
|---|---|
| `update_meeting` | Rename a meeting. |
| `bulk_update_speakers` | Name transcript speakers, unassign them, or change the speaker of a single paragraph. All or nothing. |
| `list_tags` | List and search tags. |
| `attach_tag` | Add a tag to a meeting by name. Creates the tag if it doesn't exist. |
| `detach_tag` | Remove a tag from a meeting by name. The tag itself is kept. |

### Folders

| Tool | What it does |
|---|---|
| `list_folders` | List or search your meeting folders. |
| `get_folder` | A folder's details and the meetings in it. |
| `create_folder` | Create a private folder with a name, description and icon. |
| `update_folder` | Rename a folder you own, or change its description or icon. |
| `add_to_folder` | Add up to 50 meetings to a folder in one call. |
| `remove_from_folder` | Take up to 50 meetings out of a folder. The meetings are not deleted. |

### Recordings

| Tool | What it does |
|---|---|
| `import_recording` | Start importing an audio or video recording as a new Krisp meeting. Returns a one-time upload URL; uploading the file to it creates the meeting and starts transcription. |
| `get_import_status` | Check an import: uploading, processing, ready (with the meeting ID) or failed (with the reason). |

### Events

| Tool | What it does |
|---|---|
| `events` | Subscribe an agent routine's webhook to Krisp meeting events, list your subscriptions, or unsubscribe. |

`events` connects a routine with a webhook trigger, such as a Grok Bot routine, to your meetings. Give the agent the routine's webhook URL and key and the events you want:

| Event | Sent when |
|---|---|
| `note_generated` | Meeting notes are ready |
| `summary_generated` | The meeting summary is ready |
| `key_points_generated` | Key points are ready |
| `action_items_generated` | Action items are ready |
| `transcript_created` | The transcript is created |
| `transcript_shared` | A transcript is shared |
| `recording_ready` | The recording is ready |

Krisp then sends the standard Krisp webhook payload to the routine's URL with `Authorization: Bearer <routine key>` each time a subscribed event happens. Subscribing the same URL again replaces its events and key. The key is never returned or shown. You can have up to 10 subscriptions; they also appear under **Settings > Integrations > Webhook** in the Krisp app, labelled with the app that created them, and can be removed there.

Example prompts:

- "When my meeting notes are ready, send them to this routine"
- "Also trigger it when a recording is ready"
- "Which Krisp events am I subscribed to?"
- "Stop sending Krisp events to my standup routine"

### Account and utilities

| Tool | What it does |
|---|---|
| `get_user_preferences` | Your display name, timezone and company. |
| `date_time` | The current date and time, or the dates in a range. |
| `submit_feedback` | Send feedback to Krisp about something that isn't supported, didn't work, or an idea. The agent asks for your consent first, and the message contains no meeting content or personal information. |

## Example prompts

- "What did we decide about the pricing page in last week's design review?"
- "Find every meeting where Jane mentioned the migration and summarize the open questions"
- "List my pending action items due this week"
- "Put my Acme calls from this month in a folder called Acme"
- "Speaker 2 in yesterday's standup is John Roe"

## Support

Questions about your Krisp account or plan: [krisp.ai](https://krisp.ai).
