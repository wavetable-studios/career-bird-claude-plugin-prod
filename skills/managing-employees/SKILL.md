---
name: managing-employees
description: Creates, updates, and deactivates employees, emails invitations and invitation reminders, grants organization admin access to new employees, and lists employees by department, job family, role, level, or reporting line. Use when the user asks to add people, invite employees, remind invited users, see who reports to someone, or filter the employee directory.
---

# Managing employees

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Say **role** to the user. A tool argument named `roleId` is the role. Do not say "job".

Skill labels, if they come up: Role-based skills, Core skills, Leadership skills.

Field details: [reference.md](reference.md).

## Which tool

- Find people -> `career-bird:filterEmployees`
- Known ids -> `career-bird:getEmployeesByIds`
- Add people -> `career-bird:createEmployees`, then `career-bird:getWorkflowStatuses`
- Change name, title, role, manager, or status -> `career-bird:updateEmployee`
- Change department -> `career-bird:setEmployeeDepartment`
- Deactivate -> `career-bird:deactivateEmployees` (ask first)
- Never invited -> `career-bird:sendEmployeeInvitations` (ask first)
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
