# How to publish a new blog post

Use this as a prompt for Claude: *"Publish a new blog post following NEW-POST-GUIDE.md. Here is the text: …"*
Attach the pictures, or say where they are.

---

## 1. The post file

- **Where:** create one Markdown file in `src/content/posts/`.
- **File name = web address.** Use lowercase words joined by hyphens, with the main keyword in it.
  - Example: `scope-3-emissions-for-growing-companies.md` becomes `https://jekaterinagrinberga.com/scope-3-emissions-for-growing-companies/`.
  - Keep it short, 3–6 words.
  - **Never rename a file after publishing:** that breaks the address Google has already saved.
- **Settings block:** the file starts with this. All fields are required except `updated`.

```markdown
---
title: "Visible title on the page"
date: "2026-12-01"
excerpt: "First one or two sentences of the post (used only as a fallback)."
seoTitle: "Title shown in Google, max 60 characters"
description: "Text shown under the title in Google, max 155 characters. Says what the reader will learn and includes the main keyword."
featuredImage: "/images/descriptive-picture-name.jpg"
---
```

| Setting | Rules |
|---|---|
| `title` | The heading readers see on the page. Can be longer and more personal. **Sentence case:** capitalise only the first word and names, e.g. "Sustainability for value creation", "Does ESG matter?". Use a dash "–", not a hyphen, between two parts, and no full stop at the end. |
| `date` | Publishing date, written as `YYYY-MM-DD`. |
| `seoTitle` | **Max 60 characters.** Put the main keyword near the start and make it specific. Example: "Green, Blue or Grey Hydrogen: Is Hydrogen Sustainable?" Don't add your name: Google shows the site name anyway. |
| `description` | **Max 155 characters.** A complete sentence that says what the reader gets and repeats the main keyword naturally. |
| `featuredImage` | The picture used on the blog page card, in "Keep reading" boxes and in link previews on LinkedIn. Usually it's the first picture in the post. |
| `updated` | *(Optional, add later.)* When you substantially rewrite an old post, add `updated: "YYYY-MM-DD"`. This tells Google to come back, and the sitemap and article data use it. |

## 2. Writing the text

- **Opening paragraph:**
  - Start with a normal paragraph, not a heading or a picture.
  - Its first two sentences become the excerpt on the blog page, so they should explain what the post is about and end with a full stop.
  - Mention the main keyword in the first paragraph.
- **Bold:** use `**bold**` for a few key phrases per section, not whole sentences.
- **Paragraphs:** keep them short, 3–5 sentences. The layout makes the text justified, Roboto 18px, automatically.

## 3. Subtitles (headings)

- **Main sections:** start the line with `## `. Write them as **questions people actually search for**, because Google and AI assistants like to quote the paragraph under a question heading.
  - ✅ `## What is double materiality?`
  - ✅ `## How do you calculate Scope 3 emissions?`
  - ❌ `## Introduction`, `## Part 2`
- **Smaller headings inside a section:** use `### ` for lists of types or steps.
  - Example: `### Green hydrogen`, `### 1. Decarbonisation`.
- **How many:** aim for 4–6 `##` headings per post.
- **First sentence under each heading:** it should answer the question directly in 1–2 sentences, then go into detail.
- **Never use bold lines as fake headings.** Write `## Step 1: Identify stakeholders`, not `**Step 1: Identify stakeholders**`.
- **Don't use a single `#`:** the post title is already the page's main heading.

## 4. Pictures

- **Where:** put them in `public/images/`.
- **File names:** descriptive, in lowercase with hyphens, e.g. `cop26-solar-panel-installation.jpg`. Not `IMG_1234.jpg` or `image.png`.
- **Format and size:** JPEG for photos, at most 1600px on the longest side, compressed to quality 80. Most pictures should end up under 200 KB.
  - Ask Claude to compress them; it uses the `sharp` tool already installed.
- **In the text,** put each picture on its own line, with a blank line before and after:

  ```markdown
  ![Worker installing solar panels in a field](/images/cop26-solar-panel-installation.jpg)
  ```

- **Alt text** goes between the `[ ]`. Describe what is actually in the picture, in under 125 characters. Never leave it empty.
- **Caption (optional):** put a short line on the very next line after the picture, with a blank line between them. Max 120 characters, with **no full stop at the end**:

  ```markdown
  ![Smog over a city skyline](/images/bangkok-smog.jpg)

  Smog over Bangkok in March 2023
  ```

- **Automatic:** pictures float left or right with the text wrapping around them, at the same width as the homepage photos, and sit centred on phones. Width, height and lazy loading are added for you. Two pictures never sit side by side.
- **Choosing the side:** by default the side is picked from the file name. In a post with many pictures, alternate them yourself by adding `"left"` or `"right"` after the address:

  ```markdown
  ![Tangled overhead wires above a street](/images/philippines-street-overhead-wires.jpg "right")
  ```

## 5. Links and cross-references

- **Link to 2–3 of your own older posts** where they fit naturally in the text. This helps readers and Google.
  - Use the address **with the slash at the end** and descriptive link text:
    - ✅ `as I explained in [my post on climate risks](/climate-risks/)`
    - ❌ `[click here](/climate-risks)`
- **Ask Claude** to check the existing posts and suggest where to add links, both from the new post to older ones and from older posts back to the new one.
- **Outside sources:** link to the original source (report, regulation, study) in the text where the fact is mentioned.
- **"Further reading" list at the end:**

  ```markdown
  Further reading:

  1.  [EU Corporate Sustainability Reporting Directive](https://…)
  2.  [GHG Protocol Scope 3 Standard](https://…)
  ```

  Links in lists show in bold automatically. Links in normal paragraphs show as underlined grey text.

## 6. What happens automatically

You don't need to do any of these:

- **On the post page:** a byline ("By Jekaterina Grinberga · date") under the title, the author box with "Get in touch →" at the end, and 3 related posts under **"Keep reading"**.
- **On the blog page:** the post card, using the first two sentences as the excerpt and `featuredImage` as the picture.
- **For search engines and AI assistants:**
  - Google data telling search engines this is an article by you;
  - link preview data for LinkedIn and Facebook;
  - an entry in the **sitemap** with its date, the **RSS feed** (`/rss.xml`) and **`/llms.txt`**.

## 7. Before and after publishing

1. **Build and check:** Claude runs `npx astro build`, then checks the post in the preview on desktop and mobile. That covers headings, pictures, captions and links.
2. **Commit and push to `main`** when you're happy. GitHub Pages publishes the site in a few minutes.
3. **Google Search Console:** open **URL inspection**, paste the new post's address, click **Request indexing**. Do the same for any older posts you added links to.
4. **Share on LinkedIn** with a link to the post. The link preview uses `seoTitle`, `description` and `featuredImage`.
5. **A week later:** check **Search Console → Performance** to see which searches show the post.

## Checklist

- [ ] File name: short, keyword, hyphens
- [ ] `seoTitle` ≤ 60 characters, `description` ≤ 155 characters
- [ ] `date`, `excerpt` and `featuredImage` filled in
- [ ] Opening paragraph is plain text and mentions the main keyword
- [ ] 4–6 question-style `##` headings, each answered right below
- [ ] Pictures compressed, descriptive file names, alt text for every one
- [ ] Captions without a full stop at the end
- [ ] 2–3 links to older posts with a trailing `/`, and links back from older posts
- [ ] Sources linked, plus a "Further reading" list
- [ ] Built and checked on desktop and mobile
- [ ] Pushed, then indexing requested in Search Console
