---
name: explore-job-architecture
description: Use when the user asks how Career Bird families, tracks, roles, skills, and learning resources fit together, or wants those definitions before changing job architecture.
---

Read the Career Bird domain resources before you explain or change job architecture. Use standard
MCP resources/list and resources/read.

- `career-bird://domain/family`
- `career-bird://domain/track`
- `career-bird://domain/role`
- `career-bird://domain/skill`
- `career-bird://domain/learning-resource`

Hierarchy: ontology (the organization container) → family → track → role → skill → learning
resource.

A family groups functionally related roles. A track is a career progression path inside a family. A
role sits on a track. Skills attach to roles and sometimes to families. Learning resources attach to
skills.

When talking to the user, say "Role-based skills", "Core skills", and "Leadership skills".

If you need live records, follow the use-career-bird skill. Read `career-bird://session/access`,
then call a tool listed for this session. Do not guess tool names. For learning resource actions,
follow managing-learning-resources.
