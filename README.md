# Career Bird

Connect Claude to your Career Bird account. This plugin connects to the Career Bird MCP server and
adds skills for your own career growth, employees, roles, job postings, the skill catalog, skill
surveys, job architecture, development plans, learning resources, and organization settings.

With write access, Claude can create, change, and delete Career Bird records, email invitations to
employees, and change who has access to your organization, including granting admin access. See
[What the tools can do](#what-the-tools-can-do).

## Get started

Add Career Bird from the Claude plugin directory, then connect the Career Bird server and sign in
with your Career Bird account when Claude asks. Choose read or write access in
[Career Bird](https://app.careerbird.ai/member/settings?tab=mcp).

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
- `inviteAllUninvitedEmployees` emails an invitation to every manager or employee who was never
  invited.
- `issueSkillSurveys` and `sendSkillSurveyReminders` can notify people in Career Bird and by email that
  they have a skill survey to fill in.
- `setManagerSurveyShared` can notify an employee, in Career Bird and by email, that their manager
  shared a survey about them.
- `returnRolesToReview` can notify reviewers, in Career Bird and by email, that a role is back in
  review.
- `setNightlyImport` can turn on a nightly import that emails the admins you choose.
- `nudgeEmployeeGrowthProfile` notifies a person inside Career Bird, at most once a day.
- `suggestLearningResource` and `rollOutGroupDevelopmentPlan` can notify the people you choose inside
  Career Bird.
- `assignRoleReviewers` and `applyRoleReviewerAssignments` can notify the reviewer, in Career Bird and
  by email, when a role is ready for review.
- `updateDevelopmentCard` can send a congratulations notification and email when it marks a person's
  first development card complete.

### Change who has access

- `createEmployees` adds people to your organization. It can make a new person an organization admin
  when `isAdmin` is true. Only an organization admin can do that.
- `setEmployeeAdminAccess` grants or removes organization admin and billing admin access.
- `sendEmployeeInvitations` and `inviteAllUninvitedEmployees` let the invited people sign in.
- `reactivateEmployees` lets deactivated people use Career Bird again.
- `deactivateEmployees` blocks people from using Career Bird. It does not delete their accounts.
- `updateEmployee` can change a person's status, which allows or blocks their access, and their
  manager, which changes who can see and manage them.
- `assignRoleReviewers` and `applyRoleReviewerAssignments` choose who can review a role.
- `grantFamilyEditors` and `revokeFamilyEditors` choose who can edit a job family and its roles.
- `updateSkillType` and `setSkillType` can change whether job family editors can edit a skill.
- `setOrganizationFeature` turns a Career Bird feature on or off for everyone or for chosen people.
- `startDataImport`, `submitDataImportDecisions`, and `setNightlyImport` can add, activate, and
  deactivate people, and change their managers, from imported data.

### Delete, remove, or merge

Most deleted records cannot be restored. `restoreRequirementTable` brings back a deleted requirement
table, and `reactivateEmployees` brings back a deactivated person.

- Roles, tracks, and job families: `deleteRoles`, `deleteTrack`, `deleteFamily`, `discardRoleDraft`.
- Generated content: `regenerateRoleSkills` and `regenerateTrackSkills` replace the skills on roles,
  `fillMissingRequirements` can replace answers in requirement drafts, and
  `reprocessUploadedJobDescription` writes a role again from its uploaded description, which replaces
  edits to it.
- Job postings, requirements, and uploaded descriptions: `deleteJobPosting`,
  `discardJobPostingDraft`, `deleteJobPostingTemplate`, `deleteRequirementTable`,
  `archiveUploadedJobDescription`.
- Departments and levels: `deleteDepartment`, `deleteOrganizationJobLevel`, `updateLevelDimensions`
  (can delete level expectations), and `replaceLevelingFramework`, which replaces every level.
- Skills: `deleteSkills`, `deleteSkillCategory` (also deletes its subcategories), and
  `deleteSkillSubCategory`, `deleteSkillType`, and `discardSkillDraft`.
- Skill versions: `publishSkillDraft` and `restoreSkillVersion` replace the current version of a skill,
  and `importSkills` publishes imported skills right away.
- Merging and splitting skills deletes or replaces the originals: `mergeSkills`,
  `mergeSkillCategories`, `mergeSkillSubCategories`, `splitSkillCategory`, `splitSkillSubCategory`.
- Development plans, cards, and goals: `deleteDevelopmentPlan`, `deleteDevelopmentCard`,
  `deleteDevelopmentPlanGoal`, `deleteDevelopmentCardComment`. `changeDevelopmentPlanCards` takes cards
  off a plan, and `respondToDevelopmentCardInvitation` takes you off a card when you decline.
- Group plans: `deleteGroupDevelopmentPlan` and `removeGroupDevelopmentPlanAssignees`. After roll out,
  these also delete the copies people received.
- Learning: `unsuggestLearningResource` takes back a suggestion, and `removeBlockedLearningDomain`
  unblocks a website. `setLearningProviderEnabled` and `addBlockedLearningDomain` can hide learning
  resources from everyone in your organization.
- Imports and reports: `cancelDataImport` stops an import, and `deleteContentReport` deletes a report
  you sent.

### Edit, move, or reassign

These replace the current values.

- People and departments: `updateEmployee`, `setEmployeeDepartment`, `assignRoleByTitle`,
  `updateDepartment`.
- Roles, tracks, and job families: `updateRole`, `submitRolesForApproval`, `approveRoles`,
  `publishRoles`, `updateTrack`, `updateFamily`, `assignRoleReviewers`,
  `applyRoleReviewerAssignments`, `updateRoleSkills`, `changeTrackRoles`, `setRolesFamily`.
- Job postings and requirements: `updateJobPostingDraft`, `publishJobPosting`,
  `updateJobPostingTemplate`, `updateRequirementTable`, `reorderRequirementTables`,
  `publishRequirementDrafts`, `updateUploadedJobDescription`.
- Skills: `updateSkill`, `updateSkillCategory`, `updateSkillSubCategory`, `moveSkills`,
  `moveSkillSubCategory`, `updateSkillLearningResources`, `reorderSkillTypes`, `updateCompetencyModel`,
  `updateEmergingSkillWatch`, `declineEmergingSkills`.
- Skill surveys: `rateSkillSurveySkills`, `completeSkillSurvey`.
- Development: `updateDevelopmentPlan`, `updateDevelopmentCard`, `updateDevelopmentPlanGoal`,
  `updateGroupDevelopmentPlan`, `setDevelopmentPlanGoalStatus`, `updateMyGrowthProfile`,
  `updateDevelopmentCardComment`.
- Learning: `updateMyLearningResource`, `setLearningProviderEnabled`.
- Organization: `updateOrganization`, `updateOrganizationJobLevel`, `updateNotificationSettings`
  (an admin can also change and lock settings for everyone).
- Your notifications and reports: `markMyNotificationsRead`, `updateContentReport`.

### Exchange data with other services

- `getRoleCompensation` can send a role's name and description to Salary.com to find matching pay data.
- `startDataImport` can read people from an HR system your organization already connected.
- `updateOrganization` sends a new organization name to the service that handles sign-in.

### Read public web pages

- `createLearningResource` can read the public web page at a URL you give it to fill in the details.

### Share content with other people

- Roles, skills, and learning resources you create or edit are stored in your organization's Career
  Bird account, where other people with access can see them.
- `approveRoles` and `publishRoles` make a role draft the current version other people in your
  organization see.
- `rollOutGroupDevelopmentPlan` copies a plan and its cards to every person assigned to it.
- `publishJobPosting` makes a job posting the current version in Career Bird.
- `exportEmployeesCsv` returns employee names, emails, and roles to Claude. Only an organization admin
  can use it.
- `reportContent` sends your report about a role, skill, or learning resource to Career Bird staff.
- No tool posts to social media or a public website.

### Payments

No tool makes a payment, buys anything, or changes your billing.

### Staying in control

- Keep the default read access if you only want Claude to look things up. The server then does not
  offer any tool that changes data.
- The skills tell Claude to ask you before it deletes, merges, deactivates, sends an invitation,
  changes admin access or features, imports people, rolls out a plan, approves a role, or publishes
  a role.
- Each tool is labeled as read-only or destructive, so Claude can ask for your permission first.

## Example prompts

- "Show me everyone in Finance who reports to Priya, including indirect reports."
- "Find duplicate skills in our catalog and suggest which ones to merge."
- "Draft a development plan for Jordan that starts in January, and show it to me before you save it."
- "Show me roles waiting for approval, and approve the ones I confirm."
- "What roles could I grow into, and which skills am I missing?"
- "Walk me through my skill survey."
- "Fill in the missing requirements for our warehouse roles, and let me review them before you publish."

## Skills

Each skill walks Claude through a task step by step: which tools to call, in what order, and when to
check with you.

For everyone:

- `growing-my-career` sets up your growth profile, explores next roles, writes plans and cards, finds
  mentors, and answers invitations.
- `running-skill-surveys` takes, sends, and shares skill surveys, reads skill gaps, and turns a finished
  survey into a growth plan.
- `managing-learning-resources` filters learning, updates progress, suggests resources, and manages
  providers and blocked domains.

For managers and admins:

- `managing-development-plans` creates, updates, and deletes development plans, cards, and goals,
  follows how a team is developing, and rolls group plans out to people.
- `managing-roles` creates, updates, submits, approves, publishes, and deletes roles, tracks, and
  families, and assigns reviewers and editors.
- `managing-role-content` works on job postings, requirement tables, pay data, and uploaded job
  descriptions.
- `managing-skills` creates, updates, publishes, imports, merges, and deletes skills and categories, and
  manages skill types, the competency model, and emerging skills.
- `managing-employees` creates, updates, deactivates, imports, and exports employees, emails
  invitations, and changes admin access.
- `managing-organization` shows dashboards and manages departments, levels, features, notifications, and
  organization details.

Shared:

- `use-career-bird` picks the right skill and the tools listed for this session.
- `explore-job-architecture` explains how families, tracks, roles, skills, and learning resources fit
  together.

## Privacy

Career Bird's [privacy policy](https://careerbird.ai/privacy-policy) describes how account data is
handled when you connect.

## Support

Email [support@careerbird.ai](mailto:support@careerbird.ai) or visit the
[help center](https://help.careerbird.ai).
