---
name: use-career-bird
description: Routes any request to read or change Career Bird data to the right guide and tools. Use when the user mentions Career Bird, or wants to work with employees, departments, levels, roles, tracks, job families, job postings, skills, skill surveys, their own career, development plans, goals, learning, or organization settings in it.
---

Career Bird is a workforce ontology platform. Organizations define job architecture (families,
tracks, roles), skills, learning resources, and employee development plans.

## Start here

1. Read the MCP resource `career-bird://session/access` for the signed-in profile, product role, MCP
   access level, product features, and which tools you may call.
2. Pick the guide below and follow its checklist.
3. Call a listed tool directly. Use that tool's input schema. Do not guess tool names.

| The user wants to                                                          | Follow                        |
| -------------------------------------------------------------------------- | ----------------------------- |
| Work on their own growth: profile, next role, plan, mentors, invitations   | `growing-my-career`           |
| Take, send, share, or read skill surveys, skill gaps, and proficiency      | `running-skill-surveys`       |
| Follow a report or team, confirm goals, or run a group plan                | `managing-development-plans`  |
| Find, track, suggest, or add learning                                      | `managing-learning-resources` |
| Create, change, approve, or publish roles, tracks, and job families        | `managing-roles`              |
| Work on job postings, requirements, pay, or uploaded job descriptions      | `managing-role-content`       |
| Edit, import, or organize skills, the competency model, or emerging skills | `managing-skills`             |
| Add, import, invite, or change people and their access                     | `managing-employees`          |
| Change departments, levels, features, or notifications, or see dashboards  | `managing-organization`       |
| Understand how families, tracks, roles, and skills fit together            | `explore-job-architecture`    |

Some requests cross guides. Common chains:

- **Skill gaps to a plan:** survey (`running-skill-surveys`) -> plan and cards (`growing-my-career`, or
  `managing-development-plans` for a report) -> learning (`managing-learning-resources`)
- **New hire:** role exists (`managing-roles`) -> person added and invited (`managing-employees`) ->
  first self survey (`running-skill-surveys`)
- **New role:** create and publish (`managing-roles`) -> requirements and job posting
  (`managing-role-content`)
- **New organization:** levels and departments (`managing-organization`) -> import people
  (`managing-employees`) -> families and reviewers (`managing-roles`) -> invitations
  (`managing-employees`)

## How the tools behave

- **Ids come from tools.** Look up a name with a filter or list tool and pass the id. When several
  records match, ask which one. A person's `employeeId` and `profileId` are the same id.
- **Drafts.** Role, skill, and job posting edits go into a draft. Nobody else sees them until they are
  published. The competency model, levels, skill types, and people change right away.
- **Background work.** When a tool returns a `workflowId`, poll `career-bird:getWorkflowStatuses` until
  the status is `COMPLETED` or `FAILED`. Do not start the work again to check on it.
- **Lists replace.** Most list fields on update tools replace the whole list. Read the record first and
  send back the items that stay.
- **Ask first.** Before you send, publish, delete, import, or change access, say who or what is affected
  and wait for the user to agree.
- **Missing tools.** When a tool is not listed, the user's role, MCP access, or plan does not include it.
  Say which one, from the session resource, and do not look for a way around it.
- **Career Bird only.** Uploading files, saving a PDF, and connecting an HR system happen in the web
  app. Point the user there.

Tool annotations say whether a tool only reads data (`readOnlyHint`), can destroy existing data
(`destructiveHint`), is safe to repeat with the same arguments (`idempotentHint`), or talks to
systems outside Career Bird (`openWorldHint`). Prefer read-only tools unless the user asked to
change data.

MCP access is a single level: none, read, or write. None lists no tools. Read is the default. Write
is required for tools that change data. Product permissions in the app may be narrower than the MCP
access level. Each tool still enforces access when it is called.

If the server is not connected, ask the user to connect Career Bird and sign in. Access is chosen
in Career Bird.

When you talk to the user about skills, use these names:

- Technical skills are "Role-based skills".
- Competency skills are "Core skills".
- Leadership skills are "Leadership skills".
