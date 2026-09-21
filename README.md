# 🎱 Data Magic 8 Ball

A playful Streamlit app that generates a random data-themed joke and riddle using the OpenRouter API. It picks a theme like data analytics, Python, AI, or statistics, creates a fresh puzzle, and lets the user reveal the answer or refresh for another one.

## Features

- Random data-related themes
- AI-generated joke and riddle
- Show or hide the answer with one click
- Refresh button for a new challenge
- Clean, simple Streamlit UI

## Tech Stack

- Python
- Streamlit
- OpenAI Python SDK
- OpenRouter API

## Project Structure

- `app.py` - main Streamlit application
- `requirements.txt` - Python dependencies
- `.streamlit/secrets.toml` - local API key configuration

## Prerequisites

- Python 3.9+
- A valid OpenRouter API key
- Internet access to reach the OpenRouter endpoint

## Setup

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Create and activate a virtual environment if desired.
4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Create a `.streamlit` folder and add a `secrets.toml` file with your API key:

```toml
# .streamlit/secrets.toml
OPENROUTER_API_KEY = "your_openrouter_api_key_here"
```

> The app reads the key from `st.secrets["OPENROUTER_API_KEY"]`, so it must be stored in the Streamlit secrets file.

## Run the App

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal, usually http://localhost:8501.

## How It Works

The app:

- picks a random theme from a predefined list
- sends a prompt to the OpenRouter model
- requests a JSON response containing:
  - `joke`
  - `riddle`
  - `answer`
- displays the joke and riddle in the UI
- allows the user to reveal the answer or generate a new puzzle

## Notes

- The app currently uses the free model `nvidia/nemotron-3-ultra-550b-a55b:free`.
- The prompt is configured to avoid offensive, religious, or alcohol-related content.
- If the API key is missing or invalid, the app will fail to start.

## License

This project is provided as-is for educational and personal use.
