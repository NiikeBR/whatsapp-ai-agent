# WhatsApp AI Agent for Small Businesses

**An AI receptionist that answers customers on WhatsApp, quotes prices and books appointments in Google Calendar. One codebase that adapts to any business by swapping a few files.**

Built by [Nicholas Thaylor](https://www.linkedin.com/in/nicholas-thaylor/) · Product of [NN Tech](https://nntecnologia.com) · Node.js · TypeScript · Claude · Gemini

> This is a case study. The source code is private because it contains client data. Happy to walk through it in a call.

![A simulated customer asks for a price and a time slot; the owner gets a ready summary](docs/demo.png)

---

## The problem

Small businesses in Brazil sell through WhatsApp. When the owner is busy, the customer waits, gets no answer and buys from a competitor. A full-time attendant costs too much, and the classic chatbots ("Press 1 for prices") drive people away.

## What it does

- **Answers immediately**, in short messages written in the brand's own voice. No robotic menus.
- **Understands the request and runs triage**: which service, in-person or remote, what information is still missing.
- **Quotes prices only from the catalog.** It never makes up a price, deadline or service.
- **Books appointments.** It checks free slots in Google Calendar, confirms with the customer and creates the event.
- **Hands off to a human without making it feel like a transfer.** When it doesn't know the answer, the customer complains or the negotiation goes off-catalog, it says it will check, sends the owner a summary on WhatsApp and pauses that chat. It also steps back automatically when the owner replies by hand.
- **It doesn't lie.** If someone asks "am I talking to a bot?", it says so and offers a person (Brazilian consumer law and Meta policy).
- **Respects business hours**, or tells the customer when they'll get an answer.
- **Inventory by chat (retail client):** the owner sends a photo saying what arrived and what sold. The agent updates stock, cuts out the photo's background on the machine itself and drafts the Instagram story.

## Architecture

```mermaid
flowchart LR
  C[Customer on WhatsApp] <--> W[WhatsApp channel<br/>Baileys]
  W --> O[Conversation engine<br/>TypeScript]
  O --> P[Business profile<br/>brand · catalog · hours · FAQ · learnings]
  O --> R{Model router}
  R --> G[Gemini Flash / Flash-Lite]
  R --> Q[Groq · fallback]
  R --> A[Claude Haiku / Sonnet]
  O --> T[Tools<br/>free slots · book · hand off]
  T --> GC[Google Calendar API<br/>OAuth in production]
  O --> D[Owner on WhatsApp<br/>summaries · commands · corrections]
  O --> V[Local vision<br/>ONNX Runtime · BiRefNet]
```

### Key design decisions

| Decision | Why |
|---|---|
| **One template, many businesses.** Each company is a folder: `brand.md`, `scripts.md`, `catalog.json`, `hours.json`, `faq.md`, `learnings.md` | Onboarding a new client means filling in files, not changing code. A change takes effect on the next message. |
| **"Training" means editing files, not fine-tuning** | Cheap, instant and auditable. The owner can read exactly what the agent knows. |
| **Model router with a free tier first** | Gemini's free tier handles everyday traffic, Groq is the fallback, and Claude is turned on per client when quality matters more than cost. The pilot ran at zero AI cost. |
| **The prompt lives in a Markdown file; code only fills in the variables** | Behavior can be tuned without a deploy, and prompt changes are reviewed like code. |
| **Tools instead of free text for actions** | Booking, checking slots and handing off are function calls with validation, so the model can't "promise" a slot that doesn't exist. |
| **Owner training mode** | The owner corrects an answer over WhatsApp, and the correction is saved to `learnings.md` for every future conversation. |
| **Runs on a local machine until there is a paying client** | Zero infrastructure cost. Moving to a VPS shared between clients is already planned. |
| **Image processing on the device** (ONNX, BiRefNet) | Product photo background removal with no paid API and no customer photos leaving the machine. |

## How it's tested

Testing an LLM agent isn't about checking for the exact sentence. It's about checking the **logic**.

- **Scenario matrix:** intent × what the customer already said × a twist mid-conversation. Example: *"do you format laptops?"* should confirm and offer a slot, without asking whether it's in-person, because that service is only done in-person.
- **Simulated customers:** a tester agent (Claude Haiku) plays different personas against the bot (`npm run simular`) and flags wrong prices, off-brand tone or unnecessary questions.
- **Personas by industry** (tech services, dental clinic) to prove the template generalizes.
- A mock model for deterministic tests with no API cost.

## AI-assisted engineering workflow

I build with a team of AI agents and treat it like running an engineering team:

| Role | Model | Job |
|---|---|---|
| Lead (me + Claude Opus) | Opus | Architecture, the agent's prompt, final review |
| Explorer | Haiku | Search code and docs |
| Executor | Sonnet | Implement decided changes |
| Reviewer | Sonnet | Independent review before anything ships |
| Conversation tester | Haiku | Simulates customers and reports failures |
| Business configurator | Sonnet | Turns a client's raw material (price list, website, Instagram) into a business profile |
| Social media crew | Sonnet | Market research, posts, reels, critique, scheduling, all based on the same brand file |

Every project has a short `CLAUDE.md` with its rules, and every decision is logged, so any session picks up where the last one stopped.

## Status

- ✅ WhatsApp channel, triage, catalog pricing, Google Calendar booking (OAuth app approved for production)
- ✅ Human handoff, owner commands, training mode, business-hours logic
- ✅ Running for my own company (pilot) and for a second, real client (retail, with chat-based inventory)
- ✅ Demo profile for a different industry (dental clinic)
- ⏳ Shared VPS hosting and onboarding for paying clients
- ⏳ Official WhatsApp Cloud API for clients who need it

**Results so far:** early pilot, so the numbers are still small and I'd rather show them as they are. The first weekly owner report (December 3, 2026) logged 1 customer conversation: it arrived at 11 pm, outside business hours, and ended in a pre-booking that would otherwise have waited until morning. The same report turned the customer's own words ("deu tela azul", "travou tudo") into three ad angles and post ideas. Volume numbers will be added as the pilot grows.

## Tech stack

`Node.js 24` `TypeScript` `Baileys` `Anthropic SDK (Claude)` `Google GenAI (Gemini)` `Groq` `Google Calendar API / OAuth 2.0` `ONNX Runtime` `FFmpeg` `Playwright` `Pino`

---

**Want this for your business, or want to talk about AI agents?** [LinkedIn](https://www.linkedin.com/in/nicholas-thaylor/) · [nntecnologia.com](https://nntecnologia.com)
