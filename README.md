# AI Summarizer Extension

This is a Chrome extension that uses Gemini AI to summarize web content. The extension prompts users to enter their Gemini API key on first install and provides a popup interface for summarization.

## Features

- Prompts for Gemini API key on first install
- Summarizes selected web content using Gemini AI
- Simple popup interface

## Installation

1. Clone or download this repository.
2. Go to `chrome://extensions/` in your browser.
3. Enable "Developer mode" (top right).
4. Click "Load unpacked" and select the project folder.
5. On first install, enter your Gemini API key in the options page.

## Usage

- Select text on any webpage.
- Click the extension icon to open the popup.
- Get a summary of the selected content using Gemini AI.

## Files

- `background.js`: Handles extension install and API key prompt.
- `content.js`: Injects scripts and interacts with web pages.
- `popup.html` / `popup.js`: Popup UI and logic.
- `options.html`: Options page for API key entry.
- `manifest.json`: Extension manifest.
- `icon.png`: Extension icon.

## License

MIT
