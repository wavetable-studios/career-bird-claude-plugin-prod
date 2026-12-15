# Organization skill fields

## Contents

- Skills
- Categories
- Subcategories
- Move and merge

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

`career-bird:mergeSkills` takes `skillIds` (at least two) that already share `skillSubCategoryId`, plus `survivorSkillId` or `name`. Returns `workflowId`.
