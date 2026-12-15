# Development plan fields

## Contents

- Plans
- Cards
- Goals
- Group plans

## Plans

`career-bird:listDevelopmentPlans` takes optional `profileId`, `completed`, `type` (`PERSONAL`, `MANAGER`, `ORGANIZATION`), `pageNumber`, and `perPage` (max 50).

`career-bird:getDevelopmentPlan` takes `planId` and returns the plan plus card summaries.

`career-bird:createDevelopmentPlan` needs `name`, `startDate`, and `endDate`. Optional `purpose`, `profileId`, and `isDefault`. Dates are ISO dates such as `2026-06-01`.

`career-bird:updateDevelopmentPlan` takes `planId` and any of `name`, `purpose`, `startDate`, `endDate`, `completed`, `isDefault`, `selected`.

`career-bird:deleteDevelopmentPlan` takes `planId`.

## Cards

`career-bird:listDevelopmentCards` takes optional `profileId`, `planId`, `search`, and `status` (`NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`, `DUE_SOON`, `OVERDUE`). Search, due soon, and overdue apply to your own cards.

`career-bird:getDevelopmentCard` takes `cardId`.

`career-bird:createDevelopmentCard` needs `title`, `description`, `targetStartDate`, and `targetEndDate`. Optional `type` (`LEARNING`, `PRACTICE`, `ON_THE_JOB`), `status` (`NOT_STARTED`, `STARTED`, `IN_PROGRESS`, `ALMOST_DONE`, `COMPLETED`), `priority` (`LOW`, `NORMAL`, `HIGH`), and `planId`.

`career-bird:updateDevelopmentCard` takes `cardId` and any of those fields.

`career-bird:deleteDevelopmentCard` takes `cardId`.

## Goals

`career-bird:listDevelopmentPlanGoals` takes `scope` (`personal`, `team`, `organization`), optional `profileId` for personal goals, optional `search` for your own goals, `pageNumber`, and `perPage`.

`career-bird:createDevelopmentPlanGoal` needs `description`. Optional `scope`, `profileId`, `startDate`, and `endDate`.

`career-bird:updateDevelopmentPlanGoal` takes `goalId` and at least one of `description`, `startDate`, or `endDate`. Personal goals accept a description. Team and organization goals also accept dates.

`career-bird:deleteDevelopmentPlanGoal` takes `goalId`.

## Group plans

`career-bird:listGroupDevelopmentPlans` needs `audience`: `reports` or `organization`.

`career-bird:createGroupDevelopmentPlan` needs `audience`, `name`, `purpose`, `startDate`, and `endDate`. Optional `profileIds`. Organization plans can set `includeEntireOrganization`.

`career-bird:updateGroupDevelopmentPlan` takes `planId` and any of `name`, `purpose`, `startDate`, `endDate`.

`career-bird:deleteGroupDevelopmentPlan` takes `planId`.

`career-bird:assignGroupDevelopmentPlan` takes `planId` and `profileIds`. Organization plans can set `includeEntireOrganization`.

`career-bird:removeGroupDevelopmentPlanAssignees` takes `planId` and `profileIds`.

`career-bird:rollOutGroupDevelopmentPlan` takes `planId`.
