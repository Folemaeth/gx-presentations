---
title: Layout — Text
---

Heading + body blocks. Left-aligned content. Use for text-heavy slides: paragraphs, bullet lists, multi-column breakdowns.

## Label — all 3 styles, light

`heading` (large bold), `body` (default), `caption` (small italic).

```presentation
- index: 0
  title: Label Styles
  purpose: example
  theme: light
  layout: text
  body:
    - type: label
      text: Heading label — large and bold
      style: heading
    - type: label
      text: Body label — default size, normal weight. This is the workhorse style for slide content.
    - type: label
      text: Caption label — smaller, italic, used for footnotes or source attribution
      style: caption
```

## Label — all 3 styles, dark

```presentation
- index: 0
  title: Label Styles
  purpose: example
  theme: dark
  layout: text
  body:
    - type: label
      text: Heading label — large and bold
      style: heading
    - type: label
      text: Body label — default size, normal weight. This is the workhorse style for slide content.
    - type: label
      text: Caption label — smaller, italic, used for footnotes or source attribution
      style: caption
```

## Multiline — stacked blocks, light

`multiline` groups blocks vertically. Useful for separating logical sections within one column.

```presentation
- index: 0
  title: Onboarding Steps
  purpose: example
  theme: light
  layout: text
  body:
    - type: multiline
      children:
        - type: label
          text: Day 1 — Setup
          style: heading
        - type: label
          text: Install tools, configure access, meet the team.
    - type: multiline
      children:
        - type: label
          text: Week 1 — Orientation
          style: heading
        - type: label
          text: Shadow senior engineers, review architecture docs, complete mandatory training.
    - type: multiline
      children:
        - type: label
          text: Month 1 — First Contribution
          style: heading
        - type: label
          text: Pick up a good-first-issue, submit a PR, participate in sprint planning.
```

## Multiline — stacked blocks, dark

```presentation
- index: 0
  title: Onboarding Steps
  purpose: example
  theme: dark
  layout: text
  body:
    - type: multiline
      children:
        - type: label
          text: Day 1 — Setup
          style: heading
        - type: label
          text: Install tools, configure access, meet the team.
    - type: multiline
      children:
        - type: label
          text: Week 1 — Orientation
          style: heading
        - type: label
          text: Shadow senior engineers, review architecture docs, complete mandatory training.
    - type: multiline
      children:
        - type: label
          text: Month 1 — First Contribution
          style: heading
        - type: label
          text: Pick up a good-first-issue, submit a PR, participate in sprint planning.
```

## Multicolumn — 2 columns, light

`multicolumn` splits content into side-by-side columns.

```presentation
- index: 0
  title: Before vs After
  purpose: example
  theme: light
  layout: text
  body:
    - type: multicolumn
      columns:
        - - type: label
            text: Before
            style: heading
          - type: label
            text: Manual processes. Each team maintains its own documentation in different tools.
          - type: label
            text: No single source of truth. Docs diverge from code.
          - type: label
            text: Onboarding takes weeks.
            style: caption
        - - type: label
            text: After
            style: heading
          - type: label
            text: Docs-as-code in Git. All teams share one workspace with version control.
          - type: label
            text: Docs live next to code. Always in sync.
          - type: label
            text: Onboarding takes days.
            style: caption
```

## Multicolumn — 2 columns, dark

```presentation
- index: 0
  title: Before vs After
  purpose: example
  theme: dark
  layout: text
  body:
    - type: multicolumn
      columns:
        - - type: label
            text: Before
            style: heading
          - type: label
            text: Manual processes. Each team maintains its own documentation in different tools.
          - type: label
            text: No single source of truth. Docs diverge from code.
          - type: label
            text: Onboarding takes weeks.
            style: caption
        - - type: label
            text: After
            style: heading
          - type: label
            text: Docs-as-code in Git. All teams share one workspace with version control.
          - type: label
            text: Docs live next to code. Always in sync.
          - type: label
            text: Onboarding takes days.
            style: caption
```

## Multicolumn — 3 columns, light

```presentation
- index: 0
  title: Three Teams
  purpose: example
  theme: light
  layout: text
  body:
    - type: multicolumn
      columns:
        - - type: label
            text: Engineering
            style: heading
          - type: label
            text: Architecture decisions, API contracts, runbooks.
        - - type: label
            text: Product
            style: heading
          - type: label
            text: PRDs, roadmap, release notes, feature specs.
        - - type: label
            text: Design
            style: heading
          - type: label
            text: Component library, accessibility guidelines, brand standards.
```

## Image — with caption, light

Image block renders full-width inside the slide. `src` is a catalog-relative path.

```presentation
- index: 0
  title: Architecture Overview
  purpose: example
  theme: light
  layout: text
  body:
    - type: image
      src: ./images/placeholder.png
      caption:
        type: label
        text: Figure 1 — system components and data flow
        style: caption
```

## Image — with caption, dark

```presentation
- index: 0
  title: Architecture Overview
  purpose: example
  theme: dark
  layout: text
  body:
    - type: image
      src: ./images/placeholder.png
      caption:
        type: label
        text: Figure 1 — system components and data flow
        style: caption
```
