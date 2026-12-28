# ShieldAI

ShieldAI (referred to as **Shield AI** in the web interface and **Sheild** in the Python chatbot scripts) is a rule-based conversational chatbot project with a Flask REST API backend, a browser-based chat interface with voice input, a standalone CLI chatbot, and a Python speech-to-text prototype.

## Project Structure

| File | Description |
| --- | --- |
| `sheild.py` | Flask backend API (`GET /`, `POST /chat`) with CORS enabled, rule-based responses, regex name detection, and Google Search fallback links. |
| `Interfaceshield.html` | Main web interface featuring a collapsible sidebar (`About`, `Settings`, `Theme`, `Login`), chat display, text input, and microphone button. |
| `shield.css` | Stylesheet using the `Poppins` Google Font, dark mode styling with cyan (`#00FFFF`) accents, chat bubbles, and typing indicator animation. |
| `shield.js` | Frontend logic handling message submission to `http://127.0.0.1:5000/chat`, typing animation, dark/light theme toggling, and browser voice input via the Web Speech API. |
| `chatbot` | Standalone Python CLI chatbot script using only the Python standard library (`random`, `re`). |
| `voice` | Standalone Python voice-to-text script using `SpeechRecognition` and `PyAudio` (`sr.Microphone()` + Google Speech Recognition). |
| `requirements.txt` | Python package dependencies for `sheild.py` and `voice`. |
| `README.md` | Project documentation. |

## Features

- **Conversational Rule Matching**: Responds to greetings, identity/creator questions, mood phrases, algebraic identities (`(a+b)^2`, `(a-b)^2`, `(a+b)(a-b)`), and favorite color/food/game/movie prompts.
- **Dynamic Name Greeting**: Extracts the user's name from inputs matching `my name is <name>` and greets them personally.
- **Google Search Fallback (`sheild.py`)**: Returns a clickable HTML link (`Search Google for "<query>"`) when a message does not match any predefined rule.
- **Interactive Web UI**:
  - Dark and light theme toggle (`Theme` button inside `Settings`).
  - Animated typing indicator while awaiting responses from the backend.
  - Voice-to-text input via the microphone button (`🎤`) using the browser's `SpeechRecognition` / `webkitSpeechRecognition` API (`en-US`).
- **Offline CLI Mode (`chatbot`)**: Interactive terminal loop with additional movie, game, and food recommendations.
- **Python Microphone Prototype (`voice`)**: Captures microphone audio and prints recognized speech using Google Web Speech Recognition.

## Prerequisites

- **Python 3.x** and `pip`
- **Modern Chromium-based browser** (e.g., Google Chrome or Microsoft Edge) for Web Speech API voice input in `Interfaceshield.html`
- **Microphone & Internet connection** for speech recognition (`voice` and browser voice input), loading the `Poppins` Google Font, and opening Google Search fallback links

## Installation

1. Navigate to the `ShieldAI` folder:

   ```bash
   cd ShieldAI
   ```

2. (Recommended) Create and activate a virtual environment:

   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Install the Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   > **Note:** `PyAudio` is only needed for the standalone `voice` script (`sr.Microphone()`). On Linux/macOS, installing `PyAudio` may require system PortAudio development libraries (e.g., `portaudio19-dev` on Debian/Ubuntu or `brew install portaudio` on macOS). If you only want to run the web backend (`sheild.py`), `Flask`, `Flask-Cors`, and `requests` are sufficient.

## Usage

### 1. Web Chatbot (`sheild.py` + `Interfaceshield.html`)

1. Start the Flask API server:

   ```bash
   python sheild.py
   ```

   The server starts on `http://127.0.0.1:5000` with `debug=True`.

2. Open `Interfaceshield.html` in your browser directly, or serve the folder over HTTP:

   ```bash
   python -m http.server 8000
   ```

   Then visit `http://localhost:8000/Interfaceshield.html`.

3. Type a message (press **Enter** or click `➤`) or click `🎤` to dictate into the input box.

### 2. Standalone CLI Chatbot (`chatbot`)

No third-party packages are required:

```bash
python chatbot
```

Type your message at the `you: ` prompt, and type `exit` to quit.

### 3. Standalone Voice-to-Text Script (`voice`)

Requires `SpeechRecognition`, `PyAudio`, a working microphone, and an active internet connection:

```bash
python voice
```

Speak when `Say something...` is displayed in the terminal.

## API Reference (`sheild.py`)

### `GET /`

Health check endpoint returning:

```text
Welcome to the Chatbot API!
```

### `POST /chat`

Processes a user message and returns a response string (or a clickable HTML Google Search link on fallback).

- **Request Body (`application/json`):**
  ```json
  {
    "message": "hello"
  }
  ```
- **Response (`application/json`):**
  ```json
  {
    "response": "Hello! What is your name?"
  }
  ```

## Notes & Known Limitations

- **Logo Path**: `Interfaceshield.html` references `D:/images/shield.img.webp`, a local Windows path not included in this folder. Replace the `src` attribute with a valid local/relative image path to display a logo.
- **Login Button**: The `Login` button inside `Settings` is a UI placeholder with no authentication logic wired up in `shield.js`.
- **Theme Button Handler**: `Interfaceshield.html` declares `onclick="toggleTheme()"`, while `shield.js` attaches an event listener directly to `.theme-btn` without defining a global `toggleTheme` function. Clicking the button still toggles the theme via the JS listener, though browsers may log a `ReferenceError` for `toggleTheme`.
- **Exact Input Matching**: Both `sheild.py` and `chatbot` lowercase user input and check for exact dictionary key matches (aside from `my name is <name>`). Variations with extra punctuation or different wording trigger the Google Search link (`sheild.py`) or default fallback (`chatbot`).
- **Unused Import**: `sheild.py` imports `requests` (unused at runtime) and imports `urllib.parse` twice; `requests` is included in `requirements.txt` so `sheild.py` runs without import errors.
- **HTML Rendering**: `shield.js` renders `data.response` via `innerHTML` so the `<a>` tag returned by `google_search()` is clickable.

## Credits

Credited in `sheild.py`: **Azizes.Shaik** and **Dharma Teja**.
