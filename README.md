# KashishBot — Personal AI Chatbot

KashishBot is a small Python conversational assistant that uses the Groq API. It keeps recent messages in the conversation context and supports simple built-in commands.

## Features

- Context-aware, multi-turn chat using the most recent 20 messages.
- `time` command to show the computer's current local time.
- `joke` command for a joke response.
- API credentials loaded from a local `.env` file.

## Requirements

- Python 3.8 or later.
- A Groq API key. Check Groq's current terms, availability, and usage limits before use.

Dependencies are listed in [`AI-assistent/requirements.txt`](AI-assistent/requirements.txt).

## Setup and run

Clone this repository and enter the application directory:

```bash
git clone https://github.com/Kashish-coder06/AI_chatbot.git
cd AI_chatbot/AI-assistent
```

Create and activate a virtual environment:

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Create a local `.env` file in `AI-assistent/` with your own key:

```text
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder locally. Never commit a real key, paste it into an issue, or share it in screenshots or logs. If a real key was ever committed, revoke it with the provider and create a replacement; adding it to `.gitignore` does not remove it from Git history.

Start the chatbot from the `AI-assistent/` directory:

```bash
python main.py
```

## Usage

Enter a message in the terminal prompt. Use `time` or `joke` for the built-in commands. The assistant sends chat messages to the configured Groq API; do not enter sensitive personal or confidential information.

## Project structure

```text
AI_chatbot/
├── AI-assistent/
│   ├── main.py
│   └── requirements.txt
└── README.md
```

## Limitations

This is a learning project, not a production chatbot. Conversation context is limited to the most recent 20 messages, and responses depend on the configured provider and model. The project does not claim persistent memory between runs.

## Future improvements

- Add automated tests for command handling and message-context behavior.
- Add a `.env.example` containing placeholder values only.
- Document provider/model configuration and error handling.
- Add clearer handling for missing or invalid API credentials.

## Author

[Kashish Kumari](https://github.com/Kashish-coder06)
