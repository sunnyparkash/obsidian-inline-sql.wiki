# Use Cases: Mixing Notes and SQL in a Single Obsidian File

These scenarios show how a Markdown note can keep narrative context beside SQL queries that provide evidence. The examples are illustrative: replace connection names, database names, tables, fields, and sample findings with values from your environment. Configure each connection in plugin settings before running a block.

SQL blocks run only when you click **Run query**. Results are displayed below the block; the plugin does not automatically execute queries or write results into the note source. See [[SQL Support]] for supported syntax and limitations.

## 1. Debugging a production issue

**Why mix them?** An incident note can hold the timeline, findings, and the exact bounded queries used during investigation. A teammate can understand what was checked and rerun the same checks during handoff.

Example note: `INC-2026-12-12 - Orders Stuck in Pending.md`

````markdown
# INC-2026-12-12: Orders stuck in Pending

## Summary
Customers report that orders have not moved to "Shipped" since 09:15 UTC.

## Timeline
- 10:02 - Alert fired: pending order count exceeded the incident threshold.
- 10:10 - Checked order status in SQL Server.
- 10:18 - Compared order and shipment records.

## Investigation queries

### How many orders are pending?
```sql connection=reporting db=Sales maxRows=10
SELECT TOP (1) Status, COUNT(*) AS PendingCount
FROM dbo.Orders
WHERE Status = 'Pending'
GROUP BY Status;
```

### Which pending orders are oldest?
```sql connection=reporting db=Sales maxRows=10
SELECT TOP (5) OrderId, Status, CreatedAt
FROM dbo.Orders
WHERE Status = 'Pending'
ORDER BY CreatedAt ASC;
```

### Which matching orders have a pending shipment? (MongoDB)
```sql connection=mongo db=ops maxRows=20
SELECT o.orderId, s.shipmentStatus
FROM orders o
INNER JOIN shipments s ON o.orderId = s.orderId
WHERE s.shipmentStatus = 'Pending'
LIMIT 20;
```

## Finding
Example finding: 47 orders appear affected. Replace this with the count and evidence confirmed during the incident.

## Root cause and fix
Record the confirmed cause, mitigation, and owner here. Rerun the bounded queries above to verify recovery.
````

The MongoDB example uses a supported `INNER JOIN`. It cannot find orders with no matching shipment: `LEFT JOIN` and anti-joins are not supported. Compare bounded results from each collection or use a SQL Server reporting view for that check. The count query runs against SQL Server because MongoDB aggregate functions and `GROUP BY` are not implemented.

## 2. Shared knowledge base or runbook

**Why mix them?** A runbook is easier to maintain when its verification queries live beside the steps and known gotchas they support.

Example note: `Runbook - Customer Health Check.md`

````markdown
# Runbook: Customer Health Check

Run this before a quarterly business review or support escalation.

## Step 1 - Is the customer active?
```sql connection=reporting db=Sales maxRows=1
SELECT TOP (1) AccountName, LastLoginAt, PlanTier
FROM dbo.Accounts
WHERE AccountId = 'ACME-001';
```
If `LastLoginAt` is more than 30 days ago, flag the account for follow-up.

## Step 2 - Are there open support tickets?
```sql connection=reporting db=Support maxRows=5
SELECT TOP (5) TicketId, Subject, Priority
FROM dbo.Tickets
WHERE AccountId = 'ACME-001' AND Status = 'Open'
ORDER BY Priority DESC;
```

## Step 3 - Are there recent login events? (MongoDB)
```sql connection=mongo db=analytics maxRows=10
SELECT userId, eventType
FROM events
WHERE accountId = 'ACME-001' AND eventType LIKE '%login%'
LIMIT 10;
```

## Escalation matrix
| Severity | Who to contact | SLA |
| --- | --- | --- |
| P1 | On-call and customer success manager | 15 minutes |
| P2 | Customer success manager | 4 hours |

## Known gotchas
- This account uses SSO; login event names may start with `sso_`.
- The account was migrated in November 2026; older IDs may end in `-old`.
````

The escalation table and gotchas are narrative context; the SQL blocks provide repeatable checks. Update both when the process or schema changes.

## 3. Setting up a new customer

**Why mix them?** Keep the onboarding checklist and the queries used to verify each step in one handoff note.

Example note: `Onboarding - Initech (2026-12-12).md`

````markdown
# Onboarding: Initech

**Owner:** [Owner] | **Plan:** Enterprise | **Go-live:** 2026-12-19

## Checklist
- [x] Account created in CRM
- [x] SSO configured
- [ ] First data sync verified - blocked; see verification below
- [ ] Welcome email sent

## Verification

### Does the account exist?
```sql connection=reporting db=Sales maxRows=1
SELECT TOP (1) AccountId, AccountName, PlanTier, CreatedAt
FROM dbo.Accounts
WHERE AccountName = 'Initech';
```
Example finding: account `ACME-7734` exists with the Enterprise plan.

### Is SSO configured?
```sql connection=reporting db=Auth maxRows=1
SELECT TOP (1) Provider, EntityId, IsActive
FROM dbo.SSOConfigs
WHERE AccountId = 'ACME-7734';
```
Record the provider and whether the configuration is active.

### Have first-sync events arrived? (MongoDB)
```sql connection=mongo db=analytics maxRows=5
SELECT userId, eventType, receivedAt
FROM events
WHERE accountId = 'ACME-7734'
LIMIT 5;
```
If no rows are returned, note the escalation and keep the checklist item blocked.

## Customer-specific notes
- Timezone: `America/Chicago`.
- Weekly digest preference: Monday.
- Example billing contact: `billing@example.com`.
````

The checklist captures workflow state, while the queries provide evidence for completion. Replace the sample account and contact details before using this template.

## 4. Data-quality investigation

**Why mix them?** Record a hypothesis beside the queries and findings used to test it, then keep follow-up work linked to the investigation.

Example note: `DQ - Duplicate emails in Contacts.md`

````markdown
# Data Quality: Duplicate emails

**Hypothesis:** The import process created duplicate contacts when email casing differed.

## Test 1 - Find exact duplicates (SQL Server)
```sql connection=reporting db=CRM maxRows=10
SELECT TOP (10) Email, COUNT(*) AS ContactCount
FROM dbo.Contacts
GROUP BY Email
HAVING COUNT(*) > 1;
```
Example finding: no exact duplicates. Replace with the result from your database.

## Test 2 - Inspect matching addresses (MongoDB)
```sql connection=mongo db=crm maxRows=20
SELECT email
FROM contacts
WHERE email LIKE '%@acme.com'
LIMIT 20;
```
Review the returned sample for values such as `Bob@acme.com` and `bob@acme.com`.

## Finding and follow-up
- Record whether the import normalizes email casing.
- [ ] Open a tracking issue if a fix is needed.
- [ ] Plan a backfill and document its verification query.
````

Use SQL Server for the `COUNT`/`GROUP BY` query. The MongoDB subset supports bounded filtering and `LIKE`, but does not support aggregates, `GROUP BY`, or `LOWER(email)` expressions.

## 5. Meeting notes and data checks

**Why mix them?** Keep the question asked in a meeting beside the query used to answer it and the resulting action items.

Example note: `Meeting - Initech QBR prep.md`

````markdown
# QBR Prep: Initech (2026-12-12)

**Attendees:** [Customer contacts], [Account owner]

## What they asked
> How many of our users logged in last month?

## Query (SQL Server)
```sql connection=reporting db=Analytics maxRows=1
SELECT TOP (1) AccountId, ActiveUsers30d, SeatsPurchased
FROM dbo.AccountUsage
WHERE AccountId = 'ACME-7734';
```
Example finding: 42 active users out of 100 seats. Verify the values before presenting them.

## Talking points
- Compare adoption with the agreed benchmark.
- Include the date range and any data-coverage limitations.
- Record any proposed training or follow-up.

## Action items
- [ ] [Owner]: send the agreed materials by [date].
- [ ] [Account owner]: confirm the next meeting.
````

## The pattern

| Use case | Notes provide | SQL provides |
| --- | --- | --- |
| Incident investigation | Timeline, root cause, and mitigation | Bounded evidence and recovery checks |
| Runbook | Steps, gotchas, and escalation guidance | Repeatable verification |
| Onboarding | Checklist and customer-specific context | Evidence that setup steps worked |
| Data quality | Hypothesis and follow-up | Samples or supported database aggregates |
| Meeting preparation | Questions, decisions, and actions | The data used to answer a question |

The narrative explains why a query matters; the query helps keep the note grounded in data. Keep credentials out of notes and use read-only database accounts where possible. See [[Security]] and [[SQL Support]] for security guidance and database limitations.
