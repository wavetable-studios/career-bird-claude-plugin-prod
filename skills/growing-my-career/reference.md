# Growth and career fields

## Contents

- Growth profile
- Career roles
- Generated plans
- Cards and mentors
- Invitations and activity

## Growth profile

`career-bird:getMyGrowthProfile` takes optional `archivedSkills`. It returns `isSetUp`, `summary`, `careerGoals`, `targetRole`, `suggestedNextRole`, `skills[]`, `targetRoleSkills[]`, `hasSkillGapsPlan`, `hasTargetRolePlan`, and `skillGapsPlanOverlap`.

Each row in `skills[]` has two ids:

- `skillId`: the skill in the organization catalog. Use it for cards, mentors, and learning.
- `growthProfileSkillId`: the skill on this person's profile. Use it only to accept an invitation.

`career-bird:updateMyGrowthProfile` takes `summary`, `careerGoals`, and `targetRoleId`. Omit fields that should stay the same. `targetRoleId: null` clears the target role.

`career-bird:addGrowthProfileSkills` takes up to 50 `skillIds` from `career-bird:filterSkills`.

## Career roles

`career-bird:exploreCareerRoles` takes nothing, `familyId`, or `departmentId`. `levels[].roles[]` has `id`, `name`, `trackName`, and `skillMatchPercent`.

`career-bird:compareMyRole` takes `roleId`. It returns `currentRole`, `otherRole`, and `skillMatchPercent`. Match skills by `skillId` to see what is new.

## Generated plans

`career-bird:generateGrowthPlan` takes `basis`: `skillGaps` or `targetRole`. `requested: true` means the request was accepted, not that a plan exists. It fails when that kind of plan already exists, when another plan already covers the skills, or when no target role is set.

`career-bird:createDevelopmentPlanFromLearningResource` needs `learningResourceId`, `name`, `purpose`, `startDate`, and `endDate`. Optional `addCardIds` for cards that are not on a plan.

## Cards and mentors

`career-bird:draftDevelopmentCard` takes one to ten `skillIds` and optional `context`. It returns `title`, `description`, `type`, `suggestedGoal`, `skills`, and `learningResources`.

`career-bird:suggestMentors` takes up to 20 `skillIds`. Pass a mentor's `employeeId` as `profileId` in `people`, with role `MENTOR`.

`career-bird:createDevelopmentCard` and `career-bird:updateDevelopmentCard` are described in the reference for `managing-development-plans`.

## Invitations and activity

`career-bird:listDevelopmentCardInvitations` returns `card`, `role`, and `invitedByName`.

`career-bird:respondToDevelopmentCardInvitation` takes `cardId`, `accept`, and optional `growthProfileSkillIds` and `goalIds`.

`career-bird:getMyDevelopmentActivity` returns `accomplishments[]` and `activity[]`. Activity `type` is `COMMENT`, `GOAL_CONFIRMED`, `INVITATION_ACCEPTED`, `INVITATION`, or `REVIEW_REQUESTED`, with a `cardId` or `goalId` to open next.
