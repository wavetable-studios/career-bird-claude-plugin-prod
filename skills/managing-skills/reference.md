# Organization skill fields

## Contents

- Skills
- Categories
- Subcategories
- Move and merge
- Drafts and versions
- Import
- Skill types
- Competency model
- Emerging skills

## Skills

`career-bird:filterSkills` filters: `searchTerm`, `jobFamilyId`, `skillTypeId`, `skillCategoryId`, `skillSubCategoryId`, `emerging`. `page` starts at 1. `pageSize` max 100. Optional `sortColumn`: `name`, `roles`, `rolesWithSkills`, `employeeCount`, `usersBelowRequiredLevel`, `skillType`, `lastEdited`.

`career-bird:getSkillsByIds` takes `ids`.

`career-bird:createSkill`: `name`, optional `prompt`, `roleId` (attach to a role), `skillTypeId`, `type`. Generation starts in the background. The returned skill may still be generating.

`career-bird:updateSkill`: `skillId` and `updates` with any of `name`, `description`, `ratingQuestion`, `aliases`, `anchors`, level definitions, `skillTypeId`.

`career-bird:deleteSkills` takes `skillIds`.

## Categories

`career-bird:listSkillCategories` returns categories and their subcategories.

`career-bird:createSkillCategory` takes `name`.

`career-bird:updateSkillCategory` takes `categoryId` and `name`.

`career-bird:deleteSkillCategory` takes `categoryId`.

`career-bird:mergeSkillCategories` takes `categoryIds` (at least two) and either `survivorCategoryId` or `name`.

`career-bird:splitSkillCategory` takes `categoryId` and `names` (at least two).

## Subcategories

`career-bird:createSkillSubCategory` takes `name` and `categoryId`.

`career-bird:updateSkillSubCategory` takes `subCategoryId` and optional `name` and `categoryId`.

`career-bird:deleteSkillSubCategory` takes `subCategoryId`.

`career-bird:mergeSkillSubCategories` takes `subCategoryIds` and either `survivorSubCategoryId` or `name`.

`career-bird:splitSkillSubCategory` takes `subCategoryId` and `names` (at least two).

`career-bird:moveSkillSubCategory` takes `subCategoryId` and `categoryId`.

## Move and merge

`career-bird:moveSkills` takes `skillIds` and `skillSubCategoryId`.

`career-bird:mergeSkills` takes `skillIds` (at least two), the `skillSubCategoryId` they already share, and `survivorSkillId` or `name`. Returns `workflowId`.

## Drafts and versions

`career-bird:getSkillDetails` and `career-bird:listSkillVersions` take `skillId`. A family editor also passes the `jobFamilyId` of a family that uses the skill.

`career-bird:updateSkill` level fields in `updates` are `foundationalLevelDefinition`, `intermediateLevelDefinition`, `advancedLevelDefinition`, and `expertLevelDefinition`.

`career-bird:updateSkillLearningResources` takes `skillId`, `addIds`, and `removeIds`. Ids come from `career-bird:filterOrganizationLearningResources`.

`career-bird:publishSkillDraft` and `career-bird:discardSkillDraft` take `skillId`. `career-bird:restoreSkillVersion` takes `skillId` and `versionId`.

## Import

`career-bird:importSkills` takes `csvText` with a header row, optional `fileName` ending in `.csv`, and `overwriteExisting`. It returns `importId` and `workflowId`.

`career-bird:getSkillImport` takes `importId`. It returns `status`, `totalSkills`, `createdCount`, `updatedCount`, `skippedCount`, `failedCount`, and `errorMessage`.

## Skill types

`career-bird:createSkillType` needs `name`, `description`, `generationMode` (`Generate` or `ChooseExisting`), and `skillsPerRole[]` (`levelId`, `min`, `max`). Optional `editableByFamilyEditors`.

`career-bird:updateSkillType` takes `skillTypeId`, any of those fields, and `active`.

`career-bird:setSkillType` takes `skillIds` and `skillTypeId`. `career-bird:reorderSkillTypes` takes `skillTypeIds`. `career-bird:deleteSkillType` takes `skillTypeId`.

## Competency model

`career-bird:updateCompetencyModel` takes optional `jobFamilyId`, `setSkills[]` (`skillId`, `requiredLevels[]`), and `removeSkillIds`. Each required level has `levelId`, `requiredLevel`, and optional `reason`. `career-bird:suggestCompetencyModelLevels` returns `requiredLevels[]` in the same shape.

## Emerging skills

`career-bird:listEmergingSkills` takes optional `archived`, `search`, `skillCategoryIds`, `skillSubCategoryIds`, `sortBy` (`name`, `confidence`), `sortDirection`, `pageNumber`, and `perPage`.

`career-bird:placeEmergingSkills` takes up to 100 `emergingSkillIds`, `destination`, and `targetIds`. `career-bird:declineEmergingSkills` takes up to 200 `emergingSkillIds`.

`career-bird:getEmergingSkillsReport` takes optional `from` and `to` as `YYYY-MM-DD`.

`career-bird:updateEmergingSkillWatch` takes `kind` (`competitors`, `industry`) and any of `addNames`, `removeNameIds`, and `enabled`. Adding a name also turns that agent on.
