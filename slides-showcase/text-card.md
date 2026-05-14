---
title: Layout — Text Card
---

Same as `text` but body renders inside a rounded card centered on the slide. Best for 1–3 short blocks. Use for highlighted quotes, key statements, or a focused block of text.

## Label — all 3 styles, light

```presentation
- index: 0
  title: Key Insight
  purpose: example
  theme: light
  layout: text-card
  body:
    - type: label
      text: Heading label — prominent and bold
      style: heading
    - type: label
      text: Body label — the main message. Keep it short and punchy for best impact in card layout.
    - type: label
      text: Caption label — source, footnote, or secondary note
      style: caption
```

## Label — all 3 styles, dark

```presentation
- index: 0
  title: Key Insight
  purpose: example
  theme: dark
  layout: text-card
  body:
    - type: label
      text: Heading label — prominent and bold
      style: heading
    - type: label
      text: Body label — the main message. Keep it short and punchy for best impact in card layout.
    - type: label
      text: Caption label — source, footnote, or secondary note
      style: caption
```

## Single bold statement — light

```presentation
- index: 0
  title: Our Mission
  purpose: example
  theme: light
  layout: text-card
  body:
    - type: label
      text: Every team deserves documentation that stays in sync with the code.
      style: heading
```

## Single bold statement — dark

```presentation
- index: 0
  title: Our Mission
  purpose: example
  theme: dark
  layout: text-card
  body:
    - type: label
      text: Every team deserves documentation that stays in sync with the code.
      style: heading
```

## Multiline — stacked blocks, light

```presentation
- index: 0
  title: Rule of Thumb
  purpose: example
  theme: light
  layout: text-card
  body:
    - type: multiline
      children:
        - type: label
          text: Write docs close to code.
          style: heading
        - type: label
          text: The further docs live from the code they describe, the faster they go stale.
        - type: label
          text: Treat doc PRs the same as code PRs.
          style: caption
```

## Multiline — stacked blocks, dark

```presentation
- index: 0
  title: Rule of Thumb
  purpose: example
  theme: dark
  layout: text-card
  body:
    - type: multiline
      children:
        - type: label
          text: Write docs close to code.
          style: heading
        - type: label
          text: The further docs live from the code they describe, the faster they go stale.
        - type: label
          text: Treat doc PRs the same as code PRs.
          style: caption
```

## Multicolumn — 2 columns, light

```presentation
- index: 0
  title: Key Numbers
  purpose: example
  theme: light
  layout: text-card
  body:
    - type: multicolumn
      columns:
        - - type: label
            text: 10×
            style: heading
          - type: label
            text: Faster onboarding with structured docs
        - - type: label
            text: 80%
            style: heading
          - type: label
            text: Reduction in repeated questions to senior engineers
```

## Multicolumn — 2 columns, dark

```presentation
- index: 0
  title: Key Numbers
  purpose: example
  theme: dark
  layout: text-card
  body:
    - type: multicolumn
      columns:
        - - type: label
            text: 10×
            style: heading
          - type: label
            text: Faster onboarding with structured docs
        - - type: label
            text: 80%
            style: heading
          - type: label
            text: Reduction in repeated questions to senior engineers
```

## Image — with caption, light

```presentation
- index: 0
  title: Visual Reference
  purpose: example
  theme: light
  layout: text-card
  body:
    - type: image
      src: ./images/placeholder.png
      caption:
        type: label
        text: Figure 1 — diagram caption here
        style: caption
```

## Image — with caption, dark

```presentation
- index: 0
  title: Visual Reference
  purpose: example
  theme: dark
  layout: text-card
  body:
    - type: image
      src: ./images/placeholder.png
      caption:
        type: label
        text: Figure 1 — diagram caption here
        style: caption
```
