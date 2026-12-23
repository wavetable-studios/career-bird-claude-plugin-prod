---
name: managing-organization
description: Sets up and looks after an organization in Career Bird. Shows dashboards and what needs attention, manages departments, levels, and what each level expects, turns features on or off for people, changes notification settings, organization details, and reports about content. Use when the user asks about departments, levels or a leveling framework, dashboards, setup steps, features, notifications, organization settings, or reporting wrong content.
---

# Managing the organization

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Most of this needs an organization admin. Managers have the team dashboard. Everyone has their own notifications, notification settings, and content reports.

For people, invitations, admin access, and data imports, follow `managing-employees`.

Field details: [reference.md](reference.md).

## What needs attention?

1. Admin -> `career-bird:getOrganizationDashboard`. Manager -> `career-bird:getTeamDashboard`.
2. Lead with `waitingItems`, then `limits`, then the counts.
3. Offer the next step for each item:

| Waiting                                         | Go to                        |
| ----------------------------------------------- | ---------------------------- |
| Roles to review, approve, or without a reviewer | `managing-roles`             |
| People to invite                                | `managing-employees`         |
| Skill surveys waiting                           | `running-skill-surveys`      |
| People without a development plan               | `managing-development-plans` |

For a new organization, `career-bird:getCompanySetupChecklist` lists the setup steps and which are done. `career-bird:getMyCareerChecklist` is the same for one employee.

## Departments

```
Department progress:
- [ ] career-bird:listDepartments -> ids, parentId, and employee counts
- [ ] Show the tree as it will be and wait for the user to agree
- [ ] career-bird:createDepartment for parents first, then use each returned id as parentId
- [ ] career-bird:updateDepartment to rename or move
- [ ] Move people: career-bird:updateEmployee with departmentIds, or career-bird:setEmployeeDepartment
- [ ] career-bird:deleteDepartment last (ask first)
```

To merge two departments, move the people out of one with `career-bird:filterEmployees` and `career-bird:setEmployeeDepartment`, then delete it. Deleting is permanent: people in it lose that department, and nested departments move up one level.

## Levels

Read the current state first: `career-bird:getLevelingFramework`.

**No levels yet:** `career-bird:getAllLevelSystems`, show the choices, then `career-bird:chooseLevelSystemForCurrentOrganization`.

**Change one level:** `career-bird:createOrganizationJobLevelForCurrentOrg`, `career-bird:updateOrganizationJobLevel`, or `career-bird:deleteOrganizationJobLevel` (ask first). `value` sets the order, lowest first. Roles at a deleted level lose their level. Count them with `career-bird:filterJobs` before asking.

**Change the whole framework:** prefer changing single levels. `career-bird:replaceLevelingFramework` permanently deletes every level and expectation, and **every role loses its level**. Say that, say how many roles have a level, and wait for a clear yes. Afterwards, set levels again with `career-bird:updateRole` and publish the roles.

## What each level expects

A dimension is a row such as Scope or Autonomy, with one expectation per level.

```
Dimension progress:
- [ ] career-bird:getLevelingFramework -> level ids and dimensions (pass jobFamilyId for one family)
- [ ] career-bird:suggestLevelExpectations with the dimension name -> a draft, nothing is saved
- [ ] Show it level by level and let the user edit
- [ ] Wait for the user to agree
- [ ] career-bird:updateLevelDimensions with dimensions[] (leave out dimensionId to add a new one)
```

Changes are live right away. `deleteDimensionIds`, or a `value` of null, deletes text that no tool restores, so ask first. Use the same `jobFamilyId` in every step.

## Features

```
Feature progress:
- [ ] career-bird:listOrganizationFeatures -> featureKey, availability, includedInPlan, canChangeHere
- [ ] Stop if includedInPlan or canChangeHere is false, and say why
- [ ] Tell the user who gains or loses the feature and wait for them to agree
- [ ] career-bird:setOrganizationFeature
```

`availability` is `everyone`, `selectedEmployees`, or `nobody`. Moving away from `selectedEmployees` clears the list of people, so note the names first. To add one person to the selected employees, pass only `addEmployeeIds`. Access to Claude and other AI connectors can be changed only in Career Bird.

## Notifications

- What is new -> `career-bird:listMyNotifications` with `status` `UNREAD`. Use `targetType` and `targetId` to open what each one is about.
- Mark read -> `career-bird:markMyNotificationsRead` with ids, or `all`. It cannot be undone, so only when the user asks.
- Your settings -> `career-bird:getNotificationSettings` with `scope` `mine`, then `career-bird:updateNotificationSettings`. A `locked` channel was set by an admin and cannot be changed.
- Settings for everyone (admin) -> the same tools with `scope` `organization`. Ask first: this changes the emails everyone gets. `locked: true` stops people from choosing for themselves.

## Organization details

`career-bird:getCurrentOrganization`, then `career-bird:updateOrganization` with the fields that change (ask first). Everyone sees the change. A logo must already be at a web address.

## Report wrong content

1. Find the id of the role, skill, or learning resource.
2. Show the reason and comment. Career Bird staff can read them and see who sent them.
3. `career-bird:reportContent`.
4. Later: `career-bird:listMyContentReports`, `career-bird:updateContentReport`, or `career-bird:deleteContentReport` (ask first).

A report does not change the content. If the user can edit it, offer to fix it instead.
