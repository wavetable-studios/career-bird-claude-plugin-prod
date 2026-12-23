---
name: managing-learning-resources
description: Lists and filters learning resources, updates bookmark and progress, suggests resources to someone else, creates resources, and manages learning providers and blocked domains. Use when the user asks about courses, learning, bookmarks, suggestions, or learning providers. Not every organization has learning resources enabled.
---

# Managing learning resources

Read `career-bird://session/access` first. Call only tools listed for this session. Use fully qualified names.

Check **Product features**. Learning resources are part of the organization's Career Bird plan. When **Learning resources** is not enabled, tell the user and stop. The learning tools are absent from the accessible tools list in that case.

Say **role** when a learning resource is attached to one. A tool argument named `roleId` is the role.

Field details: [reference.md](reference.md).

## Which tool

- Your learning -> `career-bird:filterLearningResources`
- A report's learning -> `career-bird:filterLearningResources` with `profileId`
- The organization catalog -> `career-bird:filterOrganizationLearningResources` (organization admin)
- One resource, its skills, and your cards -> `career-bird:getLearningResource`
- Resources you added -> `career-bird:listMyUploadedLearningResources`
- Resources used across a job family -> `career-bird:listFamilyLearningResources`
- Put a resource on a card -> `career-bird:updateDevelopmentCard` with `learningResourceIds`, which replaces the list
- Start a plan from a resource -> `career-bird:createDevelopmentPlanFromLearningResource`
- Bookmark or progress -> `career-bird:updateMyLearningResource`
- Suggest -> `career-bird:suggestLearningResource`
- Take back a suggestion -> `career-bird:unsuggestLearningResource`
- Create -> `career-bird:createLearningResource`, then `career-bird:getWorkflowStatuses` when a workflow id comes back
- Providers -> `career-bird:listLearningProviders`, `career-bird:setLearningProviderEnabled` (organization admin)
- Blocked domains -> `career-bird:listBlockedLearningDomains`, `career-bird:addBlockedLearningDomain`, `career-bird:removeBlockedLearningDomain` (organization admin)

## Whose learning

Omit `profileId` for your own learning. A manager passes `profileId` for a direct or indirect report. An organization admin passes any profile id in the organization.

`source` is `recommended`, `suggested`, or `bookmarked`. Recommended rows come from the skill survey. When `hasSurveyResults` is false, say there is no survey yet. When `showingSimilarCourses` is true, the search matched nothing and the rows are similar courses.

Bookmark and progress (`NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`) apply to your own learning. Pass `isBookmarked`, `status`, or both.

## Suggest and create

Suggest to someone else. Managers suggest to a direct or indirect report. Organization admins suggest to anyone in the organization. You cannot suggest a resource to yourself. The person can get a notification in Career Bird. Suggesting the same resource again keeps the first suggestion.

Create a resource with a URL and who it belongs to: a skill, role, track, or family. Pass `name` and `description` to save it now. Omit `name` to let Career Bird fill in the details, then poll `career-bird:getWorkflowStatuses` until the workflow is `COMPLETED` or `FAILED`.

## Providers and domains

Ask before `career-bird:setLearningProviderEnabled` with `enabled: false`, before `career-bird:addBlockedLearningDomain`, and before `career-bird:removeBlockedLearningDomain`.

Disabling a provider or blocking a domain hides those resources from employees. `enabled: true` shows the provider again.
