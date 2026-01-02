# Claude Code with Google Gemini - macOS Guide 🍎

![Claude & Gemini on macOS](../images/Claude_Code_with_Gemini_macos_banner.png)

**Date**: November 28, 2025  
**Author**: Ibrahim Memon (Code with I.T)

## 🧠 How to Use Claude Code with Google Gemini on macOS

This guide adapts the Windows setup for macOS users.

---

## 1. Prerequisites (Node.js)

Open **Terminal** and check Node version:

```zsh
node --version
```
*   Required: **v18.x or higher**.
*   Install via Homebrew:
    ```zsh
    brew install node
    ```

---

## 2. Generate Your Google API Key

1.  Visit: [Google AI Studio](https://aistudio.google.com)
2.  Click **Get API Key** -> **Create API Key**.
3.  Copy the key (`AIzaSy...`).

---

## 3. Install Required CLI Tools

Install globally using `npm` (you might need `sudo`):

```zsh
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

---

## 4. Create Directory Structure

```zsh
mkdir -p ~/.claude-code-router ~/.claude
```

---

## 5. Configure Environment Variable

Set your API key so the router can access it securely.

1.  **Permanent Setup**:
    Add it to your `.zshrc` (default shell on macOS):
    ```zsh
    echo 'export GOOGLE_API_KEY="YOUR_API_KEY_HERE"' >> ~/.zshrc
    source ~/.zshrc
    ```
2.  Verify:
    ```zsh
    echo $GOOGLE_API_KEY
    ```

---

## 6. Create the Router Configuration

Create the config file directly from the terminal:

```zsh
cat > ~/.claude-code-router/config.json << 'EOF'
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$GOOGLE_API_KEY",
      "models": [
        "gemini-2.5-flash",
        "gemini-2.0-flash"
      ],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],
  "Router": {
    "default": "gemini,gemini-2.5-flash",
    "background": "gemini,gemini-2.5-flash",
    "think": "gemini,gemini-2.5-flash",
    "longContext": "gemini,gemini-2.5-flash",
    "longContextThreshold": 60000
  }
}
EOF
```

---

## 7. Start the Service

1.  **Start Router**:
    ```zsh
    ccr start
    ```
    *Wait for the success message.*

2.  **Start Claude Code**:
    Open a **new terminal tab** (Cmd+T), navigate to your code, and run:
    ```zsh
    ccr code
    ```

## 8. Quick Test

Type `> hi`. If you see a response, Gemini is connected! 🚀

---
**Happy Coding!**

*Created by **Ibrahim Memon** for the [**Code with I.T**](https://www.youtube.com/@codewithi.t) channel.*
