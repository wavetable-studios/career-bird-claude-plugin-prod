# Role, track, and family fields

## Contents

- Roles
- Tracks
- Families
- Approval and publishing
- Reviewers
- Family suggestions

## Roles

`career-bird:filterJobs` lists roles. Filters include name search, job family, track, status, reviewer, and `jobFilter` (department via `groupId` / `groupIds`, level, whether a reviewer is set).

`career-bird:getRolesByIds` takes `ids`.

`career-bird:createJob` needs `name`, `prompt`, and either `jobFamilyId` or `jobTrackId`. It returns `workflowId`.

`career-bird:updateRole` edits the draft: `name`, `description`, `responsibilities`, `levelId`. Omit fields that should stay the same.

`career-bird:deleteRoles` takes `roleIds`.

## Approval and publishing

`career-bird:submitRolesForApproval` takes `roleIds` and marks those drafts as needing approval. It does not publish them.

`career-bird:approveRoles` takes `roleIds` for roles waiting for approval and publishes each draft as the current version.

`career-bird:publishRoles` takes `roleIds` and publishes drafts that are not waiting for approval.

## Tracks

`career-bird:filterJobTracks` lists tracks. `career-bird:getTracksByIds` takes `ids`. Response `roleIds` are the roles on the track.

`career-bird:createAndGenerateJobTrack` needs a name, family, at least one role, and `trackPlanOptions`. It starts generation.

`career-bird:updateTrack` needs `trackId`, `name`, and `jobFamilyId`.

`career-bird:deleteTrack` needs `trackId`.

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
