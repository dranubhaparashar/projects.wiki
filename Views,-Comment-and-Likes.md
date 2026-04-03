# Blog Comments, Reactions, and Views Setup Notes

## Objective

Add the following to the Astro blog:

- **Comments** on each post
- **Reactions / likes** on each post
- **Visible post views** on each post
- **Site-wide tracking** for page visits

---

## Final Tool Choices

### 1. Comments + Reactions / Likes
Used **giscus**.

Why:
- powered by **GitHub Discussions**
- works well for a static Astro site
- reactions can be enabled on the discussion
- no custom backend needed

### 2. Post Views / Visit Tracking
Used **GoatCounter**.

Why:
- lightweight analytics for a static site
- can track visits globally
- can show visible views on each post

---

## Files Touched

### For comments / likes
- `src/components/GiscusComments.astro`
- `src/pages/posts/[...slug].astro`

### For views / analytics
- `src/layouts/Layout.astro`
- `src/pages/posts/[...slug].astro`

---

## What Was Done for giscus

### 1. Created a reusable Astro component
Created:

```text
src/components/GiscusComments.astro
```

This file contains the giscus script.

Template used:

```astro
<section class="mt-10">
  <script
    src="https://giscus.app/client.js"
    data-repo="dranubhaparashar/projects"
    data-repo-id="REAL_REPO_ID"
    data-category="Blog Comments"
    data-category-id="REAL_CATEGORY_ID"
    data-mapping="pathname"
    data-strict="0"
    data-reactions-enabled="1"
    data-emit-metadata="0"
    data-input-position="top"
    data-theme="preferred_color_scheme"
    data-lang="en"
    crossorigin="anonymous"
    async>
  </script>
</section>
```

### 2. Imported the component into the post page template

Used:

```astro
import GiscusComments from "../../components/GiscusComments.astro";
```

in:

```text
src/pages/posts/[...slug].astro
```

### 3. Rendered the component on each post page

Added:

```astro
<GiscusComments />
```

### 4. Enabled GitHub Discussions
GitHub Discussions was needed because giscus stores all comments and reactions there.

### 5. Created / selected a Discussions category
Used category:

```text
Blog Comments
```

Recommended type:
- `Announcements`

### 6. Installed the giscus GitHub App
Installed the giscus app on the repo:

```text
dranubhaparashar/projects
```

### 7. Configured giscus.app
On `https://giscus.app/`, the following values were intended:

- Repository: `dranubhaparashar/projects`
- Mapping: `pathname`
- Category: `Blog Comments`
- Reactions: enabled

This generates the real values for:
- `data-repo-id`
- `data-category-id`

### 8. Important behavior
Comments and reactions are **not stored in Astro**.
They are stored in **GitHub Discussions**.

That means:
- deleting comments happens in GitHub Discussions
- locking a thread happens in GitHub Discussions
- new comments/reactions should show on refresh without rebuilding the blog

---

## What Was Done for GoatCounter

### 1. Added site-wide tracking script
Added the GoatCounter script to:

```text
src/layouts/Layout.astro
```

Correct placement:
- inside `<head>`
- after `<slot name="head"></slot>`

Example:

```astro
<slot name="head"></slot>

<script
  data-goatcounter="https://YOUR_REAL_CODE.goatcounter.com/count"
  async
  src="//gc.zgo.at/count.js">
</script>

<link rel="alternate" type="application/rss+xml" title={profileConfig.name} href={`${Astro.site}rss.xml`}/>
```

### 2. Added visible post view container
Added this to:

```text
src/pages/posts/[...slug].astro
```

```astro
<div id="post-views" class="mb-6 text-sm text-black/50 dark:text-white/50"></div>

<script is:inline>
  var t = setInterval(function () {
    if (window.goatcounter && window.goatcounter.visit_count) {
      clearInterval(t);
      window.goatcounter.visit_count({
        append: "#post-views",
        no_branding: true,
        type: "html"
      });
    }
  }, 100);
</script>
```

### 3. Important behavior
GoatCounter needs a real site code.

This placeholder:

```text
https://YOURCODE.goatcounter.com/count
```

must be replaced with the actual GoatCounter tracking URL.

Example:

```text
https://anubhablog.goatcounter.com/count
```

If the placeholder remains, views will not work.

---

## Current Known Issues / Fixes

### 1. Giscus component placement
In the post page template, `<GiscusComments />` should be rendered **inside** `MainGridLayout`, not after it.

Correct:

```astro
<GiscusComments />
</MainGridLayout>
```

Wrong:

```astro
</MainGridLayout>
<GiscusComments />
```

### 2. Duplicate RSS links in Layout
Only keep **one** RSS line in `Layout.astro`.

### 3. GoatCounter placeholder still needs replacement
`YOURCODE` must be replaced with the real GoatCounter site code.

### 4. Giscus IDs must be real
These must not remain placeholders:

- `data-repo-id`
- `data-category-id`

They must come from `https://giscus.app/`.

---

## How Comments, Likes, and Views Work Now

### Comments
- stored in GitHub Discussions
- loaded by giscus on the post page

### Likes / Reactions
- enabled through giscus
- also stored in GitHub Discussions

### Views
- tracked by GoatCounter
- visible on the post page through `visit_count()`

---

## Moderation Notes

### To delete a comment
Go to:
- GitHub repo
- Discussions
- open the matching discussion
- delete the comment there

### To stop new comments
Lock the GitHub discussion.

### To delete the full post comment thread
Delete the discussion itself.

---

## Recommended Final Checklist

- [x] Create `GiscusComments.astro`
- [x] Import `GiscusComments` into post page
- [x] Add `<GiscusComments />` to post page
- [x] Enable GitHub Discussions
- [x] Create / use `Blog Comments` category
- [x] Install giscus GitHub App on `dranubhaparashar/projects`
- [ ] Replace `data-repo-id` with real value from giscus.app
- [ ] Replace `data-category-id` with real value from giscus.app
- [x] Add GoatCounter script to `Layout.astro`
- [x] Add `post-views` block to post page
- [ ] Replace `YOURCODE` with real GoatCounter site code
- [ ] Remove duplicate RSS lines
- [ ] Rebuild and redeploy

---

## Deployment Commands

```bash
pnpm build
git add .
git commit -m "Configure comments, reactions, and views"
git push origin gh-pages
```

---

## Summary

The blog is being configured with:

- **giscus** for comments and reactions
- **GitHub Discussions** as the storage/moderation layer
- **GoatCounter** for tracking and showing post views

The remaining work is mainly:
- replace placeholder IDs and GoatCounter code
- clean minor layout issues
- rebuild and deploy
