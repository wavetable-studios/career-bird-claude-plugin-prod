# Career Bird

Connect Claude to your Career Bird account. This plugin connects to the Career Bird MCP server and
adds skills for employees, roles, the skill catalog, job architecture, development plans, and learning
resources.

With write access, Claude can create, change, and delete Career Bird records, email invitations to
employees, and change who has access to your organization, including granting admin access. See
[What the tools can do](#what-the-tools-can-do).

## Install

```bash
claude plugin marketplace add wavetable-studios/career-bird-claude-plugin-prod
claude plugin install career-bird@career-bird
```

## Connect

1. Start Claude Code and run `/mcp`.
2. Authenticate the Career Bird server when asked. Sign in with your Career Bird account.
3. In Career Bird, open [MCP settings](https://app.careerbird.ai/member/settings?tab=mcp) and choose
   your access level.

Read access is the default. Write access is required for tools that change data.

## What the tools can do

This plugin connects to one remote MCP server, `https://app.careerbird.ai/api/mcp`. With read access,
its tools only look things up. With write access, they can also create and edit Career Bird records
and take the actions below. The tools act as you: they cannot do anything your own Career Bird role
does not allow.

### Send email and notifications

- `sendEmployeeInvitations` emails people an invitation to join your organization in Career Bird.
- `resendEmployeeInvitations` emails the invitation again to people who have not accepted it.
- `createEmployees` emails an invitation to each new person when `sendInvitation` is true.
- `suggestLearningResource` and `rollOutGroupDevelopmentPlan` can notify the people you choose inside
  Career Bird.
- `assignRoleReviewers` and `applyRoleReviewerAssignments` can notify the reviewer, in Career Bird and
  by email, when a role is ready for review.
- `updateDevelopmentCard` can send a congratulations notification and email when it marks a person's
  first development card complete.

### Change who has access

- `createEmployees` adds people to your organization. It can make a new person an organization admin
  when `isAdmin` is true. Only an organization admin can do that.
- `sendEmployeeInvitations` lets the invited people sign in.
- `deactivateEmployees` blocks people from using Career Bird. It does not delete their accounts.
- `updateEmployee` can change a person's status, which allows or blocks their access, and their
  manager, which changes who can see and manage them.
- `assignRoleReviewers` and `applyRoleReviewerAssignments` choose who can review a role.

### Delete, remove, or merge

The plugin has no tool that restores a deleted record.

- Roles, tracks, and job families: `deleteRoles`, `deleteTrack`, `deleteFamily`.
- Skills: `deleteSkills`, `deleteSkillCategory` (also deletes its subcategories), and
  `deleteSkillSubCategory`.
- Merging and splitting skills deletes or replaces the originals: `mergeSkills`,
  `mergeSkillCategories`, `mergeSkillSubCategories`, `splitSkillCategory`, `splitSkillSubCategory`.
- Development plans, cards, and goals: `deleteDevelopmentPlan`, `deleteDevelopmentCard`,
  `deleteDevelopmentPlanGoal`.
- Group plans: `deleteGroupDevelopmentPlan` and `removeGroupDevelopmentPlanAssignees`. After roll out,
  these also delete the copies people received.
- Learning: `unsuggestLearningResource` takes back a suggestion, and `removeBlockedLearningDomain`
  unblocks a website. `setLearningProviderEnabled` and `addBlockedLearningDomain` can hide learning
  resources from everyone in your organization.

### Edit, move, or reassign

These replace the current values.

- People: `updateEmployee`, `setEmployeeDepartment`.
- Roles, tracks, and job families: `updateRole`, `submitRolesForApproval`, `approveRoles`,
  `publishRoles`, `updateTrack`, `updateFamily`, `assignRoleReviewers`,
  `applyRoleReviewerAssignments`.
- Skills: `updateSkill`, `updateSkillCategory`, `updateSkillSubCategory`, `moveSkills`,
  `moveSkillSubCategory`.
- Development: `updateDevelopmentPlan`, `updateDevelopmentCard`, `updateDevelopmentPlanGoal`,
  `updateGroupDevelopmentPlan`.
- Learning: `updateMyLearningResource`, `setLearningProviderEnabled`.

### Read public web pages

- `createLearningResource` can read the public web page at a URL you give it to fill in the details.

### Share content with other people

- Roles, skills, and learning resources you create or edit are stored in your organization's Career
  Bird account, where other people with access can see them.
- `approveRoles` and `publishRoles` make a role draft the current version other people in your
  organization see.
- `rollOutGroupDevelopmentPlan` copies a plan and its cards to every person assigned to it.
- No tool posts to social media or a public website.

### Payments

No tool makes a payment, buys anything, or changes your billing.

### Staying in control

- Keep the default read access if you only want Claude to look things up. The server then does not
  offer any tool that changes data.
- The skills tell Claude to ask you before it deletes, merges, deactivates, sends an invitation,
  grants admin access, rolls out a plan, approves a role, or publishes a role.
- Each tool is labeled as read-only or destructive, so Claude can ask for your permission first.

## Example prompts

- "Show me everyone in Finance who reports to Priya, including indirect reports."
- "Find duplicate skills in our catalog and suggest which ones to merge."
- "Draft a development plan for Jordan that starts in January, and show it to me before you save it."
- "Show me roles waiting for approval, and approve the ones I confirm."

## Skills

- `/career-bird:use-career-bird` calls the Career Bird tools listed for this session.
- `/career-bird:managing-employees` creates, updates, and deactivates employees, emails invitations, and
  can grant admin access to a new employee.
- `/career-bird:managing-roles` creates, updates, submits, approves, publishes, and deletes roles,
  tracks, and families, and assigns reviewers.
- `/career-bird:managing-skills` creates, updates, deletes, merges, and splits skills and categories in
  the organization skill catalog.
- `/career-bird:managing-development-plans` creates, updates, and deletes development plans, cards,
  goals, and group plans, and rolls group plans out to people.
- `/career-bird:managing-learning-resources` filters learning, updates progress, suggests resources,
  and manages providers and blocked domains.
- `/career-bird:explore-job-architecture` explains how families, tracks, roles, skills, and learning
  resources fit together.

## Privacy

Career Bird's [privacy policy](https://careerbird.ai/privacy-policy) describes how account data is
handled when you connect.

## Support

Email [support@careerbird.ai](mailto:support@careerbird.ai) or visit the
[help center](https://help.careerbird.ai).

## Update

```bash
claude plugin update career-bird@career-bird
```
