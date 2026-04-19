---
theme: default
title: Why Use Slidev Instead of PowerPoint or Keynote?
info: |
  A short deck on where Slidev fits best for modern, technical presentations.
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Why Use Slidev

## Instead of PowerPoint or Keynote?

Presentations as code, not as a pile of manual formatting.

<div class="pt-8 text-sm opacity-75">
Built with Markdown, Vue, Vite, and the Slidev CLI.
</div>

---
layout: section
---

# The Core Idea

---

# Slidev treats slides like a project

<div class="grid grid-cols-2 gap-8 pt-6 text-left">
<div>

### PowerPoint / Keynote

- Great for visual editing
- Optimized for manual layout work
- Easy to start, harder to scale
- Content and styling drift over time

</div>
<div>

### Slidev

- Write in Markdown
- Reuse web tooling and version control
- Keep structure, theme, and content in files
- Make large decks easier to maintain

</div>
</div>

---

# 1. Writing is faster when content comes first

- Slidev uses Markdown, so drafting feels like writing notes instead of dragging boxes.
- Headings, lists, speaker flow, and code samples stay readable in raw source.
- Global edits are trivial: rename a section, restructure a slide, update repeated phrasing.

```md
---
layout: center
---

# One idea

- Clear point
- Example
- Next action
```

---

# 2. Version control changes the workflow

- Your slides live in plain text, so Git diffs are meaningful.
- Branches, reviews, PRs, and change history work the same way they do for docs and code.
- Teams can collaborate without emailing around `final_v7_really_final.pptx`.

```bash
git diff slides.md
git blame slides.md
git checkout -b talk/cfp-version
```

---

# 3. It is built for technical presentations

<div class="grid grid-cols-2 gap-8 pt-4 text-left">
<div>

Slidev ships with first-class support for:

- Syntax-highlighted code
- Live coding workflows
- Vue components inside slides
- Mermaid diagrams
- Math via KaTeX

</div>
<div>

That means fewer screenshots and fewer compromises when the presentation itself is technical.

</div>
</div>

```mermaid {scale: 0.8}
flowchart LR
  A[Idea] --> B[Markdown]
  B --> C[Code / Diagrams / Components]
  C --> D[Interactive Presentation]
```

---

# 4. Design stays programmable

- Themes, layouts, components, and utility classes make decks consistent.
- Repeated patterns become reusable instead of manually copied.
- You can get polished visuals without fighting slide-by-slide formatting drift.

<div class="grid grid-cols-3 gap-4 pt-6 text-sm">
  <div class="rounded bg-zinc-100 p-4 dark:bg-zinc-800">
    <div class="font-bold">Layout</div>
    <div>Reusable structure</div>
  </div>
  <div class="rounded bg-zinc-100 p-4 dark:bg-zinc-800">
    <div class="font-bold">Theme</div>
    <div>Shared visual language</div>
  </div>
  <div class="rounded bg-zinc-100 p-4 dark:bg-zinc-800">
    <div class="font-bold">Component</div>
    <div>Custom building blocks</div>
  </div>
</div>

---

# 5. Modern output formats matter

- Run locally with a dev server for fast iteration.
- Export to PDF, PPTX, or static web output when needed.
- Host decks online like a small web app instead of treating them as a dead file.

This is especially useful when a presentation needs to keep evolving after the live talk.

---

# When Slidev wins clearly

- Engineering talks
- Developer advocacy and product demos
- Internal architecture reviews
- Training decks with code or diagrams
- Presentations you expect to update repeatedly
- Talks you want to review, version, or publish online

---

# When PowerPoint or Keynote may still be better

- Non-technical teams that want pure WYSIWYG editing
- Highly visual decks built by designers in a familiar slide UI
- Environments where local Node tooling is a non-starter
- One-off presentations where collaboration and reuse do not matter

The point is not that Slidev replaces everything. It is that it is a better fit for a specific class of presentation work.

---

# Bottom line

## Use Slidev when your presentation benefits from the same qualities you want in software:

### speed, reuse, reviewability, automation, and precision.

PowerPoint and Keynote are slide editors.

Slidev is a presentation workflow.
