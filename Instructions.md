# GitHub Pages + Astro + Fuwari Setup Instructions

This document combines the commands and notes used to set up, build, deploy, and publish posts for the website:

`https://dranubhaparashar.github.io/projects/`

---

## 1. Initialize the GitHub Pages branch

```bash
git init
git checkout -b gh-pages
git remote add origin https://github.com/dranubhaparashar/projects.git
git add .
git commit -m "Deploy site to GitHub Pages"
git push -f origin gh-pages
```

---

## 2. Configure Astro first

Set the Astro config correctly before deployment:

```js
export default defineConfig({
  site: "https://dranubhaparashar.github.io",
  base: "/projects",
})
```

Then push the changes:

```bash
git add .
git commit -m "Update website"
git push origin gh-pages
```

---

## 3. Install Astro and dependencies

```bash
pnpm add -D astro
pnpm install
pnpm build
```

---

## 4. Add Pagefind for search

```bash
pnpm add -D pagefind
pnpm build
```

---

## 5. Add GitHub Pages deploy workflow

```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Pages deploy workflow"
git push origin gh-pages
```

You may also use:

```bash
git add .
git commit -m "Set up GitHub Pages deployment"
git push origin gh-pages
```

---

## 6. Fix GitHub Pages deployment for Astro

If needed, remove the Jekyll workflow and keep the correct Astro deploy workflow:

```bash
git add .github/workflows/deploy.yml
git rm .github/workflows/jekyll-gh-pages.yml
git commit -m "Fix GitHub Pages deployment for Astro"
git push origin gh-pages
```

---

## 7. Run locally for development

```bash
pnpm install
pnpm dev
```

---

## 8. Build and preview locally

```bash
pnpm build
pnpm preview
```

---

## 9. Enable site banner and push

```bash
pnpm build
git add .
git commit -m "Enable site banner"
git push origin gh-pages
```

---

## 10. Create a new post

```bash
pnpm new-post pole-detection
```

Default post template:

```md
---
title: My New Post
published: 2026-03-31
description: This is my new post.
tags: [AI, Portfolio]
category: Guides
draft: false
---

Write your post here.
```

---

## 11. Build and publish the new post

```bash
pnpm build
git add .
git commit -m "Add new post"
git pull --rebase origin gh-pages
git push origin gh-pages
```

---

## 12. Quick command reference

### Initial deployment
```bash
git init
git checkout -b gh-pages
git remote add origin https://github.com/dranubhaparashar/projects.git
git add .
git commit -m "Deploy site to GitHub Pages"
git push -f origin gh-pages
```

### Standard update flow
```bash
git add .
git commit -m "Update website"
git push origin gh-pages
```

### Local development
```bash
pnpm install
pnpm dev
```

### Production build
```bash
pnpm build
pnpm preview
```

### New post workflow
```bash
pnpm new-post pole-detection
pnpm build
git add .
git commit -m "Add new post"
git pull --rebase origin gh-pages
git push origin gh-pages
```

---

## 13. Notes

- The website base URL is:
  `https://dranubhaparashar.github.io/projects/`
- Deployment branch is:
  `gh-pages`
- Astro config must include:
  - `site: "https://dranubhaparashar.github.io"`
  - `base: "/projects"`
- Use `pnpm build` before pushing major changes.
- Use `git pull --rebase origin gh-pages` before push when publishing a new post to avoid conflicts.

---

## 14. Recommended order for a fresh setup

```bash
pnpm add -D astro
pnpm install
pnpm add -D pagefind
pnpm build
git init
git checkout -b gh-pages
git remote add origin https://github.com/dranubhaparashar/projects.git
git add .
git commit -m "Deploy site to GitHub Pages"
git push -f origin gh-pages
```
