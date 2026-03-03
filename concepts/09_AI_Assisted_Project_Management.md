# AI-Assisted Project Management: Claude and Notion Integration at The Wool and Willow

## Why This Matters for Your Project

Managing a wedding venue business means juggling dozens of moving parts simultaneously: client communications, vendor coordination, event timelines, budget tracking, decision logs, and team assignments. Traditionally, this creates a gap between doing the work and documenting the work. The photographer sends an email about availability, and someone has to manually update Notion. A client calls with a budget increase, and someone has to log it.

What if that gap disappeared?

That's the power of AI-assisted project management. Claude, with direct access to your Notion workspace via the MCP (Model Context Protocol), can:
- Update task status in real time as work completes
- Log decisions, communications, and agreements automatically
- Search across your entire workspace and surface relevant information
- Generate reports, summaries, and actionable next steps
- Handle routine administrative tasks without human intervention

**The core advantage**: Work and documentation are no longer separate. They're synchronized in real time. This has ripple effects:

1. **Reduced friction**: Team members spend less time on admin, more time on strategy
2. **Better information flow**: The Director always has current data without asking for updates
3. **Faster decision-making**: Relevant context is retrieved instantly
4. **Audit trail**: All changes are logged automatically
5. **Scalability without hiring**: You can handle 2-3x the work with the same team size

This document explains how this integration works, what's possible, and how to use it effectively.

---

## Part 1: The MCP (Model Context Protocol) Architecture

### 1.1 What is MCP?

MCP is a standardized protocol for connecting AI models (like Claude) to external tools and data sources. It's analogous to how your phone connects to the internet — a common interface that lets different systems talk to each other.

Before MCP, integrating AI with tools required custom code. MCP standardizes this so:
- Claude can access Notion without code
- The same integration pattern works for other tools (Google Drive, GitHub, Jira, etc.)
- No authentication secrets are shared with OpenAI or exposed to the AI model directly
- Users can control exactly what data the AI can access

### 1.2 The Architecture Diagram

```mermaid
graph TB
    subgraph "User Layer"
        USER["Director<br/>(Types: 'Update the Smith wedding status')"]
    end

    subgraph "AI Layer"
        CLAUDE["Claude (via Claude.com or API)<br/>(Interprets request,<br/>decides which tools to use)"]
    end

    subgraph "Integration Layer"
        MCP["MCP Server<br/>(Notion Integration)<br/>- Authenticates<br/>- Translates requests<br/>- Returns results"]
    end

    subgraph "API Layer"
        NOTION_API["Notion API<br/>- Queries databases<br/>- Updates properties<br/>- Creates records"]
    end

    subgraph "Data Layer"
        WORKSPACE["Notion Workspace<br/>(The Wool and Willow)<br/>- Events<br/>- Tasks<br/>- Vendors<br/>- Clients"]
    end

    USER -->|Natural language| CLAUDE
    CLAUDE -->|Tool calls<br/>fetch_page,<br/>update_page,<br/>query_database| MCP
    MCP -->|API requests| NOTION_API
    NOTION_API -->|Read/Write| WORKSPACE
    NOTION_API -->|Results| MCP
    MCP -->|Structured data| CLAUDE
    CLAUDE -->|Response| USER
```

**Key points**:

1. **User** communicates in natural language to Claude
2. **Claude** interprets the request and decides which Notion MCP tools to use
3. **MCP Server** handles authentication and translation
4. **Notion API** performs the actual operations
5. **Workspace** is updated, and the result flows back to Claude
6. **Claude** summarizes and responds to the user

This architecture has a critical advantage: Claude never sees your Notion API credentials. The MCP server authenticates on your behalf using credentials you've provided once.

### 1.3 MCP Tools Available to Claude

When you enable Claude's access to Notion via MCP, these tools become available:

**Database & Page Query**:
- `fetch_page(page_id)` — Retrieve full content of a page
- `query_database(database_id, filters, sorts)` — Query a database with conditions
- `search(query)` — Semantic search across the workspace

**Content Management**:
- `create_page(parent_id, properties, content)` — Create a new page or database record
- `update_page(page_id, properties, content)` — Update page content or properties
- `duplicate_page(page_id)` — Clone a page

**Database Operations**:
- `create_database(parent_id, schema)` — Create a new database
- `update_database(database_id, schema_changes)` — Modify database structure
- `query_data_source(database_id, query)` — Advanced queries with aggregations

**Utilities**:
- `list_users(workspace_id)` — Get team members
- `fetch_comments(page_id)` — Retrieve discussion threads

These are the building blocks. Claude chains them together to accomplish complex tasks.

---

## Part 2: What Claude Can Do With Notion Access

### 2.1 Concrete Examples for The Wool and Willow

**Example 1: Logging a Client Phone Call**

**You ask Claude**: "I just got off the phone with Sarah Johnson (the Johnson Reception client). She confirmed final headcount is 125 and wants to add florals. Update everything."

**Claude does**:
1. Queries the Events database to find "Johnson Reception"
2. Updates the event's "Guest Count" property to 125
3. Adds "Florals" to the "Services Needed" multi-select
4. Creates a new task in the Tasks database: "Arrange florals for Johnson Rec"
5. Creates a comment on the Johnson event page with date/time and details of the call
6. Responds: "Updated Johnson Reception: 125 guests, added florals task. Catering will need to be confirmed at 125 covers."

**Without AI**: You'd manually update three properties, create the task yourself, and write notes.

**With AI**: One sentence to Claude, everything happens automatically.

---

**Example 2: Daily Standup Report**

**You ask Claude**: "Give me a status report. What's due in the next 7 days? What's behind schedule? What needs my attention?"

**Claude does**:
1. Queries the Events database, filters to events within 7 days
2. For each event, queries related Tasks and checks for "Open" or "At Risk" status
3. Queries the Decisions database for any "Pending" decisions related to upcoming events
4. Queries the Vendor Assignments database for any "Unconfirmed" vendors for upcoming events
5. Compiles a report like:

```
WOOL AND WILLOW STATUS REPORT
════════════════════════════════════════

🚨 CRITICAL (Needs Your Attention)
────────────────────────────────────
• Chen Anniversary (Aug 10) - Florist not yet confirmed. Task: "Confirm florist" is overdue (due Aug 2).
• Smith Wedding (Jun 15) - Catering invoice not received. Task: "Reconcile catering payment" is open.

⏰ UPCOMING (This Week)
────────────────────────────────
• Johnson Reception (Jul 22) - Final walkthrough scheduled for Thu. 3 vendor confirmations pending.
• Davis Wedding (Aug 5) - Photography contract needs signature by tomorrow.

✅ ON TRACK
────────────────────────────────
• 8 active events
• 34 tasks in progress (24 on schedule, 10 approaching deadline)
• All Q2 events completed; Q3 pipeline strong

NEXT ACTIONS
────────────────────────────────
1. Call florist re: Chen Anniversary by EOD today
2. Review catering invoice when it arrives
3. Confirm Johnson photographers by Thu
```

**Without AI**: You'd scroll through databases for 20 minutes, compile a mental picture, and might miss something.

**With AI**: Instant synthesis of all relevant data.

---

**Example 3: Automating a Communication Log**

**You ask Claude**: "Log this email in the Smith Wedding event page."

**Email content**: "Hi Sarah, Got the deposit! Event is confirmed for June 15. Excited to work with you! -Mike (Catering)"

**Claude does**:
1. Finds the Smith Wedding event
2. Extracts key information: Payment confirmed, vendor confirmation (catering/Mike)
3. Creates a comment on the event page with date and sender
4. Updates the "Catering Vendor" property to link to Mike's vendor record
5. Updates the "Catering Status" to "Confirmed"
6. Creates or updates a task: "Catering confirmed - no action needed"
7. Responds: "Logged catering confirmation from Mike. Smith event now shows catering as confirmed."

---

**Example 4: Cross-Database Insights**

**You ask Claude**: "Which clients have spent the most with us over the past 2 years? Show me the top 5."

**Claude does**:
1. Queries the Clients database
2. For each client, queries all related Events
3. For each event, sums the total vendor costs (via rollup properties)
4. Ranks clients by total spend
5. Generates a table:

```
Client Name      | # Events | Total Spend | Avg per Event
─────────────────┼──────────┼─────────────┼──────────────
Smith Family     |    3     | $24,500     | $8,167
Johnson Group    |    2     | $18,200     | $9,100
Chen Family      |    2     | $12,800     | $6,400
Davis Relatives  |    1     | $8,500      | $8,500
Rodriguez Corp   |    2     | $7,600      | $3,800
```

**Without AI**: Manual pivot table in a spreadsheet.

**With AI**: Instant query across multiple databases.

---

### 2.2 The Types of Tasks Claude Can Automate

| Task Category | Examples | Frequency |
|---|---|---|
| **Data Entry** | Update event status, log calls, record payments | Daily |
| **Cross-referencing** | Link vendors to events, update related tasks | Weekly |
| **Report Generation** | Weekly standup, pipeline overview, budget summaries | Weekly / Monthly |
| **Routine Admin** | Create boilerplate task lists, send templated responses | As needed |
| **Quality Assurance** | Check for missing required fields, find stale records | Weekly |
| **Decision Logging** | Document decisions and link to related records | As decisions happen |
| **Notifications** | Flag overdue tasks, highlight at-risk events | Daily |
| **Client Communication** | Draft responses to inquiries with data context | As needed |

---

## Part 3: The "Collapsed Feedback Loop" Concept

This is the most important idea in this document. Let me explain it carefully.

### 3.1 Traditional Project Management: The Gap

In traditional PM workflows, there are TWO separate loops:

```
┌─────────────────────────────────────────────────┐
│ LOOP 1: Doing Work (Reality)                    │
├─────────────────────────────────────────────────┤
│ Sarah coordinates with the photographer.        │
│ Email: "Is June 15 available?"                  │
│ Response: "Yes, confirmed."                     │
│                                                  │
│ [Work is DONE]                                  │
└─────────────────────────────────────────────────┘

TIME GAP (could be minutes to hours)
            ↓

┌─────────────────────────────────────────────────┐
│ LOOP 2: Documenting Work (Notion)               │
├─────────────────────────────────────────────────┤
│ Sarah opens Notion manually.                    │
│ Finds Smith Wedding event.                      │
│ Updates "Photography Vendor" to photographer's  │
│ name, changes "Photography Status" to           │
│ "Confirmed".                                    │
│ Writes a comment: "Photographer confirmed."     │
│                                                  │
│ [Work is DOCUMENTED]                           │
└─────────────────────────────────────────────────┘
```

**The problem**: There's a gap. Reality and documentation are out of sync. The Director looks at Notion and doesn't know if the data is current. Sarah might forget to update. A task might be done but marked "In Progress". This gap causes:
- Decisions made on stale data
- Duplicated work (someone doesn't know it's done)
- Audit trail is incomplete or inaccurate

### 3.2 AI-Assisted: The Collapsed Loop

With Claude's access to Notion, the loops collapse:

```
┌─────────────────────────────────────────────────────────┐
│ LOOP 1 + 2 (Collapsed): Work & Documentation Together  │
├─────────────────────────────────────────────────────────┤
│ Sarah tells Claude: "The photographer confirmed June 15" │
│                                                          │
│ Claude:                                                 │
│  1. Finds Smith Wedding event in Notion                │
│  2. Updates Photography Vendor property                │
│  3. Changes Photography Status to Confirmed            │
│  4. Logs comment with timestamp                        │
│  5. Confirms to Sarah: "Updated Smith event."          │
│                                                          │
│ [Work is DONE AND DOCUMENTED, in real time]            │
└─────────────────────────────────────────────────────────┘

NO DELAY. Reality and documentation stay in sync.
```

**Why this matters**:

1. **Accuracy**: Notion is always current
2. **Decision quality**: The Director has real-time data, not yesterday's snapshot
3. **Scalability**: The team can do more work without adding admin overhead
4. **Audit trail**: Every change is timestamped and logged
5. **Morale**: Team doesn't waste time on paperwork

### 3.3 The Paradox of Information Systems

Most project management is actually "documentation management". The real work (client calls, vendor coordination) happens outside Notion. Notion is just the mirror.

Traditional PM says: "Document first, then work." (But teams skip the documentation.)

AI-assisted PM says: "Tell the AI what happened, the AI documents it." (Documentation becomes effortless.)

The collapsed loop isn't magical. It's just making documentation so frictionless that it happens automatically.

---

## Part 4: Prompt Engineering for AI-Assisted PM

Claude's usefulness depends on how you ask. This section teaches the skill of "PM prompting" — asking Claude questions in ways that get the most useful, accurate responses.

### 4.1 The Anatomy of a Good PM Prompt

**Structure**:

```
[CONTEXT]: What domain are we in? What's the background?
[REQUEST]: What do you want Claude to do?
[DATA]: What data should Claude query or consider?
[FORMAT]: How should the response be formatted?
```

**Example (Bad)**:
```
"Update the Smith thing"
```
Ambiguous. Which database? Which property? What value?

**Example (Good)**:
```
"In the Events database, find the 'Smith Wedding' event (scheduled for June 15, 2024).
Update its Status to 'Booked' and log a comment: 'Client confirmed on 3/3 call.
Final headcount: 125 guests.'
Then show me the updated event details."
```

Clear: Which database, which record, which properties, what values, what you want back.

### 4.2 Query Patterns

**Pattern 1: Status Summary**
```
"Show me all [entity] where [filter]. For each one, include:
- [property 1]
- [property 2]
- Any [related entity] that are [at-risk condition]
Format as a table ordered by [priority]."
```

**Example**:
```
"Show me all Events where Status = 'Booked' and Date is within the next 30 days.
For each one, include: Date, Client, Assigned Photographer, Outstanding Tasks.
Format as a table ordered by Date.
Highlight any where there's no photographer assigned."
```

**Pattern 2: Cross-Database Analysis**
```
"For [entity 1], query all related [entity 2].
Calculate [aggregation] and rank by [metric]."
```

**Example**:
```
"For each Client, query all their related Events over the past 12 months.
Calculate total spend and count of events.
Rank by total spend descending."
```

**Pattern 3: Exception Detection**
```
"Find all [entity] where [normal condition is violated].
For each one, explain why it's an exception and suggest next steps."
```

**Example**:
```
"Find all Tasks assigned to me that are marked 'Open' but have a due date older than today.
For each one, explain why it's overdue and suggest whether to reschedule or complete it."
```

**Pattern 4: Templated Logging**
```
"Create a new [entity] record with these properties:
- [property]: [value]
- [property]: [value]
- [relation]: Link to [related entity name]
Add a comment: [comment text]
Confirm the update and show me the new record."
```

**Example**:
```
"Create a new Task with these properties:
- Task Name: 'Confirm floral design with client'
- Event: Link to 'Chen Anniversary' event
- Assigned To: Sarah Chen
- Due Date: March 5, 2026
Add a comment: 'Design mockup sent to client on 3/3. Awaiting feedback.'
Confirm the update and show me the new task."
```

### 4.3 Advanced Prompting: Adding Context

Claude is smarter when you give context about your business logic.

**Bad**:
```
"Update the Smith event status."
```

**Better**:
```
"The Smith Wedding is happening June 15. The client (Sarah Smith) just confirmed
the final headcount (125 guests) and deposit payment. Update:
1. Status: Booked → Confirmed
2. Guest Count: 125
3. Payment Status: Deposit Received
4. Log a comment with date and details
Then check: Are there any open Tasks that can now be closed?"
```

The context helps Claude understand your workflow logic and make better decisions about related updates.

### 4.4 Verification and Safety

Always ask Claude to confirm before making changes, especially to important records.

**Unsafe**:
```
"Update all Events where Date > June 30 to Status = Completed."
```

**Safe**:
```
"Find all Events where Date is in June 2024 and Status = Booked.
List them with Event Name, Date, and Client Name.
Then ask me to confirm before marking them as Completed."
```

Claude will show you the affected records, wait for your confirmation, then proceed. This prevents accidental bulk updates.

---

## Part 5: Automation Patterns

### 5.1 What Automation Is Possible?

With Claude + Notion, you can automate:

1. **Status Updates**: When a milestone happens, update downstream tasks
   ```
   When: "Event date reached"
   Then: Change related Tasks to "In Review"
   Then: Create a post-event survey Task
   ```

2. **Cross-Database Synchronization**: Keep related records in sync
   ```
   When: Client phone number updated in Clients DB
   Then: Update all related Events with new contact info
   ```

3. **Escalation Logic**: Flag issues when conditions are met
   ```
   When: Task is due tomorrow and status = "Open"
   Then: Flag as "At Risk" and mention in daily report
   ```

4. **Templated Workflows**: Create a series of related records at once
   ```
   When: New Event is created
   Then: Auto-create related Tasks (initial consult, quote, contract, payment, etc.)
   ```

5. **Reporting**: Regularly generate summaries without manual effort
   ```
   Daily: Standup report showing due-this-week items
   Weekly: Pipeline review showing revenue forecast
   Monthly: Budget summary by vendor category
   ```

### 5.2 Zapier vs. Claude for Automation

When do you use Zapier vs. Claude?

**Use Zapier/Make when**:
- You need real-time triggers (email arrives → create task immediately)
- The integration is stable and doesn't need logic changes
- You're connecting non-API tools (Google Forms → Notion)
- You want zero-code configuration UI

**Use Claude when**:
- The logic requires context or decision-making
- You need cross-database queries and synthesis
- You want flexible, adaptable automation (prompt can change)
- You need natural language interface for setup

**Best Practice**: Hybrid approach

```
Zapier: "When email arrives at [address], create a new record in Events DB"
  ↓
Claude: "Daily, summarize new Events created today, identify ones that need follow-up"
  ↓
Notion: Team sees opportunities and acts on them
```

### 5.3 Example Automation Workflow for The Wool and Willow

**Scenario**: Wedding venue inquiry → fully qualified lead → scheduled event

**Current (Manual)**:
1. Inquiry email arrives
2. Someone forwards to Notion
3. Manual follow-up (phone, email)
4. If interested, create Event record
5. Create task list
6. Assign team members
7. Log all interactions

**Automated with Claude + Zapier**:

```
┌──────────────────┐
│ Email arrives    │
│ (inquiry)        │
└────────┬─────────┘
         ↓
┌────────────────────────────────┐
│ Zapier Rule:                   │
│ Forward to Notion              │
│ Create "Inquiry" record in DB  │
└────────┬───────────────────────┘
         ↓
┌────────────────────────────────────────────┐
│ Claude (triggered daily or on-demand):     │
│ Find all "Inquiry" records created in last │
│ 24 hours. For each one:                    │
│ 1. Extract: Name, Date preference, Budget │
│ 2. Draft a personalized response email     │
│ 3. Create a Task: "Follow-up call"         │
│ 4. Assign to Sarah                         │
│ 5. Log in Inquiry calendar                 │
└────────┬───────────────────────────────────┘
         ↓
┌────────────────────────────────┐
│ Team reviews drafted emails    │
│ Sarah calls prospect            │
│ Logs outcome in Notion via     │
│ Claude prompt                  │
└────────┬───────────────────────┘
         ↓
┌────────────────────────────────┐
│ If interested:                  │
│ "Convert inquiry to Event"      │
│ Claude creates:                 │
│ - Event record                  │
│ - Task list (boilerplate)       │
│ - Vendor checklist              │
│ - Timeline milestones           │
└────────────────────────────────┘
```

The result: Inquiry to qualified lead to scheduled event takes 1/3 of the manual time.

---

## Part 6: Limitations and Boundaries

Claude and Notion integration is powerful but not unlimited. Understanding the boundaries helps you work within them.

### 6.1 What Claude CANNOT Do

**1. Real-time Webhooks**
- Notion doesn't offer webhooks for triggering Claude automatically on changes
- Workaround: Schedule Claude to run daily or on-demand via cron or API
- Future: Notion may add webhooks, enabling true real-time automation

**2. File Uploads**
- Claude can't upload files to Notion (but can reference existing files)
- Workaround: Upload files manually or via Zapier, then Claude can reference them
- Limitation: Can't auto-attach vendor PDFs or contracts

**3. Complex Notion Formulas**
- Claude can't execute complex formulas or write new ones (it can query the results)
- Workaround: Pre-build any complex calculations as formulas or rollups
- Limitation: If you need a formula that Notion doesn't support, that's a hard stop

**4. Password-Protected Access**
- Claude never sees Notion passwords or API tokens directly
- MCP server handles auth, but you must set it up once
- Limitation: You can't ask Claude to "log in as [user]" and see their private pages

**5. Large File Processing**
- Claude can't download and process large attachments from Notion
- Workaround: Use external tools (Google Drive API, etc.) for file processing
- Limitation: Can't extract data from PDFs stored in Notion

**6. Real-time Collaboration Awareness**
- Claude doesn't see live edits; it queries a snapshot
- Workaround: Higher query frequency, but API limits apply
- Limitation: If two people edit simultaneously, Claude might see stale data

### 6.2 When to Use Native Notion Features Instead

| Scenario | Use Notion Native | Reason |
|----------|------------------|--------|
| Set up a repeating template task | Database Template | Claude can't create templates; pre-configure them |
| Visualize 6-month timeline | Timeline View | Purpose-built; better UX than Claude-generated Gantt |
| Simple formula (e.g., "Days until event") | Formula property | Faster, more reliable than Claude query |
| Set up team notifications | Notification settings | Native; works in real time |
| Create complex workflow logic | Database Relations + Filters | Better than Claude trying to enforce rules |
| Visual collaboration (whiteboard) | Notion Gallery/Board | Better for brainstorming |

### 6.3 API Rate Limits

Notion API and MCP have practical limits:

- **Notion API**: ~100 requests/second (more than enough for most use cases)
- **Claude processing**: Limited by token usage (costs money, but generous for PM use)

**When you might hit limits**:
- Querying 10,000-record database with complex filters every minute
- Running bulk updates across thousands of records

**Mitigation**:
- Batch queries (query once, reuse results)
- Archive old records (smaller active databases)
- Use filters to narrow scope

---

## Part 7: Human-AI Collaboration Patterns

Claude is a tool, not a replacement for human judgment. The best use of AI in PM is collaboration, not automation of decisions.

### 7.1 Decision Framework: When to Use Claude

```
┌─────────────────────────────────────────────────┐
│ DECISION TYPE                                   │
└────────────┬────────────────────────────────────┘
             │
             ↓
        Let Claude Handle?
             │
    ┌────────┴────────┐
    │                 │
    ↓                 ↓
  YES               NO
┌──────────────┐  ┌──────────────────┐
│ • Data query │  │ • Client feedback │
│ • Report gen │  │ • Vendor disputes │
│ • Status log │  │ • Budget approval │
│ • Routine    │  │ • Scope changes   │
│   admin      │  │ • Team conflicts  │
│ • Lookup     │  │ • Risk mitigation │
│ • Synthesis  │  │                   │
└──────────────┘  └──────────────────┘
```

**Ask Claude to handle**: Routine, data-driven, low-risk tasks.
**Make yourself**: Strategic, judgment-call, high-impact decisions.

### 7.2 Collaboration Patterns

**Pattern 1: Claude Suggests, You Decide**
```
You: "Should we increase the Jones event budget?"
Claude:
  Events from similar clients average $9,500.
  Upgrade costs: $2,100.
  Revenue impact: +23%.
  Risk: Budget overrun if vendor costs spike.
Recommendation: If client requests upgrade, approve up to $10,500 total.
You: "Approved. Increase to $10,500 and notify the client."
Claude: Creates task, logs decision, drafts client email.
```

**Pattern 2: Claude Prepares, You Execute**
```
You: "Draft a vendor contract response for the florist."
Claude:
  [Generates contract highlighting terms, risks, advantages]
  The key question: "Do you want to lock in pricing with a 60-day buffer?"
You: Review, edit, approve, send.
```

**Pattern 3: Claude Monitors, You Alert**
```
Daily, Claude reports: "3 tasks overdue, 1 vendor unconfirmed, 1 budget discrepancy."
You: Review alerts, take action on any that matter.
```

### 7.3 Avoiding "Autopilot"

Automation can create overconfidence. Without intentional effort, you might miss when Claude makes a mistake.

**Best practices**:

1. **Spot-check regularly**: Once a week, manually verify a few Claude-updated records
2. **Set thresholds for human review**: Large budget changes (>$5k), contract approvals, etc. should need approval
3. **Keep audit trails**: Every Claude action is logged with timestamp and reasoning
4. **Don't delegate decisions**: Claude can gather data, not decide strategy
5. **Test automation in small batches first**: Don't auto-update 100 events on day one

---

## Part 8: Security and Access Considerations

### 8.1 What Data Can Claude See?

When you enable Claude's MCP access to Notion, you're granting access to:
- All pages and databases in the workspace
- All properties and relations
- All user comments and activity
- File names and metadata (but not file contents unless Claude queries them)

Claude does NOT see:
- Notion API tokens (the MCP server uses them securely)
- Other team members' Notion passwords
- Raw Notion server logs
- Workspace settings or billing info

### 8.2 Workspace Permissions and Claude

Claude respects Notion's permission model:
- If a user can't see a page, Claude running prompts from that user also can't see it
- If a user has edit access to a database, Claude can create/update records on their behalf
- A guest who can only view an event can't ask Claude to edit it

**Important**: This means:
- Don't grant Claude workspace-wide edit access unless necessary
- Create a dedicated Claude service account if doing bulk automation
- Audit Claude's access periodically

### 8.3 Sensitive Data

Be careful with:
- Client personal information (phone, address, SSN if collected)
- Payment details (credit card numbers should NEVER be in Notion)
- Vendor negotiation notes (if confidential)

**Best practice**: Store sensitive data outside Notion, reference it with identifiers only. For example:
- Instead of: "Client phone: 555-1234"
- Use: "Client phone: [Stored in secure vault]" or link to a secure external system

Claude will see and may repeat sensitive data, so be intentional about what you store in Notion.

### 8.4 Audit and Compliance

Since Claude is making changes to your workspace:
- All changes appear in Notion's activity log with "Claude" as the "actor"
- You can review what Claude changed and revert if needed
- For compliance (e.g., wedding contracts), keep a copy of the original if Claude-modified

---

## Part 9: Comparison With Other AI-PM Integrations

### 9.1 The Competitive Landscape

| Platform | AI Integration | API Access | Use Case |
|----------|---|---|---|
| **Notion + Claude (MCP)** | Powerful, flexible | Full (read/write) | Flexible, custom workflows |
| **Notion Native AI** | Limited, built-in | N/A | Quick summaries, writing assist |
| **Asana + Asana AI** | Decent | Partial | Task summaries, due date suggestions |
| **Linear + Linear AI** | Good | Partial | Issue descriptions, PR summaries |
| **Jira + Jira AI** | Good | Partial | Sprint planning, release notes |
| **Monday + Monday AI** | Decent | Partial | Status updates, automations |

### 9.2 How Notion + Claude Compares

**Advantages vs. Notion Native AI**:
- Notion's native AI is limited to summaries and writing
- Claude via MCP can query, update, create, and integrate across multiple databases
- Claude is more flexible and can handle custom business logic

**Advantages vs. Asana/Linear/Jira AI**:
- Those tools are optimized for software dev (sprints, issues)
- Notion + Claude is flexible for any workflow (wedding venue, consulting, nonprofits)
- Claude can work across multiple tools (not just one platform)
- Cost: Notion has one flat fee; Asana/Linear add AI on top

**Trade-offs**:
- Asana/Linear AI is more specialized for software workflows
- Notion + Claude requires more setup (you design the workflow)
- Notion might be slower for enterprise-scale (100+ people)
- Asana/Linear have better native reporting

**Bottom line for The Wool and Willow**: Notion + Claude is the best choice because:
1. You need cross-domain flexibility (events, vendors, clients, communications)
2. You're not doing software development (so Jira/Linear aren't needed)
3. You want cost efficiency (Notion's flat fee)
4. You want customizable automation (Claude's flexibility)

---

## Part 10: The Future Trajectory

### 10.1 Where This Is Heading

**Now** (2026):
- Claude has read/write access to Notion via MCP
- You ask Claude questions, Claude executes actions
- Automation is on-demand or scheduled

**Next** (2026-2027):
- Real-time webhooks: Notion → Claude → Notion (no delay)
- Agents: Claude can make multi-step decisions without asking for confirmation
- Multi-tool orchestration: Claude coordinates across Notion, Slack, Google Drive, email simultaneously
- Fine-tuned models: Your own Claude model trained on your Notion workspace for hyper-specific prompts

**Future** (2027+):
- Autonomous PM assistants: Claude not only updates data but actively manages projects (assigns tasks, escalates issues, suggests optimizations)
- Natural language database design: "Build me a vendor management system" → Claude designs the database structure
- Predictive analytics: Claude learns patterns and warns you of risks before they happen
- Collaborative agents: Multiple Claude agents working together on complex projects

### 10.2 Preparing for the Future

To be ready when these advances arrive:
1. **Use MCP + Claude now**: Get comfortable with the workflow
2. **Design clean databases**: Well-structured Notion workspaces are easier for AI to work with
3. **Document your workflows**: Write down how decisions are made; Claude can learn from this
4. **Audit what Claude does**: As AI becomes more autonomous, manual oversight is critical
5. **Invest in data quality**: Better data in, better AI results out

---

## Part 11: Troubleshooting Common Issues

### Issue 1: "Claude returned incorrect data"

**Symptom**: Claude said there were 5 tasks, but there are 7.

**Root Cause**: Claude's query might have had a filter, or a task was just added.

**Solution**:
1. Ask Claude to re-query without filters: "Show me ALL tasks for the Smith event"
2. Ask Claude to show the query it ran: "What filter did you use?"
3. Check Notion directly: Is the task actually in the database?
4. If Claude has a logic error, clarify: "Count only tasks where Status = 'Open', not all tasks"

### Issue 2: "Claude updated the wrong record"

**Symptom**: Claude updated "Smith Wedding" instead of "Smith Reception".

**Root Cause**: Ambiguous record names, or Claude didn't ask for confirmation.

**Solution**:
1. Always ask Claude to confirm before bulk updates: "Show me which record you found, then ask me to confirm"
2. Use unique identifiers: Include dates or client IDs: "Smith Wedding (June 15, 2024)" not just "Smith Wedding"
3. Check Notion's activity log: See what Claude changed and revert if needed
4. Be more specific in prompts: "The Smith event that's scheduled for June 15, not May 15"

### Issue 3: "Claude won't create the related record I need"

**Symptom**: "Create a new Task for the Smith event" but the task isn't linked properly.

**Root Cause**: Database template or relation configuration issue.

**Solution**:
1. Check the Task database schema: Does it have an "Event" relation property?
2. Ask Claude to check: "Verify the Task database has an Event relation, then create the task with Event linked to Smith"
3. Use Claude to query and debug: "Show me all Task properties and which ones are required"
4. Consider using a database template: Pre-configure the boilerplate for tasks, then Claude can just populate values

### Issue 4: "Claude is hitting API rate limits"

**Symptom**: "Error: Rate limit exceeded" when trying to update many records.

**Root Cause**: Too many API calls in rapid succession.

**Solution**:
1. Reduce batch size: Instead of updating 100 records, do 20 at a time
2. Add delays: "Update 10 records, wait 30 seconds, update next 10"
3. Archive old data: Smaller databases = faster queries
4. Use filters: Instead of querying entire database, filter to relevant subset first

### Issue 5: "Claude sees old data"

**Symptom**: Claude says a task is "Open" but you just closed it in Notion.

**Root Cause**: Caching or stale data (Claude queried before the update propagated).

**Solution**:
1. Wait a moment and re-query (Notion propagates changes quickly, usually <1 sec)
2. Ask Claude to refresh: "Re-query the Smith event tasks"
3. Check if you're looking at different views: "Show me the task in the table view, not the card view"
4. Verify the update actually saved: Refresh Notion in your browser

### Issue 6: "I don't know what Claude is doing"

**Symptom**: Claude made changes, but you don't understand how or why.

**Root Cause**: Lack of transparency in Claude's reasoning.

**Solution**:
1. Ask Claude to explain: "Walk me through step-by-step what you did"
2. Request a summary: "Show me exactly which records you changed and what properties were updated"
3. Check the audit log: Open Notion, see activity log for Claude's changes
4. Ask for confirmation: Before making changes, ask Claude to show you the plan first
5. Simplify prompts: Smaller, clearer prompts are easier to verify

---

## Summary: Why AI-Assisted PM Matters

The core insight: **Work and documentation should be one thing, not two separate things.**

Claude + Notion collapses the feedback loop. Team members tell Claude what happened. Claude updates Notion. Reality and documentation stay in sync. Decisions are made on current data. The team scales without proportional admin overhead.

This isn't about replacing project managers. It's about:
- Freeing managers from routine admin
- Making information flow faster
- Keeping the workspace current without manual effort
- Creating capacity for strategic work

For The Wool and Willow, this means:
- Operations manager spends less time on note-taking, more on vendor relationships
- Director has real-time status instead of asking for updates
- Team doesn't waste time on "what did we decide?" because decisions are logged
- Scaling from 5 to 15 people doesn't require doubling the admin overhead

That's the promise of AI-assisted project management.

---

## Appendix: Quick Reference

### Prompt Templates

**Status check**: "List all [entity] where [condition]. For each, show [properties] and any overdue items."

**Cross-database query**: "For [entity 1], query all [entity 2]. Calculate [metric]. Rank by [sort]."

**Log action**: "In [entity], update [property] to [value]. Log a comment: [comment]. Then show me the updated record."

**Generate report**: "Compile a [report type] covering [date range]. Include [metrics]. Format as [format]."

**Suggest next steps**: "Look at [entity] where [condition]. For each, suggest [action] and estimate effort."

---

**Document Last Updated**: March 2026
**Document Owner**: The Wool and Willow Operations Team
