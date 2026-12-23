# Development plan fields

## Contents

- Plans
- Cards
- Goals
- Group plans
- People and progress
- Comments and moving cards

## Plans

`career-bird:listDevelopmentPlans` takes optional `profileId`, `completed`, `type` (`PERSONAL`, `MANAGER`, `ORGANIZATION`), `pageNumber`, and `perPage` (max 50).

`career-bird:getDevelopmentPlan` takes `planId` and returns the plan plus card summaries.

`career-bird:createDevelopmentPlan` needs `name`, `startDate`, and `endDate`. Optional `purpose`, `profileId`, and `isDefault`. Dates are ISO dates such as `2026-06-01`.

`career-bird:updateDevelopmentPlan` takes `planId` and any of `name`, `purpose`, `startDate`, `endDate`, `completed`, `isDefault`, `selected`.

`career-bird:deleteDevelopmentPlan` takes `planId`.

## Cards

`career-bird:listDevelopmentCards` takes optional `scope` (`person`, `team`, `organization`), `profileId`, `planId`, `withoutPlan`, `search`, and `status` (`NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`, `DUE_SOON`, `OVERDUE`). `planId`, `withoutPlan`, search, due soon, and overdue apply to your own cards.

`career-bird:getDevelopmentCard` takes `cardId`.

`career-bird:createDevelopmentCard` needs `title`, `description`, `targetStartDate`, and `targetEndDate`. Optional `type` (`LEARNING`, `PRACTICE`, `ON_THE_JOB`), `status` (`NOT_STARTED`, `STARTED`, `IN_PROGRESS`, `ALMOST_DONE`, `COMPLETED`), `priority` (`LOW`, `NORMAL`, `HIGH`), `planId`, `profileId`, `skillIds`, `goalIds`, `learningResourceIds`, and `people` (`profileId` and `role` of `MENTOR` or `COLLABORATOR`).

`career-bird:updateDevelopmentCard` takes `cardId` and any of those fields except `planId` and `profileId`. Each list replaces the current one. A card that came from a group plan only allows `status`.

`career-bird:deleteDevelopmentCard` takes `cardId`.

## Goals

`career-bird:listDevelopmentPlanGoals` takes `scope` (`personal`, `reports`, `team`, `organization`), optional `status` (`OPEN`, `READY_FOR_REVIEW`, `CONFIRMED`, `CLOSED`), optional `profileId` for personal goals, optional `search` for your own goals, `pageNumber`, and `perPage`.

`career-bird:createDevelopmentPlanGoal` needs `description`. Optional `scope`, `profileId`, `startDate`, `endDate`, and `parentGoalIds`.

`career-bird:updateDevelopmentPlanGoal` takes `goalId` and at least one of `description`, `startDate`, `endDate`, or `parentGoalIds`. Personal goals accept a description. Team and organization goals also accept dates.

`career-bird:setDevelopmentPlanGoalStatus` takes `goalId` and `action`: `submit`, `withdraw`, `confirm`, `close`, or `reopen`. Optional `summary` with `submit` and `review` with `confirm`.

`career-bird:deleteDevelopmentPlanGoal` takes `goalId`.

## Group plans

`career-bird:listGroupDevelopmentPlans` needs `audience`: `reports` or `organization`.

`career-bird:createGroupDevelopmentPlan` needs `audience`, `name`, `purpose`, `startDate`, and `endDate`. Optional `profileIds`. Organization plans can set `includeEntireOrganization`, `sendSkillSurvey`, `addSkillsToRoles`, and `roleSectionName`.

`career-bird:updateGroupDevelopmentPlan` takes `planId` and any of `name`, `purpose`, `startDate`, `endDate`, `completed`.

`career-bird:deleteGroupDevelopmentPlan` takes `planId`.

`career-bird:assignGroupDevelopmentPlan` takes `planId` and `profileIds`. Organization plans can set `includeEntireOrganization`.

`career-bird:removeGroupDevelopmentPlanAssignees` takes `planId` and `profileIds`.

`career-bird:rollOutGroupDevelopmentPlan` takes `planId`.

`career-bird:getGroupDevelopmentPlanProgress` takes `planId` and optional `profileId`, `status` (`ALL`, `ON_TIME`, `BEHIND`, `COMPLETED`, `NOT_STARTED`), `pageNumber`, and `perPage`.

## People and progress

`career-bird:getDevelopmentOverview` takes optional `scope` (`team`, `organization`).

`career-bird:listEmployeeDevelopment` takes optional `scope`, `setupStatus` (`ALL`, `SETUP`, `NOT_SETUP`, `NO_ACTIVE_PLAN`), `activeStatus` (`ALL`, `ACTIVE`, `INACTIVE`), `directReportsOnly`, `managerId`, `departmentId`, and `familyId`.

`career-bird:getEmployeeDevelopmentHistory` and `career-bird:nudgeEmployeeGrowthProfile` take `profileId`.

`career-bird:listDevelopmentPlanResources` and `career-bird:listDevelopmentComments` take optional `search`, `startDate`, and `endDate`. Comments also take `profileId`.

## Comments and moving cards

`career-bird:addDevelopmentCardComment` takes `cardId` and `content`. `career-bird:updateDevelopmentCardComment` and `career-bird:deleteDevelopmentCardComment` also take `commentId` from `career-bird:getDevelopmentCard`.

`career-bird:changeDevelopmentPlanCards` takes `planId` and any of `addCardIds`, `removeCardIds`, and `move` (`cardIds`, `toPlanId`). It works on your own plans. Find cards to add with `career-bird:listDevelopmentCards` and `withoutPlan`.
