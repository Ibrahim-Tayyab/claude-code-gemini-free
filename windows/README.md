# Claude Code with Google Gemini - Windows Guide 🪟

![Claude & Gemini on Windows](../images/Claude_Code_with_Gemini_windows_banner.png)

**Date**: November 28, 2025  
**Author**: Ibrahim Memon (Code with I.T)

## 🧠 How to Use Claude Code with Google Gemini on Windows

This complete setup guide configures Claude Code with Gemini models using `claude-code` and `claude-code-router`.

---

## 1. Prerequisites (Node.js)

Open **PowerShell** and run:

```powershell
node --version
```
*   If the version is **18.x or higher**, you are good to continue.
*   If not, download the latest LTS release from [nodejs.org](https://nodejs.org).

---

## 2. Generate Your Google API Key

1.  Visit: [Google AI Studio](https://aistudio.google.com)
2.  Click **Get API Key**.
3.  Click **Create API Key**.
4.  Copy the key (starts with `AIzaSy...`).

---

## 3. Install Required CLI Tools

Open **PowerShell as Administrator** and run:

```powershell
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```
This installs both Claude Code and the router globally.

---

## 4. Create Directory Structure

Run the following in a standard PowerShell window:

```powershell
mkdir $HOME\.claude-code-router
mkdir $HOME\.claude
```

---

## 5. Create the Router Configuration

We will create the configuration file.

1.  Open Notepad creating the file:
    ```powershell
    notepad $HOME\.claude-code-router\config.json
    ```

2.  **Paste** the following JSON configuration exactly as shown:

    ```json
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
    ```
3.  **Save** and **Close** Notepad.

---

## 6. Configure Environment Variable (API Key)

This sets your API key securely so the config file can read it.

1.  Open **PowerShell**.
2.  Run this command (Replace `YOUR_API_KEY_HERE` with your actual Google key):
    ```powershell
    [System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'YOUR_API_KEY_HERE', 'User')
    ```
3.  **Close PowerShell** and open a new window to apply changes.
4.  Verify it worked:
    ```powershell
    echo $env:GOOGLE_API_KEY
    ```

---

## 7. Start the Service

1.  **Start the Router** (Terminal 1):
    ```powershell
    ccr start
    ```
    Wait until you see: `✔ Service started successfully`

2.  **Use Claude Code** (Terminal 2):
    Navigate to your project folder:
    ```powershell
    cd your-project-folder
    ccr code
    ```

## 8. Quick Test

Inside the Claude Code session, type:
```
> hi
```
If it responds, your integration is successful! 🚀

---
**Happy Coding!**

*Created by **Ibrahim Memon** for the [**Code with I.T**](https://www.youtube.com/@codewithi.t) channel.*
