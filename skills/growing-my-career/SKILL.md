---
name: growing-my-career
description: Helps an employee with their own growth. Sets up a growth profile, explores and compares roles, sets a target role, has Career Bird write a growth plan, drafts development cards, finds mentors and learning, answers card invitations, and keeps goals and cards up to date. Use when the user asks about their own career, next role, promotion, skill gaps, growth profile, mentors, invitations, or what to work on next.
---

# Growing my career

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

This guide is for the signed-in person's own growth. For a report, a team, or a group plan, follow `managing-development-plans`.

Check **Product features**. When **Development plans** is not enabled, tell the user and stop. Exploring roles and setting a target role need the career explorer feature. Learning needs **Learning resources**, and goals need **Development plan goals**. Skip a step whose tools are not listed.

Say **role**, **target role**, and **goal**. Say **Role-based skills**, **Core skills**, and **Leadership skills**.

Field details: [reference.md](reference.md).

## Where do I stand?

Start here for an open question such as "how am I doing?" or "what should I work on?". Make these calls together:

- `career-bird:getMyGrowthProfile` -> summary, goals, target role, and your rating next to the expected level
- `career-bird:listDevelopmentCards` with `status` `IN_PROGRESS`, then `OVERDUE`
- `career-bird:getMyDevelopmentActivity` -> accomplishments and comments from the last 30 days
- `career-bird:listDevelopmentCardInvitations` -> invitations waiting for an answer

For what the current role involves, take `jobForkId` from `career-bird:getCurrentUser` and pass it as `roleId` to `career-bird:getRoleDetails`.

If ratings are missing, offer the self survey first (`running-skill-surveys`). A plan written without ratings has no gaps to work from.

## Set up a growth profile

When `isSetUp` is false:

```
Growth profile progress:
- [ ] Ask about their work and strengths, and what they want next
- [ ] Draft the summary and career goals, and show them
- [ ] career-bird:updateMyGrowthProfile with summary and careerGoals
- [ ] career-bird:getMyGrowthProfile -> the skills from their role are now listed
- [ ] career-bird:filterSkills, then career-bird:addGrowthProfileSkills for anything else they want to work on
```

Their manager and organization admins can read the summary and goals. Say so before saving.

## Find a next role

```
Next role progress:
- [ ] career-bird:exploreCareerRoles with no arguments -> job families and departments
- [ ] career-bird:exploreCareerRoles with one familyId or departmentId -> roles with skillMatchPercent
- [ ] career-bird:compareMyRole with roleId for the one to three roles that interest them
- [ ] Explain what is new: responsibilities, skills they lack, and higher required levels
- [ ] When they choose, career-bird:updateMyGrowthProfile with targetRoleId
```

`suggestedNextRole` from `career-bird:getMyGrowthProfile` is a good starting point. A high match is not a promise of a promotion. Setting a target role does not change their current role.

## Have Career Bird write a plan

`basis` is `skillGaps` for the current role or `targetRole` for the target role.

```
Growth plan progress:
- [ ] career-bird:getMyGrowthProfile
- [ ] skillGaps: hasSkillGapsPlan is false and skillGapsPlanOverlap is null
- [ ] targetRole: targetRole is set and hasTargetRolePlan is false
- [ ] Tell the user which plan will be written and what changes, and wait for them to agree
- [ ] career-bird:generateGrowthPlan with basis
- [ ] Poll career-bird:getMyGrowthProfile until hasSkillGapsPlan or hasTargetRolePlan is true
- [ ] career-bird:listDevelopmentPlans, then career-bird:getDevelopmentPlan -> show the cards
```

- There is no workflow id. Check every 20 to 30 seconds for a few minutes. If the flag stays false, there were probably no gaps; do not start it again.
- The new plan takes the place of the active plan and deactivates the user's other plans. They stay in `career-bird:listDevelopmentPlans`; `career-bird:updateDevelopmentPlan` with `selected: true` switches back.
- A skill gaps plan for someone who has a manager starts with status `DRAFT`. It waits for the manager to launch it with `career-bird:rollOutGroupDevelopmentPlan`. Tell the user that.
- When a plan of that kind exists, open it and offer to add cards to it.

## Add a card

```
Card progress:
- [ ] Pick one to three skills from getMyGrowthProfile (skillId, not growthProfileSkillId)
- [ ] career-bird:draftDevelopmentCard with skillIds and context -> nothing is saved
- [ ] career-bird:suggestMentors with the same skillIds, if they want a mentor
- [ ] Show the title, description, dates, learning, and anyone to invite
- [ ] Wait for the user to agree
- [ ] If they want the suggested goal, career-bird:createDevelopmentPlanGoal -> goal.id
- [ ] career-bird:createDevelopmentCard with skillIds, goalIds, learningResourceIds, and people
```

Pass the draft's `learningResources[].id` as `learningResourceIds`. People in `people` are invited in Career Bird, so name them when you ask. Without `planId` the card joins the default plan.

To start from a course instead, use `career-bird:filterLearningResources`, then `career-bird:createDevelopmentPlanFromLearningResource`. It makes a new active plan. To add the course to a card, read the card with `career-bird:getDevelopmentCard` and pass the full list to `career-bird:updateDevelopmentCard`.

## Answer an invitation

1. `career-bird:listDevelopmentCardInvitations`, and show who invited them, the `role`, and the card.
2. When the role is assignee, ask which of their skills the card is for. Take `growthProfileSkillId` values from `career-bird:getMyGrowthProfile`.
3. `career-bird:respondToDevelopmentCardInvitation` with `accept`, and `growthProfileSkillIds` for an assignee.

Ask before declining. It takes them off the card, and only the card's creator can invite them again.

## Keep it up to date

- Progress on a card -> `career-bird:updateDevelopmentCard` with `status`. When a card came from a group plan, only `status` can change.
- Reply to a comment -> `career-bird:getDevelopmentCard`, show the text, then `career-bird:addDevelopmentCardComment`. It is posted under their name.
- Finish a goal -> ask what they achieved, then `career-bird:setDevelopmentPlanGoalStatus` with `action: submit` and `summary`. Their manager confirms it. With no manager it is confirmed right away, which cannot be undone, so ask first. `withdraw` takes back a submitted goal.
- Learning progress -> `career-bird:updateMyLearningResource`
- Getting started steps -> `career-bird:getMyCareerChecklist`
