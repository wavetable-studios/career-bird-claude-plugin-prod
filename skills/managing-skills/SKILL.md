---
name: managing-skills
description: Creates, updates, and deletes skills, categories, and subcategories, and merges, splits, or moves them. Use when the user asks to organize the skill catalog, merge duplicate skills, recategorize skills, or list skills.
---

# Managing skills

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

These tools edit the customer's skill catalog. Do not call `career-bird:createGlobalSkillCategory`, `career-bird:mergeGlobalSkillCategories`, `career-bird:filterGlobalSkills`, or other Global catalog tools. Those edit the Career Bird global catalog and require a Career Bird admin.

Say **Role-based skills**, **Core skills**, and **Leadership skills**. Do not say Technical or Competency.

Field details: [reference.md](reference.md).

## Which tool

- List skills -> `career-bird:filterSkills`
- Fetch skills -> `career-bird:getSkillsByIds`
- Create -> `career-bird:createSkill`
- Update a draft -> `career-bird:updateSkill`
- Delete -> `career-bird:deleteSkills` (ask first)
- List categories -> `career-bird:listSkillCategories`
- Category create, rename, delete -> `career-bird:createSkillCategory`, `career-bird:updateSkillCategory`, `career-bird:deleteSkillCategory`
- Subcategory create, rename, delete -> `career-bird:createSkillSubCategory`, `career-bird:updateSkillSubCategory`, `career-bird:deleteSkillSubCategory`
- Merge or split categories -> `career-bird:mergeSkillCategories`, `career-bird:splitSkillCategory`
- Merge, split, or move subcategories -> `career-bird:mergeSkillSubCategories`, `career-bird:splitSkillSubCategory`, `career-bird:moveSkillSubCategory`
- Move skills -> `career-bird:moveSkills`
- Merge skills -> the merge checklist

Pass every id in one call. Ask before delete, merge, or split.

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
