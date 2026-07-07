# Multi-Agentic Tool

A Python AI agent that uses multiple function tools to answer user queries. The agent autonomously selects the appropriate tool, executes it, and generates a natural language response using the Groq API.

## Features

* Multi-tool AI agent
* Automatic tool selection
* Weather lookup
* Local time lookup
* Function calling with JSON schemas
* Multi-turn conversations
* Open-Meteo API integration

## Installation

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

## Run

```bash
python main.py
```

Type `quit` to exit.

## Tech Stack

* Python
* Requests
* python-dotenv
* JSON
* Groq API
* Open-Meteo API

## Example

```text
You: What's the weather in Mumbai?
AI: It's currently 29°C in Mumbai.

You: What time is it in Najaf?
AI: It's currently 07:15 PM in Najaf.
```
