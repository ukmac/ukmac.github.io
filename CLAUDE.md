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
