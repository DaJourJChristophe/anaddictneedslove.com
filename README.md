# An Addict Needs Love Landing Page

A static coming-soon landing page for **An Addict Needs Love**, an initiative focused on reshaping the narrative around addiction and supporting people in recovery.

The page introduces the launch message, collects email subscriptions, and uses lightweight visual motion to give the page a more active, welcoming feel.

## Features

- Responsive single-page layout
- Embedded CSS, JavaScript, and image asset in `index.html`
- Animated canvas network background
- Email subscription form
- Honeypot field for basic spam filtering
- Google Apps Script POST endpoint for storing subscribers
- Open Graph metadata for social sharing
- Google Fonts typography

## Project Structure

```text
.
+-- index.html   # Complete landing page
+-- LICENSE      # Apache 2.0 license
+-- README.md    # Project documentation
+-- docs/
    +-- media/   # Reserved for future media/documentation assets
```

## Local Preview

Because the page is fully static, you can open `index.html` directly in a browser.

For a local server preview, run one of the following from the project root:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Subscription Form

The form submits to a Google Apps Script web app endpoint defined in `index.html`:

```js
const WEB_APP_URL = "https://script.google.com/macros/s/AKfycbzS2PAKHfQT7blWonNDKODQqCqqwsU3kJTRSAW6dwQ7RvjptQMuwm8MPoYPgnsFrM3i/exec";
```

Submitted payload:

```json
{
  "email": "subscriber@example.com",
  "hp_check": ""
}
```

The `hp_check` value comes from a hidden honeypot field. Valid human submissions should leave it blank.

## Deployment

This site can be deployed to any static hosting provider, including:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Any basic web server serving `index.html`

No build step is required.

## Maintenance Notes

- Update copy, styles, scripts, and embedded assets directly in `index.html`.
- If the Google Apps Script endpoint changes, update the `WEB_APP_URL` constant.
- If social preview assets are added later, update the `og:image` metadata to point to the final public image URL.
- The current repository does not include a separate build, minification, or test workflow.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
