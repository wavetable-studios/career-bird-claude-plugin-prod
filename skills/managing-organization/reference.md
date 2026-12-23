# Organization fields

## Contents

- Dashboards and checklists
- Departments
- Levels
- Level dimensions
- Features
- Notifications
- Organization and content reports

## Dashboards and checklists

`career-bird:getOrganizationDashboard` takes no arguments. `metrics` covers employees, roles, skills, learning, and development plans. `waitingItems[]` has `action` and `waiting`. `limits` has `used` and `limit` for employees and roles.

`career-bird:getTeamDashboard` takes optional `directReportsOnly` and adds `skillInsights`.

`career-bird:getCompanySetupChecklist` takes no arguments. `career-bird:getMyCareerChecklist` takes optional `reviewedRoleDescription` and `reviewedCareerPaths`. Pass true only when the user says they read them.

## Departments

`career-bird:listDepartments` takes optional `nameSearch`.

`career-bird:createDepartment` takes `name` and optional `description` and `parentId`.

`career-bird:updateDepartment` takes `departmentId` and any of `name`, `description`, and `parentId`.

`career-bird:deleteDepartment` takes `departmentId`.

## Levels

`career-bird:getLevelingFramework` takes optional `jobFamilyId`. It returns `levels`, `organizationDimensions`, `jobFamilyDimensions`, and `jobFamiliesWithOwnDimensions`.

`career-bird:getOrganizationJobLevelsByOrganizationId` takes `organizationId` and returns the levels alone.

`career-bird:chooseLevelSystemForCurrentOrganization` and `career-bird:replaceLevelingFramework` take `levelSystemId` from `career-bird:getAllLevelSystems`.

`career-bird:createOrganizationJobLevelForCurrentOrg` needs `label`, `value`, `type` (`IC` or `MANAGER`), `description`, and `exampleJobTitles`.

`career-bird:updateOrganizationJobLevel` takes `id` and `updates`. `career-bird:deleteOrganizationJobLevel` takes `id`.

## Level dimensions

`career-bird:suggestLevelExpectations` takes `name` and optional `description` and `jobFamilyId`. It returns `description` and `values[]` (`levelId`, `value`), which fit straight into `career-bird:updateLevelDimensions`.

`career-bird:updateLevelDimensions` takes optional `jobFamilyId`, `dimensions[]` (`dimensionId`, `name`, `description`, `values[]`), `deleteDimensionIds`, and `dimensionOrder`. Anything left out stays the same.

## Features

`career-bird:setOrganizationFeature` takes `featureKey` and any of `availability`, `addEmployeeIds`, and `removeEmployeeIds`. The two lists need `selectedEmployees`.

## Notifications

`career-bird:listMyNotifications` takes optional `status` (`READ`, `UNREAD`), `category`, `startDate`, `endDate`, `pageNumber`, and `perPage`.

`career-bird:markMyNotificationsRead` takes `notificationIds` or `all`.

`career-bird:updateNotificationSettings` takes `scope` and `changes[]` of `type`, `channel` (`inApp`, `email`), `on`, and `locked` (organization scope only). Take `type` from `career-bird:getNotificationSettings`.

## Organization and content reports

`career-bird:updateOrganization` takes any of `name`, `description`, `companyUrl`, and `logoUrl`.

`career-bird:reportContent` takes `contentType` (`role`, `skill`, `learningResource`), `contentId`, `reason`, and `comment`. Reasons are `BROKEN_URL`, `COPYRIGHT`, `INAPPROPRIATE`, `INCOMPLETE`, `IRRELEVANT`, `MISLEADING`, `OTHER`, and `POOR_QUALITY`.

`career-bird:updateContentReport` takes `reportId` and `reason` or `comment`. `career-bird:deleteContentReport` takes `reportId`.
