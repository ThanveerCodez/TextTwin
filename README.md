# TextTwin (MVP)

A local Streamlit texting copilot. It imports your own outgoing-message examples, builds a style guide, drafts replies, and flags sensitive topics for manual review. It does not send messages or connect to iMessage.

## Requirements
- Python 3.10+
- An OpenAI API key (API billing is separate from a ChatGPT subscription)

## Windows setup
1. Install Python 3.10 or newer from python.org. During installation, enable **Add Python to PATH**.
2. Extract this folder somewhere convenient.
3. Open PowerShell in the `texttwin` folder.
4. Create a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

5. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

6. Copy `.env.example` to `.env` and add your API key.
7. Start the app:

   ```powershell
   streamlit run app.py
   ```

8. Open the local URL Streamlit prints (usually http://localhost:8501).

## Importing examples
CSV format:

```csv
role,text
me,"yeah probably"
them,"are you free later?"
me,"after class maybe"
```

Use `me` only for messages you wrote. The app uses those messages to build the style profile. Incoming messages are retained as conversation context, not as style examples.

## Privacy and safety
- The database is local in `texttwin.db`.
- Keep `.env` private; never share your API key.
- When generating a draft, the incoming message, style profile, and recent conversation context are sent to the OpenAI API.
- Obtain permission before importing another person's private messages.
- All replies require manual review and sending. Sensitive topics are flagged for review, but automated detection is imperfect.
- This MVP has no iMessage integration and no automatic sending.
