---
name: running-skill-surveys
description: Runs skill surveys from start to finish. Walks a person through rating their own skills, helps a manager rate and share a survey about a report, sends surveys and reminders to a team, reads skill gaps, and turns a finished manager survey into a growth plan. Use when the user asks to take, send, answer, share, or check a skill survey, rate skills, or see skill gaps, proficiency, or how a team compares with its roles.
---

# Running skill surveys

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Check **Product features**. When **Skills intelligence** is not enabled, tell the user and stop. The survey tools are absent from the accessible tools list in that case.

How the pieces fit:

- A **self survey** is a person rating their own skills. A **manager survey** is their manager rating the same skills. A manager survey belongs to one self survey.
- The survey asks about the skills of the person's role. Someone without a role has nothing to rate, so give them a role first (follow `managing-employees`).
- The person does not see a manager survey until it is shared.

Never make up, guess, or suggest a rating as if it were the answer. Save only levels the user gave. Say Foundational, Intermediate, Advanced, and Expert to the user.

Field details: [reference.md](reference.md).

## Take your own survey

```
Self survey progress:
- [ ] career-bird:startMySkillSurvey -> survey.id (returns the unfinished survey if there is one)
- [ ] career-bird:getSkillSurvey with surveyId -> skills whose rating is null still need an answer
- [ ] Ask about a few skills at a time: show the question and the four level definitions
- [ ] career-bird:rateSkillSurveySkills with the levels the user chose, after each group
- [ ] Repeat until unratedSkillIds is empty
- [ ] If survey.completedAt is still null, career-bird:completeSkillSurvey
- [ ] career-bird:getSkillProgress -> show where the user is below, at, or above requiredLevel
```

Saving after each group means the user can stop and come back. Show `requiredLevel` only after the user has answered, so it does not steer the rating.

Next steps to offer: a plan for the gaps (`growing-my-career`) or learning for a skill (`managing-learning-resources`).

## Rate someone who reports to you

```
Manager survey progress:
- [ ] career-bird:listTeamSkillSurveys with status WAITING_FOR_MANAGER -> people whose self survey is done
- [ ] career-bird:startEmployeeSkillSurvey with employeeId -> survey.id
- [ ] career-bird:getSkillSurvey, then ask for ratings a few skills at a time
- [ ] career-bird:rateSkillSurveySkills until unratedSkillIds is empty
- [ ] If survey.completedAt is still null, career-bird:completeSkillSurvey
- [ ] career-bird:getSkillProgress with employeeId -> compare selfRating and managerRating
- [ ] Ask whether to share it, and wait for the user to agree
- [ ] career-bird:setManagerSurveyShared with shared true
```

Sharing can notify the employee in Career Bird and by email, and updates the levels on their growth profile. `shared: false` hides the survey again but does not take back an email.

If the person has not finished a self survey, say so before starting. The manager can still go first.

## Turn a manager survey into a growth plan

Needs a completed manager survey, a direct report, and **Development plans**.

```
Growth plan progress:
- [ ] career-bird:draftGrowthPlanFromSurvey with surveyId (the manager survey) and profileId
- [ ] Read status: started, no-gaps, already-exists, or overlap
- [ ] When started, wait, then call it again with the same ids until it returns already-exists with a planId
- [ ] career-bird:getDevelopmentPlan with planId -> show the cards
- [ ] Change cards with career-bird:updateDevelopmentCard if the user wants to
- [ ] Wait for the user to agree
- [ ] career-bird:rollOutGroupDevelopmentPlan with planId
```

- `no-gaps`: nothing is below what the role needs. Say so and stop.
- `overlap`: another plan already covers these skills. Show `message` and open the plan in `planId`.
- The employee cannot see the draft until roll out. Roll out makes it their active plan and deactivates their other plans.

## Send surveys to a team

```
Team survey progress:
- [ ] career-bird:listTeamSkillSurveys -> counts, and each person's status
- [ ] Leave out INCOMPLETE rows that have a latestSelfSurveyId; they already have a survey to finish
- [ ] Show who will get a survey and wait for the user to agree
- [ ] career-bird:issueSkillSurveys once, with every employeeId
- [ ] Report issuedCount and skippedCount
```

Each call to `career-bird:issueSkillSurveys` creates another survey for every person listed and can email them. Never repeat it to check on progress; use `career-bird:listTeamSkillSurveys`.

Pass `planId` to ask only about the skills in one group development plan. When `noApplicableSkills` is true, the plan has no skills to ask about.

## Remind managers

`career-bird:sendSkillSurveyReminders` emails the **managers** of the people listed, not the people themselves.

1. `career-bird:listTeamSkillSurveys` with `status` `WAITING_FOR_MANAGER`.
2. Leave out rows with a recent `managerReminderSentAt`.
3. Show the managers who will be emailed and wait for the user to agree.
4. `career-bird:sendSkillSurveyReminders` with the `employeeIds`.

No tool reminds a person about their own unfinished survey.

## Read the results

- One person against their role -> `career-bird:getSkillProgress`. No skills means no finished self survey, not that there are no gaps.
- Past surveys -> `career-bird:listSkillSurveys`, then `career-bird:getSkillSurvey`
- A team's biggest gaps (managers) -> `career-bird:getTeamDashboard`, then `career-bird:getTeamSkillGap` with a `skillName` from `skillInsights.topSkillGaps`
- Everyone's level for every skill -> `career-bird:getTeamSkillsMatrix`. Organization admins must pass at least one filter.
- Counts by level -> `career-bird:getProficiencyReport`. Start with no category, then pass a `skillCategoryId` from a row, then a `skillSubCategoryId`, to go deeper.
- Colleagues strong in a skill -> `career-bird:suggestMentors` with `skillIds`

`percentProficient` and gap counts cover only people who were rated. Say how many that is.
