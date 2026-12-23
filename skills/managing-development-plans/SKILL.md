---
name: managing-development-plans
description: Creates, updates, and deletes development plans, development cards, card comments, and development plan goals, follows how reports and teams are developing, launches draft growth plans, and creates group plans, assigns people, and rolls them out. Use when the user asks about development plans, development cards, goals, group plans, or how a person or team is developing. Not every organization has development plans or goals enabled.
---

# Managing development plans

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Check **Product features** in that resource. Development plans and development plan goals are part of the organization's Career Bird plan. When **Development plans** is not enabled, tell the user and stop. When **Development plan goals** is not enabled, skip goal tools. Goal tools are absent from the accessible tools list in that case.

Say **goal**. Do not say outcome.

Say **group development plan**. A group plan for people who report to you uses audience `reports`. A group plan for the whole organization uses audience `organization` and requires an organization admin.

Who can be changed:

- Your own plan, cards, and goals
- A direct or indirect report, when you are their manager
- Anyone in the organization, when you are an organization admin

For the user's own growth profile, next role, AI-written plan, or card invitations, follow `growing-my-career`.

Field details: [reference.md](reference.md).

## Which tool

- Your plans -> `career-bird:listDevelopmentPlans`
- Someone else's plans -> `career-bird:listDevelopmentPlans` with `profileId`
- One plan and its cards -> `career-bird:getDevelopmentPlan`
- Create a personal plan -> `career-bird:createDevelopmentPlan`
- Update a plan -> `career-bird:updateDevelopmentPlan`
- Delete a plan -> `career-bird:deleteDevelopmentPlan` (ask first)
- List cards -> `career-bird:listDevelopmentCards`
- One card -> `career-bird:getDevelopmentCard`
- Create a card -> `career-bird:createDevelopmentCard`
- Update a card -> `career-bird:updateDevelopmentCard`
- Delete a card -> `career-bird:deleteDevelopmentCard` (ask first)
- List goals -> `career-bird:listDevelopmentPlanGoals`
- Choose the active plan -> `career-bird:updateDevelopmentPlan` with `selected: true`
- Add, remove, or move cards between your plans -> `career-bird:changeDevelopmentPlanCards`
- Create a goal -> `career-bird:createDevelopmentPlanGoal`
- Update a goal -> `career-bird:updateDevelopmentPlanGoal`
- Submit, confirm, close, or reopen a goal -> `career-bird:setDevelopmentPlanGoalStatus` (ask before confirming)
- Delete a goal -> `career-bird:deleteDevelopmentPlanGoal` (ask first)
- List group plans -> `career-bird:listGroupDevelopmentPlans`
- Create a group plan -> `career-bird:createGroupDevelopmentPlan`
- Update a group plan -> `career-bird:updateGroupDevelopmentPlan`
- Delete a group plan -> `career-bird:deleteGroupDevelopmentPlan` (ask first)
- Assign people -> `career-bird:assignGroupDevelopmentPlan`
- Remove people -> `career-bird:removeGroupDevelopmentPlanAssignees` (ask first)
- Who is assigned and how far they are -> `career-bird:getGroupDevelopmentPlanProgress`
- Roll out -> `career-bird:rollOutGroupDevelopmentPlan` (ask first)

Pass every id in one call. Omit fields that should stay the same.

## Write a card

```
Card progress:
- [ ] career-bird:filterSkills -> skillIds
- [ ] career-bird:draftDevelopmentCard (forSomeoneElse true for another person) -> nothing is saved
- [ ] career-bird:listDevelopmentPlanGoals or career-bird:createDevelopmentPlanGoal -> goalIds, if goals are enabled
- [ ] Show the card, its dates, and who will be invited, and wait for the user to agree
- [ ] career-bird:createDevelopmentCard with profileId or planId
```

- Pass `profileId` for one person, or a group `planId` to put the card on a group plan. If that plan was rolled out, everyone on it gets the card.
- On `career-bird:updateDevelopmentCard`, `skillIds`, `goalIds`, `learningResourceIds`, and `people` each replace the whole list. Read the card with `career-bird:getDevelopmentCard` first and send back what stays.
- Only the person who created a personal card can change its skills and people. A card from a group plan allows only `status`.
- Comments -> `career-bird:addDevelopmentCardComment`, `career-bird:updateDevelopmentCardComment`, `career-bird:deleteDevelopmentCardComment` (ask first). A comment is posted under the user's name, so show the text first.

## Prepare for a one-on-one

1. `career-bird:getDirectReports`, or `career-bird:filterEmployees` to find the person.
2. `career-bird:getEmployeeDevelopmentHistory` with `profileId`: growth profile, plans, cards, goals, and skills.
3. `career-bird:listDevelopmentPlanGoals` with `scope` `reports` and `status` `READY_FOR_REVIEW`: goals waiting for the user.
4. Sum up progress, what is overdue, and what needs an answer. Offer a comment, a card, or a goal review.

## Confirm goals

```
Goal review progress:
- [ ] career-bird:listDevelopmentPlanGoals with scope reports and status READY_FOR_REVIEW
- [ ] Show each goal with the person's summary
- [ ] Ask for the decision and an optional review comment
- [ ] career-bird:setDevelopmentPlanGoalStatus with action confirm and review
```

A confirmation cannot be undone. No tool sends a goal back; if it is not done, suggest a card comment or a conversation. Use `close` and `reopen` for team and organization goals.

## See how a team is developing

1. `career-bird:getDevelopmentOverview` for totals. `scope` is `team`, or `organization` for an admin.
2. `career-bird:listEmployeeDevelopment` with `setupStatus` `NOT_SETUP` or `NO_ACTIVE_PLAN` finds people who need help.
3. `career-bird:nudgeEmployeeGrowthProfile` asks one person to fill in their profile (ask first, naming everyone). At most one a day each; `alreadySentToday` means nothing new was sent.
4. Organization admins also have `career-bird:listDevelopmentPlanResources` and `career-bird:listDevelopmentComments`.

## Launch a draft growth plan

A draft comes from `career-bird:draftGrowthPlanFromSurvey` (follow `running-skill-surveys`), or from a report who had a skill gaps plan written and is waiting for their manager.

1. `career-bird:listDevelopmentPlans` with `profileId`, and find the plan with status `DRAFT`.
2. `career-bird:getDevelopmentPlan` and show the cards. Adjust them if the user wants to.
3. Wait for the user to agree, then `career-bird:rollOutGroupDevelopmentPlan` with that `planId`. It becomes the person's active plan and deactivates their others.

## Plans, cards, and goals

`createDevelopmentPlan` makes a personal plan and selects it. Pass `profileId` for a report or, as an admin, anyone in the organization. Omit `profileId` for yourself.

You can update a plan you own, a plan you created, or any plan when you are an organization admin. You can delete a plan you created. The default plan cannot be deleted while it is the only plan.

A new card without `planId` joins your default plan. Pass a group plan id to add the card to that group plan. You can delete a card you created. A card linked to a confirmed goal cannot be deleted.

Personal goals use `scope: personal`. You can update and delete a personal goal you created. Team goals (`scope: team`) belong to a manager group plan, and a manager can update them. Organization goals (`scope: organization`) require an admin, and an admin can update them.

## Group plans

Copy this checklist when the user wants a group plan rolled out:

```
Rollout progress:
- [ ] career-bird:createGroupDevelopmentPlan
- [ ] If assignmentError is set, or people were requested and assignedCount is 0, call career-bird:assignGroupDevelopmentPlan with the returned planId
- [ ] career-bird:createDevelopmentCard with planId for each card (a plan without cards gives people nothing to do)
- [ ] career-bird:getDevelopmentPlan and career-bird:getGroupDevelopmentPlanProgress -> show the plan, its cards, and who is assigned
- [ ] Wait for the user to agree
- [ ] career-bird:rollOutGroupDevelopmentPlan
```

Do not create the plan again when assignment fails. Do not roll out until the user agrees. Roll out copies the plan and its cards onto each assigned person, can notify them in Career Bird, and runs once. Deleting the group plan or removing a person after roll out also deletes their copy. People added after roll out receive a copy. Managers assign direct and indirect reports. Organization admins can assign anyone, or the whole organization with `includeEntireOrganization: true`.

For an organization plan, `sendSkillSurvey` and `addSkillsToRoles` take effect at roll out: they send surveys and change people's roles. Say so when you ask. `addSkillsToRoles` needs `roleSectionName`.

After roll out, follow progress with `career-bird:getGroupDevelopmentPlanProgress` and `status` `BEHIND`. To see only the skills in the plan, send a survey with `planId` (follow `running-skill-surveys`).

To start from an existing plan, read it with `career-bird:getDevelopmentPlan` and `career-bird:getDevelopmentCard`, then create a new group plan and cards from what you read.
