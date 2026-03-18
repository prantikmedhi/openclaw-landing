# OpenClaw Landing Page

A modern, responsive landing page for [OpenClaw](https://github.com/openclaw/openclaw) - the privacy-first, extensible AI assistant platform.

## Features

- Clean, dark theme design
- Fully responsive layout
- Interactive terminal demo
- Feature showcase with cards
- Call-to-action sections
- Simple static site (no build step required)

## Development

This is a static HTML/CSS/JS site. To run locally:

```bash
# Using npx serve (recommended)
npx serve .

# Or using any other static file server
python -m http.server 8000
```

## Deployment

This project is configured for deployment on Vercel. To deploy:

1. Push to a GitHub repository
2. Import the repository in Vercel
3. Vercel will automatically detect the static site and deploy it

Or use the Vercel CLI:

```bash
vercel
```

## Project Structure

```
openclaw-landing/
├── index.html      # Main HTML file
├── styles.css      # All styles
├── vercel.json     # Vercel configuration
├── package.json    # NPM package for scripts
└── README.md       # This file
```

## Customization

- Edit `index.html` to change content
- Edit `styles.css` to modify design
- Update colors in the `:root` CSS variables

## About OpenClaw

OpenClaw is an open-source AI assistant platform that:
- Runs locally for maximum privacy
- Supports multiple AI providers
- Works across WhatsApp, Telegram, Discord, and more
- Is extensible via plugins and skills
- Gives you full control over your data

Visit the [OpenClaw repository](https://github.com/openclaw/openclaw) to learn more.
