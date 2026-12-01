
## Summary

A Docusaurus project has folders and files for your website.
This topic explains the main folders and files. It helps you understand where your text, images, and site settings are.

## Detailed Overview

### The project folder

The project folder holds the files for your site. In this example, its name is `my-website`.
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

### Content folders

Your site has different folders for different types of content.

- `docs/` holds your documentation pages. You write these pages in Markdown.
- `blog/` holds your blog posts. You can write them in Markdown too.
- `src/pages/` holds other pages, such as the home page.
- `static/img/` is a place for images, such as screenshots.

Documentation pages and other pages are not the same. Pages in `docs/` can have a documentation sidebar. Pages in `src/pages/` do not have this sidebar.
A sidebar is a menu next to the page content. It helps readers find other documentation pages.

### Site files

Some files control how your site looks and works.

- `docusaurus.config.js` holds site settings.
- `sidebars.js` defines the documentation sidebar.
- `package.json` lists the software packages that the site needs. A package is a set of software files used by the project.
- `src/css/custom.css` controls parts of the site's design, such as colours and fonts.
- `src/pages/index.js` is the home page in this example.

Your project may have more files than this example.

## Example

Imagine that you write a user guide for a small app.
Your project has these files:

```text
my-website/
├── docs/
│   └── user-guide.md
└── static/
    └── img/
        └── app-screen.png
```

This tree shows only the files for the example.

* `user-guide.md` holds the guide text.
* `app-screen.png` is a screenshot of the app.

Docusaurus uses the Markdown file to make a documentation page. The screenshot can appear on that page when you add an image link to the text.