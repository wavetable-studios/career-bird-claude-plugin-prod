# Role content fields

## Contents

- Job postings
- Posting templates
- Requirement tables
- Missing requirements
- Pay
- Uploaded job descriptions

## Job postings

`career-bird:listJobPostings` takes `roleId` for one role. An organization admin can omit it and use `search`, `departmentId`, `jobFamilyId`, `sortBy`, `sortDirection`, `pageNumber`, and `perPage`.

`career-bird:getJobPosting` takes `postingId`. It returns `posting`, `sections[]` (`key`, `title`, `content` as markdown, `canEdit`), and `draft`, which is null when nothing is unpublished.

`career-bird:createJobPostings` takes `roles[]` (`roleId`, optional `name` and `location`, up to 200) and optional `templateId`. One role returns `postingId`. Several return `workflowId`.

`career-bird:updateJobPostingDraft` takes `postingId` and any of `title`, `location`, and `sections[]` (`key`, `title`, `content`).

`career-bird:publishJobPosting`, `career-bird:discardJobPostingDraft`, and `career-bird:deleteJobPosting` take `postingId`.

## Posting templates

`career-bird:createJobPostingTemplate` takes `name` and optional `sections[]`. `career-bird:updateJobPostingTemplate` takes `templateId` and any of `name`, `sections`, and `makeDefault`. `career-bird:deleteJobPostingTemplate` takes `templateId`.

A section has `key`, `title`, `source`, `skillTypeId`, `fixedText`, and `editability`.

- `source`: `description`, `responsibilities`, `skills`, `education_certifications`, `requirement_tables`, or `fixed_text`
- `editability`: `locked`, `org_admin_only`, or `editable`

## Requirement tables

`career-bird:createRequirementTable` takes `name` and optional `description`, `jobFamilyIds`, `starter`, `options[]`, and `categories[]`. An empty `jobFamilyIds` applies the table to every job family. `starter` is `physical-requirements`, `environmental-requirements`, `yes-no-requirements`, or `start-from-scratch`.

`career-bird:updateRequirementTable` takes `tableId` and the same fields without `starter`. It fails when a role still uses an option or requirement you removed.

`options[]` items have `id`, `name`, and `description`. `categories[]` items have `id`, `name`, `description`, and `requirements[]` with the same three fields.

`career-bird:reorderRequirementTables` takes `tableIds`. `career-bird:deleteRequirementTable` and `career-bird:restoreRequirementTable` take `tableId`.

## Missing requirements

`career-bird:listRolesMissingRequirements` and `career-bird:fillMissingRequirements` take the same optional filters: `roleIds`, `search`, `jobFamilyIds`, `trackIds`, `departmentIds`, and `reviewerIds`.

`career-bird:listRequirementDrafts` takes `pageNumber`. Each role has `hasOtherDraftChanges` and `changes[]` with `requirementId`, `requirement`, `optionId`, `option`, and `previousOption`.

`career-bird:publishRequirementDrafts` takes one to ten `drafts[]` of `roleId` and optional `changedAnswers[]` (`requirementId`, `optionId`). `changedAnswers` can change only requirements listed in that role's `changes[]`.

## Pay

`career-bird:listRoleCompensation` takes optional `search`, `jobFamilyId`, `sortBy` (`roleName`, `level`, `medianSalary`, `minSalary`, `maxSalary`), `sortDirection`, `pageNumber`, and `perPage`.

`career-bird:getRoleCompensation` takes `roleId`.

## Uploaded job descriptions

`career-bird:listUploadedJobDescriptions` takes optional `search`, `status`, `roleGenerated` (`generated`, `not_generated`), `uploadedById`, `pageNumber`, and `perPage`. Status is `IMPORTED`, `PROCESSING`, `GENERATING_ROLE`, `ERROR`, `ACTIVE`, or `ARCHIVED`.

`career-bird:updateUploadedJobDescription` takes `jobDescriptionId` and any of `roleTitle`, `description`, `level`, `salaryMinUSD`, `salaryMaxUSD`, `responsibilities`, `skillNames`, `experienceAndEducation`, and `successMetrics`. Lists replace the saved lists.

`career-bird:getUploadedJobDescription`, `career-bird:reprocessUploadedJobDescription`, and `career-bird:archiveUploadedJobDescription` take `jobDescriptionId`.
