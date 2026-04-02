https://dranubhaparashar.github.io/projects/



git init 
git checkout -b gh-pages 
git remote add origin https://github.com/dranubhaparashar/projects.git 
git add .
git commit -m "Deploy site to GitHub Pages" 
git push -f origin gh-pages





Astro config first

export default defineConfig({
  site: "https://dranubhaparashar.github.io",
  base: "/projects",
})


git add .
git commit -m "Update website"
git push origin gh-pages


pnpm add -D astro
pnpm install
pnpm build



pnpm add -D pagefind
pnpm build






git add .github/workflows/deploy.yml
git commit -m "Add GitHub Pages deploy workflow"
git push origin gh-pages






git add .
git commit -m "Set up GitHub Pages deployment"
git push origin gh-pages


git add .github/workflows/deploy.yml
git rm .github/workflows/jekyll-gh-pages.yml
git commit -m "Fix GitHub Pages deployment for Astro"
git push origin gh-pages




pnpm install
pnpm dev


pnpm build
pnpm preview



pnpm build
git add .
git commit -m "Enable site banner"
git push origin gh-pages















pnpm new-post pole-detection




---
title: My New Post
published: 2026-03-31
description: This is my new post.
tags: [AI, Portfolio]
category: Guides
draft: false
---

Write your post here.












pnpm build
git add .
git commit -m "Add new post"
git pull --rebase origin gh-pages
git push origin gh-pages







