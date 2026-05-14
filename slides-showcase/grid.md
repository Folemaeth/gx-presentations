---
title: Layout — Grid
---

Heading + card grid. Each card: required `heading`, optional `text`, optional `icon` (catalog-relative image path).

`GridLayout` auto-switches columns: **1–3 items → 1 column**, **4+ items → 2 columns**.

## 2 items, 1 column — light, no icon

```presentation
- index: 0
  title: Two Features
  purpose: example
  theme: light
  layout: grid
  body: []
  items:
    - heading: Fast
    - heading: Reliable
```

## 2 items, 1 column — dark, with text

```presentation
- index: 0
  title: Two Features
  purpose: example
  theme: dark
  layout: grid
  body: []
  items:
    - heading: Fast
      text: Processes requests in under 50 ms
    - heading: Reliable
      text: 99.9% uptime SLA
```

## 3 items, 1 column — light, with text

```presentation
- index: 0
  title: Three Steps
  purpose: example
  theme: light
  layout: grid
  body: []
  items:
    - heading: Step 1 — Plan
      text: Define scope and stakeholders
    - heading: Step 2 — Build
      text: Iterate in two-week sprints
    - heading: Step 3 — Ship
      text: Deploy with zero-downtime rollout
```

## 4 items, 2 columns — light, with text

```presentation
- index: 0
  title: Four Pillars
  purpose: example
  theme: light
  layout: grid
  body: []
  items:
    - heading: Security
      text: End-to-end encryption
    - heading: Performance
      text: Sub-100 ms p99 latency
    - heading: Scalability
      text: Horizontal auto-scaling
    - heading: Observability
      text: Full trace and log pipeline
```

## 4 items, 2 columns — dark, with text

```presentation
- index: 0
  title: Four Pillars
  purpose: example
  theme: dark
  layout: grid
  body: []
  items:
    - heading: Security
      text: End-to-end encryption
    - heading: Performance
      text: Sub-100 ms p99 latency
    - heading: Scalability
      text: Horizontal auto-scaling
    - heading: Observability
      text: Full trace and log pipeline
```

## 6 items, 2 columns — light, with text

```presentation
- index: 0
  title: Six Highlights
  purpose: example
  theme: light
  layout: grid
  body: []
  items:
    - heading: Open Source
      text: MIT licensed, community driven
    - heading: Cross-Platform
      text: Windows, macOS, Linux, browser
    - heading: Git Integration
      text: GitHub, GitLab, Bitbucket, Gitea
    - heading: Offline First
      text: All data stored locally in Markdown
    - heading: Visual Editor
      text: WYSIWYG for non-technical writers
    - heading: Doc Portal
      text: Publish as a static documentation site
```

## 6 items, 2 columns — dark, with text

```presentation
- index: 0
  title: Six Highlights
  purpose: example
  theme: dark
  layout: grid
  body: []
  items:
    - heading: Open Source
      text: MIT licensed, community driven
    - heading: Cross-Platform
      text: Windows, macOS, Linux, browser
    - heading: Git Integration
      text: GitHub, GitLab, Bitbucket, Gitea
    - heading: Offline First
      text: All data stored locally in Markdown
    - heading: Visual Editor
      text: WYSIWYG for non-technical writers
    - heading: Doc Portal
      text: Publish as a static documentation site
```
