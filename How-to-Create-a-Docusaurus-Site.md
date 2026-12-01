## Summary

Create a new Docusaurus project on your computer.
The project includes example pages. You can change them later to make your own site.

## Prerequisites

You need:

- An internet connection.
- Node.js version 20.0 or later.
- npm and npx.
- A folder for your project.

These tools must be installed before you start. Node.js runs the site on your computer. npm installs the software that the site needs. npx runs the tool that creates the project. You will type commands in a terminal. A terminal is an app for running commands.

## Steps

1. Open your terminal.
2. Type this command and press Enter:
   ```bash
   node -v
   ```
   This shows your Node.js version. It must be 20.0 or later.
3. Go to the folder where you want to keep your project:
   ```bash
   cd "path-to-your-folder"
   ```
   Replace `path-to-your-folder` with your folder path. Keep the quotation marks.
   The `cd` command changes your current folder.
4. Type this command and press Enter:
   ```bash
   npx create-docusaurus@latest my-website classic
   ```
   This command creates a new folder called `my-website`. Do not use a location that already has a folder with this name.
   The command uses the latest project creation tool.
   `classic` is the template name. A template gives you example pages and basic site settings.
5. Follow the instructions in the terminal. Wait for the setup to finish.
6. Go to your new project folder:
   ```bash
   cd my-website
   ```

## Result

You now have a Docusaurus project in the `my-website` folder. Your terminal is in this folder.
The project is on your computer. The site is not running or online yet.

## Example

You want to call your project `writer-docs`.
Use this command instead of the command in step 4:
```bash
npx create-docusaurus@latest writer-docs classic
```
After the setup finishes, go to the new folder:
```bash
cd writer-docs
```
Your project is now in the `writer-docs` folder.