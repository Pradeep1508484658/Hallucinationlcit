# Contributing

## Development Setup

The web app is plain HTML, CSS, and JavaScript and does not require a build step. Install Node.js, then run:

```bash
npx live-server --port=3000
```

Open `http://localhost:3000`. Local checks use the project's hosted API proxy. For local API development, use the Vercel CLI and provide `GROQ_API_KEY` through a server-side environment variable. Do not put API credentials in client-side files or commit secrets.

To test the browser extension, open `chrome://extensions/`, enable **Developer mode**, and load the `chrome-extension/` directory as an unpacked extension.

## Guidelines

- Keep the app lightweight and use the existing vanilla JavaScript approach.
- Use conventional commit prefixes such as `feat:`, `fix:`, and `docs:`.
- Test relevant changes in Chrome and at least one other Chromium-based browser.
- Never commit API keys, tokens, or other secrets.

## Pull Requests

1. Fork the repository and create a feature branch.
2. Make a focused change and test it.
3. Commit with a descriptive message.
4. Open a pull request describing the change and any testing performed.

## Reporting Issues

Include the browser and version, steps to reproduce, expected and actual behavior, and screenshots where useful.
