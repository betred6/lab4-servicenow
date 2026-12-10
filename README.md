# Lab 4 — ServiceNow ITSM

## Overview

I built a hands-on IT service management lab on a ServiceNow Personal Developer Instance (PDI `dev446907`, Brazil release): a full incident lifecycle ending in a closed incident (**INC0010001**), a "New Laptop Request" service catalogue item, a change request (**CHG0030001**) approved and scheduled, and two reports built as Data Visualizations. This is a hands-on lab, presented as a lab — the ticketing, catalogue, change, and reporting work at the centre of IT support and system administration roles.

## Business Problem

Requests made by email or hallway chat get lost. A ticketing system gives every incident, request, and change an owner, a status, and an approval trail — so work can be tracked, prioritised, and proven afterwards. This lab covers that loop end to end: an incident is worked and closed, a standard request is offered through the catalogue instead of ad-hoc messages, a change goes through approval before it is scheduled, and reports show the workload.

## Skills Demonstrated

- ServiceNow ITSM on a Personal Developer Instance
- Incident management — full lifecycle with work notes and resolution
- Service catalogue design (variables, mandatory fields)
- Change enablement with CAB approval
- Reporting with Data Visualizations

## Key Lessons Learned

- **Developer instances expire — log in weekly.** My original PDI (`dev408678`) was closed for inactivity and the work on it was lost. I rebuilt the whole lab on a fresh instance (`dev446907`). Keeping the instance alive is part of running the lab.
- **Rebuilding is faster the second time, and it proves the skill.** The rebuild reproduced the incident, catalogue item, change, and reports from scratch — the process was in my head, not just in the instance.
- **An incident is a lifecycle, not a note.** New → In Progress → Resolved → Closed, with work notes and resolution information at each stage, is what makes a ticket auditable.
- **Changes need approval before scheduling.** CHG0030001 went through CAB approval routing before it was scheduled — that gate is the point of change enablement.
- **Reports are only as good as their filters.** When a report looks wrong, check the filter conditions and date range before changing the report itself.

## Architecture

```mermaid
flowchart LR
    INC["Incident<br/>INC0010001 — Closed"] --> CAT["Catalogue item<br/>New Laptop Request"]
    CAT --> CHG["Change request<br/>CHG0030001 — Scheduled<br/>with approvals"]
    CHG --> REP["Reports<br/>2 Data Visualizations"]
```

![Lab 4 architecture diagram](lab4-servicenow-architecture-diagram.png)

Instance: ServiceNow Personal Developer Instance **`dev446907`** (Brazil release). The original instance, `dev408678`, closed for inactivity; this lab was rebuilt on `dev446907`.

## What I Built

| Item | Exact spec |
|---|---|
| Instance | PDI `dev446907`, Brazil release |
| Incident | **INC0010001** — worked through the full lifecycle and **closed** |
| Catalogue item | **New Laptop Request**, in the Laptops category, 4 variables |
| Change request | **CHG0030001** — approved through CAB routing and **scheduled** |
| Reports | 2 reports, built as **Data Visualizations** |

### Catalogue item variables — "New Laptop Request"

| Variable | Type | Mandatory |
|----------|------|-----------|
| Requester Name | Single-line text | Yes |
| Business Justification | Multi-line text | Yes |
| Required By Date | Date | No |
| Laptop Model Preference | Select box — MacBook Pro / Dell XPS 15 / Lenovo ThinkPad X1 | No |

### Reports

| Report | Table | Grouping |
|--------|-------|----------|
| Incident Volume by Priority | Incident | Grouped by Priority |
| Open Incidents by Agent | Incident | Grouped by Assigned to, stacked by Active |

Both reports were built as Data Visualizations on the rebuilt instance.

## Steps

1. **Incident lifecycle — INC0010001.** I worked the incident through each state with work notes and resolution information, ending closed:

   ```mermaid
   stateDiagram-v2
       [*] --> New
       New --> InProgress: Assigned & work started
       InProgress --> Resolved: Fix applied, resolution notes added
       Resolved --> Closed: Caller confirmed
       Closed --> [*]
   ```

2. **Service catalogue — "New Laptop Request."** I created the catalogue item in the Laptops category with the four variables above, making Requester Name and Business Justification mandatory so requests arrive with the information needed to act on them.
3. **Change request — CHG0030001.** I raised the change, routed approvals to CAB group members, and once approved, scheduled it:

   ```mermaid
   flowchart LR
       N["New"] --> A["Assess"] --> AU["Authorize<br/>CAB approval"] --> S["Scheduled"]
   ```

4. **Reports.** I built both reports as Data Visualizations: incident volume grouped by priority, and open incidents grouped by assigned agent.
5. **Rebuild.** After the original PDI `dev408678` closed for inactivity, I repeated the build on the fresh PDI `dev446907` (Brazil release) — incident, catalogue item, change, and reports.

## Verification

| Item | Verified state |
|---|---|
| Incident INC0010001 | Closed, after the full lifecycle |
| Catalogue item "New Laptop Request" | Present in the Laptops category with its 4 variables |
| Change CHG0030001 | Scheduled, with approvals completed |
| Reports | Both present as Data Visualizations |

No screenshots are included in this repo yet, so this README does not claim any.

## Decision Record

- **Mandatory Requester Name and Business Justification on the catalogue item.** A laptop request without a name and a reason cannot be approved or prioritised; optional date and model preference keep the form short without losing the essentials.
- **A select box for laptop model** (MacBook Pro / Dell XPS 15 / Lenovo ThinkPad X1) instead of free text, so requests map to standard hardware the team actually supports.
- **Normal change with CAB approval** rather than skipping straight to scheduling — the approval trail is what separates change enablement from just making changes.
- **Reports grouped by priority and by agent.** One view shows how urgent the workload is; the other shows who is carrying it.
- **Rebuilding on a fresh PDI instead of abandoning the lab** when the first instance expired — and logging in weekly from then on to keep it alive.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Ticket stuck and not moving | Wrong assignment group, state not advanced, or an approval still waiting on someone | Check the assignment group, the current state, and whether an approval is outstanding |
| User cannot see a catalogue item | Roles, group membership, or the item's availability rules | Check the user's roles and groups, then the item's availability criteria |
| Report looks wrong | Filter conditions or date range, not the report itself | Check the filters and date range before changing the report |
| Change cannot be scheduled | Approvals incomplete | Confirm CAB approvals are recorded before moving the change to Scheduled |
| Instance gone / cannot sign in | PDI closed for inactivity (this happened to `dev408678`) | Log in weekly to keep the PDI alive; if it closes, request a fresh instance and rebuild |

## Production Readiness / What I'd Do Differently

- **Add an SLA** to the incident table with a breach report, so response and resolution targets are measured, not assumed.
- **Automate assignment** with a Flow Designer flow that routes laptop requests to the hardware team.
- **Add a knowledge base article** for common fixes and link it to the incident, so the next occurrence is faster.
- **Keep the instance alive:** weekly sign-in is now part of my routine for this lab — losing `dev408678` taught that the hard way.
- In production, catalogue items, approvals, and reports sit behind real roles and groups, with change windows and freeze periods — the lab covers the mechanics, not the full governance.

## Cleanup

There is nothing to delete while the lab is active: the PDI is the lab. Keep signing in weekly so `dev446907` does not close for inactivity like `dev408678` did. If the instance is ever retired, this README and the diagram remain as the record of the build.

---

**Author:** Betredawit Arega · **Aligned with:** IT Support / Help Desk roles, ITIL® 4 Foundation
