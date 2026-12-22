# Mostra skills

Agent skills for [Mostra](https://mostrajs.com), the CMS that runs inside your Medusa project. They teach your coding agent how to model content with `@mostrajs/cms` and how to show it in your storefront. They work with every agent the [`skills` CLI](https://github.com/vercel-labs/skills) supports, including Claude Code, Codex and Cursor.

## Skills

| Skill | Use it for |
| --- | --- |
| `mostra-cms-backend` | Adding Mostra to a Medusa project, writing the content models, the CMS config, and backend code that reads or writes documents |
| `mostra-cms-storefront` | Reading content from the Store API and rendering blocks, rich text, media and links in a storefront |

Each skill asks you a few questions before it writes code, such as what kind of content you need and whether it has drafts. Ask your agent to go ahead without questions, and it takes the recommended options.

## Install

The `skills` CLI needs Node.js 22.20 or later. Run this in your project's folder:

```bash
npx skills add mostrajs/skills
```

Install one skill, such as the storefront skill in a storefront's repository:

```bash
npx skills add mostrajs/skills --skill mostra-cms-storefront
```

Add `-a claude-code` or another agent to target one agent, and `-g` to install for every project. `npx skills update` brings the latest version.

## Docs

The skills follow the [Mostra docs](https://mostrajs.com/docs/cms) and [tutorials](https://mostrajs.com/tutorials), and fetch their pages when a task needs the details.

## License

MIT
