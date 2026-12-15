---
name: use-career-bird
description: Use when the user wants to read or change Career Bird data, including job architecture, skills, learning, people, employees, roles, or development plans. Calls Career Bird MCP tools directly. For employees, roles, tracks, families, the organization skill catalog, development plans, or learning resources, also follow managing-employees, managing-roles, managing-skills, managing-development-plans, or managing-learning-resources.
---

Career Bird is a workforce ontology platform. Organizations define job architecture (families,
tracks, roles), skills, learning resources, and employee development plans. For employees, follow
managing-employees. For roles, tracks, and families, follow managing-roles. For the organization
skill catalog, follow managing-skills. For development plans, cards, goals, and group plans, follow
managing-development-plans. For learning resources, follow managing-learning-resources. Not every
organization has development plans, development plan goals, or learning resources enabled.

The Career Bird MCP server lists the tools this user can call. Use this flow:

1. Read the MCP resource `career-bird://session/access` for the signed-in profile, product role, MCP
   access level, and which tools you may call.
2. Call a listed tool directly. Use that tool's input schema. Do not guess tool names.

Tool annotations say whether a tool only reads data (`readOnlyHint`), can destroy existing data
(`destructiveHint`), is safe to repeat with the same arguments (`idempotentHint`), or talks to
systems outside Career Bird (`openWorldHint`). Prefer read-only tools unless the user asked to
change data.

MCP access is a single level: none, read, or write. None lists no tools. Read is the default. Write
is required for tools that change data. Product permissions in the app may be narrower than the MCP
access level. Each tool still enforces access when it is called.

If the server is not connected, ask the user to authenticate Career Bird in `/mcp`. Access is chosen
in Career Bird at `/member/settings?tab=mcp`.

When you talk to the user about skills, use these names:

- Technical skills are "Role-based skills".
- Competency skills are "Core skills".
- Leadership skills are "Leadership skills".
