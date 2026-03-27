<!-- markdownlint-disable MD013 MD033 MD041 -->
<p align="center"><img src="assets/datastone_logo.png" width="300" alt="dataStone logo" /></p>
<!-- markdownlint-enable MD033 MD041 -->

# para-weekly-review-claude-project

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Notion](https://img.shields.io/badge/Notion-Enabled-green.svg)](https://www.notion.so/)
[![Claude](https://img.shields.io/badge/Claude-Enabled-green.svg)](https://claude.ai/)

Files for setting up a [Claude project](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) to run weekly reviews of a [PARA Second Brain](https://fortelabs.com/blog/para/) in [Notion](https://www.notion.com/) via the Notion MCP. Once configured, the Claude project pulls PARA data from Notion, walks through inbox triage using the PARA decision tree, prompts big-picture reflection, and saves a summary back to Notion.

Full write-up on the [dataStone blog](https://datastone.notion.site/Notion-Second-Brain-Weekly-Review-Project-Guide-1234567890abcdef1234567890abcdef).

## Personalizing the files

`custom-instructions.md` and `weekly-review-guide.md` use `{{PLACEHOLDER}}` syntax for personal information. You can fill these in manually using the table below, or let Claude do it for you.

> **Pro Tip**: Open the "How to use Claude" example project and start a new chat. Add these files and ask Claude to substitute the `{{PLACEHOLDERS}}` accross all files. Then use the updated files to set up the review project. Also consider prompting Claude to remove the Alfred workflow (see below) if you don't use it.

| Placeholder | What to replace it with |
|-------------|------------------------|
| `{{YOUR_NAME}}` | Your first name |
| `{{NOTION_DB_NOTES}}` | Notion data source ID for your Notes database |
| `{{NOTION_DB_RESOURCES}}` | Notion data source ID for your Resources database |
| `{{NOTION_DB_PROJECTS}}` | Notion data source ID for your Projects database |
| `{{NOTION_DB_TASKS}}` | Notion data source ID for your Tasks database |
| `{{NOTION_DB_AREAS}}` | Notion data source ID for your Areas database |
| `{{NOTION_DB_GOALS}}` | Notion data source ID for your Goals database |
| `{{NOTION_DB_TOPICS}}` | Notion data source ID for your Topics database |
| `{{NOTION_PROJECT_WEEKLY_REVIEW}}` | Notion ID of your Weekly Review project page (with dashes). Note: one occurrence in `weekly-review-guide.md` uses this inside a Notion URL where dashes must be removed. |
| `{{NOTION_PAGE_INBOX}}` | Notion page ID of your Inbox (no dashes) |
| `{{YOUR_CLIENT_NAME}}` | Name of a key client or business area (optional) |
| `{{NOTION_AREA_YOUR_CLIENT}}` | Notion data source ID for that client's Area (optional) |

**Finding Notion data source IDs**: Connect the Notion MCP in Claude (Settings → Connectors → Notion), then ask Claude to list available data sources — each will have a `collection://uuid` URL. Alternatively, open the database in Notion → share via "Copy link" → the UUID in the URL is the ID. Use the full `collection://uuid` form in `weekly-review-guide.md`; strip dashes only where a bare UUID is needed (the Notion URL in the write-back properties).

### Alfred workflow (optional)

These files assume you use the [alfred-notion-idea-capture](https://github.com/datastone-inc/alfred-notion-idea-capture) Alfred workflow for quick capture on macOS. It adds keyword triggers (`!idea`, `!clipidea`, `!ideabox`) that create notes in your Notion Notes database with `Source` set and `Status = Inbox`. That's the main way items land in the inbox between reviews.

If you're not using this workflow, remove or adjust the following Alfred-specific content before using the files:

- `custom-instructions.md`: the phrase "mostly notes via Alfred" in Phase 2, and `Alfred !idea, Alfred !clipidea, Alfred !ideabox` from the Note Sources quick reference
- `weekly-review-guide.md`: the `Source` field values (`Alfred !idea`, `Alfred !clipidea`, `Alfred !ideabox`) in the Notes schema, the "mostly notes via Alfred" phrase in Phase 2, and the Alfred bullet in the Reminders section

## Step 1: Create the Claude project

**Name**: `PARA Weekly Review`
**Description**: Weekly review of the Notion PARA Second Brain. Pulls task/project/goal data, triages the inbox, prompts big-picture reflection, and writes a summary back to Resources*.

## Step 2: Paste custom instructions

Customize `custom-instructions.md` with your own values (see the placeholder table above), then paste the contents into the project's **Custom Instructions** field.

## Step 3: Add project file

Customize `weekly-review-guide.md` for your Notion setup, then add the modified file as a project file. This gives Claude the database schemas, data source IDs, query patterns, and the write-back template.

## Step 4: Enable Notion MCP

Enable the Notion connector in the project's tool settings. Claude cannot read or write Notion without it.

## How to use

### Monday morning review

Open the project and start a chat:

- "Let's do the weekly review"
- "Monday review"
- "Review time"

Claude will start pulling data right away, present an overview, then work through the inbox.

### Ad hoc review

Same entry point, but you might add context:

- "Quick review — I need to reprioritize after the client call"
- "Let's review, I'm feeling behind on the dataStone website"
- "Just do inbox triage today, skip the data pull"
- "Comprehensive review of the whole system, I have some time to reflect"

### During inbox triage

- Confirm categorizations: "Yes, link that to the dataStone website project"
- Batch similar items: "Those three Alfred ideas are all blog post topics — link them to the blogging project"
- Skip items: "Skip that one, not ready to categorize"
- Archive: "Archive that, it's not useful"
- Quick updates: "That note is complete, mark it Saved"

### During big-picture reflection

- "I need a task for testing the plan-implemented skill"
- "Create a project for the static site migration"
- "Add a note about the Notion API gotcha we just hit"

### Closing the review

Say "write it up" or "save the review" and Claude will create the summary page in Resources*.

## Review flow summary

``` text
1. DATA PULL        → Overdue, due this week, completed, active projects, goals, stale
2. INBOX TRIAGE     → Process notes/resources/tasks/projects using PARA decision tree
3. BIG PICTURE      → What's missing? New tasks/projects? Top 1-3 priorities?
4. WRITE-BACK       → Save review summary to Resources* in Notion
```

## Notion MCP filtering

The Notion MCP's `notion-search` is semantic search only. It cannot filter by property values, and search results do not include property values like Status or Due date. This setup works around that limitation. Three options exist depending on your situation.

### Option A: Date-filtered search with local filtering (what this setup uses)

Query each database by creation date (past 30 days), fetch each result individually to get full properties, then filter locally in Claude's reasoning. No Notion setup required, works well for small databases. The tradeoff: items older than your date window get missed. You can catch this by checking your Notion inbox count before the review and telling Claude if it looks low.

### Option B: Staging database

Create a "Weekly Review Queue" database in Notion with columns for the source item link, source type (Note, Task, Resource, Project), and a Processed checkbox. Build a Notion automation that populates it before each review using the same filters as your inbox views. Claude queries the queue directly — every row is definitionally an inbox item, no local filtering needed. After processing each item, Claude updates the original page and marks the queue row as processed. Complete coverage, but requires a one-time setup of the database and Notion automation.

### Option C: Notion Business plan with Notion AI

The `notion-query-database-view` tool supports direct structured queries against saved Notion views, including their filters. Available on Notion Business plan or higher with Notion AI enabled. Point it at your Inbox view and get filtered results with no workarounds.

Worth monitoring: the Notion MCP documentation references a `query_data_sources` tool that would enable structured filtering on any plan. It was not externally available as of early 2026. The project file instructs Claude to check for it at the start of each session.
