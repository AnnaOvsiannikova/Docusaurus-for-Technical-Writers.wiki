## Summary

A Docusaurus project has folders and files for your website.
This topic explains the main folders and files. It helps you understand where your text, images, and site settings are.

## Detailed Overview

### The project folder

The project folder holds the files for your site.
The classic template gives you a site with example pages and a blog. A template is a starting point for your site.
This tree shows the main folders and some files. It is not a full list.

```text
my-website/
├── blog/
├── docs/
├── src/
│   ├── css/
│   │   └── custom.css
│   └── pages/
│       └── index.js
├── static/
│   └── img/
├── docusaurus.config.js
├── package.json
└── sidebars.js
```

The screenshot below shows a project file list on GitHub.

<img width="682" height="412" alt="project file list" src="https://github.com/user-attachments/assets/a4acc3c5-e259-4b1f-800e-44bf65ea9067" />

### Content folders

Different folders hold different types of content.

- `docs/` holds your documentation pages. You write these pages in Markdown.
- `blog/` holds your blog posts.
- `src/pages/` holds other pages, such as the home page.
- `static/img/` is a place for images, such as screenshots.

Documentation pages can have a sidebar. A sidebar is a menu next to the page content. It helps readers find other documentation pages.

### Site files

Some files control how your site looks and works.

- `docusaurus.config.js` holds site settings.
- `sidebars.js` defines the documentation sidebar.
- `package.json` lists the software packages that the site needs. A package is a set of software files used by the project.
- `src/css/custom.css` controls parts of the site's design, such as colours and fonts.
- `src/pages/index.js` is the home page in this example.

The screenshot also shows `.gitignore`, `README.md`, and `package-lock.json`. These files are not included in the tree above.
Your project may have more files than this tree shows.

## Example

Imagine that you write a user guide for an app.
Your project has these files:

```text
my-website/
├── docs/
│   └── user-guide.md
└── static/
    └── img/
        └── app-screen.png
```

This tree shows only the files for this example.

* `user-guide.md` holds the guide text.
* `app-screen.png` is a screenshot of the app.

Docusaurus uses the Markdown file to make a documentation page. You can show the screenshot on that page by adding an image link to the text.