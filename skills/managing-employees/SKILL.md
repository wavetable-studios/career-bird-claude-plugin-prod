---
name: managing-employees
description: Creates, updates, deactivates, reactivates, imports, and exports employees, emails invitations, assigns roles by title, runs HR system imports, and changes admin access. Use when the user asks to add, import, or export people, invite employees, change someone's role, manager, or access, see who reports to someone, or filter the employee directory.
---

# Managing employees

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Say **role** to the user. A tool argument named `roleId` is the role. Do not say "job".

For departments, levels, features, notifications, dashboards, and organization settings, follow `managing-organization`.

Skill labels, if they come up: Role-based skills, Core skills, Leadership skills.

Field details: [reference.md](reference.md).

## Which tool

- Find people -> `career-bird:filterEmployees`
- Known ids -> `career-bird:getEmployeesByIds`
- Add people -> `career-bird:createEmployees`, then `career-bird:getWorkflowStatuses`
- Change name, title, role, manager, or status -> `career-bird:updateEmployee`
- Several departments, or none -> `career-bird:updateEmployee` with `departmentIds`
- Change department -> `career-bird:setEmployeeDepartment`
- Deactivate -> `career-bird:deactivateEmployees` (ask first)
- Reactivate -> `career-bird:reactivateEmployees` (ask first)
- Organization admin or billing admin access -> `career-bird:setEmployeeAdminAccess` (ask first)
- Give everyone with a title the same role -> `career-bird:listEmployeesByTitle`, `career-bird:assignRoleByTitle` (ask first)
- Export -> `career-bird:exportEmployeesCsv`
- Never invited -> `career-bird:sendEmployeeInvitations` (ask first)
- Everyone never invited -> `career-bird:inviteAllUninvitedEmployees` (ask first)
- Already invited -> `career-bird:resendEmployeeInvitations` (ask first)
- Direct reports -> `career-bird:getDirectReports`
- Direct and indirect reports -> `career-bird:getAllReports`

Pass every id in one call. Do not call a fetch tool once per person.

## Invite or remind

Copy this checklist:

```
Invite progress:
- [ ] Tell the user who will be emailed and wait for them to agree
- [ ] Status is not invited -> sendEmployeeInvitations
- [ ] Status is invited -> resendEmployeeInvitations
- [ ] Do not send both for the same person
```

`sendEmployeeInvitations` rejects anyone who is not uninvited. `resendEmployeeInvitations` rejects anyone who is not invited. Neither creates a new employee. Creating with `sendInvitation: true` invites during create; do not invite those ids again.

## Deactivate

Ask the user before `career-bird:deactivateEmployees`. Deactivate sets status to inactive, which blocks the person from using Career Bird. It does not delete the account. Ask before using `career-bird:updateEmployee` to change a status too.

## Create

1. Set `isAdmin` and `sendInvitation` to false unless the user asked for them. `isAdmin: true` makes the person an organization admin. `sendInvitation: true` emails them an invitation. Name each person who gets either one and wait for the user to agree.
2. Call `career-bird:createEmployees`.
3. Poll `career-bird:getWorkflowStatuses` with the returned workflow ids until each status is `COMPLETED` or `FAILED`.
4. Tell the user the result after the workflows finish. If `limitReached` is true, no one was added.

## Change access

`career-bird:setEmployeeAdminAccess` grants or removes organization admin or billing admin access. Organization admins can see and change everything.

1. Find the person with `career-bird:filterEmployees`. To review who has access now, pass `isOrganizationAdmin: true`.
2. Name the person and the access they gain or lose, and wait for the user to agree.
3. Pass only the flag that changes. Only a billing admin can change billing access.

`career-bird:reactivateEmployees` lets people use Career Bird again and counts toward the plan's employee limit. It sends no email.

## Give everyone with a title the same role

```
Title progress:
- [ ] career-bird:listEmployeesByTitle with every spelling of the title
- [ ] career-bird:filterJobs -> roleId
- [ ] Show who changes, and point out people who already have a different role
- [ ] Wait for the user to agree
- [ ] career-bird:assignRoleByTitle
```

It replaces the role each person has now, and future imports use the same match. For a few people, use `career-bird:updateEmployee` with `roleId` instead.

## Import people

An import overwrites matching employees and can activate or deactivate people. It sends no invitations.

```
Import progress:
- [ ] career-bird:listDataImports -> connected HR systems, and whether an import is already running
- [ ] Show the rows, or name the HR system, and wait for the user to agree
- [ ] career-bird:startDataImport with rows or connectionId -> import.id
- [ ] Poll career-bird:getDataImport until waitingForDecisionsOn is set or the status is final
- [ ] When it waits: show waitingRecords with each suggested match, and ask the user
- [ ] career-bird:submitDataImportDecisions with step set to waitingForDecisionsOn
- [ ] Repeat for departments, jobFamilies, roles, and employees
- [ ] career-bird:getDataImport with list employees, then the other lists -> report what changed
- [ ] Offer to invite the new people (Invite or remind)
```

- The final statuses are `COMPLETED`, `FAILED`, and `CANCELED`. Writing new roles takes a while, so check about once a minute.
- For each decision pass `existingId` to match, or leave it out to create a new record. `suggestedExistingId` is a suggestion: show the name it points to. Future imports reuse the choices.
- Send up to 500 decisions per call. `waitingCount` says how many are left, and the import continues at zero.
- `level` in a row must match an existing level by name. Check `career-bird:getLevelingFramework` first.
- `career-bird:cancelDataImport` (ask first) stops the import, keeps what it already changed, and cannot be resumed.
- For a large file, the import page in Career Bird is easier.

**Nightly import:** `career-bird:setNightlyImport` with a `connectionId` from `career-bird:listDataImports`. Explain the modes and wait for the user to choose: `manual` waits for a person, `exactName` matches equal names, and `ai` also matches similar names. The last two create whatever is left. Someone in `notifyEmployeeIds` must be an organization admin. `off` stops it.

## Export

`career-bird:exportEmployeesCsv` returns names and emails as CSV text. Filter to the people the user asked for, and do not paste the whole file into the chat unless they want it.
