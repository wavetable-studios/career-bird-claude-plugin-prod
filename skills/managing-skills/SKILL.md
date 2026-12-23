---
name: managing-skills
description: Creates, updates, publishes, imports, and deletes skills, categories, and subcategories, merges, splits, or moves them, and handles skill types, the competency model, and emerging skills. Use when the user asks to organize the skill catalog, edit a skill definition, merge duplicate skills, recategorize, import, or list skills, set the skills every job level needs, or review emerging skills.
---

# Managing skills

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

These tools edit the organization's own skill catalog. To take, send, or read skill surveys, or see proficiency and gaps, follow `running-skill-surveys`.

Say **Role-based skills**, **Core skills**, and **Leadership skills**. Do not say Technical or Competency.

Field details: [reference.md](reference.md).

## Which tool

- List skills -> `career-bird:filterSkills`
- Fetch skills -> `career-bird:getSkillsByIds`
- Create -> `career-bird:createSkill`
- One skill in full -> `career-bird:getSkillDetails`
- Update a draft -> `career-bird:updateSkill`, then `career-bird:publishSkillDraft` (ask before publishing)
- Discard a draft -> `career-bird:discardSkillDraft` (ask first)
- Past versions -> `career-bird:listSkillVersions`, `career-bird:restoreSkillVersion` (ask before restoring)
- Learning resources on a skill -> `career-bird:updateSkillLearningResources`, then `career-bird:publishSkillDraft`
- Set the skill type of many skills -> `career-bird:setSkillType`
- Skill types -> `career-bird:listSkillTypes`, `career-bird:createSkillType`, `career-bird:updateSkillType`, `career-bird:reorderSkillTypes`, `career-bird:deleteSkillType`
- Skills with no subcategory -> `career-bird:listUncategorizedSkills`, `career-bird:autoCategorizeSkills`
- Import a CSV -> `career-bird:importSkills` (ask first), then `career-bird:getSkillImport`
- Delete -> `career-bird:deleteSkills` (ask first)
- List categories -> `career-bird:listSkillCategories`
- Category create, rename, delete -> `career-bird:createSkillCategory`, `career-bird:updateSkillCategory`, `career-bird:deleteSkillCategory`
- Subcategory create, rename, delete -> `career-bird:createSkillSubCategory`, `career-bird:updateSkillSubCategory`, `career-bird:deleteSkillSubCategory`
- Merge or split categories -> `career-bird:mergeSkillCategories`, `career-bird:splitSkillCategory`
- Merge, split, or move subcategories -> `career-bird:mergeSkillSubCategories`, `career-bird:splitSkillSubCategory`, `career-bird:moveSkillSubCategory`
- Move skills -> `career-bird:moveSkills`
- Merge skills -> the merge checklist

Pass every id in one call. Ask before delete, merge, or split.

## Change a skill

```
Skill change progress:
- [ ] career-bird:getSkillDetails -> definition, canEdit, hasDraftChanges, roleCount, affectedFamilies
- [ ] If hasDraftChanges is true, career-bird:listSkillVersions -> show the open draft before adding to it
- [ ] career-bird:updateSkill with only the fields that change
- [ ] career-bird:updateSkillLearningResources to link or unlink learning (same draft)
- [ ] Show the change and how many roles use the skill, and wait for the user to agree
- [ ] career-bird:publishSkillDraft
```

- `updates.skillTypeId` skips the draft and is live right away.
- `career-bird:discardSkillDraft` (ask first) also drops draft learning changes.
- To go back, `career-bird:listSkillVersions`, then `career-bird:restoreSkillVersion` with a past `versionId` (ask first). It publishes right away and deletes any open draft.

## Import skills

```
Skill import progress:
- [ ] Show the columns, the number of rows, and a few sample rows
- [ ] Ask what to do with skills that already exist: skip them, or overwrite the published definition
- [ ] Wait for the user to agree
- [ ] career-bird:importSkills with csvText, fileName, and overwriteExisting
- [ ] Poll career-bird:getSkillImport with importId until COMPLETED or FAILED
- [ ] Report created, updated, skipped, and failed counts
- [ ] career-bird:listUncategorizedSkills, and offer to categorize the new skills
```

Imported skills are published right away, with no draft. The limit is 5,000 rows or 5 MB.

## Categorize skills that have no subcategory

1. `career-bird:listUncategorizedSkills` for the count.
2. A few: `career-bird:listSkillCategories`, propose a place for each, then `career-bird:moveSkills`.
3. Many: ask first, then `career-bird:autoCategorizeSkills`. It covers every uncategorized skill and can create categories. Poll `career-bird:getWorkflowStatuses`, then show `career-bird:listSkillCategories`.

## Competency model

The competency model lists the skills everyone at a job level needs. A job family can add its own on top.

```
Competency model progress:
- [ ] career-bird:getCompetencyModel (pass jobFamilyId for one family) -> levels, skills, and source
- [ ] career-bird:filterSkills -> the skill to add
- [ ] career-bird:suggestCompetencyModelLevels -> a suggestion, nothing is saved
- [ ] Show the level for each job level, let the user edit, and wait for them to agree
- [ ] career-bird:updateCompetencyModel with setSkills or removeSkillIds
```

The update is live right away, without a draft. `requiredLevels` replaces every level of that skill, so include the levels that stay the same. In a family model, a skill with source `organization` is inherited; change it in the organization model.

## Skill types

1. `career-bird:listSkillTypes`.
2. `career-bird:createSkillType` or `career-bird:updateSkillType`. `skillsPerRole` must list every job level; take the ids from `career-bird:getOrganizationJobLevelsByOrganizationId`.
3. `career-bird:setSkillType` moves skills to a type, `career-bird:reorderSkillTypes` sets the order.

Ask before changing `editableByFamilyEditors` or using `career-bird:setSkillType`: both can change who may edit skills. A type that is built in or in use cannot be deleted. Deactivate it with `active: false` instead.

## Emerging skills

Needs the emerging skills feature.

```
Emerging skill progress:
- [ ] career-bird:listEmergingSkills -> name, whySurfaced, findings, and confidence
- [ ] Go through them with the user: add or decline each one, and where to add it
- [ ] Wait for the user to agree
- [ ] career-bird:placeEmergingSkills once per destination
- [ ] career-bird:declineEmergingSkills with the rest they turned down
- [ ] If workflowId is set, poll career-bird:getWorkflowStatuses
```

- `destination` is `skillCatalog`, `organizationCompetencyModel`, `familyCompetencyModels`, `tracks`, or `roles`. The last three need `targetIds`; the first two do not take them.
- Placing is live right away on every role it reaches. Say how many roles that is.
- Declined skills stay in `career-bird:listEmergingSkills` with `archived: true`.
- What was added lately -> `career-bird:getEmergingSkillsReport`
- What Career Bird watches -> `career-bird:getEmergingSkillWatch`, then `career-bird:updateEmergingSkillWatch`. Up to five names for each of `competitors` and `industry`, shared by the organization.

## Merge skills

Skills must already share a subcategory. There is no tool that splits one skill into two skills.

Copy this checklist:

```
Merge progress:
- [ ] career-bird:getSkillsByIds and confirm one subcategory
- [ ] If they differ, career-bird:moveSkills first
- [ ] Ask the user for a survivor skill or a new name, not both
- [ ] career-bird:mergeSkills
- [ ] Poll career-bird:getWorkflowStatuses until COMPLETED or FAILED
```

## Merge or split a category

1. `career-bird:listSkillCategories`
2. Ask the user which ids to merge, or which names to split into.
3. Merge with a survivor id or a new name, not both. Split needs at least two names.
4. Same rule for subcategories.
