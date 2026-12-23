# Learning resource fields

## Contents

- A person's learning
- Catalog
- Bookmark, progress, and suggestions
- Create
- Providers and domains

## A person's learning

`career-bird:filterLearningResources` takes optional `profileId`, `type` (`ARTICLE`, `BOOK`, `CERTIFICATE`, `COURSE`, `ONLINE`, `PODCAST`, `VIDEO`), `status` (`NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`), `source` (`recommended`, `suggested`, `bookmarked`), `search`, `sortKey` (`title`, `type`, `status`, `progress`), `sortDirection` (`asc`, `desc`), `pageNumber`, and `perPage` (max 50).

A search longer than three characters, while viewing someone else, can include catalog courses that are not already on their list.

## Catalog

`career-bird:filterOrganizationLearningResources` is for organization admins. Optional `search`, `skillId`, `roleId`, `trackId`, `familyId`, and `engagement` (`saved`, `in_progress`, `completed`).

## Bookmark, progress, and suggestions

`career-bird:updateMyLearningResource` takes `learningResourceId` and `isBookmarked`, `status`, or both.

`career-bird:suggestLearningResource` and `career-bird:unsuggestLearningResource` take `profileId` and `learningResourceId`.

## Create

`career-bird:createLearningResource` needs `url` and `linkedTo` (`kind` of `skill`, `role`, `track`, or `family`, plus `id`).

With `name`, also pass `description`. Optional `type`, `duration`, `durationType` (`MINUTES`, `HOURS`, `DAYS`, `WEEKS`, `MONTHS`, `YEARS`), and `isPaid`.

Without `name`, the result includes `workflowId`. Poll `career-bird:getWorkflowStatuses`.

## Providers and domains

`career-bird:listLearningProviders` takes optional `search`. `enabled` false means the provider is blocked.

`career-bird:setLearningProviderEnabled` takes `providerId` and `enabled`.

`career-bird:listBlockedLearningDomains` takes no arguments.

`career-bird:addBlockedLearningDomain` takes `domain`, a hostname without a protocol or path.

`career-bird:removeBlockedLearningDomain` takes `domainId` from the list.
