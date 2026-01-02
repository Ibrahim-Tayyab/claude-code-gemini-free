# Claude Code with Google Gemini - Linux Guide 🐧

![Claude & Gemini on Linux](../images/Claude_Code_with_Gemini_linux_banner.png)

**Date**: November 28, 2025  
**Author**: Ibrahim Memon (Code with I.T)

## 🧠 How to Use Claude Code with Google Gemini on Linux

This guide adapts the Windows setup for Linux users (Ubuntu, Debian, Fedora, Arch, etc.).

---

## 1. Prerequisites (Node.js)

Open your terminal and check your Node version:

```bash
node --version
```
*   Required: **v18.x or higher**.
*   Install via package manager:
    ```bash
    # Ubuntu/Debian
    sudo apt install nodejs npm
    
    # Or use nvm (Recommended)
    nvm install 18
    ```

---

## 2. Generate Your Google API Key

1.  Visit: [Google AI Studio](https://aistudio.google.com)
2.  Click **Get API Key** -> **Create API Key**.
3.  Copy the key (`AIzaSy...`).

---

## 3. Install Required CLI Tools

Install globally using `sudo` (if not using nvm):

```bash
sudo npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

---

## 4. Create Directory Structure

```bash
mkdir -p ~/.claude-code-router ~/.claude
```

---

## 5. Configure Environment Variable

Set your API key so the router can access it securely.

1.  **Temporary (Current Session)**:
    ```bash
    export GOOGLE_API_KEY="YOUR_API_KEY_HERE"
    ```

2.  **Permanent (Recommended)**:
    Add it to your shell config (`.bashrc` or `.zshrc`):
    ```bash
    echo 'export GOOGLE_API_KEY="YOUR_API_KEY_HERE"' >> ~/.bashrc
    source ~/.bashrc
    ```
3.  Verify:
    ```bash
    echo $GOOGLE_API_KEY
    ```

---

## 6. Create the Router Configuration

Create the config file directly from the terminal:

```bash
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
    ```bash
    ccr start
    ```
    *Keep this terminal open.*

2.  **Start Claude Code**:
    Open a **new terminal tab**, navigate to your project, and run:
    ```bash
    ccr code
    ```

## 8. Quick Test

Type `> hi`. If you see a response, Gemini is powering your Claude Code! 🚀

---
**Happy Coding!**

*Created by **Ibrahim Memon** for the [**Code with I.T**](https://www.youtube.com/@codewithi.t) channel.*
