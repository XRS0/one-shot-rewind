![A tangled ribbon winding onto a single reel](assets/cover.webp)

# one-shot-rewind

Get the prompt you wish you had started with. This agent skill turns a finished conversation into a single request that can stand on its own in a fresh session.

![A revised brief compressed into a final task with one acceptance example](assets/example.svg)

[Read the skill](skills/one-shot-rewind/SKILL.md) · [Exact replay](examples/offline.md) · [Reusable template](examples/template.md) · [Download](https://github.com/XRS0/one-shot-rewind/releases/latest)

## Try it

Paste a short conversation into your agent and add one of these requests.

> Use one-shot-rewind to recreate this exact result. Keep the filename, the final copy and the example I gave you.

> Write a reusable prompt for another client. Parameterize the names and inputs. Tell me what to attach.

The agent returns one copyable block, in your language, and a short attachment list where needed. Questions remain questions. A later correction replaces only the requirement it changes. Unavailable references become explicit placeholders.

## When to use it

| Request | Fit |
| --- | --- |
| “We finally got it right. What should I have asked for?” | Recreate the result |
| “Make a template out of these revisions.” | Reusable recipe |
| “Summarize unfinished work for the next engineer.” | Use a handoff workflow |
| “Run the last instruction again.” | Execution is outside this skill |

Only provide the history you want to reuse. The skill does not retrieve private logs or other sessions. Review any pasted text for sensitive information before sharing it with a model.

## Install

Download the [v0.1.0 skill ZIP](https://github.com/XRS0/one-shot-rewind/releases/download/v0.1.0/one-shot-rewind-0.1.0.zip) and extract the folder into the skills directory supported by your agent. From a checkout, copy [skills/one-shot-rewind/](skills/one-shot-rewind/) instead. Keep the directory name and `SKILL.md` together.

With the [Skills CLI](https://github.com/vercel-labs/skills), you can also run

```sh
npx skills add XRS0/one-shot-rewind --skill one-shot-rewind
```

The skill is plain Markdown. It needs no scripts, credentials or network calls of its own. You can also open `SKILL.md` and provide its instructions directly to a model.

[Agent Skills format](https://agentskills.io/specification) · [MIT license](LICENSE)
