---
name: apostrophe-ai-guidance
description: Write or review the AI guidance of an ApostropheCMS project, the `guidance` option of `@apostrophecms/harness` and the `aiWhen`, `aiHow`, `aiHowAssistant` and `aiHowMcp` options on types, field types and fields. Use when asked to teach the AI assistant or the content MCP server a site's design and content rules, or to audit existing guidance. Pairs with the `apostrophe-branding` skill for the design system.
---

# Writing AI guidance for an ApostropheCMS project

Two channels read guidance: the assistant in the admin UI, and an editor's own AI tool connected through the content MCP server. Write only what the model can't learn from the schema or the content. Every word is paid for, much of it on every request.

## Find the project's layout

Paths in this skill are for a standard project. Check the layout first:

| Layout | How to tell | Modules, `lib/` and tasks | Templates and CSS |
| --- | --- | --- | --- |
| Standard | `app.js` at the root | `modules/`, `lib/` | `views/`, `modules/*/views/`, `modules/*/ui/src/` |
| Astro | `backend/` and `frontend/` folders | `backend/modules/`, `backend/lib/` | `frontend/src/`: `templates/`, `widgets/`, `components/`, `styles/`. The backend's `views/` don't render the site |
| Multisite | `sites/` and `dashboard/` folders, under `backend/` in an Astro project | `sites/modules/`, `sites/lib/`. `dashboard/` is the site manager, not site content | `sites/views/` and `sites/modules/*/views/`, or `frontend/src/` with Astro |

Run tasks (`node app …`) in the folder that holds `app.js`. In a multisite project every task needs `--site=` and one of the site's hostnames, such as `--site=company1.localhost`.

## Where guidance lives

| Option | Reaches the model | Use it for |
| --- | --- | --- |
| `guidance` on `@apostrophecms/harness` | Every request | Rules for most tasks: headings, tone, color, spacing. One paragraph |
| `aiWhen` on a page, piece or widget type | Every request, one line per type with guidance | When to pick the type. One sentence |
| `aiHow` on a type | When the model asks for it with `get_guidance` | How to use the type once it is picked |
| `aiHow` on a field type (`addFieldType`) | With every schema read that shows such a field | Rules for every field of that type |
| `aiHow` on a field | On the field's line in the schema read, **replacing its `help`** | Rules for that field's value |
| `aiHowAssistant`, `aiHowMcp` on a type | After `aiHow`, to that channel only | Steps only one channel can take (below) |

All options are plain static strings. They are never i18n keys and never translated.

Each rule lives in one place, the narrowest one still read when it matters. A paragraph repeated in several types belongs on the shared field, or in `guidance`. A type's `aiHow` speaks only about its own type and starts where its `aiWhen` ends.

A widget type that shares its name with a piece type (`article`) is a separate type with its own options. The model sees it as `article (widget)`. Put each rule on the one it is about.

## Shared or per channel

Write shared guidance. Almost every project needs nothing else.

Split only when the *steps* differ because one channel has something the other lacks. The assistant works beside the editor in the admin UI: it sees the page, can open editors and windows, and asks before acting. An MCP client works from outside with none of that. If a rule names a tool, window, button or panel, it is channel-specific. Otherwise it is shared.

When you do split, the content rule stays in `aiHow`, and only the procedure goes to `aiHowAssistant` or `aiHowMcp`. Core's Global Styles is the model case:
- **`aiHow`:** the look of one widget is that widget's style fields, not Global Styles.
- **`aiHowAssistant`:** change Global Styles in their own window, where the editor confirms.

Only types have per-channel options. `guidance`, `aiWhen` and every field-level `aiHow` are shared, so they never name a tool or a UI.

## What to write: what the model can't see

The model already has every type's label, every field's name, type, values, defaults, conditions and `help`, the widgets each area accepts and starts with in a new document, each rich text style's class and label, and each area's widgets in order. Don't repeat any of it. Markup a rich text area doesn't keep is refused on write, naming what it removed, so don't restate the allowed markup either. Write what it lacks:

- **Names as stored.** People's rules use labels ("Badge", "the wide layout"). For select, radio and checkbox fields the model sees field names and choice values, not choice labels. Map every such label to what the code stores, and keep the label in parentheses only if editors say it: `labelStyle: "badge"`, `layout: "full" (wide)`. Rich text styles need no mapping: the model sees `p.type-lead "Lead"`.
- **The template.** The model sees each area's widgets in order, and controls that order. It does not know the order of the areas on the page, or what the template adds by itself. For every page or piece type with more than one area, or with template-made content, say so in its `aiHow`:
  - "The top Hero goes in `hero`, above `main`."
  - "The template shows the title, date and author. Never add them as widgets."
  - "`subtitle` is no longer shown. Leave it empty."
- **The design.** The model never sees CSS or the rendered site: "Neutral text with links in the brand primary. No colored text for emphasis." When Global Styles hold the brand, name roles and tokens, not values, so a rebrand doesn't make the guidance wrong.
- **Limits on style fields.** The model sees a style field's property and unit, not its selector, preset colors or CSS. Where a style field allows more than the design system, its `aiHow` says what to keep to: "Only `--brand-primary`, `--brand-accent` or `--surface`. Never a literal color." A color field limited to its presets already refuses other values on write; its `aiHow` then says which preset is for what.
- **Conventions and traps.** Heading levels, which widget for which job, what editors get wrong, defaults that are wrong in context ("A new Hero defaults to `h1`. Set `h2` on every Hero but the top one."), values others depend on ("Never change an existing anchor ID.").

Core already writes guidance for some of its own types, such as the layout widget and Global Styles. Setting the option replaces core's text. To add to it, append in the project-level module's `init`:

```js
init(self) {
  self.options.aiHow = [ self.options.aiHow, 'Never use a layout to narrow text.' ]
    .filter(Boolean).join(' ');
}
```

## Style

- Write instructions, not documentation: imperative sentences, one idea each, concrete values ("3 or more items that each link to a page").
- No hedging ("try to", "usually") and no history.
- `aiWhen` makes the choice: "Customer stories. Never for news." For a type the model must not pick unprompted: "Only when the editor asks for it by name."
- `aiHow` is the briefing you'd give a new editor on their first day. If it runs past a short paragraph, part of it belongs on fields or in `guidance`.
- Use one language for all of a project's guidance.

## Process

1. **Ask the people first:** their design and content rules (a style guide if one exists), common mistakes, types never to pick unprompted, and two or three good example pages. Design rules the code should enforce go to the branding skill.
2. **Read narrowly.** Look at each module's `index.js` for types and fields. If the site's content MCP server is connected, `get_schema` and `get_guidance` show exactly what an MCP client gets, guidance from installed modules included. That is `aiHow` plus `aiHowMcp`; the assistant's `aiHowAssistant` doesn't show there, so check it in the code. If the server isn't connected, offer to connect it, so you can check your work the same way: the person copies its URL from Connected Tools in their account menu on the site, and must be able to view drafts (a contributor, editor or admin). Either way, `node app @apostrophecms/harness:print-instructions` prints the always-on part for each channel and its size in characters (`--door=assistant` or `--door=mcp` for one, and `--site=` in a multisite project). In the templates, search for where areas and fields are rendered rather than reading whole components. If you can see the site in a browser, logged in, one page of each type shows the area order and what the template adds faster than the templates do; write it down anyway, because the model doesn't browse on every request. Never read `node_modules` wholesale or export content. Delegate wide reads to a subagent if you can.
3. **Draft in one file** that the modules import, such as `ai-guidance.js` in the project's `lib/`, so the whole text is reviewed in one place.
4. **Show the draft before wiring it in,** with a token estimate at about 4 characters per token: the always-on part (`guidance` plus every `aiWhen`) and each `aiHow`.
5. **Wire it in, start the app (both the backend and the frontend in an Astro project), and try a few real requests** on a draft page: create, edit, and audit against the rules. Code changes reach a deployed site, and an MCP server connected to it, only after the project's usual commit and deploy; unless the person runs the site locally, say so when you finish.

## Example

```js
// lib/ai-guidance.js
export default {
  guidance: 'Each page has one H1, its title. Sections start with an H2; never ' +
    'skip levels. Sentence case. Links in the brand primary; no other colored text.',
  landingPage: {
    aiWhen: 'Product and campaign pages.',
    aiHow: 'The top Hero goes in "hero", above "main"; its heading is the H1. ' +
      '"main" holds features, a testimonial, the FAQ, then a call-to-action ' +
      'Hero. The template shows breadcrumbs; never add them.'
  }
};

// modules/landing-page/index.js:
//   import aiGuidance from '../../lib/ai-guidance.js';
//   export default { options: { ...aiGuidance.landingPage } };
// modules/@apostrophecms/harness/index.js:
//   import aiGuidance from '../../../lib/ai-guidance.js';
//   export default { options: { guidance: aiGuidance.guidance } };
```

The paths are for a standard project. In an Astro or multisite project, put the modules where the layout table says and adjust the import paths. A project that uses `require` and `module.exports` uses them here too.

## With the branding skill

`apostrophe-branding` applies a brand and design system: Global Styles tokens, widget styles, CSS and templates. Use both when a project has a brand:

- Hand it design problems: style fields that allow off-brand values, literal colors or fonts in templates, Global Styles fields without an `aiHow`, a brand to apply.
- Rules it finds the code can't enforce come back here as guidance.

Run it first, so the guidance describes a design system that holds.
