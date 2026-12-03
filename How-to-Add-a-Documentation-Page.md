## Summary

Create a documentation page and open it in your browser.
You will use Markdown, a text format with simple symbols for headings, lists, and links.

## Prerequisites

- Complete [Create a Docusaurus Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Create-a-Docusaurus-Site) and [Preview Your Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Preview-Your-Site).
- Have a text editor, such as Visual Studio Code. A text editor is an app for editing text files.

This task uses your project with its default settings.

## Steps

1. Open your project folder in your text editor.
   In the previous articles, this folder was called `my-website`. If you used a different name, open that folder.
2. Find the `docs` folder. Create a new file inside it and save it as `greeting.md`.
   Make sure the file name is `greeting.md`, not `greeting.md.txt`. Keep the existing files.
3. Add this text:

   ```markdown
   # Welcome

   This is my first documentation page.

   ## About this guide

   This guide helps you use our product.
   ```

   `#` followed by a space creates the page title. `##` followed by a space creates a section heading.

4. Save your changes.
   Your file should be here:

   ```text
   my-website/
   └── docs/
       └── greeting.md
   ```

   Other project files are not shown.

5. Start the preview if it is not already running.
   Follow Preview Your Site if you need help. Keep the terminal open.
6. Open the new page in your browser:

   ```text
   http://localhost:3000/docs/greeting
   ```

   If your preview uses a different address, use that address with `/docs/greeting` after it.
   You should see the title “Welcome” and your text.
   If the page does not open, check that `docs/greeting.md` is saved, the preview is running, and the browser address is correct.

## Result

Your new page is saved at `docs/greeting.md`. You can view it in your browser while the preview is running.

## Example

Create `contact.md` inside `docs` with this text:

```markdown
# Contact Us

Contact our support team if you need help.
```

Save the file. With the preview running at the default address, open:

```text
http://localhost:3000/docs/contact
```

You should see the “**Contact Us**” page.