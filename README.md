# 📞 AI Voice Agent for Customer Support

A browser-based voice support assistant for a business. It greets callers, answers questions from an editable knowledge base, collects appointment requests, confirms the details, and escalates cases that need a human.

The included business is **ABC Dental Clinic**, a fictional sample. You can replace its details in **Business setup**.

Built for the IIT Patna AIML B4 Capstone (Project 3).

## Features

- Voice and typed conversations with live captions
- Business-specific FAQs, services, hours, and contact details
- Appointment request collection with read-back confirmation
- Human escalation for complaints, sensitive requests, and unanswered questions
- Request tracking, status updates, and CSV export
- Editable business knowledge base
- Call transcripts and a conversation test lab
- Optional OpenAI-powered conversations and an offline rule-based mode
- English and Hindi speech options where supported by the browser

## Getting started

### Requirements

- Node.js 18 or later
- Chrome or Edge for browser speech recognition
- An OpenAI API key for optional AI-powered conversations

The project uses no external npm dependencies.

### Run locally

```bash
npm start
```

Open [http://localhost:3200](http://localhost:3200).

For optional AI features, copy the environment example and add your key before starting the server.

```bash
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env`.

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | Enables the optional OpenAI engine |
| `OPENAI_MODEL` | Selects the model, with `gpt-4o-mini` as the example value |
| `PORT` | Sets the server port, default example `3200` |
| `SHEETS_WEBHOOK_URL` | Optional Google Apps Script endpoint for mirroring requests to a sheet |

Without a key, the built-in rule-based engine handles the sample conversations. Keep your local `.env` file out of Git.

## Using the app

| Tab | Purpose |
|---|---|
| **Live call** | Speak or type to the agent and follow the conversation captions. |
| **Requests** | Review appointments, callbacks, and escalations, update statuses, or export CSV. |
| **Business setup** | Edit the business details and FAQs, and copy a prompt for a voice platform. |
| **Test lab** | Run scripted conversation scenarios and download the report as Markdown. |
| **Transcripts** | Review completed conversations. |

For voice input, allow microphone access when the browser asks. Speech support varies by browser. Typed input remains available.

## Conversation flow

1. Greet the caller using the business name.
2. Answer questions using the business knowledge base.
3. Collect the name, service, preferred day and time, and phone number for an appointment request.
4. Read the details back and ask for confirmation.
5. Record confirmed requests or escalate cases that need staff follow-up.

The app records appointment requests. Staff must confirm availability separately because the demo has no live scheduling calendar.

## Architecture

```text
Caller → Browser voice or text interface → Node.js server
                                            ↓
                                  Agent conversation logic
                                   ↙                  ↘
                           Business knowledge     OpenAI or offline engine
                                   ↓
                       Requests, transcripts, and responses
```

The agent uses the business configuration for its answers and checks request details before saving a confirmed request.

## Testing

```bash
npm test
```

The test lab includes 33 scripted conversation scenarios. See the testing report for scenario details and recorded results.

## Project structure

```text
server.js                       HTTP server and API routes
agent.js                        Conversation logic and prompts
llm.js                          OpenAI client
store.js                        Request storage and CSV export
testlab.js                      Conversation scenarios and reports
config/business.default.json    Sample business knowledge base
public/                         HTML, CSS, and browser JavaScript
test/agent.test.js               Automated agent tests
docs/                           Reports and setup guides
output/screenshots/              Interface screenshots
output/video/                    Demo recording
.env.example                    Environment configuration example
package.json                    Start and test commands
```

## Voice platforms

Business setup includes a prompt that can be copied into platforms such as Vapi, Retell AI, ElevenLabs, or Bland AI. A real phone number and request integration require separate platform setup.

See the [platform setup guide](docs/PLATFORM_SETUP.md) and [conversation design](docs/CONVERSATION_DESIGN.md).
