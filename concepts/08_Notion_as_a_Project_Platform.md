# Notion as a Project Platform: Technical Foundation for The Wool and Willow

## Why This Matters for Your Project

When a small team starts scaling — whether from 3 people to 10, or 10 to 20 — the tools you choose for project management become the nervous system of your organization. Bad tool choices create friction, duplicate work, and information silos. Good tool choices scale *with* your team without requiring constant infrastructure rewrites.

The Wool and Willow chose Notion over traditional project management suites like Jira, Asana, or Linear because:

1. **Unified workspace**: Instead of jumping between task management, wiki, decision logs, and calendar, everything lives in one place. The Director doesn't need to ask "which tool has the vendor contact info?" — it's in Notion.

2. **Flexible data structure**: A wedding venue business isn't like software development. Your workflows aren't sprint-based. You need to track vendor relationships, venue availability, event timelines, client communications, and team tasks — all with different structures. Notion's flexible database model handles all of this without forcing you into a predetermined framework.

3. **Lower cognitive overhead**: Teams don't need training on complex permission models or workflow engines. Notion feels like an intelligent Google Doc / Excel hybrid, not enterprise software.

4. **Extensibility**: Notion's API and third-party integrations (including Claude via MCP) mean you can automate and extend without hiring a dedicated DevOps engineer.

5. **Cost efficiency**: As you scale from 5 to 50 team members, Notion grows with you at a fixed cost, whereas Jira and other platforms charge per user.

This document explains how Notion works under the hood so you understand not just *what* you're looking at, but *why* it's structured that way.

---

## Part 1: Notion's Data Architecture

### 1.1 The Hierarchy: Workspaces → Pages → Blocks

Notion's data model is nested and hierarchical. Understanding this structure is fundamental to using it effectively.

```
┌─────────────────────────────────────────────┐
│            NOTION WORKSPACE                 │
│     (The Wool and Willow - Premium)         │
│                                               │
│  ┌──────────────────────────────────────┐   │
│  │  Page: "2024 Events" (Parent)        │   │
│  │                                       │   │
│  │  ┌────────────────────────────────┐  │   │
│  │  │ Database: Events Table         │  │   │
│  │  │  (Kanban, Calendar, Timeline) │  │   │
│  │  └────────────────────────────────┘  │   │
│  │                                       │   │
│  │  ┌────────────────────────────────┐  │   │
│  │  │ Child Page: "Event Template"   │  │   │
│  │  └────────────────────────────────┘  │   │
│  └──────────────────────────────────────┘   │
│                                               │
│  ┌──────────────────────────────────────┐   │
│  │  Page: "Vendor Management"           │   │
│  │  ├─ Database: Vendors Table          │   │
│  │  └─ Database: Contracts Table        │   │
│  └──────────────────────────────────────┘   │
│                                               │
└─────────────────────────────────────────────┘
```

**Workspace**: Your top-level container. The Wool and Willow has one workspace. All pages, databases, files, and team members belong to this workspace. Think of it as your organization's home.

**Pages**: Containers for content. A page can be:
- A simple document (like a meeting note or decision log)
- A "database" page (which contains structured data)
- A parent page with child pages nested underneath

Pages can contain *blocks* of content.

**Blocks**: The atomic unit of Notion content. Examples:
- Text blocks (headings, paragraphs)
- Database blocks (a table, Kanban board, or calendar view)
- File/image blocks
- Callout blocks
- Toggle blocks
- Embed blocks

```
┌───────────────────────────────────────┐
│        Sample Page Structure           │
├───────────────────────────────────────┤
│ Heading Block: "Client Contact Plan"  │ ← Block
├───────────────────────────────────────┤
│ Paragraph Block: "This page tracks..." │ ← Block
├───────────────────────────────────────┤
│ Callout Block: "⚠️ Action: Call by..." │ ← Block
├───────────────────────────────────────┤
│ Database Block: "All Clients"          │ ← Block
│ [Displays a table view of data]        │
├───────────────────────────────────────┤
│ Toggle Block: "More Details"           │ ← Block
│ └─ Hidden paragraph content            │
└───────────────────────────────────────┘
```

### 1.2 Databases: The Core Abstraction

A **database** is Notion's most powerful feature. It's like a spreadsheet, but:
- Each row is also a full page with rich content
- You can create multiple *views* (Kanban, Timeline, Calendar, Table) of the same data
- Data can *relate to* and *reference* other databases
- You can aggregate data across related databases with *rollups*

For The Wool and Willow, databases are where the real work happens.

```
Example Database: "Events"

┌────────────────────────────────────────────────┐
│  Property Definitions (Column Headers)         │
├────────────────────────────────────────────────┤
│ Event Name (Title)                             │
│ Date (Date)                                    │
│ Status (Select: Inquiry / Booked / Completed) │
│ Client Name (Text)                             │
│ Client (Relation → Clients database)           │
│ Tasks (Relation → Tasks database)              │
│ Budget (Number)                                │
│ Vendor Count (Rollup)                          │
└────────────────────────────────────────────────┘

Each row becomes a page with its own content, attachments, comments.
```

### 1.3 Properties: The Data Types

When you create a database, you define *properties* (columns). Notion supports many types:

| Property Type | Use Case | Example |
|---|---|---|
| **Title** | The name/primary identifier of each row | "Summer Garden Wedding" |
| **Text** | Short text fields | Client notes, descriptions |
| **Rich Text** | Long-form content with formatting | Event details, requirements |
| **Number** | Numeric data | Budget, head count, vendor costs |
| **Select** | Single choice from a list | Status: Inquiry/Booked/Completed |
| **Multi-Select** | Multiple choices | Services: Photography, Catering, DJ |
| **Date** | Calendar dates, with optional time | Event date, deadline |
| **Checkbox** | Boolean (true/false) | "Contract signed?", "Paid deposit?" |
| **Person** | Assignee or contact field | "Assigned to: Sarah" |
| **Email** | Email addresses | Client email, vendor contact |
| **Phone** | Phone numbers | Client phone, vendor phone |
| **URL** | Web links | Vendor website, Pinterest board |
| **Relation** | Link to another database | Event → Tasks, Client → Events |
| **Rollup** | Aggregate function across related records | Count of tasks, sum of vendor costs |
| **Formula** | Calculated field | "Days until event" = date minus today |
| **Created Time** | Auto-populated timestamp | When record was created |
| **Last Edited Time** | Auto-populated timestamp | When record was last modified |
| **Status** | Special select type | Used for workflow tracking |

For The Wool and Willow's Events database, you might have:

```
Event Name (Title) | Date | Status | Client | Budget | Vendor Count (Rollup)
─────────────────────────────────────────────────────────────────────────────
Smith Wedding      | 6/15 | Booked | Smith  | $8,500 | 5
Johnson Reception  | 7/22 | Inquiry| Johnson| TBD    | 0
```

---

## Part 2: Relations and Rollups — Connecting Databases

The real power of Notion emerges when you have multiple databases that reference each other.

### 2.1 Relations: Creating Links Between Databases

A **Relation** property lets you link records in one database to records in another. This creates a many-to-many relationship.

**Example**: The Wool and Willow has separate databases for Events and Tasks. An Event can have multiple Tasks (e.g., "Send contract", "Arrange catering", "Confirm final headcount"), and a Task belongs to one Event.

```
┌──────────────────────────────┐
│      Events Database         │
├──────────────────────────────┤
│ Event Name   | Date | Tasks  │ ← Relation property
│──────────────────────────────│
│ Smith Wed    | 6/15 | [→ 3]  │ → Links to 3 task records
│ Johnson Rec  | 7/22 | [→ 5]  │ → Links to 5 task records
└──────────────────────────────┘

┌──────────────────────────────────┐
│       Tasks Database             │
├──────────────────────────────────┤
│ Task Name         | Event | Stat │ ← Back-relation property
│──────────────────────────────────│
│ Send contract     | Smith | Done │
│ Arrange catering  | Smith | Open │
│ Confirm headcount | Johnson | Open │
│ ...               | ...   | ...  │
└──────────────────────────────────┘
```

When you create a Relation, Notion automatically creates a reciprocal back-relation in the linked database. So if Events links to Tasks, Tasks automatically shows which Event each task belongs to.

**Mermaid ER Diagram**:

```mermaid
erDiagram
  EVENTS ||--o{ TASKS : "has"
  EVENTS ||--o{ VENDOR_ASSIGNMENTS : "requires"
  EVENTS ||--o{ CLIENTS : "served_by"
  TASKS ||--o{ ASSIGNMENTS : "assigned_to"
  VENDOR_ASSIGNMENTS }o--|| VENDORS : "uses"
  CLIENTS ||--o{ CONTACTS : "has"
```

In plain English:
- One Event can have many Tasks
- One Event can require many Vendor Assignments (e.g., photographer, caterer, florist)
- One Event is served by one Client (or sometimes multiple if it's a corporate event with multiple contacts)
- One Task can be assigned to multiple team members
- One Vendor Assignment references a Vendor record
- One Client can have multiple Contacts

### 2.2 Rollups: Aggregating Related Data

A **Rollup** property lets you calculate something across all related records. It's like a SQL GROUP BY for Notion.

**Example**: You have an Events database. For each Event, you want to know:
- How many tasks are there?
- How many are completed?
- What's the total cost of all assigned vendors?
- Who's assigned to the most tasks?

You create a Rollup property:

```
Event: Smith Wedding
├─ Task Count (Rollup): 8
├─ Completed Tasks (Rollup): 3
├─ Total Vendor Cost (Rollup): $6,200
└─ Primary Assignee (Rollup): Sarah Chen
```

The Rollup applies a function to related records:

| Function | Input | Output | Use Case |
|----------|-------|--------|----------|
| **Count** | Related records | Number | "How many tasks for this event?" |
| **Count values** | Property name | Number | "How many tasks are marked 'Done'?" |
| **Sum** | Number property | Sum | "Total cost of all vendors?" |
| **Average** | Number property | Average | "Average task complexity?" |
| **Min** | Number property | Minimum | "Earliest deadline?" |
| **Max** | Number property | Maximum | "Latest deadline?" |
| **Show original** | Any property | Single value | "What's the primary vendor's name?" |
| **Count all** | All related records | Number | "All tasks (without filter)?" |

**Example Rollup for The Wool and Willow**:

```
Database: Events
Property: "Tasks Remaining" (Rollup)
  Relation: Tasks
  Filter: Status ≠ "Done"
  Function: Count

This shows for each Event: "How many uncompleted tasks are left?"
```

---

## Part 3: Views — The Same Data, Different Perspectives

A database can have multiple **views**. Each view shows the same underlying data but organized differently. This is powerful because one team member might work in Kanban (drag cards), while another prefers Calendar (see dates), and a manager wants Table (see all properties).

### 3.1 View Types

**Table View**: Traditional spreadsheet layout. Best for seeing all properties at once, editing multiple records quickly.

```
Event Name       | Date    | Status   | Client    | Budget
─────────────────────────────────────────────────────────
Smith Wedding    | Jun 15  | Booked   | Smith     | $8,500
Johnson Rec      | Jul 22  | Inquiry  | Johnson   | TBD
Chen Anniversary | Aug 10  | Booked   | Chen      | $5,200
```

**Kanban View**: Cards organized in columns (like Trello). Best for tracking workflow status.

```
┌─────────────┬─────────────┬──────────────┐
│  INQUIRY    │   BOOKED    │  COMPLETED   │
├─────────────┼─────────────┼──────────────┤
│ Johnson Rec │ Smith Wed   │ Davis Gala   │
│             │ Chen Anniv  │ (Jun 12 - ✓) │
│             │             │              │
└─────────────┴─────────────┴──────────────┘
```

**Calendar View**: Shows records by date. Best for planning, seeing what's coming up.

```
     June 2024
Su Mo Tu We Th Fr Sa
                  1
2  3  4  5  6  7  8
9  10 11 12 13 14 15  ← Smith Wedding (Jun 15)
16 17 18 19 20 21 22
23 24 25 26 27 28 29
30
```

**Timeline View**: Shows date ranges (like a Gantt chart). Best for project dependencies and scheduling.

```
Event                Start  |━━━━━━━━━━━━━━━━━━━| End
Smith Wedding        Jun 1  |━━━━━ (15 days)   | Jun 15
Johnson Reception    Jul 1  |━━━━━━━━━━━━━━━   | Jul 22
Chen Anniversary     Aug 1  |━━━━━━━━━━━ (10d) | Aug 10
```

**Gallery View**: Shows records as cards with images. Best for visual organization (useful for venues with photos).

**List View**: Compact list with expandable details. Best for quick scanning.

### 3.2 Filters and Sorts

Within any view, you can apply filters and sorts without changing the underlying data.

**Example Filters for Events**:
- Show only "Booked" events (Status = "Booked")
- Show only events from a specific vendor (Vendor_Assignments → Vendor Name = "Smith Catering")
- Show only events happening next month (Date is within next 30 days)
- Show only events with no assigned photographer (count(Tasks where Task Type = Photography) = 0)

**Example Sorts**:
- Sort by Date ascending (upcoming events first)
- Sort by Budget descending (highest revenue events first)
- Sort by Status (Inquiry, then Booked, then Completed)

One database, one team member uses:
- **Kanban view**: Status column filters to "In Progress"
- **Table view**: All properties, filtered to events I'm assigned to
- **Calendar view**: All events, showing dates
- **Timeline view**: Showing vendor dependencies

---

## Part 4: Notion Permissions Model

As The Wool and Willow scales from a core team to including part-time staff, freelance photographers, and vendors, permissions become critical.

### 4.1 Permission Levels

Notion has permission hierarchies:

```
┌──────────────────────────────────────┐
│  WORKSPACE Level (Top)               │
│  - Owner(s)                          │
│  - Members (guests & team)           │
│  - Access: Everything or restricted  │
└──────────────────────────────────────┘
          ↓
┌──────────────────────────────────────┐
│  PAGE Level (Intermediate)           │
│  - Can be private to owner           │
│  - Can be shared with specific users │
│  - Can be shared with workspace      │
└──────────────────────────────────────┘
          ↓
┌──────────────────────────────────────┐
│  DATABASE Level (Lowest granular)    │
│  - View a database but no edit       │
│  - Edit properties but not structure │
│  - Full database control             │
└──────────────────────────────────────┘
```

**Permission Roles**:

| Role | Workspace | Workspace Pages | Databases | Can Invite |
|------|-----------|-----------------|-----------|------------|
| **Owner** | ✅ Full access | ✅ View/Edit/Delete | ✅ Full control | ✅ Yes |
| **Member** | ✅ Full access* | ✅ Per page rules | ✅ Per database rules | ✅ Usually |
| **Guest** | ❌ No access | ✅ Invited specific | ✅ Invited specific | ❌ No |
| **Viewer** | ❌ No access | ✅ Read-only | ✅ Read-only | ❌ No |

*Members can be restricted at workspace level to only see certain teamspaces.

### 4.2 Use Case: The Wool and Willow Team

**Owner**: Director (full access)

**Members** (Full workspace access):
- Operations Manager
- Venue Coordinator
- Marketing Lead

**Guests** (Limited access):
- Freelance Photographer: Can see "Events" database, the "Photography Tasks" view, but can't edit event metadata
- Caterer contact: Can see only events that specifically mention catering, view the catering checklist
- External accountant: Can view the financials database but not vendor contact info

This is configured at the **page level**:

```
Page: "Events"
├─ Owner, Members: Edit access
├─ Guest (Photographer): View access (filtered to events with photography tasks)
├─ Guest (Caterer): View access (filtered to events with catering needs)
└─ Guest (Accountant): No access
```

---

## Part 5: Notion API and Integrations

Notion provides an API for third-party integrations. This is critical for connecting Notion to other tools and to AI systems like Claude.

### 5.1 API Capabilities

The Notion API allows you to:
- **Read** pages, databases, and properties
- **Create** new pages and database rows
- **Update** page properties and content
- **Query** databases with filters and sorts
- **Search** across a workspace
- **List** pages, databases, and users
- **Delete** pages (soft delete, goes to trash)

The API does NOT (yet) support:
- Real-time webhooks or subscriptions
- File uploads (you can reference files, but not upload new ones)
- Complex Notion formulas (but you can query formula results)
- Direct email-to-Notion capture

### 5.2 Integrations via MCP (Model Context Protocol)

Claude accesses Notion via MCP, which is a standardized protocol for connecting AI models to tools. The architecture looks like:

```
┌──────────────────────────────────────────────────────────┐
│  User                                                    │
│  (Types prompt: "Update the Smith wedding status")       │
└────────────────────┬─────────────────────────────────────┘
                     │
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Claude (via Claude.com or API)                          │
│  - Interprets the user's request                         │
│  - Decides which Notion tools to use                     │
│  - Constructs API calls                                  │
└────────────────────┬─────────────────────────────────────┘
                     │
                     ↓
┌──────────────────────────────────────────────────────────┐
│  MCP Server (Notion Integration)                         │
│  - Authenticates to Notion                              │
│  - Translates Claude requests to API calls              │
│  - Returns results back to Claude                        │
└────────────────────┬─────────────────────────────────────┘
                     │
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Notion API                                              │
│  - Queries databases                                    │
│  - Updates properties                                   │
│  - Creates records                                      │
└────────────────────┬─────────────────────────────────────┘
                     │
                     ↓
┌──────────────────────────────────────────────────────────┐
│  Your Notion Workspace (The Wool and Willow)             │
│  - Events database                                       │
│  - Tasks database                                        │
│  - Vendor database                                       │
│  - (etc.)                                                │
└──────────────────────────────────────────────────────────┘
```

### 5.3 Common Integrations for Wedding Venues

**Zapier / Make**: Automate workflows without code
- When a new email arrives → Create an "Inquiry" in Events
- When event status changes to "Completed" → Send confirmation email
- When task is assigned → Notify assignee via Slack

**Slack**: Two-way integration
- Post Notion reminders to Slack
- Create Notion tasks from Slack messages

**Google Calendar**: Sync Notion event dates to team calendars

**Stripe / Invoicing**: Link payments to events in Notion

**Email forwarding**: Send emails to a Notion email address to create records

**Claude (via MCP)**: Direct AI access to update and query Notion

---

## Part 6: Templates — Consistency at Scale

As you handle more events, you need templates to ensure consistency and save time.

### 6.1 Database Templates

When you create a **database template**, you define a blueprint for new rows. When someone adds a new event, they can use the template to auto-populate common fields.

**Example: Event Template for The Wool and Willow**

```
New Event Form (Template)
─────────────────────────────────────────
Event Name: [Required]
Date: [Required]
Status: Inquiry (pre-filled)
Client: [Required]
Budget: [Auto-calculate from vendor estimate list]
Venue: The Wool and Willow (pre-filled)
Services Needed: [Multi-select template]
  □ Photography
  □ Catering
  □ Florals
  □ Entertainment
  □ Rentals

Automatically create related Tasks:
  - [ ] Initial client meeting
  - [ ] Send quote
  - [ ] Venue confirmation
  - [ ] Vendor coordination meeting
  - [ ] Final walkthrough
```

When a new event is created from this template, all the pre-filled fields appear, and related tasks are auto-created in the Tasks database.

### 6.2 Page Templates

Page templates let you create standardized page layouts for common document types.

**Example: Client Communication Template**

```
Client: [Client name]
Event Date: [Linked from Event record]

Contact Information
─────────────────────────────────────────
Name: [Name]
Email: [Email]
Phone: [Phone]
Address: [Address]

Communication Log
─────────────────────────────────────────
[Database block: Shows all emails/calls related to this client]

Preferences & Constraints
─────────────────────────────────────────
Budget: [Budget from Event]
Guest Count: [Count]
Dietary Restrictions: [Notes]
Parking: [Notes]
Accessibility: [Notes]

Action Items
─────────────────────────────────────────
[Database block: Tasks assigned to this client's event]
```

---

## Part 7: Notion vs Alternatives Comparison

To understand why The Wool and Willow chose Notion, here's how it stacks up:

| Feature | Notion | Jira | Asana | Linear | Trello | Monday |
|---------|--------|------|-------|--------|--------|--------|
| **Ease of Use** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Knowledge Base / Wiki** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ❌ | ⭐⭐⭐ |
| **Database Flexibility** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **API Quality** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **AI Integration** | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| **Multi-Team Support** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Reporting** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **Cost (SMB)** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Offline Access** | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Customization** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |

**Detailed Analysis**:

**Notion**: Best for small-to-medium teams that need flexibility and a unified workspace. Weaknesses: Slower for enterprise-scale teams, not optimized for complex software workflows, API real-time updates.

**Jira**: Best for software development teams. Overkill for The Wool and Willow unless you're managing the technical side of a wedding website build. Steeper learning curve.

**Asana**: Great middle ground for teams. Better reporting than Notion. Less flexibility. Still good for event management.

**Linear**: Optimized for software teams like Jira but more modern. Not ideal for wedding venue management.

**Trello**: Simple and visual, good for small teams with straightforward workflows. Lacks database flexibility and reporting. Better for simpler use cases.

**Monday.com**: Feature-rich, good for larger teams. More expensive than Notion at scale.

**Verdict for The Wool and Willow**: Notion wins because:
1. You need a unified workspace (events, vendors, clients, decisions, communication logs)
2. Your workflows aren't sprint-based; they're event-driven
3. You want to integrate AI without complex engineering
4. You need to scale from 3 to 30 people without major retooling
5. Cost stays flat as you grow

---

## Part 8: Best Practices for Scaling Your Notion Workspace

### 8.1 Naming Conventions

As your workspace grows, consistent naming prevents confusion:

**Databases**: Use singular nouns, capitalize properly
- ✅ `Event` not `events` or `All Events`
- ✅ `Vendor` not `vendor list` or `vendors db`
- ✅ `Task` not `to-do` or `task_items`

**Properties**: Descriptive, avoid abbreviations
- ✅ `Event Date` not `date` or `event_dt`
- ✅ `Primary Contact Email` not `email` or `primary_contact_email`
- ✅ `Total Vendor Cost` not `cost` or `total_cost`

**Views**: Purpose-first naming
- ✅ `Upcoming Events (30 days)` not `view 1`
- ✅ `Completed - Gallery` not `past events`
- ✅ `My Assigned Tasks` not `tasks - sarah`

**Pages**: Hierarchy-aware naming
- ✅ Parent: "2024 Planning"
  - Child: "Q2 Events"
    - Child: "June Events"
- ❌ Parent: "2024 Planning"
  - Child: "June Events Q2 2024 Planning"

### 8.2 Archival Strategy

Notion workspaces grow over time. Without an archival strategy, you get "page graveyards" — old events, closed vendors, completed projects cluttering your workspace.

**Strategy**:

1. **Archive Old Records**: Move completed events to an "Archive" database after 6 months
   ```
   Database: "Events (Active)"
   └─ Records: 2024 and upcoming

   Database: "Events (Archive)"
   └─ Records: 2023 and earlier
   ```

2. **Delete Truly Old Data**: Every 2-3 years, permanently delete very old records (consider backup first)

3. **Mark Deprecated Pages**: Use a "Status" property to mark pages as "Archived", "Deprecated", "In Review"
   ```
   Page: "Old Vendor Contact System"
   Status: Archived (use the new Vendor database instead)
   Replacement: [Link to new database]
   ```

4. **Use Database Templates for Cleanup**: Create a template that marks records when they're moved to archive
   ```
   Before Archive:
   - Change Status to "Archived"
   - Add "Archive Date" (Today)
   - Move to Archive Database
   ```

### 8.3 Avoiding Page Graveyards

**Graveyard**: Abandoned pages that no one updates or references.

**Prevention**:
- Define an owner for each major section (Events, Vendors, Team)
- Review quarterly: "Which pages haven't been touched in 3 months?"
- If not useful, archive it or delete it
- Create a "How to..." guide for common processes so people don't create personal workarounds

### 8.4 Workspace Housekeeping Checklist

**Monthly**:
- [ ] Remove duplicate records
- [ ] Update outdated client contact info
- [ ] Review and close old "Open" tasks

**Quarterly**:
- [ ] Review all views — are they still relevant?
- [ ] Check permissions — do team members still need their current access?
- [ ] Read through the workspace strategy document to ensure Notion is being used as designed

**Annually**:
- [ ] Archive completed events from the previous year
- [ ] Review all databases — any that are no longer used?
- [ ] Update process documentation
- [ ] Audit and update templates

---

## Part 9: Troubleshooting Common Notion Issues

### Issue 1: "My view is showing the wrong records"

**Symptom**: You filtered by Status = "Booked" but see "Inquiry" records.

**Root Cause**: Filters can be confusing when there are multiple database relations.

**Solution**:
1. Click the filter icon and review all active filters
2. Check if any filters use relations (often cause confusion)
3. If using multi-select filters, remember that "OR" logic applies by default
4. Try removing all filters, then adding them back one by one

### Issue 2: "I can't see records I created"

**Symptom**: You created a new event but it's not showing in the main view.

**Root Cause**: The view has a filter that excludes your record.

**Solution**:
1. Check the view's filters and sorts
2. Confirm your record matches the filter criteria
3. If you need to see all records regardless of status, create an "All Records" view without filters
4. Verify you have edit permission in that database

### Issue 3: "The relation between databases is broken"

**Symptom**: Events database shows "Relation property broken" or links aren't working.

**Root Cause**: The related database was renamed or deleted.

**Solution**:
1. Don't delete a database that other databases depend on
2. To "retire" a database, first create a new one, migrate data, then delete the old one
3. To fix a broken relation: Delete the property, recreate it, and relink

### Issue 4: "Rollups are showing the wrong numbers"

**Symptom**: "Task Count" shows 0 but there are clearly tasks linked.

**Root Cause**: Rollup function doesn't match what you're counting.

**Solution**:
1. Verify the Relation property is correctly linking to the right database
2. Check the Rollup function: Are you counting all or with a filter?
3. Example: If you want to count only "In Progress" tasks, set the Rollup filter to Status = "In Progress"
4. Note: Rollups update with a slight delay; if data just changed, wait a moment

### Issue 5: "Performance is slow when scrolling a large database"

**Symptom**: The Events database (5,000+ events) is sluggish.

**Root Cause**: Too many relations or rollups in a single view.

**Solution**:
1. Hide unnecessary properties in that view (Database menu → Properties → Hide)
2. Reduce the number of relations shown (especially if they require loading related data)
3. Use Table view instead of Gallery if possible (Gallery loads images, slower)
4. Archive very old records to a separate database
5. Notion loads 100 records at a time, so pagination helps

### Issue 6: "Database templates aren't creating related records"

**Symptom**: You created a template that should auto-create tasks, but it's not working.

**Root Cause**: Template buttons can't auto-create in *other* databases (a Notion limitation).

**Solution**:
1. Manually create the related records after using the template, OR
2. Use Zapier/Make to automate this, OR
3. Use Claude via MCP to create the related records programmatically
4. Consider combining event and task creation into a single form

### Issue 7: "I'm exceeding my API rate limits"

**Symptom**: Claude or integrations are hitting errors when trying to update Notion at scale.

**Root Cause**: Too many API calls in short time.

**Solution**:
1. Notion allows ~100 calls per second; batch operations together
2. Reduce automation frequency (don't update every property every minute)
3. Cache query results if possible (don't re-query the same database repeatedly)
4. Upgrade plan if hitting absolute limits

---

## Summary: Why Notion Works for The Wool and Willow

Notion provides:
- **Unified workspace** combining task management, knowledge base, and data
- **Flexible data model** supporting events, vendors, clients, and decisions
- **Multiple views** so different roles work their way
- **Relations and rollups** for connecting and aggregating data
- **Extensibility** via API and MCP for AI integration
- **Scalability** without cost explosion as you grow

The trade-offs:
- Not optimized for complex enterprise workflows (but you don't need that)
- API doesn't support real-time webhooks (work-around with scheduled updates)
- Can feel slow with 10,000+ records per view (archive old data)

For a small-to-medium team running a wedding venue business, Notion is the right choice.

---

**Document Last Updated**: March 2026
**Document Owner**: The Wool and Willow Operations Team
