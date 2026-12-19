# Gemini AI Panel for Adobe Premiere Pro

An AI editing assistant panel for Adobe Premiere Pro powered by Google Gemini (project & cut scanning, timeline editing, transitions, and auto SRT subtitles from selected audio).

## Installation

1. Click **Code > Download ZIP** and extract the files into a folder named **`GeminiPanel`** (containing `index.html` and the `CSXS` folder).
2. Move the **`GeminiPanel`** folder into your Adobe CEP extensions directory:
   - **Windows:** `C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\`
   - **macOS:** `/Library/Application Support/Adobe/CEP/extensions/`
3. Make sure unsigned CEP extensions are enabled (`PlayerDebugMode = 1` in your CSXS registry/plist settings).
4. Restart **Adobe Premiere Pro** and open the panel from **Window > Extensions > Gemini AI**.

## Setup

1. Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/).
2. Paste your API key into the panel, click **Save**, and select a **Flash** model.
