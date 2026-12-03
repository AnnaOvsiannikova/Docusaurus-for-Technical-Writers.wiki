## Summary

Build your site to prepare its files for publishing. Then check the built site in your browser.

## Prerequisites

- Complete [Create a Docusaurus Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Create-a-Docusaurus-Site) and [Preview Your Site](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Preview-Your-Site).
- Save your changes to the project files.

## Steps

1. Open a terminal in your project folder.
   This is the folder that contains `package.json`. Follow Preview Your Site if you need help.
   If the preview is running in this terminal, press Ctrl+C to stop it.
2. Build your site:

   ```bash
   npm run build
   ```

   Wait until the command finishes and you can type another command in the terminal.
   Continue only if the build finishes without errors. If it fails, check the error message. It may name a file or link that needs attention.
3. Open your project folder in your text editor or file manager.
   Find the `build` folder:

   ```text
   my-website/
   ├── build/
   ├── docs/
   └── package.json
   ```

   Other project files are not shown.
   Docusaurus creates `build` for you. Do not edit the files inside it. Make changes to your original project files instead.

4. In the same terminal, start a preview of the built site:

   ```bash
   npm run serve
   ```

   Unlike `npm run start`, this preview uses the files in `build`, not your original project files. Keep the terminal open.

5. Open the address shown in the terminal.
   The default address is:

   ```text
   http://localhost:3000/
   ```

   Open your documentation pages. Check that the text and images appear correctly and the links open the expected pages.

6. When you finish, click inside the terminal and press Ctrl+C.
   If you change your project files, run `npm run build` again to update the built site. Then run `npm run serve` to check it.

## Result

The `build` folder contains the files prepared for publishing. You have checked the built site in your browser.
Your site is not published online.

## Example

You change the text in `docs/greeting.md` and save it.

Run:

```bash
npm run build
```

After the build finishes successfully, run:

```bash
npm run serve
```

Open the address shown in the terminal and go to your “Welcome” page. Check that it shows your updated text.