[![one-shot-rewind — A ribbon of film winds back onto a reel in a spacecraft cabin](assets/cover.webp)](https://xrs0.github.io/one-shot-rewind/)

<h3 align="center">Get the prompt you wish you had started with.</h3>

<p align="center"><strong><a href="https://xrs0.github.io/one-shot-rewind/">Build a prompt</a></strong> &nbsp; · &nbsp; <a href="https://github.com/XRS0/one-shot-rewind/releases/download/v0.2.0/one-shot-rewind.html">Offline HTML</a> &nbsp; · &nbsp; <a href="#install">Install</a> &nbsp; · &nbsp; <a href="skills/one-shot-rewind/SKILL.md">Skill guide</a> &nbsp; · &nbsp; <a href="examples/update.md">Worked case</a> &nbsp; · &nbsp; <a href="https://github.com/XRS0/one-shot-rewind/releases/tag/v0.2.0">v0.2.0</a></p>

Turn a finished conversation into one request for a fresh session. Keep final decisions, resolve corrections and name the files the next agent will need.

[![A prompt builder switches from an exact replay to a reusable template and a patch request.](assets/preview.gif)](https://xrs0.github.io/one-shot-rewind/)

Choose **Update** in the [prompt builder](https://xrs0.github.io/one-shot-rewind/). See how an existing callback and a price calculation survive a change of scope. [Read the worked example](examples/update.md).

Edit the fields and copy the prompt or save a Markdown file. Select **Include skill instructions** to use it in a fresh chat. The [builder](playground/) runs locally and makes no model calls.

<details>
<summary>From revisions to a reusable brief</summary>

![A revised brief compressed into a final task with one acceptance example](assets/example.svg)

</details>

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

## Field guide

Choose between an exact replay, a reusable recipe and a patch against an existing artifact. Each approach preserves a different set of inputs.

- [Worked case](examples/update.md) · [Decision rules](skills/one-shot-rewind/references/decisions.md) · [Output worksheet](skills/one-shot-rewind/assets/worksheet.md)
- [Review the skill with 5 cases](evals/README.md) covering both intended and unrelated requests.

## Install

Download the [v0.2.0 skill ZIP](https://github.com/XRS0/one-shot-rewind/releases/download/v0.2.0/one-shot-rewind-0.2.0.zip) and extract the folder into the skills directory supported by your agent. From a checkout, copy [skills/one-shot-rewind/](skills/one-shot-rewind/) instead. Keep the references and assets beside `SKILL.md`.

With the [Skills CLI](https://github.com/vercel-labs/skills), you can also run

```sh
npx skills add XRS0/one-shot-rewind --skill one-shot-rewind
```

The skill is plain Markdown. It needs no scripts, credentials or network calls of its own. You can also open `SKILL.md` and provide its instructions directly to a model.

[Agent Skills format](https://agentskills.io/specification) · [MIT license](LICENSE)
