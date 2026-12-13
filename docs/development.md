# Website development guide

This guide is for contributors making direct edits to the website's source files.

For updates, contact [Aryan](mailto:aryan.r.jha@gmail.com). For collaborator access, contact [Anamika](mailto:anamika.dubey@wsu.edu) with your GitHub username.

## Files

- `_pages/`: biographies and other pages.
- `_pages/profiles.md`: member order, portraits, links, and milestone photos.
- `_news/`: announcements.
- `_bibliography/papers.bib`: publications.
- `assets/img/`: website photos.
- `_config.yml`: site settings.

## Preview and publish

1. Start a branch from the latest `master`, make your edits, and open a pull request.
2. Wait for the build and GitHub Pages publication to finish. Your preview is at `https://anamika-dubey.github.io/previews/pr-N/`, with your PR number in place of `N`.
3. Check the affected pages, including the mobile layout, then merge the reviewed PR. The live website updates automatically.

Build progress is under [Actions](https://github.com/anamika-dubey/anamika-dubey.github.io/actions). If a page looks stale, refresh with Ctrl + Shift + R.

Edit source files on `master` or a working branch. The workflow manages `gh-pages`, which contains the generated site and previews. The site uses Jekyll; build dependencies are listed in `.github/workflows/deploy.yml`.

To reduce build emails, change your personal [GitHub Actions notification settings](https://github.com/settings/notifications).
