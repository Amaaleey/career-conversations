# Career Conversations

**Live demo:** [huggingface.co/spaces/Amaaleey/career_conversations](https://huggingface.co/spaces/Amaaleey/career_conversations)

An AI chatbot that represents me — **Amal Hassan** — on my portfolio site. It answers questions about my career, background, skills, and experience as if you were talking to me directly, grounded in my actual LinkedIn profile rather than generic web knowledge.

The bot doesn't just answer — it also knows when *not* to answer. If it gets a question it can't confidently address, it logs it instead of guessing. And if a visitor wants to get in touch, it captures their contact info and pushes me a real-time notification so I can follow up personally.

## Why I built this

Static portfolio sites are read-only. This one talks back. A recruiter or potential collaborator can ask specific questions ("What did you work on at Ledelsea?", "Have you built anything with LLM agents?") and get a direct, grounded answer instead of scrolling through a PDF resume — while I still get looped in on any conversation worth following up on.

## How it works

```
┌─────────────────┐     ┌────────────────────┐     ┌──────────────────┐
│  LinkedIn PDF     │ ──▶ │   System Prompt      │ ──▶ │  gpt-4o-mini       │
│  (background)     │     │  ("Act as Amal...")   │     │  + function tools  │
└─────────────────┘     └────────────────────┘     └──────────────────┘
                                                              │
                                          ┌───────────────────┴───────────────────┐
                                          ▼                                       ▼
                              record_unknown_question                  record_user_details
                              (logs gaps in knowledge)               (captures contact info)
                                          │                                       │
                                          └───────────────────┬───────────────────┘
                                                               ▼
                                                      Pushover notification
                                                         (real-time alert)
```

1. **Grounding** — On startup, the app parses my LinkedIn profile (exported as PDF) and folds the extracted text into the system prompt, so every response is grounded in my actual experience rather than hallucinated.
2. **Conversation** — The model (`gpt-4o-mini` via the OpenAI API) handles the back-and-forth using standard chat completions with function calling enabled.
3. **Tool use** — Two tools keep the bot honest and useful:
   - `record_unknown_question(question)` — fires when the bot can't answer something, so I can see where my profile content has gaps.
   - `record_user_details(email, name, notes)` — fires when a visitor shows interest in connecting, so no lead gets lost in a chat transcript.
4. **Notifications** — Both tools push an alert via [Pushover](https://pushover.net/), so I find out about interesting conversations as they happen, not days later.
5. **Interface** — Served through a [Gradio](https://www.gradio.app/) `ChatInterface`, deployed as a Hugging Face Space for a stable, always-on public URL.

## Tech stack

| Layer | Tool |
|---|---|
| LLM | OpenAI `gpt-4o-mini` (function calling) |
| PDF parsing | `pypdf` |
| Notifications | Pushover API |
| UI | Gradio `ChatInterface` |
| Hosting | Hugging Face Spaces |
| Config | `python-dotenv` |

## Project structure

```
.
├── app.py              # Entry point: system prompt, tools, chat loop, Gradio UI
├── me/
│   └── profile.pdf      # LinkedIn export used to ground the bot's answers
├── requirements.txt
└── README.md
```

## Running it locally

```bash
git clone https://huggingface.co/spaces/Amaaleey/career_conversations
cd career_conversations

This starts a local Gradio server at `http://127.0.0.1:7860`.

> Pushover credentials are optional locally — the bot still runs and answers questions without them; you just won't get push notifications for unanswered questions or new contacts.

## Deployment

This Space runs on Hugging Face using the Gradio SDK. Secrets (`OPENAI_API_KEY`, `PUSHOVER_USER`, `PUSHOVER_TOKEN`) are set under **Settings → Repository secrets** on the Space rather than committed in a `.env` file.

## Possible next steps

- Swap the static PDF for a live-synced version of my resume/portfolio content
- Add conversation memory across sessions per visitor
- Track which questions get logged most often, to spot recurring gaps to fill in my profile

## License

MIT — feel free to fork this for your own portfolio chatbot.
