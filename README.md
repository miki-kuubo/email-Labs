# Mailable

A no-build email template maker designed to run as a static site on GitHub Pages. It uses plain HTML, CSS, and JavaScript; there are no server functions, API keys, or package dependencies.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server.

## Publish on GitHub Pages

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then save.

GitHub Pages will publish `index.html` and its adjacent static files. No build step is required.

## Use the editor

- Choose a starter email or start from the clean draft.
- Select a block in the email preview to edit its text, colors, or links. Add heading, text, image, button, and divider blocks from the content panel.
- Switch the email copy between English, French, Spanish, and Japanese with the language menu.
- Insert Salesforce Marketing Cloud personalization strings (for example `%%FirstName%%` or a custom `%%AccountName%%`) into text, headings, buttons, brand names, or footers. For custom strings, enter just the field name (such as `AccountName`) and the editor adds the `%%` delimiters. Use **%% Personalize** to preview with built-in or custom sample values; the exported HTML keeps the original tokens for Marketing Cloud to resolve at send time.
- The email **Preview** action asks for a sample value for each personalization string used in that draft, then opens a rendered preview. Image blocks without a hosted URL show an upload reminder instead of a broken image; the exported HTML still needs the Content Builder URL.
- Create an original decorative SVG in Image studio, or upload an image. The artwork generator runs locally in your browser; it is not an AI image service.
- Drag image files onto Image Studio to add them to your library, or drag an image onto the email canvas to add it. You can also drag a saved library image from an image block's settings onto the email.
- Export a responsive, table-based HTML file. Upload image files separately to Salesforce Marketing Cloud Content Builder, then replace any image URL placeholders in the exported HTML with the Content Builder URLs.

Drafts and image-library data are stored in the current browser's local storage. They are not synced between devices or included in the exported HTML.
