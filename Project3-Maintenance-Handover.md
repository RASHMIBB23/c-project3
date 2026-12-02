# Project 3: System Maintenance, Handover & Client Training Pack (ServiceNow)

Simulated client: Brightwave Technologies. This project closes out Projects 1 and 2: it hands the onboarding solution to the client and keeps it healthy.
Covers the job description items: ongoing system maintenance, escalation to leadership, client consulting, and end-user communication.
Status: TEMPLATE. Dates, owners and results are blank until you do the work. Only claim what you actually completed.

---

## 1. Escalation playbook

### Escalation matrix
| Level | Who | When to escalate | Response target |
|---|---|---|---|
| L1 | Consultant (you) | Config questions, routine defects, user how-to | Same business day |
| L2 | Senior consultant / solution lead | Defect not resolved in 1 day, design change needed | Within 4 business hours |
| L3 | Engagement lead | Scope change, client dispute, data/security risk, missed deadline | Immediately, then same day written note |
| L4 | Vendor support (ServiceNow Now Support) | Platform bug, outage, upgrade failure | Raise a case with logs and steps |

Severity guide: S1 = service down or data exposed; S2 = core step broken, workaround exists; S3 = minor defect; S4 = enhancement.

### Escalation template
- To / From / Date
- Issue (one line)
- Impact (who is affected, since when, severity)
- What I have tried
- Options (2 to 3)
- Recommendation
- Decision needed by (date/time)

### Three example escalations
1. **Scope creep:** the client asks for an HR-portal integration mid-build. Impact: timeline +1 week. Options: change request / defer to phase 2 / decline. Recommendation: raise a change request with an estimate.
2. **Blocker:** the client has not provided the list of approvers, so the flow cannot be finished. Impact: build stalled. Options: use a placeholder group / wait / escalate to the client sponsor. Recommendation: build with a group and escalate for the list by a stated date.
3. **Data risk:** testing shows personal data visible to fulfillers. Impact: privacy exposure. Options: hide fields / mask / remove. Recommendation: restrict to HR immediately and notify the engagement lead.

## 2. Ongoing maintenance plan

### Health-check checklist (run weekly or monthly)
| # | Check | Where to look | Pass? | Date | Notes |
|---|---|---|---|---|---|
| 1 | Flow executions: failures or errors | Flow Designer > Executions | | | |
| 2 | Email outbox: stuck or failed emails | System Mail > Outbox / Email Logs | | | |
| 3 | Open onboarding requests older than 7 days | Requests list filter | | | |
| 4 | Unassigned catalog tasks | Task list, assignment group empty | | | |
| 5 | Inactive manager / approver users | User table | | | |
| 6 | Group membership (IT Support, Facilities, HR) up to date | Groups | | | |
| 7 | Error log review | System Logs > Errors | | | |
| 8 | Scheduled jobs running | System Scheduler | | | |
| 9 | Update set / backup exported | Update Sets | | | |
| 10 | Release notes reviewed for upcoming upgrade | docs.servicenow.com | | | |

### Monthly maintenance calendar
| Week | Activity |
|---|---|
| Week 1 | Run full health check; review failed flows and emails |
| Week 2 | Review open requests and SLA misses; clean up stale tasks |
| Week 3 | Review users and groups (joiners/leavers); verify roles |
| Week 4 | Export update set backup; review release notes; plan any change requests |

Quarterly: review the build against the quality scorecard; re-run the regression suite from Project 2 before any upgrade.

### Knowledge base articles (write 3 to 5; examples)
Template: Title | Symptoms | Cause | Resolution | Related | Last reviewed.
1. **KB-001 Approval not received by the manager.** Cause: wrong or inactive manager on the request. Resolution: update manager, resend the approval.
2. **KB-002 Onboarding email not received.** Cause: notification inactive or email stuck in Outbox. Resolution: check the notification and the Outbox.
3. **KB-003 Facilities task missing.** Cause: Needs Building Access was No. Resolution: confirm the variable; add a task manually if needed.
4. **KB-004 HR cannot see the catalog item.** Cause: User Criteria / group membership. Resolution: add the user to the HR group.
5. **KB-005 Past start date error.** Cause: client script validation. Resolution: choose today or a later date.

## 3. Admin handover guide

Sections to complete for the client administrator:
1. Solution overview: what the catalog item, flow, groups and notifications do (reference Project 1).
2. Component list: catalog item name, flow name, notifications, UI policy, client script, User Criteria (all prefixed BW_).
3. How to change things safely: edit in a development instance, test, move by update set; never edit directly in production.
4. Common admin tasks: add a new approver group, change the laptop options, add a variable, deactivate the flow.
5. Support contacts and escalation matrix (section 1).
6. Known limitations and open follow-up actions (from the Project 1 scorecard and Project 2 defect register).
7. Handover sign-off: Name / Role / Date / Signature.

## 4. Client training

### End-user guide: "How to submit a new hire request" (HR)
1. Open the Service Portal and sign in.
2. Search "New Hire Onboarding" and open it.
3. Fill in name, department, job title, start date, manager and laptop type.
4. Tick "Needs Building Access" if a badge or desk is required, and add badge notes.
5. Click Submit and note the request number.
6. Track status under My Requests. You will be emailed when onboarding is complete or if it is rejected.

### Guide for managers: approving a request
Open the approval email or My Approvals, review the details, click Approve or Reject and add a comment if rejecting.

### Guide for IT / Facilities fulfillers
Open My Tasks or the group task queue, take ownership, complete the work, add work notes and close the task.

### Release notes: "What changed" (fill from your real changes)
| Version | Date | Change | Who is affected | Action needed |
|---|---|---|---|---|
| 1.0 | | Onboarding catalog item and flow released | HR, managers, IT, Facilities | Training |
| 1.1 | | [e.g. sensitive fields restricted to HR (CR-001)] | Fulfillers | None |
| 1.2 | | [e.g. approver mapped to the manager variable (CR-002)] | Managers | None |

### Training deck outline (8 slides)
1. Why the change (problems from the interview)
2. The new process (future-state map)
3. HR: submitting a request
4. Managers: approving
5. IT and Facilities: working tasks
6. Notifications you will receive
7. Where to get help (KB articles, escalation contacts)
8. Q&A and feedback

## 5. Final handover checklist
- [ ] Health-check checklist completed once
- [ ] Maintenance calendar agreed with the client
- [ ] 3 to 5 KB articles written
- [ ] Admin handover guide signed
- [ ] End-user guides sent
- [ ] Release notes issued
- [ ] Training session held (or deck delivered)
- [ ] Open follow-ups logged with owners

## 6. Resume bullets (real numbers only)
- Created a maintenance and handover pack for a simulated ServiceNow client: health-check checklist, monthly maintenance calendar and [X] knowledge base articles.
- Wrote an escalation matrix and [3] example escalations (scope creep, blocker, data risk).
- Produced end-user guides, release notes and a training deck for HR, managers and fulfillers.

## 7. Interview points
1. How you decide when to escalate and to whom.
2. What a good escalation note contains.
3. Why changes go through a dev instance and update sets.
4. What you check in a ServiceNow health check.
5. How you communicate "what changed" to end users.
