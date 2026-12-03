## Summary

Add an image to a documentation page and view it in your browser.

## Prerequisites

- Complete [Create a Documentation Page](https://github.com/AnnaOvsiannikova/Docusaurus-for-Technical-Writers/wiki/How-to-Add-a-Documentation-Page).
- Have a PNG image that you can use in your documentation.

This task uses `docs/greeting.md` from the previous article.

## Steps

1. Open your project folder in your text editor.
2. Inside `docs`, create a folder named `assets`. If it already exists, use it.
3. Copy your PNG image into `assets` and name the copy `example.png`.
   Your files should be here:

   ```text
   my-website/
   └── docs/
       ├── assets/
       │   └── example.png
       └── greeting.md
   ```

   Other project files are not shown.

4. Open `greeting.md`. Add a blank line after the existing text, then add:

   ```markdown
   ![Description of the image](./assets/example.png)
   ```

   Replace `Description of the image` with a short description of your image. This helps people who cannot see it.

   `./assets/example.png` is the path to the image from the folder that contains `greeting.md`.

5. Save your changes and make sure the preview is running.
   Follow Preview Your Site if you need help.
6. Open the page in your browser:

   ```text
   http://localhost:3000/docs/greeting
   ```

   If your preview uses a different address, use it with `/docs/greeting` after it.
   You should see the image below your text. If it does not appear, check its folder and file name, including capital letters.

## Result

Your page displays the image stored in `docs/assets`.

## Example

For an image named `app-screen.png` in `docs/assets`, add this line to `greeting.md`.
Save the page and check it in your browser.
