<sub><b>HOME LAB // GLPI MULTI-TENANT MSP</b></sub>

# One GLPI, Four Clients: Building a Multi-Tenant MSP Against the API

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>July 11, 2026</td></tr>
<tr><th align="left">Environment</th><td>GLPI 11.0.8, AlmaLinux 10, Node 24 (native fetch), GLPI REST API v2.3 (OAuth2) + v1 (legacy session), MariaDB, system cron</td></tr>
<tr><th align="left">Skills</th><td>Multi-tenant ITSM design, entity isolation, SLA/OLA modeling, business rules and approval routing, REST API automation, idempotent provisioning scripts, cron automation, reporting and query validation</td></tr>
</table>

---

I took a working single-tenant GLPI instance and turned it into a managed service provider running four client companies out of one box: isolated entities, per-client SLAs on per-client business calendars, internal OLA escalation, and a reporting layer. Every phase was scripted against the GLPI API, 815 objects provisioned with 0 failures, and the four bugs I had to dig out are the reason I would trust the result.

## The goal

My previous lab ended with a working service desk: installed on a self-managed AlmaLinux box, hardened, Entra ID SSO, email-to-ticket, notifications leaving through a relay. One company, one queue. That is where most tool labs stop.

An MSP is a different problem. Four client companies share one instance and none of them can see each other's data, each one has its own business hours and its own contracted response times, and the internal escalation targets have to be tighter than the customer-facing ones or Tier 1 never escalates until it's already too late. On top of that, I wanted the whole thing built by script rather than by clicking, because a build you can re-run is a build you can reason about.

So: a fictional MSP called Modera IT Solutions, 4 fictional clients, and roughly 10 build scripts in Node 24 talking to GLPI's REST API.

## The build

The discipline that made this work is one rule: **probe before you build.** Every script has four modes, `--probe`, `--dry`, `--build`, `--verify`. The probe mode never writes anything. It reads the live instance, dumps the real field names and the real enum values for whatever I'm about to create, and I only write the build once I've seen what the object actually looks like on this box.

That sounds like overhead. It saved the lab. GLPI's API documentation does not cover the legacy surface at all, and nearly every assumption I carried in from the docs turned out to be wrong.

Every script is idempotent: match by name or key, create what's missing, update what differs, never delete. That's what let me iterate against a live instance for two weeks instead of tearing it down and rebuilding. Secrets come in through `node --env-file=.env.local`, so no credential ever appears in a script.

### Part A: two API surfaces, and you need both

GLPI 11 ships a modern API (v2.3, OAuth2 Bearer tokens) and keeps the legacy one (v1, session token). The v2.3 API is much nicer to write against. It's also incomplete.

Business rules, ticket templates, approvals, recurring tickets, cron tasks, forms, dashboards, and saved searches are all v1-legacy-only. Every v2.3 route for those objects 404s. So each script holds both a Bearer token and a session token and picks whichever surface actually exposes the object it needs.

```js
// Both, in every script. v2.3 for the object model, v1 for everything GLPI never ported.
const bearer  = await getOAuthToken(cfg);   // OAuth2 password grant -> /api.php/v2.3
const session = await initSession(cfg);     // Basic auth -> Session-Token -> /api.php/v1
```

One trap here worth its own line. GLPI 11 moved forms into core under a namespaced itemtype, `Glpi\Form\Form`. A raw backslash in the URL path returns 400. URL-encode it and the route works:

```
GET /api.php/v1/Glpi%5CForm%5CForm     # 200
GET /api.php/v1/Glpi\Form\Form         # 400
```

### Part B: the entity tree and 815 objects

Entities are GLPI's multi-tenancy primitive, so the tenancy model is a tree: root, then `Internal` for the MSP's own staff, then `Clients` with the 4 client companies underneath. Data does not cross entity boundaries, which is the whole contract an MSP is selling.

Then the fleet. 210 users plus computers, monitors, network gear, printers, phones, software, and 6 contracts. 815 objects total, 0 failures, all of it provisioned through v2.3 in batches with the reconciliation logic above.

### Part C: the service model

This is the part that makes it an MSP rather than four ticket queues in a trench coat.

- **16 SLM containers** (each client x P1 through P4) holding **32 SLA rows**, a time-to-own and a time-to-resolve for each priority. Every SLA runs on that client's own business calendar, so a P3 raised at 4:55pm against a 9-to-5 client does not burn its clock overnight. P1 carries no calendar at all, because a Sev 1 at 2am is still a Sev 1.
- **4 OLAs**, one per client, on P2. These are the internal Tier 1 to Tier 2 escalation targets, and they land hours ahead of the customer-facing SLA deadline. That gap is the point of an OLA.
- **A 33-node ITIL category tree** (23 leaves), each leaf routed to a technician group.
- **16 business rules**: entity plus priority in, the right client's SLA pair out.
- **6 approval rules** sending spend and access categories to a Tier 2 approver group.
- **16 recurring tickets**: weekly backup check, monthly patch review, monthly license true-up, quarterly firewall review, times 4 clients.
- **A knowledge base** (6 categories, 14 articles) and a **service catalog** (2 form categories, 3 intake forms), both published to the self-service portal, plus a CSAT survey policy.

### Part D: reporting, and a history to report on

A dashboard with 16 cards and 12 saved searches. One dashboard, not four: dashboard cards render in the **active entity context**, so a single dashboard shows each client their own numbers when they're scoped into their own entity. Four copies would be four things to maintain and one thing to get out of sync.

To have anything to report on, I seeded 120 backdated tickets: 89 solved or closed, 240 team member assignments, 115 followups, a solution on every closed ticket, and 77 satisfaction responses. Synthetic, and that matters later.

## What broke and how I fixed it

### The saved-search wall: `["ERROR_GLPI_ADD",""]`

All 12 saved searches failed to create. HTTP 400, and the body was this:

```json
["ERROR_GLPI_ADD",""]
```

An empty message. The dashboard and all 16 of its cards had created fine in the same run against the same session, so auth, session, and API surface were all good. It was something about this object.

I had 4 hypotheses: a missing right, a missing owner id, an entity-scoping rule, or a bad constant. Guessing and retrying twelve times against a live instance is how you spend an afternoon learning nothing, so I wrote a bisect probe instead: an 8-variant create matrix walking from the most minimal payload I could construct up to exactly the one that had failed, force-purging every row it managed to create.

Every single variant failed. Including the minimal one:

```json
{ "name": "probe-01", "type": 1, "itemtype": "Ticket", "query": "criteria[0][field]=12&criteria[0][searchtype]=equals&criteria[0][value]=6..." }
```

That all-fail result looks like a wasted experiment. It was the answer. If a payload containing almost nothing still gets rejected, then nothing I was **sending** was poisoning it. The guilty field had to be one I was **not** sending.

And the empty error string was the fingerprint. GLPI's validation failures carry text: which field, what was wrong with it. An empty message means the object bailed out before it ever looked at my data.

It wanted a `url`. I had been sending `query`. GLPI's SavedSearch takes the actual browser URL with the criteria in its query string, runs `parse_url()` on it, and rebuilds the `query` and `path` columns itself. `query` is a **derived column**. I had been handing it the finished cake and never the ingredients.

```js
// Wrong: query is derived. GLPI writes it, you don't.
{ name, type: 1, itemtype: 'Ticket', query: 'criteria[0][field]=12&...' }

// Right: hand it the URL and let it parse.
{
  name, type: 1, itemtype: 'Ticket',
  url: '/front/ticket.php?criteria[0][field]=12&criteria[0][searchtype]=equals&criteria[0][value]=notold',
  users_id: MY_ID,      // GLPI will NOT backfill this from the session
  is_private: 0,        // defaults to 1
  is_recursive: 1       // defaults to 0
}
```

Every shape succeeded on the first try after that.

The probe caught two more things that would have shipped silently. On an API create, GLPI does not backfill `users_id` from the session. It lands as 0, owned by nobody, and a private search owned by nobody is invisible to everyone including the person who created it. And `is_private` defaults to 1 while `is_recursive` defaults to 0, which is exactly backwards from what a shared MSP report needs.

**The lesson: an empty error message is itself a clue.** It means the code bailed before validation ran, so stop staring at the fields you sent and start asking which one you didn't.

### The searchtype trap: the API answers, it just answers wrong

With the searches finally creating, I wrote a `--counts` mode to check them. Four came back wrong. The per-client open-ticket queues read **2 / 4 / 0 / 6**. The truth, counted off the ticket rows, was **16 / 3 / 4 / 8**.

I blamed the entity field. For two full rounds of investigation, I was wrong.

The entity criteria was perfect. `entity equals 3` returns 52, which is exactly that client's true ticket total. The bug was in the other half of the criteria, the half I hadn't questioned: `status lessthan 5`, my clever way of saying "not yet solved."

GLPI's status field is an internal `specific` datatype, not a plain integer. A numeric comparator on it is meaningless. But the API does not reject it. It does not warn. **It returns a different number and lets you believe it.** `status lessthan 5` came back with 12 where the truth was 31.

That impeached a second search by the same reasoning: "Low CSAT," which used `satisfaction lessthan 3`. And here is where I made myself do the annoying thing. I could have assumed the analogy held, that `lessthan` is broken so Low CSAT must be broken too. But satisfaction is a genuine number field where status is not, so the analogy might not hold at all. Reasoning about it would have been faster. I tested it.

```
satisfaction lessthan 3          -> 4     (true count of 1- and 2-star ratings: 8)
status notequals 5 AND notequals 6 -> 0     (my own proposed fix, at one point)
status equals "notold"           -> 31    (correct, in a single criterion)
```

Broken there too, and the count was off by half. The `notequals` pair is worse: two `notequals` on the same field annihilate each other and return 0 for everything. That "fix" would have shipped 4 saved searches that silently matched nothing, on a dashboard, forever.

What works is `equals`, OR-chains of `equals`, and GLPI's own meta-status keywords. `status equals "notold"` is exactly right and it's what the UI itself emits when you filter for "not solved." I found it by opening the UI, running the filter, and reading the URL it produced. Asking what the tool does beats asking what seems reasonable.

And my diagnostic tool lied too, which stung. The `--counts` mode had its own hand-rolled criteria serializer that hardcoded the `AND` link, so it turned the CSAT OR-chain into `satisfaction=1 AND satisfaction=2` and reported 0 for a saved search that was, by then, actually correct. Same class of bug, in the thing I was using to find the bug. One serializer, one source of truth, and the build script and the checker both call it now.

**The lesson, and it's the one I'd put on a wall: every number I took from the search API was wrong, and every number I read off the ticket rows was right.** Ground truth comes from the data. The query layer is the thing being tested, not the thing you test with.

### The automation that was never running

Phase 6 was supposed to be a formality. Turn on GLPI's automatic actions, move on.

The probe found something else. GLPI runs cron tasks in one of two modes, internal (fires on web page loads) or external (needs a real system cron). I compared `lastrun` timestamps across both groups:

```
internal tasks: 19 of 19 had run at some point
external tasks:  0 of 12 had EVER run
```

There was no system cron on the box at all. The 16 recurring tickets I had carefully built in Phase 4.8 were never going to fire, and neither was anything else on that external list, and the UI shows you all of it sitting there looking enabled.

Installing the cron turned up a documentation trap immediately: `bin/console glpi:cron` does not exist in GLPI 11. The entrypoint is `front/cron.php`.

And the cron has to run as the web user, or it poisons the ownership of GLPI's own working directory the first time it writes there. Determining that user took some care, because the obvious check lies:

```bash
ps -C php-fpm -o user=                   # says root. That's the FPM master, not the workers.
stat -c '%U' /var/www/glpi/files/_cron   # the web user. This is the authoritative answer.
```

`ps` reports `root` because the FPM master process runs as root and forks workers under the pool user. Had I trusted it, I would have run cron as root and broken the directory GLPI writes into. The files GLPI already writes tell you who writes them.

Two more things from the same probe. The **approval-reminder task ships disabled**, which meant my 6 approval rules had been creating approval requests that nobody would ever be reminded to action. And a naming trap: the task that spawns recurring tickets is not named anything you'd guess, and one task name, `createinquest`, exists **twice under two different itemtypes**. A name-only lookup silently collapses them and flips the wrong one. I matched on name plus itemtype.

Then I made myself verify it properly. After the change, 2 tasks still showed a stale `lastrun`, and it would have been easy to call that a rounding error. I refused to close the phase until a full cron cycle had elapsed and I watched the timestamps actually advance.

The real proof came later and I did not have to be there for it. The weekly backup check was scheduled to spawn on 2026-07-13 at 09:00. It spawned on 2026-07-13 at 09:00: 4 tickets, one in each client entity, each one carrying its template's checklist, each one routed to Tier 1 by its category, and each one sending its notification out through the mail relay. That last part is the previous lab's work carrying this lab's automation, which I did not plan and enjoyed more than I expected. A timestamp advancing tells you a task ran. A ticket appearing in four tenants at nine in the morning while you are asleep tells you the system works.

### The OLA that never attached

This is the best catch in the lab and I found it by accident.

The reporting layer had one search that always returned zero: "OLA breached." Easy to shrug at. Zero breaches is good news. And that is exactly what makes it dangerous, because an empty report on a dashboard reads as "no breaches" when it might mean "no instrumentation," and those look identical from the outside.

So I went and counted off the tickets instead of trusting the report. All 4 OLAs existed, configured correctly. They were attached to **0 of 120 tickets.**

The business rules I wrote back in Phase 4.6 assigned the two SLA fields and nothing else. Nothing anywhere in the system ever set the OLA field on a ticket. Which means the "is this OLA breached" flag was pinned to false by construction, the report could never return a row no matter what happened on the service desk, and the OLA escalation cron task I had so carefully enabled in Phase 6 had been running on schedule with nothing to escalate since the day I turned it on.

Three separate things I built. Each one correct in isolation. The chain between them was broken, and nothing in the UI would ever have told me, because every individual screen showed a green, valid, well-formed object. It took building the report to expose it.

The fix was one action added to the 4 P2 rules. And it surfaced one last trap on the way out: the OLA record ids are not sequential per client. They came back **1, 3, 2, 4**. The name-matched lookup I'd already been using quietly saved me from attaching client B's escalation target to client C's tickets. Positional indexing would have "worked," produced no error, and been wrong.

Verified by raising a fresh high-priority ticket in a client entity and watching all 3 fields land: SLA time-to-own, SLA time-to-resolve, and the internal OLA, auto-attached, with the OLA target sitting hours ahead of the customer-facing deadline. Tier 1 now gets pushed to escalate before the SLA is at risk, which is the entire reason an OLA exists.

### Smaller traps, one line each

- **A default ticket template locked the Category field on every new-ticket form, instance-wide.** GLPI's root entity ships pointing at template id 1, and a template I hand-built happened to land on that id with Category marked read-only. Every client entity inherits the root default, so one stray id turned a required field grey across all 4 tenants.
- **Closed tickets are locked.** The seeder couldn't add actors or solutions after closing a ticket. So it creates each ticket open, wires up requester, assignee, followups, and solution, and only then backdates it into its final status.
- **Recurring-ticket periodicity has two encodings.** Day and week periods store as integer seconds. Month and year periods store as strings (`"1MONTH"`). GLPI stores verbatim whatever you post it, so there's no guessing your way in. I built one by hand in the UI and read the encoding back off it.
- **The forms wall.** GLPI 11's form builder objects aren't exposed through the flat collection endpoints, so the question-and-destination graph genuinely cannot be scripted. I scripted the layer that is reachable (service-catalog categories, form metadata) and built the rest in the UI. Knowing where the API stops is part of the job.

## What the numbers actually mean

Two of the reports return numbers that need saying out loud, because a portfolio piece that quietly rounds off its own results isn't worth reading.

**"SLA breached (time to own)" returns 107 of 120 tickets. That's 89%, and it is a fact about my seeder, not about a service desk.** The seeded first-response timestamps simply exceed the tight time-to-own targets I set. My first theory was that the tickets had never been taken into account at all, so the clock was running against nothing. I was wrong, and I only know that because I went and read the field: all 120 carry a real take-into-account time. They were picked up. They were picked up late. The report is correct. The data underneath it is synthetic. An 89% breach rate is what happens when you invent 120 tickets without checking them against SLA targets you invented separately.

**"Awaiting approval" returns 0, and 0 is the correct answer.** Business rules fire on ticket creation or update, and the seeded history was written straight into the system, so the approval rules never had a chance to run against it. It'll populate on the first real request that hits a spend or access category. Knowing *why* zero is right is the difference between a working report and a broken one you haven't noticed yet, which, as the OLA bug proved, is not a hypothetical distinction.

## What I would do differently in production

**Make it declarative.** The build scripts are idempotent, but idempotent is not the same as version-controlled infrastructure. In production I'd drive the whole thing from a declarative spec (desired entities, SLAs, rules) with a plan/apply loop and a state file, so drift is visible and reviewable instead of discovered.

**Scope the API user down.** It's a Super-Admin, because the legacy surface demands it. That's far too much standing privilege for automation. I'd cut a dedicated profile limited to exactly the itemtypes the scripts touch.

**Get a test instance.** Every one of these scripts ran against the live box. That's fine for a lab and wrong for anything real. The probe/dry/build/verify pattern was my substitute for a staging environment and it is not a good enough one.

**Give the reporting layer an alert path.** A breached SLA that only shows up on a dashboard nobody has open is not a control. It needs to reach a human who can act on it.

**Seed against the model, not beside it.** The 89% breach rate above is the direct cost of generating history without validating it against the SLA targets. Real seed data should be generated from the service model, so the reports it produces mean something.

## Evidence

![The proof that ran without me: the weekly backup check spawning on schedule at 09:00 on 2026-07-13, one ticket per client entity, each carrying its template checklist and routed to Tier 1 by category.](screenshots/glpi-msp-recurrent-spawn.png)

<sub><b>Fig 1.</b> <i>The proof that ran without me: the weekly backup check spawning on schedule at 09:00 on 2026-07-13, one ticket per client entity, each carrying its template checklist and routed to Tier 1 by category.</i></sub>

More screenshots for this lab (entity tree, SLA lists, the saved-search bisect, cron timestamps before and after) are being captured and will be added here.

## Takeaway

> I turned a single-tenant GLPI instance into a 4-client MSP with isolated entities, per-client SLAs on per-client calendars, internal OLA escalation, and a reporting layer, and I built all of it by script against an API whose legacy half is undocumented. 815 objects, 0 failures. The work I'd actually talk about in an interview is the debugging: an empty error message that turned out to name the field I wasn't sending, a search API that answered every query wrong without ever raising an error, a cron that had never once run, and an OLA that was attached to nothing because 3 correct components had a broken chain between them. Every one of those was invisible from the UI, and every one of them was found by checking the result against the underlying data instead of against the tool's own report of itself. Build it, then go verify it somewhere the tool isn't the one grading its own work.
