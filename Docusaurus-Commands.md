## Summary

Use this reference to choose a command for previewing, building, or clearing your site.
The examples use npm, like the other articles in this guide.

## Command Format

Run these commands in the terminal from your project folder. This folder contains `package.json`.
The `scripts` section in `package.json` gives short names to commands. For example:

```json
"start": "docusaurus start"
```

When you enter `npm run start`, npm runs `docusaurus start`.
You do not need to change `package.json` to use the commands listed below.

## Main Commands

| Command | Purpose | When to use it |
| --- | --- | --- |
| `npm run start` | Starts a local preview that updates when you save changes. | While writing and editing your pages. |
| `npm run build` | Creates the site files in the `build/` folder. | When you want to check the build or prepare files for publishing. |
| `npm run serve` | Shows the built site on your computer. | After a successful build, to check the result. |
| `npm run clear` | Removes temporary files and generated site files. | When you need to clear old generated files, for example after a Docusaurus update. |

`start` and `serve` show the site on your computer. They do not publish it online.

`serve` does not update the build when you edit a page. Run `npm run build` again to include your changes.

After `clear`, run `npm run build` again before using `npm run serve`.

## Preview Options

An option changes how a command works. With npm, add `--` before the options.
These options work with both `npm run start` and `npm run serve`.

| Option | Purpose | Example |
| --- | --- | --- |
| `--port 3001` | Uses port `3001` instead of the default port `3000`. The port is the number after `:` in the local site address. | `npm run start -- --port 3001` |
| `--no-open` | Starts the preview without opening the browser automatically. | `npm run start -- --no-open` |

For example, with port `3001`, the local address is usually `http://localhost:3001/`.
Use the address shown in your terminal to open the preview.