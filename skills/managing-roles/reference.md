# Role, track, and family fields

## Contents

- Roles
- Role content and skills
- Approval and publishing
- Tracks
- Families
- Reviewers
- Family suggestions
- Family editors

## Roles

`career-bird:filterJobs` lists roles. Filters include name search, job family, track, status, reviewer, and `jobFilter` (department via `groupId` / `groupIds`, level, whether a reviewer is set).

`career-bird:getRolesByIds` takes `ids`.

`career-bird:createJob` needs `name`, `prompt`, and either `jobFamilyId` or `jobTrackId`. It returns `workflowId`.

`career-bird:updateRole` edits the draft: `name`, `description`, `responsibilities`, `levelId`, `qualifications`, `successMetrics`, `requirements`. Omit fields that should stay the same.

`career-bird:deleteRoles` takes `roleIds`.

## Role content and skills

`career-bird:getRoleDetails` takes `roleId` and optional `version` (`current` or `draft`) or `versionId`. Asking for a draft fails when there is none. `requirements[]` lists each table's `options[]` and `dimensions[]`.

`career-bird:updateRole` nested fields:

- `responsibilities[]`: `name`, `description`
- `qualifications[]`: `category`, `name`, `description`
- `successMetrics[]`: `category` (`BUSINESS_OUTCOME_IMPACT`, `QUALITY_CRAFT`, `EXECUTION_RELIABILITY`, `COLLABORATION_INFLUENCE`, `LEARNING_GROWTH`), `name`, `description`
- `requirements[]`: `dimensionId`, `optionId`, optional `explanation`. Only the dimensions given change.

`career-bird:updateRoleSkills` takes `roles[]` of `roleId`, `set[]` (`skillId`, `requiredLevel`), and `removeSkillIds`. Levels are `FOUNDATIONAL`, `INTERMEDIATE`, `ADVANCED`, or `EXPERT`.

`career-bird:regenerateRoleSkills` takes `roleIds` and returns `workflowId` and `skippedRoleIds`. Roles on a track are skipped.

`career-bird:listRoleVersions` and `career-bird:discardRoleDraft` take `roleId`. `career-bird:returnRolesToReview` takes `roleIds`.

`career-bird:setRolesFamily` takes `familyId` and `roleIds`, and replaces the family each role is in.

## Approval and publishing

`career-bird:submitRolesForApproval` takes `roleIds` and marks those drafts as needing approval. It does not publish them.

`career-bird:approveRoles` takes `roleIds` for roles waiting for approval and publishes each draft as the current version.

`career-bird:publishRoles` takes `roleIds` and publishes drafts that are not waiting for approval.

## Tracks

`career-bird:filterJobTracks` lists tracks. `career-bird:getTracksByIds` takes `ids`. Response `roleIds` are the roles on the track.

`career-bird:createAndGenerateJobTrack` needs a name, family, at least one role, and `trackPlanOptions`. It starts generation.

`career-bird:updateTrack` needs `trackId`, `name`, and `jobFamilyId`. `moveRoles` also moves its roles to the new family.

`career-bird:deleteTrack` needs `trackId`.

`career-bird:getTrackMatrix` takes `trackId` and optional `version`. `roles[]` has `levelName`, `hasDraftChanges`, and `draftStatus`. `skills[]` has `requiredLevels[]` by `roleId`.

`career-bird:changeTrackRoles` takes `trackId` and one `change`:

- `{ type: "add", roleId, generateSkillLevels }`
- `{ type: "remove", roleId }`
- `{ type: "switch", roleId, newRoleId }`: `roleId` leaves and `newRoleId` takes its place

`career-bird:regenerateTrackSkills` takes `trackIds` and `progression` (`addAndRemoveByLevel`, `sameAtEveryLevel`). It returns `workflowId` and `skippedTrackIds`.

## Families

`career-bird:filterJobFamilies` lists families. `career-bird:getFamiliesByIds` takes `ids`.

`career-bird:createJobFamily` needs `name`. `career-bird:updateFamily` needs `familyId` and `name`. `career-bird:deleteFamily` needs `familyId`.

## Reviewers

`career-bird:assignRoleReviewers`: `roleIds` plus `reviewerProfileId`, or null to clear.

`career-bird:previewRoleReviewerAssignments` is read-only. `resolved` rows have a proposed reviewer. `unresolved` rows need a person chosen by the user. `reason` is `single_manager`, `lca`, `no_employees`, `no_managers`, or `no_common_ancestor`.

`career-bird:applyRoleReviewerAssignments` takes `assignments[]` of `reviewerProfileId` and `roleIds`.

## Family suggestions

`career-bird:listRolesMissingFamilies` lists roles with no family.

`career-bird:startRoleFamilySuggestions` returns `workflowId`. The id is stable per organization. Read it with `career-bird:getWorkflowStatuses`. The completed `result` has the suggestion artifact, role links, and existing family keys.

`career-bird:confirmRoleFamilyAssignments` assignments:

- Existing family: `{ roleId, target: { type: "existing", jobFamilyId } }`
- New family: `{ roleId, target: { type: "suggested", suggestedKey, name } }`

## Family editors

`career-bird:listFamilyEditors` takes `familyId` and returns `editors`, `organizationAdmins`, and `suggestedEditors`.

`career-bird:grantFamilyEditors` takes `grants[]` of `familyId` and `profileId`. `career-bird:revokeFamilyEditors` takes `familyId` and `profileIds`.
