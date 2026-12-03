## Summary

Group related pages in the sidebar, the navigation menu for your documentation.
Docusaurus can create these groups automatically from folders inside `docs`.

## Prerequisites

- Complete [Create a Documentation Page](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Add-a-Documentation-Page) and [Preview Your Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Preview-Your-Site).
- Use the project created in [Create a Docusaurus Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Create-a-Docusaurus-Site). Keep its sidebar settings unchanged.

## Steps

1. Open your project folder in your text editor.
2. Inside `docs`, create a folder named `guides`.

   Keep the existing files and folders.

3. Inside `guides`, create a file named `start.md` with this text:

   ```markdown
   # Start Here

   Learn how to start using our product.
   ```

4. In the same folder, create `features.md` with this text:

   ```markdown
   # Main Features

   Learn about the main features of our product.
   ```

5. Save both files.

   Your new files should be here:

   ```text
   my-website/
   └── docs/
       └── guides/
           ├── features.md
           └── start.md
   ```

   Other project files are not shown.

6. Start the preview if it is not already running.

   Follow Preview Your Site if you need help.

7. Open this page in your browser:

   ```text
   http://localhost:3000/docs/guides/start
   ```

   If your preview uses a different address, use it with `/docs/guides/start` after it.

8. Find `guides` in the sidebar.

   On a small screen, open the navigation menu first.

   If the pages are hidden, click the arrow next to `guides`. You should see:

   - Main Features
   - Start Here

   The links use the page titles, but their default order follows the file names. `features.md` comes before `start.md`, so **“Main Features”** appears first. If the group does not appear, check that both files are saved inside `docs/guides`.

## Result

Your sidebar contains a `guides` group with links to two pages. Click each link to open its page.

## Example

To add another page to the same group, create `docs/guides/support.md`:

```markdown
# Get Support

Find help when you have a problem.
```
Save the file and check the sidebar. **“Get Support”** appears after **“Start Here”** because `support.md` comes after `start.md`.