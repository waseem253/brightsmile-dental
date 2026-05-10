# Architecture

## End-to-end call flow

```mermaid
sequenceDiagram
    participant Caller
    participant Vapi
    participant Aria as Aria (GPT-4.1)
    participant Make as Make.com
    participant GCal as Google Calendar

    Caller->>Vapi: Calls +1 (470) 568-2077
    Vapi->>Aria: Streams transcribed audio
    Aria->>Caller: "Thank you for calling Bright Smile Dental..."
    Caller->>Aria: "I'd like to book a cleaning"

    Note over Aria: Collects name, phone, visit type, day preference

    Aria->>Make: tool: checkAvailability(day, timeOfDay)
    Make-->>Aria: { slots: ["Tue 10 AM", "Thu 2:30 PM"] }
    Aria->>Caller: Offers slots aloud
    Caller->>Aria: "Tuesday 10 AM works"

    Aria->>Make: tool: bookAppointment(name, phone, type, slot, ISO)
    Make->>GCal: Create event (Detail mode)
    GCal-->>Make: Event ID
    Make-->>Aria: { success: true, eventId }

    Aria->>Caller: "You're booked for Tuesday at 10 AM. Confirmation incoming."
```

End-to-end booking time: under 90 seconds. Cost per call: ~$0.04.

## Components

### Vapi — voice orchestration
Real-time pipeline that fuses ASR, LLM, and TTS into a single conversational stream with sub-second latency.

- Assistant: `Bright Smile Dental - Aria` (id `7dbfa29e-ee64-4d71-81e9-a6e9216845e2`)
- Phone number: `+1 (470) 568-2077` (free Vapi US number)
- Transcriber: Deepgram Flux General
- LLM: OpenAI GPT-4.1
- Voice: Vapi built-in (ElevenLabs swap supported via API key)

### Aria — the LLM agent
GPT-4.1 driven by a custom system prompt encoding four conversation flows:
1. New appointment booking
2. FAQ / general inquiry
3. Urgent / toothache triage
4. Reschedule / cancel

The prompt also includes a `# Current Date and Time` section with Vapi's `{{now}}` template variable. Without this, GPT-4.1 confidently hallucinates dates from its 2024 training data and books appointments two years in the past — a subtle bug that took 30 minutes to track down.

Full prompt in [`prompts/aria-system-prompt.md`](./prompts/aria-system-prompt.md).

### Make.com — the workflow glue
Two HTTP-webhook scenarios bridge Vapi tool calls and Google Calendar:

| Scenario | Inputs | Outputs |
|---|---|---|
| `checkAvailability` | `day`, `timeOfDay` | `{ slots: [...] }` — three open 60-minute slots within business hours |
| `bookAppointment` | `callerName`, `callerPhone`, `visitType`, `chosenSlot`, `startTimeISO` | `{ success: true, eventId }` after writing the event to Google Calendar |

Important detail: `bookAppointment` uses Google Calendar's "Create an Event" module in **Detail mode** rather than **Quickly mode**. Quickly mode parses natural language dates and was unreliable — Detail mode takes the explicit ISO timestamp from Aria and writes deterministically.

Scenario blueprints (when exported) live in [`make-scenarios/`](./make-scenarios/).

### Google Calendar — the source of truth
Single dedicated calendar named "Bright Smile Dental Demo" inside an existing Gmail account. Stores all booked appointments with caller name, phone, and visit type.

### Vercel — landing page hosting
The `index.html` file in this repo deploys as a static site to Vercel: https://brightsmile-dental-sooty.vercel.app

## Why this stack

- **Vapi over Retell or LiveKit:** simplest first-party tool integration, generous free tier, free US phone number provisioning, fast iteration loop.
- **Make.com over n8n:** lower learning curve for service-business owners who may want to maintain it themselves; visual editor; instant webhook triggers.
- **GPT-4.1 over GPT-4o:** more reliable tool-call structuring and better instruction adherence under this prompt's flow-routing logic.
- **No CRM in v1:** the demo stays lean. GoHighLevel or HubSpot is a one-scenario add when a real client deploys it.

## Production-readiness checklist

This repo is a **portfolio demo**, not yet a turnkey production product. To deploy for a real client, the following hardening steps would apply:

- [ ] Replace `checkAvailability` hardcoded slots with a real Google Calendar free/busy query
- [ ] Add Twilio SMS confirmation in `bookAppointment` ($15.50 trial credit available)
- [ ] Wire CRM write-back (GoHighLevel / HubSpot / Salesforce)
- [ ] Add call recording + transcript archival
- [ ] PII redaction in logs (HIPAA-track if medical)
- [ ] Add a fallback transfer-to-human number for off-script calls
- [ ] Per-tenant prompts and calendars for multi-tenant deployments
