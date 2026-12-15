# Career Bird

Connect Claude to your Career Bird account. This plugin installs the Career Bird MCP server and
skills for employees, roles, the skill catalog, job architecture, development plans, and learning
resources.

## Install

```bash
claude plugin marketplace add wavetable-studios/career-bird-claude-plugin-prod
claude plugin install career-bird@career-bird
```

## Connect

1. Start Claude Code and run `/mcp`.
2. Authenticate the Career Bird server when asked. Sign in with your Career Bird account.
3. In Career Bird, open [MCP settings](https://app.careerbird.ai/member/settings?tab=mcp) and choose
   your access level.

Read access is the default. Write access is required for tools that change data.

## Skills

- `/career-bird:use-career-bird` calls the Career Bird tools listed for this session.
- `/career-bird:managing-employees` creates and updates employees, invitations, and reporting lines.
- `/career-bird:managing-roles` manages roles, tracks, families, and reviewers.
- `/career-bird:managing-skills` manages the organization skill catalog.
- `/career-bird:managing-development-plans` manages development plans, cards, goals, and group plans.
- `/career-bird:managing-learning-resources` filters learning, updates progress, suggests resources,
  and manages providers and blocked domains.
- `/career-bird:explore-job-architecture` explains how families, tracks, roles, skills, and learning
  resources fit together.

## Privacy

Career Bird's [privacy policy](https://careerbird.ai/privacy-policy) describes how account data is
handled when you connect.

## Update

```bash
claude plugin update career-bird@career-bird
```
