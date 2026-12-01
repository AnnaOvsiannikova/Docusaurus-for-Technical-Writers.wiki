## Summary

Use this reference to find the main folders and files in your Docusaurus project.
The examples use the project name `my-website`. Some file names may be different in your project.

## Main Folders

| Folder | What it contains |
| --- | --- |
| `docs/` | Your documentation pages, usually written in Markdown. |
| `blog/` | Blog posts and related files. |
| `src/` | Files for custom pages, site design, and reusable parts of the site. |
| `src/css/` | Files that control the site's appearance, such as colors and fonts. |
| `src/pages/` | Standalone pages, such as the home page. These are separate from the pages in `docs`. |
| `static/` | Files copied into the built site without changes. |
| `static/img/` | Images, such as the site logo. |
| `node_modules/` | Software packages installed for your project. You do not normally edit these files. |
| `build/` | Files created by `npm run build` for publishing your site. This folder appears after a successful build. |

## Main Files

| File | What it is used for |
| --- | --- |
| `docusaurus.config.js` | Site settings, such as the title, website address, and top navigation links. |
| `sidebars.js` | Settings for the documentation sidebar. It can use your folder structure to create the menu automatically. |
| `package.json` | Project information, required software packages, and commands such as `start` and `build`. |
| `package-lock.json` | Exact package versions recorded by npm. You do not normally edit this file yourself. |
| `README.md` | Notes about the project and how to work with it. It is not a documentation page in your site. |
| `src/css/custom.css` | Custom styles for the site, such as colors and fonts. |
| `src/pages/index.js` | The home page in the JavaScript project used in this guide. |
| `src/pages/styles.module.css` | Styles used by the home page when this file is included in your project. |

Projects that use Yarn may have `yarn.lock` instead of `package-lock.json`. The tasks in this guide use npm.

## Folders Used in This Guide

These folders are added in the earlier tasks. They may not be present in a new project.

| Folder | What it contains |
| --- | --- |
| `docs/assets/` | Images added in Add an Image. |
| `docs/guides/` | Pages grouped in the sidebar in Create a Sidebar Category. |

## Example Structure

This example shows selected folders and files after you complete the earlier tasks. It is not a full list.

```text
my-website/
├── blog/
├── docs/
│   ├── assets/
│   │   └── example.png
│   ├── guides/
│   │   ├── features.md
│   │   └── start.md
│   └── greeting.md
├── src/
│   ├── css/
│   │   └── custom.css
│   └── pages/
│       ├── index.js
│       └── styles.module.css
├── static/
│   └── img/
├── build/
├── node_modules/
├── docusaurus.config.js
├── package.json
├── package-lock.json
├── README.md
└── sidebars.js
```