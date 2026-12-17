# 🤖 ChatBot — Browser AI, Coding & Scientific Calculator

A 100% browser-based AI chatbot built with pure HTML, CSS, and JavaScript. No **API keys**, **backend servers**, and no **subscriptions required**—everything runs locally in the user's browser and hosts for **free** on **GitHub Pages**. For school devices that have their AI blocked, you can use this **Unblocked AI Chatbot**.

## ✨ Features

- **Zero-API-Key Browser AI:** Powered by [Transformers.js](https://huggingface.co) (`Qwen2.5-0.5B-Instruct`), downloading the model straight into the browser cache so it even works offline after the first load.
- **Built-In Accounts & Guest Mode:**
  - **Sign Up & Log In:** Create a local account with a name and password to automatically save your chat history.
  - **Guest Mode:** Jump straight into the chat without signing up (nothing is saved once you leave or refresh).
- **Customizable AI Profile:**
  - Rename your assistant (defaults to **ChatBot**).
  - Add a personal **Bio** so the AI tailors its explanations and humor to you.
  - Switch between **All-Rounder**, **Strict Coding & Math Tutor**, and **Stand-Up Comedian** modes.
- **Code Blocks with One-Click Copy:** Cleanly formats **JavaScript**, **HTML**, and **Python** responses with a **Copy Code** button.
- **Side-by-Side Scientific Calculator:** Includes `sin`, `cos`, `tan` (**DEG / RAD** toggle), `log`, `ln`, `√`, `xʸ`, `n!`, `%`, `π`, `e`, and a button to send calculations directly to the AI for step-by-step explanations.

## 🚀 How to Deploy on GitHub Pages

1. Upload `index.html` and `README.md` to your GitHub repository.
2. Open your repository **Settings** → **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the **`main`** branch and **`/ (root)`** folder, then click **Save**.
5. Open your live GitHub Pages URL and wait for the AI model to finish its one-time browser download.

## 🛠️ Built With

- **HTML5 & CSS3** (Responsive Flexbox & Grid layout)
- **Vanilla JavaScript (ES Modules)**
- **Hugging Face Transformers.js** (`onnx-community/Qwen2.5-0.5B-Instruct`)
