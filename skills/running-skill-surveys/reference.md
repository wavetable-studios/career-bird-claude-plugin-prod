# Skill survey fields

## Contents

- Levels and statuses
- One survey
- Team surveys
- Results
- Growth plan from a survey

## Levels and statuses

Ratings use `FOUNDATIONAL`, `INTERMEDIATE`, `ADVANCED`, or `EXPERT`.

Team status is `INCOMPLETE` (self survey not finished), `WAITING_FOR_MANAGER` (self survey done, manager survey not), or `COMPLETE`.

## One survey

`career-bird:listSkillSurveys` takes optional `employeeId`. Omit it for your own.

`career-bird:startMySkillSurvey` takes no arguments.

`career-bird:startEmployeeSkillSurvey` takes `employeeId` and optional `selfSurveyId`. Without it, the survey answers the person's newest self survey.

`career-bird:getSkillSurvey` takes `surveyId`. `survey` has `kind` (`self` or `manager`), `completedAt`, `sharedWithEmployee`, and `selfSurveyId`. `groups[].skills[]` has `skillId`, `question`, `levels[]`, `requiredLevel`, and `rating`.

`career-bird:rateSkillSurveySkills` takes `surveyId` and `ratings[]` of `skillId` and `level`. It returns `ratedCount` and `unratedSkillIds`. Use skill ids from `career-bird:getSkillSurvey`; any other id fails the whole call. Only the person filling in the survey can rate it.

`career-bird:completeSkillSurvey` takes `surveyId`. Every skill must be rated.

`career-bird:setManagerSurveyShared` takes `surveyId` and `shared`. The survey must be a completed manager survey.

## Team surveys

`career-bird:listTeamSkillSurveys` takes optional `managerId`, `directReportsOnly`, `departmentId`, `status`, `nameSearch`, `pageNumber`, and `perPage`. Rows have `employeeId`, `managerId`, `status`, `latestSelfSurveyId`, and `managerReminderSentAt`.

`career-bird:issueSkillSurveys` takes `employeeIds` and optional `planId`. It returns `issuedCount`, `skippedCount`, and `noApplicableSkills`.

`career-bird:sendSkillSurveyReminders` takes `employeeIds`. It returns `managerRemindersSent` and `skippedCount`.

## Results

`career-bird:getSkillProgress` takes optional `employeeId`. Each skill has `requiredLevel`, `selfRating`, `managerRating`, and `learningResourceCount`.

`career-bird:getTeamSkillsMatrix` and `career-bird:getProficiencyReport` take optional `managerId`, `directReportsOnly`, `departmentId`, `jobFamilyId`, `roleId`, `jobLevelId`, `status`, `nameSearch`, and `pageNumber`.

`career-bird:getProficiencyReport` also takes `skillCategoryId`, `skillSubCategoryId`, `sortColumn`, `sortDirection`, and `perPage`. It needs skill categories to be enabled. A family editor must pass the `jobFamilyId` of a family they edit.

`career-bird:getTeamSkillGap` takes `skillName` and optional `directReportsOnly`.

`career-bird:suggestMentors` takes up to 20 `skillIds`. Nobody is contacted.

## Growth plan from a survey

`career-bird:draftGrowthPlanFromSurvey` takes `surveyId` and `profileId`. It returns `status`, `planId`, and `message`. Calling it again while the draft is being written does not start a second one.
