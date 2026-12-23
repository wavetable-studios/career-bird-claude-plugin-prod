---
name: managing-role-content
description: Handles the content built around roles. Creates, edits, and publishes job postings and posting templates, sets up requirement tables and fills in missing requirement answers, reads salary benchmarks, and corrects or reprocesses uploaded job descriptions. Use when the user asks about job postings, posting templates, physical or other role requirements, role pay or salary ranges, or uploaded job description files.
---

# Managing role content

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Say **role** to the user. For the role itself (description, skills, reviewers, approval), follow `managing-roles`.

Get role ids from `career-bird:filterJobs`. Field details: [reference.md](reference.md).

Who can do this: anyone who can see a role can work on its postings. Making postings for several roles at once, templates, requirement tables, pay, and uploaded job descriptions need an organization admin.

## Create a job posting

A posting is filled in from the published role and a template. Publishing keeps it inside Career Bird. Nothing goes to a job board; the user copies the text there.

```
Job posting progress:
- [ ] career-bird:listJobPostings with roleId -> check for one that already exists
- [ ] career-bird:listJobPostingTemplates -> use the default unless the user picks another
- [ ] career-bird:createJobPostings with roles[] and templateId
- [ ] One role: use postingId. Several roles: poll career-bird:getWorkflowStatuses with workflowId, then career-bird:listJobPostings
- [ ] career-bird:getJobPosting -> show the sections
- [ ] career-bird:updateJobPostingDraft with only the sections that change
- [ ] Show the draft and wait for the user to agree
- [ ] career-bird:publishJobPosting
```

- Two postings for one role need different names. Pass `name`, for example with the location.
- Edit sections by `key` from `career-bird:getJobPosting`. Skip sections where `canEdit` is false and say they are locked.
- To put one section back, save its published `content` into the draft. To drop every edit, `career-bird:discardJobPostingDraft` (ask first).
- `career-bird:deleteJobPosting` (ask first) needs an organization admin and cannot be undone.

## Set up a posting template

1. `career-bird:listJobPostingTemplates`.
2. `career-bird:createJobPostingTemplate` with a name, or `career-bird:updateJobPostingTemplate` for an existing one.
3. When you update, send **every** section you want to keep, each with its `key`. A section left out is removed.
4. A `skills` section needs a `skillTypeId` from `career-bird:listSkillTypes`.
5. `career-bird:updateJobPostingTemplate` with `makeDefault: true` sets the default. The default cannot be deleted.

Ask before `career-bird:deleteJobPostingTemplate`. Existing postings do not change when a template changes.

## Fill in missing requirements

A requirement table is a grid of requirements (rows) and options (answers), such as "Lifting: Often". Every role in its job families shows it.

```
Requirements progress:
- [ ] career-bird:listRolesMissingRequirements with filters -> totalCount and missingCount per role
- [ ] Tell the user how many roles will change and wait for them to agree
- [ ] career-bird:fillMissingRequirements with the same filters -> workflowId
- [ ] Poll career-bird:getWorkflowStatuses until COMPLETED or FAILED
- [ ] career-bird:listRequirementDrafts, page by page -> show each changed answer
- [ ] Ask which roles to publish and which answers to change
- [ ] career-bird:publishRequirementDrafts, up to 10 roles per call
- [ ] Report publishedRoleIds and failedRoleIds
```

- Without filters, `career-bird:fillMissingRequirements` covers every role in the organization. Only one run happens at a time, and a call during a run returns that run, which may have other filters.
- When `hasOtherDraftChanges` is true, publishing also publishes the other edits in that draft. Point these roles out by name before asking.
- To correct an answer, pass `changedAnswers` with a `requirementId` from the draft and an `optionId` from `career-bird:listRequirementTables`.
- To set answers for one role by hand, follow `managing-roles` and use `career-bird:updateRole` with `requirements`.

## Set up requirement tables

- See tables -> `career-bird:listRequirementTables`
- Create -> `career-bird:createRequirementTable` with a `starter`, or with your own `options` and `categories`
- Change -> `career-bird:updateRequirementTable`. `options` and `categories` replace the saved lists. Read the table first and send back each item you keep **with its `id`**. An item without an `id` is new, and an item left out is deleted.
- Order -> `career-bird:reorderRequirementTables` with every table id
- Delete -> `career-bird:deleteRequirementTable` (ask first). It disappears from every role that shows it.
- Bring back -> `career-bird:listRequirementTables` with `deleted: true`, then `career-bird:restoreRequirementTable`

After adding a table or a requirement, offer to fill in the missing answers.

## Look up pay

1. `career-bird:listRoleCompensation` for ranges and averages. Roles without a benchmark are left out, so compare with `career-bird:filterJobs` before saying a role has no pay data.
2. `career-bird:getRoleCompensation` for one role: percentiles, company size, geography, and sources.

`career-bird:getRoleCompensation` writes a benchmark when there is none, and can send the role name and description to Salary.com. Tell the user before the first call for a role. These are market estimates, not what employees are paid.

## Correct an uploaded job description

Files are uploaded on the job descriptions page in Career Bird. No tool uploads one.

```
Uploaded description progress:
- [ ] career-bird:listUploadedJobDescriptions -> look for status ERROR or roleIds that are empty
- [ ] career-bird:getUploadedJobDescription -> details, requirement answers, processingError
- [ ] Small fixes: career-bird:updateUploadedJobDescription. The role does not change
- [ ] Read the file again: warn the user, wait for them to agree, then career-bird:reprocessUploadedJobDescription
- [ ] Poll career-bird:getWorkflowStatuses
- [ ] career-bird:getRoleDetails with version draft and a role id from roleIds
```

Reprocessing replaces edits to the details **and** the generated content of the role. Do not reprocess to apply a small fix: it overwrites the fix. To change the role itself, use `career-bird:updateRole`.

Reprocess and `career-bird:archiveUploadedJobDescription` (ask first, cannot be undone) work only when the status is `ACTIVE` or `ERROR`.
