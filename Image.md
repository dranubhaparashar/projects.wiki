# How to Store the Generated Cover Image for Your Fuwari Post

Use these steps to save the generated pole-detection image and connect it to your post.

## 1. Download the generated image
Save the generated image from ChatGPT to your computer.

Suggested name:

```text
cover.png
```

If the downloaded file already has a different name, rename it to:

```text
cover.png
```

---

## 2. Place the image in your post folder

Create this folder structure inside your website project:

```text
src/content/posts/
└── pole-detection/
    ├── cover.png
    └── index.mdx
```

- Put the image file inside the `pole-detection` folder
- Keep it in the same folder as your `index.mdx`

---

## 3. Add the image in frontmatter

At the top of your `index.mdx`, use:

```md
---
title: AI-Powered Pole Validation
published: 2026-03-31
description: AI-powered pole validation using GIS, imagery, OCR, and multi-system data reconciliation.
image: ./cover.png
tags: [AI, Portfolio]
category: Guides
draft: false
---
```

The line below is what shows the big cover image on the post page:

```md
image: ./cover.png
```

---

## 4. Add optional image credit below the GitHub card

If you want to show a source line below the cover image area, add this in the post body:

```md
::github{repo="dranubhaparashar/Pole-Detection"}

> Cover image source: AI-generated project illustration
```

If you want to mention that the image was generated specifically for this blog, use:

```md
> Cover image source: AI-generated image created for the Pole Detection project post.
```

---

## 5. Full example structure

```text
src/content/posts/
└── pole-detection/
    ├── cover.png
    └── index.mdx
```

Example `index.mdx` start:

```md
---
title: AI-Powered Pole Validation
published: 2026-03-31
description: AI-powered pole validation using GIS, imagery, OCR, and multi-system data reconciliation.
image: ./cover.png
tags: [AI, Portfolio]
category: Guides
draft: false
---

> Building an AI system that doesn’t just **detect poles** — but **validates and decides**.

::github{repo="dranubhaparashar/Pole-Detection"}

> Cover image source: AI-generated project illustration
```

---

## 6. If the image does not show

Check these points:

- The file name is exactly `cover.png`
- The file is in the same folder as `index.mdx`
- The frontmatter contains `image: ./cover.png`
- The image is committed to Git
- You rebuilt the site after adding the image

---

## 7. Git commands to save the image and post

After placing the image and updating the post:

```bash
git add src/content/posts/pole-detection/cover.png
git add src/content/posts/pole-detection/index.mdx
git commit -m "Add pole detection cover image"
git push origin gh-pages
```

---

## 8. Suggested README note

You can also add this short note in your README:

```md
The blog cover image for the Pole Detection post is stored at:

`src/content/posts/pole-detection/cover.png`

and referenced in the MDX frontmatter as:

`image: ./cover.png`
```
