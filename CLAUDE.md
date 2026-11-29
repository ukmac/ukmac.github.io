# ukmac.net — Claude notes

Hugo blog (hugo-theme-stack) deployed to GitHub Pages by `.github/workflows/pages-deploy.yml` on every push to `main`. Pushing to `main` publishes to the live site.

## Writing a new post

When Scott asks to write or create a new post, follow this process:

1. **Ask for the details**, in one message:
   - **Subject / title**
   - **Category**: usually one of Apple, Daily Post, Microsoft, Cycling, Videos, Zwift, Hints and Tips, Humour, Cyber Security
   - **Tags** (optional): e.g. Apps, Strava, Zwift, Hints and Tips, PowerApps
   - **Content**: rough notes or finished text, plus any links
   - **Daily Links** (optional): link + one-line description pairs
   - **Images / embeds** (optional): file paths for images (the first can be the cover), Strava/YouTube embed code
2. **Create the post** as a page bundle using the template in `archetypes/post/index.md`:
   - Folder: `content/post/YYYY-MM-DD-short-slug/index.md` (today's date unless told otherwise)
   - Front matter: `title`, `slug:` set to a short kebab-case slug (empty slugs fall back to the title, so punctuation like "...." ends up in the URL), and `description:`, quoted `date: "YYYY-MM-DDTHH:MM:SSZ"`, `image:` (cover filename in the bundle or empty), `categories:` list, `tags:` list (omit the `tags:` block if none)
   - Copy any images into the post folder and reference them by filename
   - Embeds go inside `{{< rawhtml >}} ... {{< /rawhtml >}}` (Goldmark `unsafe` is off)
   - End with the `## Daily Links` table only if links were given
3. **Match Scott's voice**: first person, informal British English, short paragraphs, inline links to apps/places. Tidy up spelling and grammar, but keep his words and don't pad or add marketing tone.
4. **Show the draft** and iterate until Scott says he's happy. If Hugo is installed, `hugo server -D` gives a local preview.
5. **Publish only when asked**: when Scott says to push/publish, commit just that post's folder with a message like `Add post: <title>` and `git push origin main`. Remind him it goes live after the Pages workflow finishes (a minute or two).

## Writing a link post (Daring Fireball style)

Link posts live in `content/link/` and are separate from blog posts. Their title goes to the external URL (with a →), the body is Scott's comment, and a ∞ links to the post's own page at `/l/<slug>/`. They show in full on the homepage stream (because `link` is in `mainSections` in `config.yaml`), on `/link/`, and in the RSS feeds, where the item links to the external page.

When Scott asks for a new link or link post:

1. **Ask for**: the **URL**, a **title** (or offer to use the linked page's title), his **comment**, any **quote** to include from the page, and optional **tags**.
2. **Create** `content/link/YYYY-MM-DD-short-slug.md` from `archetypes/link.md`: `title`, `slug` (short kebab-case), `link`, quoted `date`, optional `tags`. No categories, no cover image, no Daily Links table. Quotes go in a `>` blockquote.
3. **Same voice, review and publish rules** as blog posts above (commit message `Add link: <title>`).

Site overrides that make this work, in case the theme is updated: `layouts/partials/article/components/details.html`, `layouts/partials/article-list/default.html`, `layouts/_default/rss.xml`, `layouts/link/list.html` and the link-post styles in `assets/scss/custom.scss`.

## Local preview

Hugo is installed with Homebrew. `hugo server -D` previews the site, but the stylesheet needs Dart Sass (`brew install sass/sass/sass`), which the deploy workflow installs on GitHub.
