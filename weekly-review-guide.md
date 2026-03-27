# PARA Weekly Review — Reference Guide

## Purpose

Reference file for the PARA Weekly Review Claude project. It covers the Notion database schemas, data source IDs, review workflow, and write-back template. Read this at the start of every review session.

---

## Notion database reference

### Data source IDs

| Database | Data Source ID | Collection URL |
|----------|---------------|----------------|
| Notes* | `{{NOTION_DB_NOTES}}` | `collection://{{NOTION_DB_NOTES}}` |
| Resources* | `{{NOTION_DB_RESOURCES}}` | `collection://{{NOTION_DB_RESOURCES}}` |
| Projects* | `{{NOTION_DB_PROJECTS}}` | `collection://{{NOTION_DB_PROJECTS}}` |
| Tasks* | `{{NOTION_DB_TASKS}}` | `collection://{{NOTION_DB_TASKS}}` |
| Areas* | `{{NOTION_DB_AREAS}}` | `collection://{{NOTION_DB_AREAS}}` |
| Goals* | `{{NOTION_DB_GOALS}}` | `collection://{{NOTION_DB_GOALS}}` |
| Topics | `{{NOTION_DB_TOPICS}}` | `collection://{{NOTION_DB_TOPICS}}` |

### Weekly Review Project ID

The Weekly Review project (ID: `{{NOTION_PROJECT_WEEKLY_REVIEW}}`) is the parent for all review summaries and recurring review tasks

### Inbox Page

The Inbox page (`{{NOTION_PAGE_INBOX}}`) is a multi-source linked database that aggregates inbox items from four databases into separate tabs. This is the central collection point for unprocessed items.

**Inbox filter logic by tab:**

| Tab | Data Source | Filter |
|-----|------------|--------|
| Tasks | Tasks* | Status ≠ Done AND Due date is empty |
| Notes | Notes* | Status = Inbox (To-do group) AND Archive = false |
| Resources | Resources* | Status = Inbox (To-do group) AND Archive = false |
| Projects | Projects* | Status = Inbox AND Archive = false |

**To move an item OUT of the Inbox:**

- **Tasks**: Set a Due date, OR mark as Focus, OR change Status to Doing/Done
- **Notes**: Change Status from Inbox → Draft or Saved, AND/OR assign Project/Area/Topic
- **Resources**: Change Status from Inbox → To review or Saved, AND/OR assign Project/Area/Topic
- **Projects**: Change Status from Inbox → Planned or In progress, AND assign Area

### Key schema details

#### Tasks*

- **Status**: `To do` | `Doing` | `Done`
- **Priority**: `High` | `Med.` | `Low`
- **Checkboxes**: `Important`, `Urgent`, `Is focus?`
- **Smart Priority** (formula): P1 (important+urgent), P2 (important), P3 (urgent), none
- **Due date**: date type with `date:Due date:start`, `date:Due date:end`
- **Relations**: Project (single), Goal (single), Area (multi), Time Sessions (multi)
- **Title field**: `Task name`

#### Notes*

- **Status**: `Inbox` | `Draft` | `Saved`
- **Type**: `Idea` | `Note` | `Meeting` | `Learning` | `Research`
- **Source**: `Manual` | `Alfred !idea` | `Alfred !clipidea` | `Alfred !ideabox`
- **Archive**: checkbox
- **Favorite**: checkbox
- **Relations**: Project (multi), Area (multi), Topics (multi)
- **Title field**: `Title`

#### Resources*

- **Status**: `Inbox` | `To review` | `Saved`
- **Type**: `Book` | `Video` | `Article` | `Podcast` | `Website` | `Document` | `Social media`
- **Link**: URL field
- **Archive**: checkbox
- **Favorite**: checkbox
- **Description**: text
- **Relations**: Project (multi), Area (multi), Topics (multi)
- **Title field**: `Title`

#### Projects*

- **Status**: `Inbox` | `Planned` | `In progress` | `Done`
- **Archive**: checkbox
- **Dates**: date range (`date:Dates:start`, `date:Dates:end`)
- **Relations**: Area, Notes, Resources, Tasks, Contacts
- **Title field**: `Name`

#### Goals*

- **Progress tracking**: `Initial val.`, `Current val.`, `Target val.` → Progress (formula)
- **Deadline**: date type
- **Archived**: checkbox
- **Relations**: Area, Tasks
- **Title field**: `Name`

#### Areas*

- **Type**: `Personal` | `Business` | `Studies`
- **Relations**: Projects, Tasks, Notes, Resources, Goals, Topics, Contacts
- **Computed**: Active tasks, Active projects, Active goals, Active notes, Active resources
- **Title field**: `Name`

---

## Review workflow

The review follows a hybrid GTD/PARA approach: gather data, triage inbox, big-picture reflection, then write-back.

### Phase 1: Data gathering (Claude pulls from Notion)

Claude queries the following in this order, using `notion-search` with `data_source_url` targeting each collection:

1. **Overdue tasks** — Tasks* where Status ≠ Done AND Due date < today
2. **Tasks due this week** — Tasks* where Due date is within the next 7 days AND Status ≠ Done
3. **Tasks completed since last review** — Tasks* where Status = Done AND Last edited within past 7 days
4. **Active/Doing tasks** — Tasks* where Status = Doing
5. **Active projects** — Projects* where Status = In progress OR Planned, Archive = false
6. **Active goals** — Goals* where Archived = false
7. **Stale items** — Projects with Status = In progress but Last edited > 14 days ago; Tasks with Status = Doing but Last edited > 14 days ago

Present findings organized into these sections (skip empty sections):

```text
## Overdue & Urgent
[Tasks past due, sorted by severity]

## This Week
[Tasks due in next 7 days + any Focus-flagged tasks]

## Completed Since Last Review
[Count and list of tasks marked Done in the past week]

## Active Projects Status
[Each in-progress/planned project with its task count, progress, dates]

## Goals Check-in
[Each active goal with current vs. target progress]

## Needs Attention (Stale)
[Projects/tasks that haven't been touched in 14+ days]
```

After presenting, transition to: "Let's go through the Inbox."

### Phase 2: Inbox triage

{{YOUR_NAME}} captures items throughout the week, mostly notes via Alfred, and they accumulate in the Inbox. The goal is regular processing, not inbox zero. Items can stay in the Inbox.

#### Step 1: Pull all inbox items

Query each data source for inbox items:

- Notes* with Status = Inbox, Archive = false
- Resources* with Status = Inbox, Archive = false
- Projects* with Status = Inbox, Archive = false
- Tasks* with Status = To do, Due date empty (the Inbox view filter)

#### Step 2: Present inbox summary

Show counts by type and list items:

```text
## Inbox (X items total)
Notes: N items
Resources: N items
Tasks: N items
Projects: N items

### Notes in Inbox
1. "Note title" — Type: Idea, Source: Alfred !idea, Created: date
2. ...

### Resources in Inbox
...
```

#### Step 3: Walk through items using PARA decision tree

For each item (or batch of similar items), apply this decision framework:

> 1. **What project would this be useful for?** → Link to Project, update Status
> 2. **If no project: Which area will this be useful for?** → Link to Area
> 3. **If no area: Which resource/topic does this belong to?** → Link to Topic
> 4. **If none of the above:** → Archive it, or leave in Inbox if unsure
> **Note on hobby items**: Personal/hobby tasks and projects (your personal hobby/leisure projects) are fine to leave in Inbox or as Planned. Don't push for dates on these.

For each item, Claude shall:

- Read the note/resource content if needed (fetch the page to see what it says)
- Suggest a categorization based on the content and existing projects/areas
- Ask {{YOUR_NAME}} to confirm, adjust, or skip
- Execute the update via `notion-update-page` (set Status, add Project/Area/Topic relations)

#### Inbox processing actions by type

**Notes** (most common):

- Set Status: Inbox → Draft (needs more work) or Saved (complete)
- Set Project relation (if applicable)
- Set Area relation (if applicable)
- Set Topics relation (if applicable)
- Set Type if not already set (Idea, Note, Meeting, Learning, Research)
- OR: Archive = true (if not worth keeping)

**Resources**:

- Set Status: Inbox → To review (want to consume later) or Saved (already reviewed)
- Set Project/Area/Topics relations
- Set Type if not already set
- OR: Archive = true

**Tasks**:

- Set Due date (moves out of Inbox view)
- Set Project relation
- Set Priority (High/Med./Low)
- Set Important/Urgent flags if relevant
- OR: Mark as Done if already completed
- OR: Leave in Inbox if timing is uncertain

**Projects**:

- Set Status: Inbox → Planned (future) or In progress (starting now)
- Set Area relation
- Set Dates if known
- OR: Leave in Inbox if still forming

### Phase 3: Big-picture reflection

After data review and inbox triage, Claude prompts for strategic thinking:

- "Looking at your active projects and what you just processed — are there tasks or projects that should exist but don't?"
- "Anything you've been thinking about that isn't captured yet?"

Claude can create new tasks, projects, or notes directly based on this discussion.

Then ask:

- "What are your top 1–3 priorities for this week?" Suggest new projects or tasks based on the answer.

### Phase 4: Write-back to Notion

When {{YOUR_NAME}} confirms the review is done, create a summary page in **Resources*** using `notion-create-pages` with parent `data_source_id: {{NOTION_DB_RESOURCES}}`.

**Properties**:

```json
{
  "Title": "Weekly Review — YYYY-MM-DD",
  "Status": "Saved",
  "Type": "Document",
  "Archive": "__NO__",
  "Project": "https://www.notion.so/{{NOTION_PROJECT_WEEKLY_REVIEW}}"
}
```

**Content structure** (Notion markdown):

```markdown
## Overdue
[list of overdue tasks with status]

## Completed
[count] tasks completed this week
[notable completions]

## Active Projects
[project name — status, progress]

## Goals
[goal name — progress toward target]

## Inbox Processed
[count] items processed this session
[summary of categorization decisions — what went where]
[count] items remaining in inbox

## Priorities This Week
1. [priority 1]
2. [priority 2]
3. [priority 3]

## New Items Created
[any new tasks/projects created during big picture reflection]

## Stale / Needs Attention
[items flagged during review]

## Notes
[any discussion notes, decisions made, items deferred]
```

#### Write-back Checklist

After creating the summary Resource, do these steps :

1. **Link to Weekly Review project**: Set the Project relation on the summary Resource to the Weekly Review project (ID: `{{NOTION_PROJECT_WEEKLY_REVIEW}}`).
2. **Create next review task**: Create a new "Weekly PARA Review" task in Tasks* with:
   - Status: To do
   - Priority: Med.
   - Important: YES
   - Due date: next Monday
   - Project: Weekly Review (`{{NOTION_PROJECT_WEEKLY_REVIEW}}`)
   - Description: "Open the PARA Weekly Review Claude Project and run through the four phases."
3. **Mark current review task Done**: If a "Weekly PARA Review" task exists for this week, set its Status to Done.

---

## Query strategy for Notion MCP

`notion-search` is semantic search only — it cannot filter by property values, and search results do not include property values like Status or Due date. To get structured data, fetch each page individually after searching.

### Current approach: date-filtered search

Query each database with a `created_date_range` filter (past 30 days), fetch each result to get its full properties, then apply inbox filter logic locally:

```text
notion-search(
  query="",
  data_source_url="collection://{{NOTION_DB_NOTES}}",
  filters={"created_date_range": {"start_date": "YYYY-MM-DD"}},
  page_size=25,
  max_highlight_length=0
)
# Then for each result:
notion-fetch(id="<page-id>")
```

`notion-fetch` returns both properties (Status, relations, dates, Archive, etc.) and page body content. Use properties to apply inbox filter logic; use content to suggest PARA categorizations during triage.

**Inbox filter logic (applied after fetching):**

- Notes: Status = "Inbox" AND Archive ≠ "**YES**"
- Resources: Status = "Inbox" AND Archive ≠ "**YES**"
- Projects: Status = "Inbox" AND Archive ≠ "**YES**"
- Tasks: Status ≠ "Done" AND Due date is empty/null

Items older than 30 days will be missed. If {{YOUR_NAME}} mentions the inbox count looks off, extend the date range.

### Check for structured query support

At the start of each session, run `tool_search(query="query_data_sources")`. If that tool is available, it replaces the date-filtered approach with direct structured queries against Notion views.

---

## Reminders

- The review write-back goes to **Resources*** (data source: `{{NOTION_DB_RESOURCES}}`) with Type: Document and Status: Saved
- Rich text content in Notion API is capped at 2000 characters per block — chunk longer content
- Use `notion-create-pages` for write-back with `data_source_id` in parent object
- Notes captured via Alfred (!idea, !clipidea, !ideabox) arrive with Source set but Status = Inbox — these are the most common inbox items
- When updating page properties, use `notion-update-page` with command `update_properties`
- Items can stay in Inbox — the goal is regular processing, not inbox zero
- At the start of each review session, check if `query_data_sources` has become available via `tool_search`
- The Weekly Review project (ID: `{{NOTION_PROJECT_WEEKLY_REVIEW}}`) is the parent for all review summaries and recurring review tasks
- Hobby projects (your personal hobby/leisure projects) are fine to leave in Inbox or as Planned — don't push for dates during reviews
