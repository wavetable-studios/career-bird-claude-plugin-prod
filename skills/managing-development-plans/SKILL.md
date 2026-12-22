---
name: managing-development-plans
description: Creates, updates, and deletes development plans, development cards, and development plan goals, and creates group plans, assigns people, and rolls them out. Use when the user asks about development plans, growth plans, development cards, or goals. Not every organization has development plans or goals enabled.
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
- Create a goal -> `career-bird:createDevelopmentPlanGoal`
- Update a goal -> `career-bird:updateDevelopmentPlanGoal`
- Delete a goal -> `career-bird:deleteDevelopmentPlanGoal` (ask first)
- List group plans -> `career-bird:listGroupDevelopmentPlans`
- Create a group plan -> `career-bird:createGroupDevelopmentPlan`
- Update a group plan -> `career-bird:updateGroupDevelopmentPlan`
- Delete a group plan -> `career-bird:deleteGroupDevelopmentPlan` (ask first)
- Assign people -> `career-bird:assignGroupDevelopmentPlan`
- Remove people -> `career-bird:removeGroupDevelopmentPlanAssignees` (ask first)
- Roll out -> `career-bird:rollOutGroupDevelopmentPlan` (ask first)

Pass every id in one call. Omit fields that should stay the same.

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
- [ ] Show the plan name, dates, and who is assigned
- [ ] Wait for the user to agree
- [ ] career-bird:rollOutGroupDevelopmentPlan
```

Do not create the plan again when assignment fails. Do not roll out until the user agrees. Roll out copies the plan and its cards onto each assigned person, can notify them in Career Bird, and runs once. Deleting the group plan or removing a person after roll out also deletes their copy. People added after roll out receive a copy. Managers assign direct and indirect reports. Organization admins can assign anyone, or the whole organization with `includeEntireOrganization: true`.
