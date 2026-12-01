## Summary

Use this reference to find where to add content, change settings, or check generated files in your Docusaurus project.

File names may be different in your project.

## Content

| Location | Purpose |
| --- | --- |
| `docs/` | Documentation pages written in Markdown. |
| `blog/` | Blog posts and related files. |
| `static/` | Files copied into the built site without changes. Add or update the original files here. |
| `static/img/` | Images such as the site logo. |
| `src/pages/` | Standalone pages, separate from the documentation in `docs`. |
| `README.md` | Notes about working with the project. This file is not displayed as a page on your site. |

The earlier tasks in this guide also use these locations:

| Location | Purpose |
| --- | --- |
| `docs/greeting.md` | The page created in Create a Documentation Page. |
| `docs/assets/` | Images added in Add an Image. |
| `docs/guides/` | Pages grouped in Create a Sidebar Category. |

## Settings and Appearance

| File | Purpose |
| --- | --- |
| `docusaurus.config.js` | Site settings, such as the title, website address, and top navigation links. |
| `sidebars.js` | Documentation sidebar settings, including automatic menu generation from folders. |
| `src/css/custom.css` | Site styles, such as colors and fonts. |
| `src/pages/index.js` | Home page content in the JavaScript project used in this guide. |
| `src/pages/styles.module.css` | Home page styles, if this file is present. |

## Packages and Generated Files

| Location | Purpose | Editing |
| --- | --- | --- |
| `package.json` | Project information, required software packages, and commands such as `start` and `build`. | Edit when you need to change packages or project commands. |
| `package-lock.json` | Exact package versions recorded by npm. | Normally updated by npm, not by hand. |
| `node_modules/` | Installed software packages. | Do not edit these files directly. |
| `build/` | Site files created by `npm run build` for publishing. | Edit the original project files, then build again. |

The tasks in this guide use npm. Projects that use Yarn may have `yarn.lock` instead of `package-lock.json`.