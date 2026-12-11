# kotiful-blog

Source of truth for kotiful.app/blog. One folder per post:

```
posts/<slug>/post.md        # YAML front matter + Markdown body (see posts/_template/post.md)
posts/<slug>/hero.jpg       # ≥1200 px wide; the 1200×630 OG image is generated from it
posts/<slug>/*.jpg|png|webp # inline images, referenced as ./file.jpg
```

Only `status: published` posts are built. Topics: olive-young · ingredients · seoul-shopping · label-decoder · app-vs-app · data.
The server pulls this repo (no token needed), validates every post and builds it; nothing appears on the site until a batch is published.
