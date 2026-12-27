# NES Random Password Generator

A retro NES-inspired password generator that runs in your browser. It combines a pixel-art game aesthetic with cryptographically secure password generation and configurable password rules.

### Demo
> https://irwandi.github.io/password-generator-single-page/
> https://midnite.dev/password-generator.html

## Features

- Generate passwords locally in the browser using the Web Crypto API (`crypto.getRandomValues()`).
- Configure password length.
- Choose uppercase letters, lowercase letters, numbers, and symbols.
- Exclude visually similar characters.
- Avoid a built-in set of common words.
- Add a custom prefix to generated passwords.
- Reveal passwords character by character with a typing animation.
- Copy passwords to the clipboard.
- Show a retro-styled confirmation modal with **Copy Again** and **New Password** actions.
- Remember generator preferences with browser `localStorage`.
- Responsive NES/Mario-inspired visual theme.

## Privacy and security

- Generated passwords are created in the browser.
- The application does not send generated passwords to an application server.
- Generated passwords are not saved in `localStorage`.
- Only generator preferences (such as length, selected character sets, similar-character setting, common-word setting, and prefix) are saved in the browser's `localStorage`.
- Clearing this site's browser storage resets the saved preferences.

The page loads jQuery from a CDN, so an internet connection is needed for that library unless you change the page to use a locally hosted copy. Loading jQuery from a CDN does not require sending generated passwords to the CDN.

**Important:** A custom prefix is predictable and does not add random entropy. The common-word filter uses a built-in list; it is not a complete dictionary or a guarantee against every recognizable word. Use a password manager to store generated passwords securely.

## Run locally

No build step or backend is required.

1. Clone or download this repository.
2. Open `password-generator.html` in a modern browser.
3. Configure the password options and generate a password.

For a local web server, you can also run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/password-generator.html>.

## Browser requirements

- A modern browser with Web Crypto API support.
- Clipboard access for the copy feature (usually available on HTTPS or `localhost`).
- Internet access to load jQuery from its CDN.

## Configuration storage

Preferences are stored under the browser `localStorage` key:

```text
nesPasswordGeneratorConfig
```

The generated password itself is not included in this saved configuration.

## Project files

```text
.
├── icons/
│   ├── android-chrome-192x192.png
│   ├── android-chrome-512x512.png
│   ├── android-chrome-maskable-512x512.png
│   ├── apple-touch-icon.png
│   ├── favicon.ico
│   ├── icon-128.png
│   ├── icon-16.png
│   ├── icon-180.png
│   ├── icon-192.png
│   ├── icon-256.png
│   ├── icon-32.png
│   ├── icon-48.png
│   ├── icon-512.png
│   ├── icon-64.png
│   └── icon-96.png
├── password-generator.html
├── README.md
└── site.webmanifest
```

## License

No license is specified yet. Add a `LICENSE` file before publishing if you want to grant others explicit permission to use, modify, and distribute this project.
