# Hallucination Hunter

Hallucination Hunter checks AI-generated answers one factual claim at a time. It extracts individual claims, checks them through an AI verification service, and presents each result as **Verified**, **Unverifiable**, or **Wrong**, with confidence, source links, and corrections where available.

Use the [live demo](https://hallucination-hunter-five.vercel.app) or install the Chrome extension to check selected text without leaving the page.

## Screenshots

### Web app

![Hallucination Hunter web app showing claim-by-claim verification results](screenshots/app-main.png)

### Chrome extension

![Hallucination Hunter Chrome extension popup](screenshots/extension-popup.png)

More views: [example analysis](screenshots/app-example.png), [how it works](screenshots/app-howitworks.png), and [sources](screenshots/app-sources.png).

## Features

- Extracts separate factual claims from a block of text and checks them independently.
- Shows verdicts, confidence scores, source links, and corrections for incorrect claims.
- Annotates the original text and calculates an overall trust score.
- Supports batch checks, voice input, examples, search, history, and light/dark themes.
- Includes a Chrome extension for checking selected text from web pages.
- Uses a server-side Groq API proxy; API credentials are not required in the browser extension.

## How It Works

1. Enter or select an AI-generated answer.
2. The app extracts its factual claims.
3. Each claim is sent to the verification service and receives a verdict and sources.
4. Review the annotated answer, corrections, and overall trust score.

## Tech Stack

- Front end: HTML, CSS, and vanilla JavaScript
- API: Vercel serverless functions for Groq inference and source search
- Storage: Supabase
- Browser extension: Chrome Manifest V3
- Progressive web app assets and service worker for installability and offline support

## Run Locally

The app has no build step. Clone the repository and run a static server:

```bash
git clone https://github.com/Pradeep1508484658/Hallucinationlcit.git
cd Hallucinationlcit
npx live-server --port=3000
```

Then open `http://localhost:3000`. Local checks use the hosted API proxy. To run the API locally or deploy your own copy, configure `GROQ_API_KEY` as a server-side environment variable (for example, in Vercel project settings). Never put API keys in browser JavaScript or commit them to the repository.

## Chrome Extension

1. Open `chrome://extensions/` in Chrome or a Chromium-based browser.
2. Enable **Developer mode**.
3. Select **Load unpacked** and choose the `chrome-extension/` directory.
4. Select text on a page and use the context-menu item, or open the extension popup.

## Project Structure

```text
api/                    Serverless API endpoints
assets/                 Web app and PWA artwork
chrome-extension/       Chrome extension
resources/              Source artwork
screenshots/            README screenshots
app.js                  Application logic
index.html               Web app
style.css                Application styles
sw.js                    Service worker
vercel.json              Deployment and security headers
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and contribution guidance.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
