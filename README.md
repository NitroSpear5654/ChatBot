# ChatBot

A self-contained, browser-based AI chat application for math, programming, and humor. ChatBot uses an in-browser language model, a scientific calculator, customizable profiles, and temporary guest sessions.

No server-side API key or backend is required.

## Features

- **Local AI chat** — loads `onnx-community/Qwen2.5-0.5B-Instruct` with Transformers.js and runs it in the browser
- **Scientific calculator** — supports trigonometry, logarithms, roots, powers, factorials, percentages, constants, degrees, and radians
- **Chat-to-calculator workflow** — sends a calculation directly to the AI for explanation
- **Code-formatted replies** — renders JavaScript, HTML, and Python code in copyable blocks
- **Personal profiles** — custom bot name, personality mode, user bio, and bot instructions
- **Saved sessions** — stores profiles and chat history in browser `localStorage`
- **Guest mode** — runs without saving messages or profile settings
- **Responsive interface** — adapts the workspace and calculator for smaller screens

## Getting Started

ChatBot is a static application. It can be opened directly in a modern browser or served with any local static file server.

### Run locally

Clone the repository, enter the project directory, and start a local server:

```bash
git clone https://github.com/NitroSpear5654/ChatBot.git
cd ChatBot
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

Alternative local servers:

```bash
npx serve .
# or
php -S localhost:8000
```

### First use

1. Choose **Sign Up**, **Log In**, or **Continue as Guest**.
2. Wait for the AI model status to change to **Ready**.
3. Enter a math, coding, or general chat prompt.
4. Open the calculator from the left rail and use it alongside the conversation.

The first AI initialization downloads model files, so it may take longer and requires a stable internet connection. Initial downloads can consume significant storage and browser memory.

## Profile Options

Open **Account** to customize the chat experience:

| Option | Description |
| --- | --- |
| Your bio | Gives the model context about the user |
| Bot name | Changes the assistant name shown in the interface |
| Specialty mode | Chooses balanced, coding/math tutor, or comedian behavior |
| Bot instructions | Adds a custom instruction for the assistant |
| Password | Updates the local profile password |

## How It Works

- `index.html` contains the complete UI, application logic, calculator, authentication state, and AI integration.
- Transformers.js is loaded dynamically from a CDN.
- The Qwen 0.5B model is downloaded to browser-managed cache/storage.
- Recent chat messages are sent as context to the model with a system prompt generated from the active profile.
- Signed-in profiles and guest sessions are managed entirely in the browser.

## Data and Privacy

This project is intended for learning and personal use.

- Sign-up and login data are stored in `localStorage` on the current browser.
- Guest chat and profile data remain in memory and disappear when the page is refreshed or closed.
- Clearing site data removes saved accounts and chat history.
- Account passwords are stored locally in plain text and **must not be reused from another service**.
- This is not production authentication. Anyone with access to the browser profile or developer tools can inspect or modify stored data.
- Messages and model requests are processed locally after the model is downloaded, but the browser and CDN still require network access to load application dependencies and model files.

## Browser Requirements

Use a current desktop or mobile browser with support for:

- JavaScript modules
- WebAssembly
- Web Workers
- `localStorage`
- A WebGPU or CPU fallback supported by the configured Transformers.js build

Large models may require substantial RAM. Close other memory-intensive tabs if model loading or generation fails.

## Project Structure

```text
.
├── index.html  # Static UI and application code
└── README.md   # Project documentation
```

## Limitations

- AI output can be inaccurate, incomplete, or inconsistent.
- The calculator uses JavaScript evaluation for a limited scientific expression language; validate critical results independently.
- Browser storage is not shared across devices or browsers.
- The app does not include server-side accounts, encryption, analytics, or moderation.
- First-load model size and inference speed depend on the browser, device, network, and available memory.
