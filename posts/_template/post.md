---
title: "Sample post: how a Kotiful blog file is laid out"
slug: sample-draft
description: "A draft used to test the blog pipeline. Not for publishing."
h1: "How a Kotiful blog post file is laid out"
topic: data
primary_keyword: kotiful blog sample
date_published: 2026-12-11
date_modified: 2026-12-11
author: Kotiful Editorial
hero_image: hero.jpg
hero_alt: "athé vegan relief sun essence tube on white"
key_takeaways:
  - "Every post is one folder: post.md plus its images."
  - "Only status: published posts are built."
  - "The site shows /blog only after the publish switch is flipped."
faqs:
  - q: "Where do images go?"
    a: "In the same folder as post.md; reference them as ./file.jpg in the markdown."
  - q: "What makes a post live?"
    a: "status: published, a rebuild, and the data/blog/ENABLED switch."
sources:
  - name: "Kotiful catalog facts, 2026-12-11"
    url: "https://kotiful.app/best"
internal_links:
  - /best/korean-sunscreen
  - /ingredients/niacinamide
tags: [korean-sunscreen, niacinamide]
status: draft   # set to published when ready
---

## Why one folder per post

Short paragraphs. A **bold** word, an *italic* word, and a [link to the sunscreen list](/best/korean-sunscreen).

## Images

![Sun essence tube](./hero.jpg "The hero image again, as a figure")

## A table

| Form | Count |
|---|---|
| cream | 320 |
| stick | 90 |

> A blockquote for a quoted source.

## Checklist

1. Write the front matter.
2. Keep H2s short; they become the table of contents.
3. Put the FAQ in the front matter, not the body.
