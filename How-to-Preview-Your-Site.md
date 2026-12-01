## Summary

Open your Docusaurus site in a browser on your computer. Use this preview to check your pages while you work.
This does not publish your site online.

## Prerequisites

- Complete the task [Create a Docusaurus Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Create-a-Docusaurus-Site).
- Have a web browser installed.

## Steps

1. Open your terminal. A terminal is an app where you type commands. You can use the terminal from the previous task.
2. Make sure your terminal is in your project folder. This is the folder that contains `package.json`.
   If you completed the previous task and kept the same terminal open, you are already in this folder. Go to step 3.
   If you opened a new terminal, type `cd`, a space, and the full path to your project folder. Put the path in quotation marks:

   ```bash
   cd "path-to-your-project"
   ```

   Replace `path-to-your-project` with your own folder path before you run the command. Then press Enter.

3. Start the preview:

   ```bash
   npm run start
   ```

   Keep this terminal open while you use the preview.

4. Wait for the site to open in your browser. The terminal shows the preview address. The default address is:

   ```text
   http://localhost:3000
   ```

   If the browser does not open:
   - Copy the address shown in the terminal.
   - Paste it into your browser's address bar.
   - Press Enter.

   Use the address from your terminal if it is different from the default address.

5. Browse your site. Open a page to check its content. When you change and save the text of a documentation page, the preview updates.
6. When you finish, stop the preview. Click inside the terminal window and press Ctrl+C.

## Result

You can open your site in a browser and check your pages while the preview is running.
Your site is not published online. After you stop the preview, you can start it again with `npm run start` from your project folder.

## Example

Your terminal is in the folder that contains `my-website`. Open the project folder and start the preview:

```bash
cd my-website
npm run start
```

Open the address shown in the terminal to view your site.