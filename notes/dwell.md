# Property management SaaS

**Technical architecture v1.0 · 15 December 2026**

## 01  Architecture decisions

This multi-tenant platform gives each landlord or agency a private workspace, its own team and a subscription. A resident sees only the leases, receipts and repairs shared with them.

### The launch design

| Decision | Recommended default | What this means |
| --- | --- | --- |
| Customers | Individual landlords and property companies | Create an organization for every customer, even a single owner. One person can join several. |
| Pricing model | Monthly or annual plans with building and unit limits | Count vacant units too. Keep prices configurable and versioned. The sample prices remain open for review. |
| Workspace | One subdomain per customer | Use sunrise.example.com first. Add verified customer domains when demand justifies the extra support. |
| Application | Laravel, React and TypeScript in one codebase | Deploy the web app and background workers independently. Keep one shared MySQL schema. |
| Money | Two independent sets of financial records | Bill organizations online for the software. In version 1, staff record rent after the landlord or agency receives it directly. |

> **First working milestone**  
> Create two organizations with different roles for the same person. Add one building to each. Prove that lists, direct links, exports, background jobs and file downloads stay within the correct workspace.

### How to use this blueprint

| Pages | Decision area | Who should review it |
| --- | --- | --- |
| 02-05 | System structure, access and database design | Product owner and engineering lead |
| 06-10 | Leases, subscriptions, rent and maintenance | Operations, finance and support |
| 11-15 | API, mobile access, hosting and recovery | Developers and infrastructure team |
| 16-17 | Acceptance tests and release order | Quality assurance and release owner |

This is a design specification. The reference schema illustrates the data model. The system still needs implementation, target-database testing and a pilot before launch.

## 02  One application, three work areas

Build a modular monolith. Each module owns its writes, while one Laravel application handles authentication, authorization and transactions. A shared React interface adapts to desktop and mobile.
<img width="556" height="704" alt="Untitled Diagram" src="https://github.com/user-attachments/assets/72044213-451d-49fa-b641-e480ec20501a" />


### Where each responsibility lives

| Component | Responsibility and boundary |
| --- | --- |
| React + TypeScript | Share a design system, form validation and generated API types. Load routes by role. The API makes every access decision. |
| Laravel 13 / PHP 8.4 | Use thin controllers, request validation, resource policies and application services. Group code by business module. Lock tested dependency versions. |
| MySQL 8.4 / InnoDB | Store durable business records, audit events, payment events and pending work. Use transactions for changes spanning several tables. |
| Redis and workers | Separate short-lived caches from queues. MySQL keeps the record of pending work. Workers send mail, process events, generate reports and scan uploads. |
| Private storage | Keep files in private object storage. Store ownership, access links and scan state in MySQL. Use adapters for email, payments and push delivery. |

Keep one repository. Group server code under app/Modules by business area, React features under resources/js, and the API contract under docs. Give each module its own policies, tests and migrations.

> **Example of a module boundary**  
> When an accountant records rent, the rent service commits the payment, its allocation, the audit event and a notification request in one transaction. A worker sends the receipt after commit. Subscription balances stay unchanged.

References · [Laravel releases](https://laravel.com/docs/13.x/releases) · [Laravel policies](https://laravel.com/docs/13.x/authorization) · [AWS outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

## 03  From registration to a private workspace

A user is a person who can sign in. An organization is the customer that pays for the software. A membership connects them and gives that person a role within that organization.

### Self-service registration

1. **Verify identity.** At example.com, collect the name, verified email and credentials. Collect a phone number only if the selected workflow needs it. An existing user signs in before creating another workspace.
2. **Reserve a workspace.** Validate the company name, business type, address, time zone and unique slug. Block reserved names such as platform, www and hooks. Require a unique normalized host in the domain registry.
3. **Provision atomically.** Create the organization, domain, owner membership, role and trial in one transaction. A retry for the same slug by its verified creator resumes setup. Start paid checkout only after commit.
4. **Open the customer host.** Redirect to the registered host and require sign-in there. Activate the workspace when the domain and initial access state are ready. Resume incomplete setup after a failed checkout.
5. **Add the portfolio.** Guide the owner through the first building, optional floors and units. Then offer team invitations. A completed step stays complete if the user refreshes or returns tomorrow.

### Session and domain rules

Serve the UI and API on the same host. Use separate platform and workspace session stores or namespaces. Issue Secure, HttpOnly, host-only cookies with the `__Host-` prefix, Path=/ and SameSite=Lax. Require CSRF protection and check the expected origin on browser writes.

Rotate sessions at sign-in and privilege changes. Require multi-factor authentication for platform operators and owners. Require fresh verification for exports, owner transfers and changes to billing details. Rate-limit sign-in, password reset and invitations.

> **Invitations and account switching**  
> Store a hash of each short-lived, single-use invite. Bind it to the email, organization and role. Give new managers no building access until assigned. Recheck the inviter’s authority on acceptance. Switching workspaces opens the selected host and rechecks membership. Never reuse a session cookie across subdomains.

Later, accept a customer-owned domain only after proof of ownership and certificate issuance. Monitor renewals. Remove its routing and block stale mappings when the customer leaves.

References · [Session security](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [Laravel authentication](https://laravel.com/docs/13.x/authentication) · [CSRF protection](https://laravel.com/docs/13.x/csrf) · [AWS certificates](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate-characteristics.html)

## 04  Who can see and change each record

Resolve the host, authenticate the person, load the active membership, then check the action and the record. A valid subscription alone grants no permission to a user.

| Role | Allowed by default | Boundary |
| --- | --- | --- |
| Platform operator | Manage customer status, plans, support tickets, SaaS charges and platform analytics. | Separate identity and session. No routine access to leases, resident files or rent. |
| Owner | Manage the organization, all buildings, team, subscription and exports. | Transfer ownership with fresh verification. Never remove the last active owner. |
| Manager | Manage assigned properties, occupants, leases and maintenance. View rent status. | No plan changes, role grants, payment reversals or access to other buildings. |
| Accountant | Issue invoices, record receipts, reconcile and report on assigned buildings. | No team administration. An owner must approve reversals and exceptional refunds. |
| Staff | View assigned jobs, update work status and record personal attendance. | Limit details to each assignment. No access to rent reports or identity documents. |
| Resident | View their linked lease, permitted invoices, receipts and repair requests. | A verified membership must link to the resident and the relevant lease. No resident directory. |

### Checks on every request

Treat the host as a lookup hint. Reject unknown or inactive hosts. Resolve an immutable organization context before loading any business object. Ignore or reject a client-supplied organization ID. Enforce the policy again for lists, counts, search, files and exports.

Scope every query by organization and any required building or participant link. A manager with no assigned buildings sees none. Keep portal actions separate from staff actions for people with multiple roles. Deny unrecognized actions by default.

> **A concrete isolation test**  
> Asha owns Sunrise and is an accountant at Royal. Her two tabs have separate sessions. She may invite a manager at Sunrise. The same request at Royal must fail. A direct link to a Sunrise lease through Royal returns 404 without confirming that the lease exists.

For support, show only ticket content and platform metadata by default. Any future access to property data needs a time-limited, customer-approved grant, a reason and a separate audit trail.

References · [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html) · [Laravel policies](https://laravel.com/docs/13.x/authorization) · [MySQL foreign keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

## 05  How the records fit together

The 40-table schema calls the SaaS customer an organization and the renter a resident. Arrows point from parent to dependent records.

```mermaid
erDiagram
 USERS ||--o{ MEMBERSHIPS : joins
 ORGANIZATIONS ||--o{ MEMBERSHIPS : authorizes
 ORGANIZATIONS ||--o{ BUILDINGS : owns
 BUILDINGS ||--o{ UNITS : contains
 UNITS ||--o{ LEASES : has
 LEASES ||--o{ LEASE_RESIDENTS : names
 RESIDENTS ||--o{ LEASE_RESIDENTS : signs
 LEASES ||--o{ RENT_INVOICES : bills
 LEASES ||--o{ RENT_PAYMENTS : receives
 RENT_PAYMENTS ||--o{ RENT_ALLOCATIONS : allocates
 RENT_INVOICES ||--o{ RENT_ALLOCATIONS : settles
```

### Two layers of protection

Scope reads by organization and permission. Use `organization_id` for the brief’s `tenant_id`. Reference the parent’s organization and ID together.

```sql
-- Parent key on buildings
UNIQUE (organization_id, id)
-- Child key on units
FOREIGN KEY (organization_id, building_id)
    REFERENCES buildings (organization_id, id)
```

Include the building ID in floor references. For rent allocations, require both parent records to share the same lease and organization.

### Other ownership paths

Subscriptions belong to organizations and reference a plan version. Keep operator access to plans and payment events separate from customer records.

> **Database conventions**  
> Use UTC for timestamps, local dates for lease periods and integer minor units for money. Index common queries by organization first, then status, date or parent ID. Keep indexed global lookups for hosts, sign-in and scheduled work.

References · [MySQL foreign keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html) · [MySQL locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

## 06  Buildings, residents and leases

A building can contain numbered units directly or group them into floors. A resident may sign a lease before creating a login. Multiple residents can share one lease.

| Record | Workflow | Rule to enforce |
| --- | --- | --- |
| Building | Create, edit, archive or restore. | Check the plan on creation and restoration. Archive only after dependent units are archived. |
| Unit | Record a unique unit number within its building. | Track inventory as available, out of service or archived. Derive occupancy from the lease on the selected day. |
| Resident | Create a profile, then optionally invite the person to the portal. | Verify identity before linking the membership. A matching email alone cannot grant access. |
| Lease | Draft, sign, end or cancel before commencement. Renew through a new term. | Require a unit, at least one resident, agreed rent, currency, due day, payee and valid dates. Preserve signed history. |

### Prevent two contracts from reserving the same unit

1. **Lock the unit.** In one transaction, load the organization-scoped unit with FOR UPDATE. Every signer, renewal, move, archive and date correction must use this lock. Lock multiple units in ID order.
2. **Check the interval.** The start date counts. The end date is the first free day. Treat a missing end date as open-ended. Check signed and historical terms, excluding only the record being edited.
3. **Commit once.** Reject conflicts with HTTP 409. Otherwise sign, persist resident links and record the audit event and billing request. Roll back every change if any check fails.

```
overlap = (new_end is null OR old_start < new_end)
      AND (old_end is null OR new_start < old_end)
```

> **Move-out example**  
> If the old lease ends on 1 July, 30 June is its last occupied day. A second lease may begin on 1 July. A start date of 30 June overlaps and must fail.

At move-out, close the term, review the final bill and deposit, and remove continuing access to the unit. Keep explicitly permitted historical receipts separate from the next resident’s records.

References · [MySQL locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) · [MySQL foreign keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

## 07  Plans, limits and failed renewals

An organization buys access to the software. Version each plan by billing interval, currency, price and features. Keep an issued invoice tied to the terms the customer actually accepted.

| Example tier | Buildings | Units | How to use these limits |
| --- | --- | --- | --- |
| Starter | 1 | 25 | For the initial trial and small portfolios. |
| Professional | 5 | 200 | For a growing landlord or small agency. |
| Business | 20 | 1,000 | For a larger management company. |
| Enterprise | Agreed | Agreed | Publish a version with negotiated limits. |

These caps are examples. Confirm prices, annual discounts, taxes and renewal terms before launch. Features default to off until enabled.

### Proposed access policy

| State | What the customer can do |
| --- | --- |
| Trialing or active | Use the selected features until the trial or paid period ends. Start with a configurable 14-day trial. Require explicit checkout for paid service. |
| Past due | After a failed paid renewal, notify the owner and allow a proposed seven-day grace period. Keep the original deadline through retries. |
| Restricted or expired | Allow authorized reading, owner export, support and payment recovery. Pause new business writes and bill generation. Reconcile money already in flight. |
| Canceled | Honor paid time through the period end. Then apply the export and retention policy. Security suspension overrides normal access immediately. |

### What happens at the limit

Lock the organization row, read the current plan and count all non-archived buildings and units, including vacant and out-of-service units. Recheck inside the write transaction for imports and restores too. A 25-unit plan must reject the 26th unit even under concurrent requests.

Enable an upgrade after the customer pays for the agreed change. Schedule downgrades at renewal only if usage fits. Recheck before the change. If usage has grown, hold the change and notify the owner. Preserve every record and avoid an unapproved higher charge.

> **Payment method matters**  
> Razorpay is a candidate for subscriptions in India. Its documentation limits in-place changes to eligible card subscriptions. For UPI or eMandate, arrange fresh authorization and coordinate the cutover so both plans cannot collect for the same period.

References · [Razorpay plan changes](https://razorpay.com/docs/payments/subscriptions/faqs/) · [Subscription states](https://razorpay.com/docs/payments/subscriptions/states/) · [Locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

## 08  From checkout to confirmed payment

Use a hosted checkout for the software subscription. A return to the dashboard may show a pending payment. Only a verified server-side result can mark an invoice paid or extend access.

### The payment sequence

1. **Create the billing record.** Price the selected plan on the server. Save the billing key, seller, buyer, tax and line items. Map the external subscription before posting funds.
2. **Collect through the provider.** Send the customer to hosted checkout. Keep card details and mandates with the provider. Separate test and live merchant identifiers, keys and webhook secrets.
3. **Verify the callback.** At hooks.example.com, verify the raw request bytes against the expected signature. With Razorpay, use HMAC-SHA256 and the webhook secret. Reject invalid signatures without modifying business records.
4. **Save before acknowledging.** Insert a durable provider event keyed by provider, environment-qualified account and event ID. Return success only after the insert commits or a matching duplicate is confirmed. Quarantine conflicting payloads.
5. **Post the payment.** Resolve the merchant, subscription and invoice using trusted mappings. Verify amount, currency and final collection status. Lock the invoice. Write one capture per provider transaction plus its audit and outbox entries in a transaction.
6. **Reconcile independently.** Check open invoices, missing events, refunds and settlement differences against the provider daily. Fetch authoritative payment state when events arrive out of order. Alert a billing operator when a mismatch persists.

### Failure cases that change the design

| What happened | Required outcome |
| --- | --- |
| Two events describe one charge | Keep both events for investigation. Post one payment and send one receipt. Event IDs and financial transaction IDs serve different purposes. |
| Two actual charges arrived | Keep both financial entries. Flag overpayment for review and refund the excess through the original provider after approval. |
| Refund or chargeback | Link a new movement to its original capture, validate the amount under lock and recalculate access. Keep earlier invoices and receipts intact. |
| Provider status changed | Recalculate paid coverage from the local invoice history. Reactivation can leave earlier invoices unpaid. Never extend access twice for one period. |

References · [Razorpay webhook validation](https://razorpay.com/docs/webhooks/validate-test/) · [Delivery and retries](https://razorpay.com/docs/webhooks/best-practices/) · [Subscription states](https://razorpay.com/docs/payments/subscriptions/states/)

## 09  Rent, deposits and expenses

A resident pays the landlord or managing agency directly. The accountant records a confirmed receipt and assigns it to rent invoices. Software fees stay in the platform’s separate billing records.

| Example for unit A-204 | Amount | Treatment |
| --- | --- | --- |
| January rent invoice | ₹20,000 | Amount due from the resident. |
| Confirmed bank transfer | ₹12,000 | Issue a receipt and allocate it to January rent. |
| Remaining rent | ₹8,000 | Show as outstanding until a second payment clears. |
| Security deposit received | ₹30,000 | Track separately as a refundable balance. |
| Plumbing expense | ₹1,500 | Record against the building and unit. Rent due stays ₹8,000. |

### Rent generation and collection

Generate monthly invoices using the organization’s local calendar. Intersect the calendar month with the lease dates, clamp the due day to month end and never bill a day outside the term. For a partial month, multiply rent by days under lease, divide by calendar days in the month and round once to the nearest paisa. Require owner approval of this rule before automatic billing.

Lock the lease, reject overlapping periods and enforce one live invoice per lease and period start. Snapshot the agreed payee and amount. Re-running a failed job must return the same invoice. Skip zero amounts. Flag incomplete or inconsistent terms for review.

To post a receipt, lock the lease and invoices in ID order. Require one currency and one lease. The allocations must total the receipt and cannot exceed any balance. Route an unexplained excess to manual review. Check duplicate bank references before recording a transfer.

### Corrections and reports

For a posting mistake, an owner reverses the entire receipt once with a reason. Preserve the original rows and issue a corrected receipt. Void and reissue an invoice only after reversing active allocations. Prevent a deposit balance from going below zero.

> **Keep the reports separate**  
> Show billed rent, confirmed collections, overdue amounts, deposit balances and expenses by property and period. Show subscription collections and refunds in the platform dashboard. For online rent later, verify the intended payee and provider approval before enabling payments.

## 10  Repairs, staff and private documents

A resident reports a leaking tap in A-204. The manager assigns a technician. The resident can follow the repair without seeing staff records.

### Repair workflow

| Step | Actor | What the system checks and records |
| --- | --- | --- |
| Open | Resident or manager | Check the unit and current lease or management scope. Save a priority, description and optional photographs. |
| Assign | Manager | Verify the staff profile and building assignment. Add one or more tasks with due dates. Notify only the selected staff. |
| Work | Assigned staff | Recheck assignment for each update. Record work in progress and completion. Do not include rent, other residents or unrelated files. |
| Resolve | Manager | Require all tasks to be completed or canceled. Review work evidence and enter any expense through the finance workflow. |
| Close or reopen | Manager | Confirm resolution with the resident. Record a reason for reopening and notify the original requester. Keep the activity history. |

### Attendance and user removal

Permit a staff member to clock in only at an assigned property. Allow a single open shift. Lock the staff row when correcting historical shifts and reject overlaps. Require a manager’s reason for a correction. On departure, revoke sessions and push access, then reassign unfinished tasks.

### Private file handling

Authorize the parent resource before upload. Limit file types and sizes, validate content and assign a random object key under the organization. A document belongs to one building, lease, resident, expense or repair request. Keep new objects in quarantine until scanning succeeds.

Before every download, recheck the account, parent permissions, deletion state and scan result. For residents, require explicit portal visibility too. Stream sensitive files through the authorized API. Log access and never expose public bucket paths.

> **Platform support**  
> Give support agents access to the ticket and the minimum account metadata required. Billing staff handle invoices. Auditors read redacted logs. Record administrative changes, their reasons and the operator identity in the platform audit history.

References · [OWASP upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) · [OWASP access boundaries](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## 11  Requests, responses and retries

Publish JSON endpoints under /api/v1. Generate TypeScript types from the OpenAPI contract. Check compatibility in continuous integration.

| Example endpoint after /api/v1 | Contract |
| --- | --- |
| POST /organizations | A verified user provisions a workspace at the registration host. Return the trusted destination host and setup state. |
| GET /me | Return membership, permissions, assignments, effective features and remaining limits for the current workspace. |
| POST /buildings/{id}/units | Owner or assigned manager. Validate floor, unique unit number and quota under lock. Return the new unit. |
| POST /leases/{id}/sign | Recheck the unit, dates, participants and manager scope. Return a conflict for overlapping terms. |
| POST /billing/checkout | Owner only. Accept a published plan version. Return a hosted checkout destination after pricing on the server. |
| POST /rent-payments | Owner or assigned accountant. Atomically post the receipt and allocations. Return receipt number and new balances. |
| POST /maintenance-requests | Validate the resident link or management scope. Return a request ID. Use separate task endpoints for staff. |
| POST /exports | Require report permission. Return 202 and a job ID. Check access at creation, generation and download. |
| POST /platform/organizations/{id}/suspend | Platform host only. Require a privileged role and reason. Invalidate sessions, pause operations and record the audit. |

### Example receipt for INR 12,000

```http
POST /api/v1/rent-payments
Idempotency-Key: rcpt-a204-2027-01-11-01

{"lease_id":"74","method":"bank_transfer","reference_no":"BANK-093",
 "amount_minor":1200000,"currency":"INR","received_at":"2027-01-11T09:20:00Z",
 "allocations":[{"rent_invoice_id":"981","amount_minor":1200000}]}
```

Return 201 with the receipt ID. Store a request hash and result reference by organization, membership, operation and retry key. Reauthorize identical retries and return the original result. Reject changed input with 409. Protect posted money with permanent unique references.

Use 401 for sign-in, 403 for forbidden actions, 404 for foreign records, 409 for state conflicts, 422 for invalid fields and 429 for rate limits. Return a stable error code and request ID. Send large IDs as strings. Use cursor pagination with bounded page sizes.

## 12  Reliable jobs and private mobile access

Use one responsive web application that can be installed on a phone. The server owns the current data. Background workers handle work that can finish after the original request.

### Keep the business change and its notification together

1. **Write once.** Save the business record and an outbox row with a stable event key in one MySQL transaction. A rollback leaves neither. Include only the IDs and minimal context needed for delivery.
2. **Dispatch with recovery.** A dispatcher claims pending rows for a limited time and publishes to Redis. Mark them published only after queue acknowledgement. Reclaim expired work. Reconcile published events against expected results after a queue failure.
3. **Run in a clean context.** Reload the organization and target, verify the event source and check the actor’s current access for delegated work. Give scheduled jobs narrowly defined system privileges. Clear context even on failure.
4. **Handle repeats.** Deduplicate by event and recipient. Back off on transient failures, cap retries and alert on failed jobs. Pass a provider idempotency key where available. Reconcile uncertain email delivery before replaying.

### What a phone may store

| Information | Policy |
| --- | --- |
| Public assets | Allowlist versioned scripts, fonts, icons and a generic offline page. Check for a compatible update after reconnecting. |
| Private workspace | Keep personal pages, API results, leases, reports and files network-only. Send private, no-store headers and exclude them from the service worker cache. |
| Offline actions | Show “Reconnect to continue.” Disable billing, lease signing, attendance and payment writes. Refresh permissions and balances before enabling actions again. |
| Push alerts | Ask after a user action. On iOS, guide users through Home Screen installation. Use a generic alert and reauthorize on open. Offer in-app and email alternatives. |

> **Shared-device test**  
> Sign out, disconnect the network and press Back. The previous user’s name, invoices and files must stay hidden. Clear local state and disable the device’s prior notification binding on logout, revocation or an account change.

References · [Laravel queues](https://laravel.com/docs/13.x/queues) · [Scheduling](https://laravel.com/docs/13.x/scheduling) · [Outbox design](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) · [MDN Cache API](https://developer.mozilla.org/en-US/docs/Web/API/Cache) · [WebKit push](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)

## 13  Production layout on AWS

For an India-first launch, use the Mumbai region as a planning default. Provision staging and production separately. Verify service availability, cost and data-location requirements before selecting the production region.

```mermaid
flowchart TD
 A["DNS and TLS load balancer"] --> B["Web tasks in two zones"]
 B --> C["MySQL Multi-AZ"]
 B --> D["Managed Redis"]
 B --> E["Private S3"]
 F["Scheduler and workers"] --> C
 F --> D
 F --> E
 F --> G["Payment, email and push providers"]
```

### Network and service boundaries

Use a wildcard DNS record for customer subdomains. Cover the apex name separately in the certificate. Allow only the load balancer to reach web tasks. Trust forwarding headers only from that proxy. Validate the host against the registry before building a redirect or invitation link.

Place web tasks, workers, Redis and MySQL in private subnets. Use separate service roles for web, workers, backups and migrations. Encrypt traffic and storage. Keep credentials in a managed secret store. Restrict external traffic to approved integrations.

Start with two web tasks in different availability zones, independent workers and a scheduler with a shared leader lock. Use separate queues for payment events, notifications and heavy reports. Keep evictable cache keys apart from non-evicting queues and locks.

Provision each environment from version-controlled infrastructure templates. Use separate AWS accounts, keys and payment endpoints. Collect logs and alerts in CloudWatch. Set cost alerts for compute, database capacity, storage and outbound traffic.

### Release without breaking in-flight work

Build an immutable image after lint, type, policy, dependency and MySQL checks. Deploy it to staging with fake data and test keys. Add backward-compatible schema changes first. Roll out web tasks, restart workers and run a two-organization smoke test.

> **Rollback rule**  
> If error rates rise, roll back the application image and pause the affected jobs. Keep new columns until older workers and releases no longer need them. Repair committed financial entries through explicit corrections.

References · [RDS MySQL versions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html) · [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [AWS certificates](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate-characteristics.html) · [Laravel queues](https://laravel.com/docs/13.x/queues)

## 14  Capacity planning and monitoring

These are planning targets for a pilot. Measure them against the expected customer mix and adjust infrastructure from the results. No production capacity has been measured.

### A workload the team can reproduce

Model 1,000 organizations with an average of 100 units and 90% occupancy. With one monthly rent invoice per occupied unit, that is about 90,000 invoices per month. If all are due in one hour, workers must finish 25 per second on average. Test at 50 per second for headroom.

| Pilot measure | Proposed target | What to do when it slips |
| --- | --- | --- |
| Interactive API | 95% of common reads under 400 ms and writes under 800 ms, excluding external checkout. | Trace slow requests. Inspect database plans and repeated queries before adding more web tasks. |
| Month-end bills | Finish the 90,000-invoice run within one hour. No duplicate bills. | Stagger jobs in local time. Split by organization and lease range. Cap concurrent work per customer. |
| Payment processing | Alert if the oldest verified event waits over two minutes or a mismatch survives reconciliation. | Scale payment workers separately. Keep exports from consuming payment capacity. Investigate provider outages. |
| Availability | Aim for 99.9% successful eligible requests over 30 days. Monitor errors and latency by route. | Check the web tier, queue lag, lock waits and database connections. Assign an incident owner. |

### Scale in this order

First, index the scoped list and due-date queries, batch related reads and paginate. Cache only derived values. Include organization, access version, viewer scope and query filters in each private cache key. Never use a cached balance to authorize a charge.

Next, add web tasks and workers based on observed demand. Send stale-tolerant reports to a read replica if needed. Keep payments, authorizations and current balances on the primary. A single Multi-AZ standby provides failover and cannot serve report queries.

> **When to split a customer onto a separate database**  
> Consider it after measurable contention or a contractual isolation requirement. Route the organization through a placement registry. Copy, reconcile and test its rows and files before changing routing. Keep the old location read-only until rollback is safe.

References · [RDS availability and replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [Laravel scheduler](https://laravel.com/docs/13.x/scheduling)

## 15  Recover one customer safely

An accidental deletion at Sunrise must leave Royal’s current records untouched. Keep encrypted backups independent of the running application and rehearse a selective restore before launch.

### Proposed recovery objectives

| Area | Operating policy |
| --- | --- |
| Database | Keep 30 days of point-in-time recovery. Aim for at most 15 minutes of lost database writes and a four-hour in-region recovery. Measure both in rehearsals. |
| Documents | Enable S3 versioning and retain independent encrypted copies. Match restored versions to the stored content hash. Track file recovery separately from database recovery. |
| Independent copies | Take daily snapshots in a restricted backup account. Test key and role access. Set a distinct regional recovery target before promising a geographic failover service. |

### Selective restore procedure

1. **Contain the issue.** Identify the organization, incident time and affected data. Pause its writes, scheduled work and outbound messages. Preserve a fresh snapshot and audit evidence.
2. **Restore in isolation.** Recover MySQL to a new isolated instance at the chosen time. Block outgoing email, payment calls and push notifications. Never route production traffic to this copy.
3. **Reconcile the difference.** Extract only that organization’s related rows and object versions. Compare current memberships, shared user identities, newer transactions, reversals and provider references. Keep valid later changes.
4. **Apply and verify.** Have a second operator review the scoped repair. Test it on a clone. Import only approved changes, recheck totals and links, invalidate caches and verify another organization is unchanged. Record the result and resume service.

### Retention, privacy and closure

Log actor, organization, action, target, time, request ID and reason. Redact personal data and credentials. Restrict audit writes to append operations. Alert on role changes, exports and unusual access denials. Rehearse recovery monthly and after material schema changes.

Before launch, approve retention by record type, export windows, legal holds and deletion rules. At closure, revoke access, disable domains and push, then delete eligible data and expire backup copies on schedule. Preserve shared identities still used by other customers.

References · [RDS backup and restore](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html) · [S3 versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [OWASP isolation](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## 16  What must pass before launch

Run the following scenarios against the real application in staging with MySQL 8.4, Redis and separate test payment credentials. Use two fictional companies and at least one user who belongs to both.

| Test owner | Scenario | Pass condition |
| --- | --- | --- |
| Backend | Request another company’s unit, list, count, repair, document or report. Supply a different organization ID. | No unauthorized data or side effects. Invalid parent links also fail at the database level. |
| Identity | Use one login in two workspaces. Remove a role while an export waits. Attempt a platform action. | Permissions differ per workspace. The queued export and subsequent download fail after revocation. |
| Database | Submit two simultaneous final-unit requests, sign two overlapping leases and run the same bill job twice. | Only one final unit, signed term and live invoice survive. Verify deadlock handling and adjacent date boundaries. |
| Billing | Replay a payment event. Send a late failure, a different event for the same capture and a refund. | One capture, one linked refund and correct access dates. No double extension or subscription entry in rent. |
| Finance | Test partial payments, over-allocation, duplicate receipts, reversal, leap February and move-out. | The lease balance matches allocations. Deposits remain separate. Invalid or duplicate financial postings fail. |
| Workers | Fail a job in Sunrise, then use the same worker for Royal. Interrupt publishing and restart the queue. | No leaked context. Pending work recovers. Repeated delivery does not duplicate a bill or recipient record. |
| Web and PWA | Use a shared device, log out and go offline. Open an old notification or rejected file. | No private data appears. New permission checks run before access. Offline writes remain disabled. |
| Operations | Run month-end load, simulate failover and restore one company with notifications disabled. | Measure latency, backlog and recovery time. Reconcile balances and file hashes. Show that the other company is unchanged. |

> **What was verified for this design**  
> Static review covered 40 tables and 67 foreign keys. An in-memory SQLite translation accepted 95 valid inserts and rejected 104 invalid operations, including 48 cross-organization links. The local MySQL server failed during startup. MySQL syntax, concurrency, access policies and service behavior still need native and application tests.

References · [OWASP multi-tenant security](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html) · [MySQL checks](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html) · [Razorpay webhook tests](https://razorpay.com/docs/webhooks/validate-test/)

## 17  Build order and release decisions

Each phase includes its own permission checks, error handling, migrations and regression tests. Prove workspace isolation before adding property features.

| Phase | Build | Evidence required to move on |
| --- | --- | --- |
| 01 | Foundation | Laravel API, React shell, shared components, verified sign-in and automated checks run in staging. |
| 02 | Organization isolation | Two companies, separate hosts, membership roles and one scoped resource pass list, detail, file and job tests. |
| 03 | Platform administration | Operators can search accounts, handle tickets, suspend access and inspect redacted audit events. |
| 04 | Subscription billing | Trial, limits, hosted checkout, renewal, failure, cancellation and replay cases work in the provider sandbox. |
| 05 | Customer workspace | An owner completes setup, invites a manager, assigns access and revokes it. Test role changes across tabs. |
| 06 | Building inventory | Create and import buildings, floors and units with clear row errors. Concurrent imports respect plan limits. |
| 07 | Residents and leases | Multiple residents, signing, renewals, move-out and overlap prevention work under concurrent requests. |
| 08 | Property finance | Generate a bill, receive a partial payment, reverse it, reissue a receipt and reconcile deposits and expenses. |
| 09 | Staff and repairs | Track attendance and move a repair from request to closure. Confirm technician scope and task reassignment. |
| 10 | Private portals | Residents and staff can complete their workflows without seeing unrelated users, files or reports. |
| 11 | Mobile installation | Installation, opt-in push, offline screen, shared-device logout and reconnect pass on target phones. |
| 12 | Pilot and release | Finish the test matrix, rehearse rollback and recovery, then pilot with a landlord and an agency before wider rollout. |

### Decisions for the product owner

Before a paid launch, approve pricing, plan limits, trial and grace periods, proration, cancellation and retention rules. Confirm the region, GST invoicing requirements and payment provider. Defer online rent, custom domains, maps, vendor records and forecasting.

> **Where engineering starts**  
> Start with identity and membership migrations. Use Sunrise and Royal to prove that the first building, file and export stay private to each customer.





# Property management SaaS

**Implementation guide v1.0 · 15 December 2026**

## 01  Start here · Start here

Follow one fictional customer, Sunrise, from signup to its first rent receipt. Use a second customer, Royal, to prove that switching workspaces never reveals the wrong company’s records.

### How to use this guide

For a new project, start on page 2. If you already have a Laravel project, work on a branch and inspect its existing login, migrations, PHP version and package lock files. Skip project creation. Use an isolated development database before changing any tables.

| Sections | What you will build | Evidence to keep |
| --- | --- | --- |
| 02-04 | Local application, MySQL, Redis and a separate test environment | A working site, two distinct database names and passing starter tests. |
| 05-07 | Phases 1 and 2. Login, organizations and a first protected building screen | Two companies with different buildings. A user sees only the permitted records. |
| 08-10 | Phases 3 to 5. Platform administration, subscriptions and staff permissions | A trial account can upgrade in test mode, invite a manager and revoke access. |
| 11-13 | Phases 6 to 8. Buildings, residents, leases, rent and expenses | One signed lease, a partial receipt and a correct outstanding balance. |
| 14-16 | Phases 9 to 11. Repairs, portals and mobile installation | A resident can report a repair and follow it to completion from a phone. |
| 17-18 | Phase 12. Staging, recovery, pilot and production | A tested release, a recovery record and a rollback procedure. |

### Keep these three things beside your editor

Use the architecture document for business rules, the 40-table SQL reference for relationships, and Property-Local.yaml for the development services. The SQL reference is a design aid. Convert its tables to Laravel migrations in the order shown here.

Follow one phase at a time. As each feature is completed, record the test result and save a Git commit. Finish the isolation test on page 7 before adding billing or property data.

> **What the commands do**  
> Terminal commands create the starting application, services and empty code files. The numbered development tasks describe the code, pages and tests you still need to write. The commands alone will not produce a finished SaaS application.

## 02  Setup 1 of 3 · Create a working application

Use Terminal on an Apple Silicon Mac. Open the new project in your preferred editor.

### Install the tools once

1. **Install Laravel Herd.** Use the Herd for macOS link below. Open it, finish setup, select PHP 8.4 and a supported Node.js LTS version such as 24. This gives you a local web server, PHP, Composer and the Laravel installer.
2. **Install Docker Desktop.** Choose the Apple Silicon download, start Docker Desktop and wait until the engine is running. This guide runs MySQL and Redis inside Docker, separate from any existing database on the Mac.
3. **Open a new Terminal window.** Check the tools below. For missing commands, finish the installer and reopen Terminal. Check the PHP version selected in Herd.

```sh
php -v
composer --version
laravel --version
node -v
npm -v
docker compose version
git --version
```

### Create the project once

```sh
cd ~/Herd
laravel new property-saas
```

Select the React starter kit, built-in Laravel authentication and PHPUnit. Choose SQLite temporarily if the installer asks for a database. Choose npm if asked. Leave optional team features off because the membership model below handles companies.

```sh
cd property-saas
php artisan --version
composer require predis/predis
npm install
npm run build
herd secure
```

> **Pass this check before moving on**  
> Confirm Laravel 13.x and open https://property-saas.test. Check that the page is styled and the certificate is trusted. Use only disposable data until MySQL is connected.

References · [Herd for macOS](https://herd.laravel.com/docs/macos/getting-started/installation) · [Local HTTPS](https://herd.laravel.com/docs/macos/sites/securing-sites) · [React starter](https://laravel.com/docs/13.x/starter-kits) · [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)

## 03  Setup 2 of 3 · Connect MySQL and Redis

Place Property-Local.yaml in the project root beside artisan. Run all remaining project commands from that folder. Keep your installed MySQL data directory untouched.

1. **Generate two different local passwords.** Run openssl rand -hex 24 twice. Use one result for each password below. Keep the passwords private. These are development credentials only.
2. **Edit the existing .env file.** Replace matching entries, uncommenting them where necessary. Keep the generated APP_KEY. Remove conflicting DB_URL or REDIS_URL values. Leave SESSION_DOMAIN unset for host-only cookies.

```dotenv
APP_ENV=local
APP_URL=https://property-saas.test
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=13306
DB_DATABASE=property_dev
DB_USERNAME=property_app
DB_PASSWORD=replace_with_first_random_value
LOCAL_TEST_PASSWORD=replace_with_second_random_value
REDIS_CLIENT=predis
REDIS_HOST=127.0.0.1
REDIS_PORT=16379
CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
SESSION_SECURE_COOKIE=true
MAIL_MAILER=log
```

Add .env and .env.testing to .gitignore. Check that neither is tracked. Commit only a sanitized .env.example. The local mail log may contain private verification links. Keep it private.

```sh
docker compose -f Property-Local.yaml config --quiet
docker compose -f Property-Local.yaml up -d --wait
docker compose -f Property-Local.yaml ps
docker compose -f Property-Local.yaml exec redis redis-cli ping
php artisan config:clear
php artisan db:show
```

> **Pass this check before moving on**  
> Check for three healthy services, a Redis PONG and database property_dev on port 13306. Only then run php artisan migrate and php artisan migrate:status. Existing installations must review pending migrations first.

References · [Docker Compose](https://docs.docker.com/reference/cli/docker/compose/up/) · [MySQL image](https://hub.docker.com/_/mysql) · [Laravel Redis](https://laravel.com/docs/13.x/redis) · [Migrations](https://laravel.com/docs/13.x/migrations)

## 04  Setup 3 of 3 · Keep test data separate

Automated tests can rebuild tables. Give them a temporary MySQL instance with its own user and no access to your working data.

### Create the test configuration

Copy .env.example to .env.testing. Set DB_CONNECTION=mysql, DB_HOST=127.0.0.1 and the local APP_URL. Use page 3’s second password. Remove conflicting SQLite or :memory: overrides in phpunit.xml and your shell. Generate the test key once.

```dotenv
APP_ENV=testing
DB_PORT=13307
DB_DATABASE=property_test
DB_USERNAME=property_tester
DB_PASSWORD=replace_with_second_random_value
CACHE_STORE=array
SESSION_DRIVER=array
QUEUE_CONNECTION=sync
MAIL_MAILER=array
```

```sh
php artisan key:generate --env=testing
php artisan config:clear
php artisan db:show --env=testing
```

Confirm property_test on port 13307. Before any test resets tables, abort unless the environment is testing and the actual connection is property_test.

```sh
php artisan migrate --env=testing
php artisan test
npm run build
```

### Daily development routine

| When | What to do |
| --- | --- |
| Start work | Start Herd and Docker. Run the Compose up command on page 3. Reapply test migrations after the test container restarts. |
| Run scheduled work | In two separate terminals run php artisan queue:work redis --tries=3 and php artisan schedule:work. Restart workers after changing their code. |
| Check and stop | Run php artisan test and npm run build. Commit reviewed changes. Stop workers with Ctrl+C. Run docker compose -f Property-Local.yaml stop. |

Keep the development volume. Never run destructive reset commands on working data.

References · [Laravel testing](https://laravel.com/docs/13.x/testing) · [Database inspection](https://laravel.com/docs/13.x/database) · [Workers](https://laravel.com/docs/13.x/queues) · [Scheduler](https://laravel.com/docs/13.x/scheduling)

## 05  Phase 01 · Make sign-in work end to end

Use the React starter’s Inertia pages for screens and Fortify for authentication. Use same-origin JSON endpoints for operations such as creating a building. Keep a single login session per host.

### Implement in this order

1. **Reconcile the user model.** Keep the starter users table, its hashed password column, remember token and two-factor fields. Map the reference users.password_hash to the starter password field. Add nullable phone and disabled_at columns with a new migration. Never import a second users table.
2. **Require account verification.** Check config/fortify.php, the User model and the registration action. Enable email verification and password reset. Require verified email for customer routes. Reject disabled people at sign-in and on every authenticated request.
3. **Complete the front end.** Locate existing React pages under resources/js. Test registration, verification, sign-in, forgotten password, reset and logout. Add loading, validation, empty and failure states. Open local mail links from storage/logs only in development.
4. **Create shared layouts.** Build separate navigation for /platform, /app and /portal. Reuse form fields, tables, dialogs and status badges. Show a workspace name and signed-in identity on every private page. Keep the platform area inaccessible until Phase 3.
5. **Define the API convention.** Group browser JSON routes under api/v1 in routes/web.php, using the web session and CSRF protection. Apply the auth and verified middleware. Generate an OpenAPI file as endpoints are added. Return an error code and request ID without private details.

### Generate the starting files

```sh
php artisan make:migration add_profile_fields_to_users_table --table=users
php artisan make:test AccountAccessTest
php artisan route:list -vv
```

Edit both generated files, migrate the development database and run the test. Keep framework migrations for sessions, reset tokens and background jobs where the application requires them.

> **Pass this check before moving on**  
> Register Asha, verify the email, sign in and sign out. An unverified account cannot open a private page. A reset link works once. An account disabled while signed in loses access on the next request.

References · [Starter authentication](https://laravel.com/docs/13.x/starter-kits) · [Routing](https://laravel.com/docs/13.x/routing) · [CSRF](https://laravel.com/docs/13.x/csrf) · [Tests](https://laravel.com/docs/13.x/testing)

## 06  Phase 02 · Create two independent companies

Use fictional companies Sunrise and Royal. Asha owns Sunrise and works as an accountant at Royal. This is the first workflow that tests the central promise of the product.

### Create the records and domains

1. **Build the organization tables.** Migrate organizations, domains, memberships, membership_roles and invitations. Also create organization_audit_logs, outbox_events and idempotency_keys after their parents exist. Use the SQL reference for types, unique keys and constraints.
2. **Map the local workspaces.** In Herd, add aliases for sunrise.property-saas.test, royal.property-saas.test and platform.property-saas.test to the same project. Enable HTTPS on each host and verify the certificate. Add only the two customer hosts to the domains table.
3. **Provision the first owner.** Create the registration form on property-saas.test. Check the normalized slug and block reserved names. In one transaction create a provisioning organization, verified workspace host, owner membership and role. Add trial provisioning in Phase 4. Use active seeded fixtures until then.
4. **Resolve each request.** Match the validated host to an enabled domain, then authenticate, load active membership and build a request-scoped OrganizationContext. Do this before loading customer models. Do not use a company ID supplied by the form. Check organization status, permission and building scope.
5. **Make repeated work safe.** Include the organization, actor and record IDs in queued work. Recheck permissions in the worker. Clear context even on failure. Scope cache entries by organization, viewer and membership access version. Audit membership changes and revoke obsolete sessions.

### Files to create

```sh
php artisan make:model Organization -m
php artisan make:middleware ResolveOrganization
php artisan make:seeder WorkspaceDemoSeeder
php artisan make:test WorkspaceIsolationTest
```

The model command includes a migration. Register middleware in bootstrap/app.php. Keep sessions host-specific. Run the demo seeder only on disposable data.

> **Pass this check before moving on**  
> Asha’s two tabs retain different roles. A Royal-only user cannot open Sunrise. Unknown hosts and disabled memberships fail closed.

References · [Herd aliases](https://herd.laravel.com/docs/macos/sites/managing-sites) · [Laravel middleware](https://laravel.com/docs/13.x/middleware) · [Tenant isolation](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## 07  Phase 02 · Build one protected building list

Implement this small vertical slice before creating the full inventory module. It proves that the UI, backend and database agree about who can see each property.

### Generate the pieces once

```sh
php artisan make:model Building -m
php artisan make:policy BuildingPolicy --model=Building
php artisan make:controller BuildingController
php artisan make:request StoreBuildingRequest
php artisan make:test BuildingAccessTest
```

1. **Write the migration.** Create buildings with id, organization_id, name, address_json, archived_at and timestamps. Index the organization and archive state. Make the organization and ID pair unique. Create building_assignments after buildings and memberships.
2. **Write the policy.** Owners may list all buildings in their active organization. Managers and accountants see assigned buildings only. A resident has no building-list permission. Start with owner-only creation. Add quota checks before customer use.
3. **Implement the query.** In the controller, authorize viewAny, then call a shared query method that filters by organization and viewer. Return an explicit allowlist of fields. The example assumes the context and policy are already defined.

```php
Gate::authorize('viewAny', Building::class);
$query = Building::query()
    ->where('organization_id', $context->organizationId)
    ->whereNull('archived_at');
if (! $context->isOwner()) {
    $query->whereIn('id', $context->assignedBuildingIds());
}
return $query->select(['id', 'name'])->orderBy('id')->paginate(25);
```

Register GET and POST /api/v1/buildings in the protected group. Scope detail lookups too. Validate inputs, set ownership on the server and commit the building with its audit event.

Create a React page at /app/buildings with search, pagination and an Add building form. Return field errors for invalid submissions. Refresh the scoped list on success. Keep unauthorized actions unavailable in the UI and denied by the server.

> **Pass this check before moving on**  
> Seed Sunrise Tower and Royal Court. Verify lists, counts, searches and links. Accountants cannot add buildings. Foreign records return 404. Repeat for exports and downloads.

References · [Authorization](https://laravel.com/docs/13.x/authorization) · [Migrations](https://laravel.com/docs/13.x/migrations) · [Routing](https://laravel.com/docs/13.x/routing)

## 08  Phase 03 · Build your private admin panel

Give platform staff their own entry point at platform.property-saas.test/platform. A customer owner cannot sign in here using a workspace session.

### Database changes

Migrate platform_admins, platform_settings, support_tickets and platform_audit_logs. Create a separate admin guard and provider. Map the model’s password_hash explicitly.

### Build the screens in this order

| Screen | Implementation tasks |
| --- | --- |
| Admin sign-in | Create the initial operator through a restricted one-time setup command. Require multi-factor authentication. Disable public operator registration. Use a dedicated host-only session cookie. |
| Company directory | List customer name, status, trial or plan, creation date and usage totals. Add search and pagination. Read subscriptions only after Phase 4 migrations exist. |
| Company details | Support suspend and reactivate actions. Require a reason and fresh verification. Revoke sessions and pause customer work on suspension. Continue provider reconciliation. |
| Support inbox | Expose only the ticket and necessary company metadata. Allow assignment, pending, resolved and closed states. Avoid automatic access to private property records. |
| Settings and audit | Store non-secret settings and record actor, target, reason, timestamp and request ID for every privileged change. Keep an exportable, redacted audit history. |

### Separate administrative roles

Limit billing staff to plans and invoices, support agents to tickets, and auditors to redacted logs. Check permissions on each action.

```sh
php artisan make:test PlatformAccessTest
php artisan make:test OrganizationSuspensionTest
```

> **Pass this check before moving on**  
> A Sunrise owner and a normal staff account both fail to open the platform API. A suspension stops Sunrise operations without interrupting Royal. The action and its reason appear in the platform audit log.

References · [Laravel authentication](https://laravel.com/docs/13.x/authentication) · [Session protection](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## 09  Phase 04 · Charge companies for the software

Build the subscription flow in test mode. Keep the provider behind a billing service so the rest of the application can use a fake provider during tests.

### Database changes

Create plans, plan_versions, feature_limits, subscriptions, saas_invoices, saas_payments and provider_events. Store currency and integer minor units. Keep immutable invoice snapshots and one current subscription per organization.

### Implement the billing flow

1. **Publish plan versions.** Build the platform plan editor. Create monthly and annual versions. Test with 1 building and 25 units on Starter, 5 and 200 on Professional, and 20 and 1,000 on Business. Keep amounts configurable.
2. **Connect signup to a trial.** Create the trial with the first owner in one transaction. Use 14 days as a test setting. Build an entitlement service that checks subscription state and enabled features. Apply it to imports, API writes, background jobs and the UI.
3. **Build checkout.** On /app/billing, show usage, current plan, renewal date and billing history. POST /api/v1/billing/checkout accepts a plan version. Calculate the charge on the server, create the billing reference and open hosted test checkout. Show pending until verified.
4. **Process callbacks.** Use a dedicated HTTPS webhook route on a test host. Exempt only this non-browser route from browser CSRF checks. Verify the provider signature over raw bytes. Save each event once before acknowledging. Resolve the trusted merchant and subscription, then check payment status, amount and currency.
5. **Post the result.** Lock the invoice. Save each confirmed transaction once, update the paid period and enqueue the receipt in the same transaction. Reconcile daily. Process refunds as linked entries. Never use the browser redirect as proof of payment.
6. **Handle changes.** Upgrade after confirmed payment. Recheck downgrade limits at renewal. After a failed paid renewal, test seven days of grace and then restricted access with billing recovery and export. Preserve customer records. Recheck payment-method rules before changing mandates.

> **Test with the provider sandbox**  
> Replay a webhook, deliver a late failure after a success and retry an interrupted checkout. One genuine payment must produce one capture and one period of access. Verify a real second charge is flagged for review. Software fees must never enter rent history.

References · [Razorpay verification](https://razorpay.com/docs/webhooks/validate-test/) · [Retries](https://razorpay.com/docs/webhooks/best-practices/) · [Plan changes](https://razorpay.com/docs/payments/subscriptions/faqs/) · [Transactions](https://laravel.com/docs/13.x/database)

## 10  Phase 05 · Set up owners, teams and permissions

Build a guided setup that a landlord can finish without contacting support. A larger agency should be able to invite several team members without giving everyone owner access.

### Build the onboarding pages

1. **Collect business details.** Save the organization name, business type, address, time zone and currency. Derive the workspace URL from the verified domain. Send users to the next incomplete step when they return.
2. **Show the subscription step.** Offer a trial or paid checkout. On the dashboard, show a setup list for the first building, first unit, team invitations and first lease. Link to each screen as it becomes available.
3. **Invite a member.** Store only a hash of a single-use token with its email, organization, role, inviter and expiry. Email a link to the correct host. Check the verified address and inviter’s current authority before accepting.
4. **Assign buildings.** Save membership roles and building assignments in one transaction. Enforce an empty scope for unassigned managers and accountants. Prevent removal of the last active owner and require fresh authentication for ownership transfers.
5. **Return the signed-in context.** GET /api/v1/me returns the current membership, role, assignments and effective features. Update the menu from this result. Increment access_version on permission changes and invalidate cached private results.

### Use these fictional accounts for the test

| Person | Sunrise | Royal | Expected behavior |
| --- | --- | --- | --- |
| Asha | Owner | Accountant | May invite a team member at Sunrise only. |
| Irfan | Manager | No access | May manage Sunrise Tower once assigned. |
| Meera | Resident | No access | May open explicitly shared lease records only. |
| Sam | No access | Owner | May manage Royal without seeing Sunrise. |

> **Pass this check before moving on**  
> Accept an invitation, then replay the same link and verify it fails. Remove Irfan from the building while his tab remains open. His next request and pending export must be denied. Asha’s two tabs retain different permissions.

References · [Policies](https://laravel.com/docs/13.x/authorization) · [Authorization checks](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)

## 11  Phase 06 · Add buildings, floors and units

Extend the protected building feature from page 7. First make manual creation reliable. Add spreadsheet import only after a single unit obeys all the same validation and quota rules.

### Database changes

Reuse buildings and building_assignments. Add floors and units. Add a unique key on organization, building and unit number. If a floor is selected, its organization and building must match the unit.

### Build the workflow

1. **Create the property pages.** Add a building list, detail page, optional floor editor and unit table. Collect a building name and address. Each unit needs a number and inventory state. Do not store a permanent occupied flag.
2. **Enforce the limit.** Inside a transaction, lock the organization, load its current plan and count all non-archived inventory. Include vacant and out-of-service units. Check quota before inserting or restoring records. Make plan changes use the same lock.
3. **Protect relationships.** Resolve a building from the user’s authorized set. For POST /api/v1/buildings/{id}/units, validate floor ownership and uniqueness. Derive organization and building on the server. Return 409 for quota conflicts and 422 for invalid fields.
4. **Add import preview.** Accept CSV with building, floor and unit number. Show valid, duplicate and rejected rows before saving. Repeat validation and quota checks at commit. Use a stable import reference so a retry does not insert the same units twice.
5. **Archive carefully.** Reject archiving an occupied unit or a unit reserved by a signed future lease. Require child units to be archived before their building. Preserve leases, payments and audit history. Recheck the plan when restoring.

### Example to enter in the UI

| Company | Building | Floor | Unit | Expected record |
| --- | --- | --- | --- | --- |
| Sunrise | Sunrise Tower | 2 | A-204 | First unit for the lease example. |
| Royal | Royal Court | 2 | A-204 | A separate unit with the same number. |

> **Pass this check before moving on**  
> A duplicate A-204 in the same building fails. Two companies can each have A-204. With 24 units already on a 25-unit plan, two simultaneous requests create exactly one additional unit.

References · [Foreign keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html) · [Locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) · [Validation](https://laravel.com/docs/13.x/validation)

## 12  Phase 07 · Create residents and sign leases

A resident profile represents the person who rents a unit. Create the profile before deciding whether they need an online account. An organization is the customer that runs the property.

### Database changes

Create residents, leases and lease_residents. Allow a resident to have no login. Multiple people can share one agreement. Enable portal access separately for each participant and lease.

### Implement the lease editor

1. **Build the resident directory.** Collect only required contact details. Limit manager searches to permitted residents. Where a new resident has no lease yet, restrict access to the owner or use a building-scoped intake workflow.
2. **Create a draft.** Pick a permitted unit, one or more residents, start date, first free day, rent, due day, currency and payee. Show a review screen before signing. Preserve the signed terms for future billing.
3. **Sign in a transaction.** Lock the unit row. Recheck its organization, status and access. Test for overlap against signed and historical terms on the same unit. Exclude the current record. Return 409 on conflict. Save participant links and audit the signature.
4. **Calculate occupancy.** A signed term covers the start date up to, but excluding, its end. Treat a blank end as open-ended. For historical reports include ended terms. For a renewal, close the old term at the next start and create a new term.
5. **Handle move-out.** Close the term, check final rent, return or deduct the deposit with a reason, and remove access to ongoing unit activity. Keep only the historical records the former resident may still view.

### Test the boundary dates

| Current lease | New start | Expected result |
| --- | --- | --- |
| 1 Jan to 1 July | 30 June | Reject because both leases cover 30 June. |
| 1 Jan to 1 July | 1 July | Allow because 1 July is the first free day. |
| 1 Jan with no end | 1 August | Reject until the open term is ended or corrected. |

> **Pass this check before moving on**  
> Sign the lease for Meera in Sunrise Tower A-204 at INR 20,000 per month. Submit two overlapping agreements simultaneously. Only one succeeds. Royal’s occupancy and resident search stay unchanged.

References · [Transactions](https://laravel.com/docs/13.x/database) · [MySQL locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

## 13  Phase 08 · Generate rent and record payments

Residents pay the property owner or agency directly. An accountant confirms and records each transfer. Keep these payments separate from software charges.

### Database changes

Migrate rent_invoices, rent_payments, rent_allocations, rent_reversals, deposits and expenses. Keep receipt numbers, reports and permissions separate from SaaS billing.

### Implement the monthly cycle

1. **Issue rent.** Write a scheduled command that selects eligible leases by local date. Lock each lease and create one invoice per period. Restrict the dates to the agreement. Clamp due days at month end. Confirm the partial-month calculation with the owner before enabling automation.
2. **Post a receipt.** Validate POST /api/v1/rent-payments with a retry key, lease ID, amount, method, date and reference. Lock the lease and invoices in ID order. Check currency, remaining balances and duplicate bank references. Require allocations to total the payment.
3. **Commit and notify.** Save the receipt, allocations, audit event and outbox message in one transaction. Reuse the result for identical retries. Send a receipt only after commit. Reject an amount above the remaining balance for manual review.
4. **Reverse mistakes.** Allow one owner-approved full reversal with a reason. Keep the original allocations. Restore the balance, then issue a corrected receipt. Never silently edit earlier receipts.
5. **Add reports.** Build billed rent, collections, outstanding balances and expenses by property and period. Track deposits separately. Prevent deductions beyond the amount held. Require the same building scope on PDF and CSV exports.

### Run this exact test in A-204

| Action | Stored amount in paise | Rent still owed |
| --- | --- | --- |
| Issue January rent | 2,000,000 | ₹20,000 |
| Record one transfer | 1,200,000 | ₹8,000 |
| Retry the same receipt | No second posting | ₹8,000 |
| Reverse the receipt | One linked reversal | ₹20,000 |

> **Pass this check before moving on**  
> Post the corrected receipt. A deposit and a repair expense leave rent due unchanged. Repeating the monthly job issues no extra bill. SaaS balances stay unchanged.

References · [Laravel scheduling](https://laravel.com/docs/13.x/scheduling) · [Transactions](https://laravel.com/docs/13.x/database) · [MySQL locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

## 14  Phase 09 · Take a repair from request to closure

Build the workflow around a leaking tap in A-204. The manager can assign a repair without exposing the resident’s payment records or identity documents to a technician.

### Database changes

Create staff_profiles, attendance, maintenance_requests and maintenance_tasks. Then create documents, which references earlier property, resident, lease, expense and maintenance records. Add notifications for in-app updates.

### Build the work queue

1. **Register staff.** Create an employee number, name and role. Link the profile to a verified membership if the person needs a login. Assign only the buildings where they work. Add clock-in and clock-out actions. Lock the staff profile to prevent overlapping shifts.
2. **Log the issue.** Let a manager open a repair from the unit screen. Add priority, title and description. Accept photos through the protected upload flow. Store an open request and show the manager a filterable queue.
3. **Assign the repair.** Check the staff member’s building access before assigning a task and due date. Show the task in the technician’s personal queue. Recheck assignment on each update and record transitions in the audit history.
4. **Track progress.** Move the request through open, assigned, in progress, resolved and closed. Require each task to be completed or canceled before resolution. A manager can reopen the request with a reason. Record repair costs through the expense screen.
5. **Send updates.** Save an outbox event in the same transaction as each change. Schedule a dispatcher to claim pending rows, enqueue work and retry expired claims. Deduplicate notifications by recipient and event. Release stale claims and alert on repeated failure.

### Add private attachments

Assign every file a random private object key and exactly one parent record. Limit type and size, validate the content and quarantine new uploads until scanned. Recheck the parent, file state and viewer before download. Use the protected API for personal documents.

> **Pass this check before moving on**  
> Assign the repair to one technician. A second technician cannot open it. Reassign the job, then confirm the previous assignee immediately loses access. A rejected upload remains unavailable. A repeated event sends one in-app notice.

References · [Resource policies](https://laravel.com/docs/13.x/authorization) · [File handling](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)

## 15  Phase 10 · Give residents and staff a safe view

Reuse the main project, login and common design components. Place the portal under /portal on each company host. Give users a small menu based on the actions they can perform.

### Connect a real person to the right records

1. **Invite a resident.** Choose Meera from the resident directory. Send an expiring single-use invitation to the verified address. After sign-in, connect her membership to her resident record and explicitly enable the permitted lease link.
2. **Build a resident dashboard.** Display only authorized leases, rent due, issued receipts, approved attachments and requests. Filter on the server by membership, resident and lease. Do not infer access solely from an email or unit number.
3. **Build a technician dashboard.** Show personal attendance and assigned work with the minimum repair details. Deny rent, private identity documents and unrelated staff records. A person with two roles must use the correct route and permission for every action.
4. **Handle departures.** When a lease ends or a staff member leaves, remove access to ongoing activity, invalidate sessions as appropriate and cancel old notification bindings. Keep historical receipts visible only when explicitly permitted.

### Implement one API response per screen

| Example route under /api/v1 | Authorization check |
| --- | --- |
| GET /portal/home | Find the current profile through active membership. Include only fields intended for that role. |
| GET /portal/receipts/{id} | Check the payment’s organization, linked lease and the resident’s portal access before returning a receipt. |
| POST /maintenance-requests | Resolve a permitted unit from the current lease or manager assignment. Validate the attachment parent. |
| PATCH /portal/tasks/{id} | Check the current staff assignment and requested status change. Reject stale or completed assignments. |

> **Pass this check before moving on**  
> Sign in as Meera and report the leak from page 14. Sign in separately as the technician and update it. Meera sees progress but cannot see staff notes meant for managers. Another resident in the same building cannot read the request.

References · [Laravel authorization](https://laravel.com/docs/13.x/authorization) · [Session guidance](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## 16  Phase 11 · Install the app and handle offline use

Make the existing React interface usable on phones. Begin with a safe offline screen. Keep payments, attendance, lease signing and other private transactions online.

### Database changes

Add push_subscriptions. Store encrypted browser subscription details and a unique endpoint digest per organization. Link the endpoint to the active membership and revoke it on logout or account change.

### Build and test on phones

1. **Adapt layouts.** Check the main flows at narrow phone widths. Put the most-used actions within easy reach. Replace wide finance tables with labeled rows on small screens. Test keyboard navigation, zoom, focus, loading errors and empty lists.
2. **Add installation metadata.** Create a web app manifest, short name, standalone display mode and 192 px and 512 px icons. Link it from the main layout. Use a same-host start path that checks the current role before redirecting. Serve over trusted HTTPS.
3. **Limit the service worker.** Allowlist versioned public scripts, styles, fonts, icons and a generic offline page. Never cache API results, signed-in HTML, private PDFs or uploads. Keep private responses marked private, no-store and explicitly out of the worker cache.
4. **Add notifications.** Implement opt-in from a user action, register the browser subscription and send a generic test message from a worker. On iOS, guide the user through Home Screen installation first. Opening a message must recheck permission. Provide email and in-app alternatives.
5. **Handle reconnects.** Show a clear offline message and disable writes. Restore the server session, refresh permissions and reload balances when online. Clear private state on logout and remove expired subscriptions. Never automatically resend a payment after reconnecting.

### Test the installed app after an update

Deploy a new asset version, open an older installed copy and reconnect. Confirm the app refreshes outdated scripts without dropping the session into a reload loop. Test both Android and iOS. Check the fallback when push permission is denied.

> **Real-device walkthrough**  
> Use a test deployment with a trusted HTTPS address. Test a phone browser and its installed version. Sign out, turn on airplane mode and press Back. No name, balance or document should appear. Reconnect and sign in as a different user. Old alerts must reveal no private information.

References · [Web app manifest](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest) · [Cache API](https://developer.mozilla.org/en-US/docs/Web/API/Cache) · [iOS push](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)

## 17  Phase 12 · Deploy to a private staging environment

Staging is a rehearsal with fictional data, isolated credentials and test payments. Complete the full workflow there before opening registration to customers.

### Set up infrastructure in this order

1. **Separate environments.** Use distinct AWS accounts or strongly isolated environments, domains, storage, secrets and provider keys. Estimate costs and confirm the hosting region first. Use version-controlled infrastructure templates and budget alerts.
2. **Provision the network.** Create a VPC with public load balancer subnets and private application and data subnets across two availability zones. Allow database and Redis access from required service roles and network groups only. Configure controlled outbound connectivity.
3. **Create managed services.** Provision encrypted RDS MySQL 8.4 with automated backups, private object storage with versioning, and managed Redis. Separate queues and locks from evictable cache storage. Keep secrets in a managed secret store.
4. **Build the release.** Run backend tests against MySQL, the TypeScript checks defined in package.json and the frontend build. Install locked PHP dependencies for production without development packages. Package the compiled assets and Laravel into one immutable image. Exclude secrets.
5. **Run the application.** Deploy web tasks, queue workers and a scheduled task using the same image. Point the web server at public/. Configure health checks, centralized logs and alerting. Use one runner for migrations. Run the scheduler every minute under a shared lock.
6. **Connect domains.** Configure DNS, certificates and a load balancer for the registration host, platform, customer subdomains and callbacks. Cover the apex and wildcard hosts. Require HTTPS, secure host-only cookies and APP_DEBUG=false. Send test email only to a controlled inbox.

### Release checks

Apply compatible migrations once, warm Laravel caches after injecting environment configuration, deploy web tasks and restart workers. Compare the route list, test both company hosts and trigger a background receipt. Watch errors, queue age, database locks and payment event delays.

> **Pass this check before moving on**  
> A complete signup, trial, unit, lease, rent receipt and repair work in staging. A foreign host is rejected. No live account is charged. Save the release image identifier, migration status and rollback instructions.

References · [Laravel deployment](https://laravel.com/docs/13.x/deployment) · [Managed MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) · [Backup recovery](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html)

## 18  Phase 12 · Run the pilot and release safely

Record the owner, date and evidence for each check. Resolve any gaps in isolation, billing or recovery before inviting customers.

| Rehearsal | Evidence required |
| --- | --- |
| Native database | Build all tables in empty MySQL 8.4. Test foreign keys, uniqueness and concurrent writes. Repeat the earlier SQLite checks here. |
| Company isolation | Royal cannot retrieve Sunrise lists, totals, IDs, exports, documents or notification content. Reuse a worker after a failed job and recheck permissions after revocation. |
| Payment integrity | Replay events and exercise partial rent, refund, reversal and downgrade. Compare provider totals to the SaaS ledger. Reconcile property collections independently. |
| Load | Run a representative month-end batch while people browse. As a planning example, 90,000 invoices in an hour need 25 per second. Check latency, duplicate bills and the longest queue wait. |
| Recovery | Restore a backup to an isolated instance with outgoing messages and payment calls disabled. Recover one organization and its file versions. Compare balances, hashes and unchanged records for the other company. |
| Rollback | Deploy the previous image against the compatible schema. Verify login, reads and writes. Pause failing jobs. Preserve payment history and correct it with linked records. |

### Move from staging to live customers

1. **Approve operating rules.** Confirm prices, tax and invoicing requirements, payment terms, refund handling, retention, privacy notices, support contacts and backup targets. Obtain provider approval for the subscription account.
2. **Release to a small group.** Use production-only secrets and approved domains. Run a controlled pilot with one landlord and one agency. Monitor errors, mismatches and access denials daily. Keep online resident payments disabled in this version.
3. **Expand after review.** Observe a full rent cycle, resolve defects, repeat the recovery drill and widen access gradually. Schedule dependency updates, incident reviews and monthly restore rehearsals.

> **Completion criteria**  
> A landlord completes signup, leasing, billing and a repair with both companies isolated. The team can restore data and roll back a release.

References · [RDS restore](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html) · [Object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [Queue workers](https://laravel.com/docs/13.x/queues)



I've created the **complete Step 5 UI source code** using React, TypeScript and CSS, with separate code files for each screen.

## 1. Download the code

| File | Purpose |
|---|---|
| Keynest-Auth-UI.zip[Keynest-Auth-UI.zip](sandbox:/Users/fahidkhan/Documents/Codex/2026-12-15/new-chat/outputs/Keynest-Auth-UI.zip) | Complete runnable source code |
| Keynest-Step-by-Step.md[Keynest-Step-by-Step.md](sandbox:/Users/fahidkhan/Documents/Codex/2026-12-15/new-chat/outputs/Keynest-Step-by-Step.md) | Step-by-step instructions with actual code |
| Keynest-Preview\.html[Keynest-Preview.html](sandbox:/Users/fahidkhan/Documents/Codex/2026-12-15/new-chat/outputs/Keynest-Preview.html) | Interactive preview without installation |

## 2. Implemented screens

- Login
- Forgot password and reset password
- Personal registration
- Business information
- Workspace creation
- Subscription selection
- Email verification
- Welcome screen
- Dashboard preview
- Light and dark modes
- Responsive layouts

## 3. How to run the project

Extract the ZIP, open the `keynest` folder in your preferred editor and run the following commands using Node.js 24.15 or later in the 24.x series.

```bash
npm install
npm run dev
```

## 4. Demo login

| Field | Value |
|---|---|
| Email | `asha@example.com` |
| Password | `Sunrise27!` |

**Testing:** All nine automated tests passed. Visual browser verification remains pending.

I used **Keynest** as a temporary project name. Authentication, Google login, verification and subscriptions are simulated for UI development. Laravel integration instructions are included in the guide.
