---
name: apostrophe-branding
description: Apply a brand and a design system to an ApostropheCMS project. Check that Global Styles carry the design tokens and that widgets, project CSS and templates follow them, make the project brand-ready, and brand a site from design tokens, a style guide or a brand document. Use when asked to brand or rebrand a site, apply a design system or style guide, prepare or review Global Styles or widget styles, or check whether a site follows its brand.
---

# Applying a brand and a design system to an ApostropheCMS project

On every request, run Step 1 first. Work from the code. If the site's content MCP server is connected, also use it to see what the model sees (`get_schema`) and to read and write content. If not, offer to connect it, so you can check your work as the model sees it: the person copies its URL from Connected Tools in their account menu on the site, and must be able to view drafts (a contributor, editor or admin).

## Find the project's layout

Paths in this skill are for a standard project. Check the layout first:

| Layout | How to tell | Modules, `lib/` and tasks | Templates and CSS |
| --- | --- | --- | --- |
| Standard | `app.js` at the root | `modules/`, `lib/` | `views/`, `modules/*/views/`, `modules/*/ui/src/` |
| Astro | `backend/` and `frontend/` folders | `backend/modules/`, `backend/lib/` | `frontend/src/`: `templates/`, `widgets/`, `components/`, `styles/`. The backend's `views/` don't render the site |
| Multisite | `sites/` and `dashboard/` folders, under `backend/` in an Astro project | `sites/modules/`, `sites/lib/`. `dashboard/` is the site manager, not site content | `sites/views/` and `sites/modules/*/views/`, or `frontend/src/` with Astro |

Run tasks (`node app …`) in the folder that holds `app.js`. In a multisite project every task needs `--site=` and one of the site's hostnames, such as `--site=company1.localhost`.

## How styling works

- **Global Styles:** the `styles` section of `@apostrophecms/styles`, at the top level of the module like `fields`, not in `options`. One document per locale, and per site in a multisite project. Each field writes a `property` (and `unit`) to a `selector`, optionally in a `mediaQuery`, or adds a class (`class: true`). Saved values go live on every page at once.
- **Scope is per project.** Global Styles may hold a few colors or style the whole site, widgets and template content included. Read it; don't assume.
- **Tokens:** fields on `:root` that set a custom property (`--brand-primary`), used elsewhere as `var(--brand-primary)`. A field that writes a literal value to an element is a second copy of the brand.
- **Widget styles:** the `styles` section of a widget type, also at the top level of the module. Same field shapes, set per widget, stored in page content. A color field accepts a custom property name (`--brand-primary`) as its value. Its `options.presetColors` lists the values offered first.
- **A palette the code enforces:** a color field with `presetColors`, `disableSpectrum: true` and `disableFields: true` in its `options` takes only its presets. An AI write outside them is refused with "Only these colors: …", so this holds where an `aiHow` only asks.
- **Project CSS and templates** (see the layout table) hold the rest of the look.
- **The schema read** shows a style field's property, unit, default and `aiHow`. Not its selector, `presetColors` or any CSS. What a style field must keep to goes in its `aiHow`, unless the field enforces it.

## Step 1: check the design system holds

Report; change nothing.

1. List Global Styles fields: what each styles, token or literal.
2. Search CSS and templates for each token's `var(--name)`. Unused tokens do nothing.
3. Find what bypasses tokens: literal colors, fonts, radii and spacing, inline `style`, `<style>` blocks, framework palettes.
4. For each widget type's style fields: free colors where the brand has a palette, fonts outside the brand, ranges off the scale, literal defaults. In its CSS and template: literal values, rules that override Global Styles.
5. Find contradictions: two sources for the same element, overrides by specificity or `!important`.
6. For each finding, give the fix: code, a Global Styles value, or guidance.

With only the MCP server, do 1 and 4 from the schemas and say the rest needs the code. If you can see the site in a browser, look at its main pages: they show where the brand doesn't hold, and the code says why.

## Step 2: make the project brand-ready (code)

With the people's agreement:

- One token per brand decision. Replace literals with `var(--token)`. Merge duplicate fields.
- List what this brand defines that no field holds, and what the site styles that no field reaches. Add fields only if the people want them.
- Widget style fields: tokens as `presetColors`, ranges on the scale, tokens as defaults, and an `aiHow`: "Only `--brand-primary`, `--brand-accent` or `--surface`. Never a literal color."
- To make a palette hold for people and AI alike, limit the color field to its presets (`disableSpectrum` and `disableFields`). AI writes outside the presets are then refused, not just discouraged. Editors lose free colors too, so do this only when the people ask for it, and keep the `aiHow` either way: it says which preset is for what.
- Every Global Styles field gets an `aiHow`: its role in brand terms, where it shows, and its mode when the site has light and dark sets. Roles, never values:

  ```js
  // modules/@apostrophecms/styles/index.js, or where the layout table puts modules
  styles: {
    add: {
      primaryColor: {
        type: 'color',
        selector: ':root',
        property: '--brand-primary',
        aiHow: 'Brand primary: buttons, links and active navigation, light mode.'
      }
    }
  }
  ```

- A field whose value is another custom property (`--nav-color`) follows it. Say so in its `aiHow` ("Keep `--nav-color`; change the navigation color instead"), or a branding run overwrites the link with a literal.

Code changes reach a deployed site, and an MCP server connected to it, only after the project's usual commit and deploy; unless the person runs the site locally, say so when you finish.

## Step 3: brand a site

1. Ask for values (tokens file, style guide). Without them, offer to derive a token set from what the people have (a brand document, a logo, a live site's CSS, screenshots) and show it for approval. Mark values taken from images as estimates.
2. Read the Global Styles fields, the style fields of the widget types in use and, with MCP, the current values (`get_document`).
3. Show a mapping before writing: field, current value, new value, source token. Convert to each field's unit. List what no field can hold and the fields left unchanged.
4. After agreement, with MCP, write all values in one `update_document` call; without it, hand over the mapping to enter in Global Styles. Ask which locales.
5. With MCP, find on the main pages widgets whose styles hold literal values; offer to switch them to tokens.
6. If you can see the site in a browser, look at the main pages after writing; fix a value with `update_document`, never in the browser. Report what changed, what didn't, and what the fields can't express.

For a review only ("does the site follow our style guide?"), stop after 3.

When the site's assistant is available, recommend it for previewing: it edits Global Styles in their own window, the site restyles live, and the person saves or cancels. `update_document` goes live at once.

## With the guidance skill

`apostrophe-ai-guidance` writes the model's rules in words. Use both when a project has a brand:

- Every `aiHow` here is guidance; write it by that skill's rules.
- Rules the code can't enforce become guidance: a field or type `aiHow`, or a line in `guidance`.
- Design problems found during guidance work come back here.

Run this skill first, so the guidance describes a design system that holds.
