# Assistant-AI

A simple command-line AI assistant built with the Google Gen AI Python SDK. It keeps conversational context between turns using the previous interaction ID.

## Requirements

- Python 3.9 or later
- A Google Gemini API key

## Setup

1. Install the SDK:

   ```bash
   pip install google-genai
   ```

2. Set `GEMINI_API_KEY` in your environment.

   macOS/Linux:

   ```bash
   export GEMINI_API_KEY="your-api-key"
   ```

   Windows PowerShell:

   ```powershell
   $env:GEMINI_API_KEY="your-api-key"
   ```

3. Save the script as `assistant.py` and run it:

   ```bash
   python assistant.py
   ```

## Code

```python
from google import genai

# Reads GEMINI_API_KEY automatically from your environment
client = genai.Client()

SYSTEM_PROMPT = "You are a helpful, concise AI assistant."
previous_id = None

print("AI Assistant ready! Type 'exit' to quit.\n")

while True:
    user_input = input("You: ").strip()
    if user_input.lower() in {"exit", "quit"}:
        print("Goodbye!")
        break
    if not user_input:
        continue

    try:
        kwargs = {
            "model": "gemini-4-hydrogen",
            "input": user_input,
            "system_instruction": SYSTEM_PROMPT,
        }
        if previous_id:
            kwargs["previous_interaction_id"] = previous_id

        response = client.interactions.create(**kwargs)
        previous_id = response.id

        print(f"Assistant: {response.output_text}\n")
    except Exception as e:
        print(f"Error: {e}\n")
```
