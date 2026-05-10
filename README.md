# Bright Smile Dental — AI Receptionist (Portfolio Demo)

A production-grade AI voice receptionist for a fictional dental practice. Built as a portfolio piece to show what's possible for service businesses (dental, medical, salons, HVAC, real estate) that want 24/7 call handling with real appointment booking.

- 🌐 **Live demo site:** https://brightsmile-dental-sooty.vercel.app
- 📞 **Call Aria:** +1 (470) 568-2077 (real number, real bookings, 24/7)
- 🎥 **Loom walkthrough:** https://www.loom.com/share/b322d9f69f984837b51ac3f387b39249

## What it does

Aria, the AI receptionist, answers every inbound call in under one second and handles four conversation flows:

| Flow | Behavior |
|---|---|
| **New booking** | Collects name + phone + visit type + slot preference → checks calendar → confirms appointment |
| **FAQ** | Answers questions about hours, location, insurance, pricing |
| **Urgent triage** | Offers same-day slots; transfers to staff if needed |
| **Reschedule / cancel** | Verifies caller, modifies existing appointment |

End-to-end booking time: under 90 seconds per call. Cost: ~$0.04 per call.

## Stack

- **Voice platform:** Vapi (ASR + LLM + TTS pipeline, sub-second latency)
- **LLM:** OpenAI GPT-4.1 with a custom 4-flow system prompt
- **Phone:** Free Vapi US number — `+1 (470) 568-2077`
- **Workflow glue:** Make.com (webhooks ↔ Google Calendar)
- **Calendar:** Google Calendar
- **Hosting:** Vercel (static landing page)

## Architecture

```mermaid
sequenceDiagram
    participant Caller
    participant Vapi
    participant Aria as Aria (GPT-4.1)
    participant Make as Make.com
    participant GCal as Google Calendar

    Caller->>Vapi: Calls +1 (470) 568-2077
    Vapi->>Aria: Streams audio
    Aria->>Caller: Greets, collects info
    Aria->>Make: checkAvailability(day, timeOfDay)
    Make-->>Aria: { slots }
    Aria->>Caller: Offers slots
    Caller->>Aria: Picks slot
    Aria->>Make: bookAppointment(...)
    Make->>GCal: Create event
    Make-->>Aria: { success }
    Aria->>Caller: Confirms aloud
```

Full architecture details: [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Repo structure

```
brightsmile-dental/
├── index.html                          # Landing page (deployed to Vercel)
├── README.md                           # This file
├── ARCHITECTURE.md                     # Architecture + diagrams
├── case-study.md                       # 1-page case study (markdown)
├── case-study.pdf                      # 1-page case study (PDF — Upwork portfolio piece)
├── prompts/
│   └── aria-system-prompt.md           # Aria's full v1 system prompt
└── make-scenarios/
    ├── README.md                       # Scenario import/export instructions
    ├── checkAvailability.blueprint.json   # Make.com blueprint export
    └── bookAppointment.blueprint.json     # Make.com blueprint export
```

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Redeploy the site

```sh
npx vercel --prod
```

## About the author

Built by **Waseem Iftikhar** — an AI Voice Agent engineer with 7 years of production Python backend experience, including HIPAA-compliant US healthcare systems at PRG and Gen AI / Vertex AI work at Confiz.

I build voice receptionists, lead-qualification agents, and HIPAA-compliant medical voice AI for clinics, agencies, and SaaS companies.

**Hire me on Upwork:** https://www.upwork.com/freelancers/~0166938f759e168a91

## License

This repo is open as a portfolio demonstration. Use the code freely for learning. "Bright Smile Dental" is a fictional practice — no business or trademark rights granted.
