# AI Talyer

> Turning What's Left Into What's Next.

The public website for **AI Talyer**, a static, single-page marketing site with sections for the home page, solutions, about, and team. It is built with [Parcel](https://parceljs.org/) and deployed to [Azure Static Web Apps](https://learn.microsoft.com/azure/static-web-apps/) on every push to `main`.

There is no backend, database, or form handling. The site is HTML, a small amount of CSS, and one inline script for smooth scrolling and fade-in animations.

---

## Quick start

You need a current Node.js LTS release and npm.

```bash
git clone https://github.com/bluestella/ai-talyer.git
cd ai-talyer
npm install
npm run build
```

The production build is written to `dist/`. Open `dist/index.html` in a browser, or serve the folder with any static file server, to check it.

For local development with live reload:

```bash
npx parcel src/index.html
```

Parcel prints the local URL when the dev server starts.

---

## Project structure

```
ai-talyer/
├── src/
│   ├── index.html        # Main site. The only Parcel entry point (see package.json "source").
│   ├── index3.html       # Alternate landing page. Not linked and not built. See Known issues.
│   ├── css/
│   │   └── index.css     # Tailwind v4 entry. Only linked from index3.html. See Known issues.
│   ├── img/              # Team and brand photos, referenced as ./img/... from HTML
│   ├── icons/            # Favicons and app icons (not referenced by index.html yet)
│   └── robots.txt
├── .github/workflows/
│   └── azure-static-web-apps-*.yml   # Build and deploy pipeline
├── .postcssrc            # PostCSS config (Tailwind v4 plugin)
├── package.json          # Scripts and dev dependencies
└── .gitignore            # Ignores node_modules, dist, .parcel-cache, logs
```

Parcel reads `src/index.html`, bundles what it references, and writes the output to `dist/`. Everything in `dist/` is generated, so do not edit it by hand.

---

## Scripts

| Command | What it does |
| --- | --- |
| `npm install` | Installs dependencies. |
| `npm run build` | Runs `parcel build src/index.html --dist-dir dist`, producing the deployable site in `dist/`. |
| `npx parcel src/index.html` | Starts the Parcel dev server with live reload. |
| `npm test` | Currently a placeholder that exits with an error. See Known issues. |

---

## Deployment

The workflow in `.github/workflows/` runs on pushes and pull requests that target `main`:

1. **Build.** Checks out the repo, installs Parcel, and runs `npm run build`.
2. **Deploy.** Uploads `./dist` to Azure Static Web Apps using the repository secret `AZURE_STATIC_WEB_APPS_API_TOKEN_SALMON_BAY_0148A1A00`.
3. **Preview.** Pull requests into `main` get a preview environment. When the PR closes, the close job removes it.

Pushes to `main` deploy to production. Do not push to `main` directly. Open a pull request so the preview can be checked first.

---

## Known issues

These are real gaps in the current repo. Fix them as part of the normal workflow, and remove an item when it is resolved.

1. **Builds are not reproducible.** No lockfile is committed, `parcel` is pinned to `"*"` in `devDependencies`, and CI runs `npm install parcel`. A build can change without any code change.
2. **The Tailwind v4 pipeline is not used by the main page.** `src/index.html` loads Tailwind from the Play CDN (`cdn.tailwindcss.com`) and never imports `src/css/index.css`. The PostCSS and Tailwind v4 setup applies only to `index3.html`, which Parcel does not build.
3. **`index3.html` is orphaned.** Nothing links to it and the build does not include it. Either wire it in deliberately, or move it out of `src/`.
4. **A file name contains a space.** `src/img/DSC_9748 sc.jpg` is referenced with a literal space. It works, but it breaks naive shell scripts and URLs. Rename it to kebab-case.
5. **Navigation contains placeholder links.** Several `href="#"` links point nowhere.
6. **Icons and a web manifest are not wired up.** `src/icons/` is not referenced by any HTML, and no `manifest.webmanifest` exists, even though the Parcel manifest transformer is installed.
7. **No tests.** `npm test` exits with an error.
8. **Third-party runtime dependencies.** The page loads Tailwind from a CDN, fonts from Google Fonts, and photos from Unsplash. If any of these are unavailable, the page degrades.
9. **Metadata is empty.** `package.json` has an empty `description` and `author`.
10. **Some photos are far too large.** `npm run build` warns about `src/img/tamps.jpg` (about 3.7 MB) and `src/img/DSC_9748 sc.jpg` (about 1.7 MB). Resize and recompress them to meet the image standard below.

---

## Standards

These apply to every change in this repo. Reviewers should check them.

### Branches

- `main` is production. Only merge into it through a reviewed pull request.
- Work on a short-lived branch named for the change, such as `feat/team-section-layout` or `fix/nav-placeholder-links`.
- Keep a branch focused on one change. Split unrelated edits into separate branches.

### Commits

Use [Conventional Commits](https://www.conventionalcommits.org/), as the existing history does:

```
<type>(<optional scope>): <short summary in the imperative mood>
```

Common types: `feat`, `fix`, `style` (visual changes with no behaviour change), `ci`, `docs`, `chore`, `refactor`.

Examples from this repo:

```
feat: update team section with new CEO information and add CSO role
style(index): update color scheme and typography for elegant branding
ci: update parcel to latest version in workflow
```

Keep the summary under about 72 characters. Put the reason for a non-obvious change in the body.

### HTML

- Use HTML5 with `<!DOCTYPE html>`, `lang="en"`, `meta charset="UTF-8"`, and the viewport meta tag. Every page needs a unique, descriptive `<title>`.
- Use semantic elements (`header`, `nav`, `main`, `section`, `footer`) and give each `<section>` an `id` that matches its navigation link.
- Every `<img>` needs meaningful `alt` text, or `alt=""` if it is decorative.
- Every link must point somewhere real. Do not commit `href="#"` placeholders. If a link is not ready, leave it out.
- Keep inline `<script>` to a few lines. Move larger code into a file under `src/` so Parcel can bundle and minify it.

### CSS

- Pick one styling approach per page and say which one in the change. The site currently uses both the Play CDN and the Tailwind v4 build. Known issue 2 tracks consolidating these.
- Define colours and fonts once as CSS custom properties on `:root`, and reuse them. Do not repeat hex values across the page.
- Make every layout work at phone width. Test at 375px and at desktop width before opening a PR.
- Respect `prefers-reduced-motion` for any new animation.

### Images and other assets

- File names are lowercase kebab-case with no spaces, for example `team-grace.jpg`.
- Compress images before committing. Photos should be no wider than they are displayed, and ideally under about 300 KB.
- Give every new asset a `width` and `height` (or an aspect ratio) so the layout does not shift as it loads.
- Reference local assets with a relative path (`./img/...`) so Parcel bundles them. Do not hard-code absolute paths.
- Do not add external image hosts without a reason. Prefer committing the file.

### Dependencies

- Pin direct dependencies to exact versions, or to a range you have verified, and commit the lockfile (`package-lock.json`) with every dependency change. This is how Known issue 1 gets fixed.
- Add a dependency only if it is needed. Explain why in the pull request.
- Do not add a runtime dependency for something plain HTML and CSS can do.

### Content

- Do not include personal contact details, private email addresses, or internal URLs in the page or in commits. Use the approved public contact channel.
- Team bios and photos must be approved by the person they describe before they are published.
- Check spelling of the company name (**AI Talyer**) and the tagline against the brand references before publishing copy changes.

### Accessibility and performance

- Text contrast must meet WCAG 2.1 AA (4.5:1 for body text).
- Interactive elements must be reachable and usable with the keyboard, and show a visible focus state.
- Keep the home page lightweight. Avoid large unoptimised images and render-blocking scripts.

### Documentation (this file)

- Update this README in the same pull request as any change that affects setup, scripts, structure, deployment, or the standards above.
- Remove a Known issues entry when it is fixed, and do not leave it in as history.
- Write for a new developer who has never seen the repo. Put the most useful information first, and show commands rather than describing them.

---

## Contributing

1. Create a branch from an up-to-date `main`.
2. Make the change and run `npm run build`. The build must succeed.
3. Check the change at phone and desktop widths, and with the keyboard.
4. Update this README if the change affects anything it documents.
5. Commit using the format above and open a pull request into `main`.
6. Wait for the preview deployment, check it, and request review.

Reviewers check the change against the Standards section. A change that breaks the build, adds a placeholder link, or drops the lockfile should be sent back.

---

## Links

- Repository: https://github.com/bluestella/ai-talyer
- Issues: https://github.com/bluestella/ai-talyer/issues
- Parcel documentation: https://parceljs.org/
- Tailwind CSS documentation: https://tailwindcss.com/docs
