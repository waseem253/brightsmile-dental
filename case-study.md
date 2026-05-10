# Case Study — Bright Smile Dental AI Receptionist

## The challenge

Service businesses — dental, medical, salons, HVAC, real estate — lose **20–30% of inbound calls** outside business hours and during peak times. Each missed call is a lost appointment, and most ring a competitor next. A 24/7 human receptionist costs $40,000+/year per location.

**Goal:** an AI voice receptionist that answers every call in under one second, books appointments directly into the practice calendar, and routes urgent issues to staff — for a fraction of the cost.

## The build

A production-grade AI voice agent ("Aria") that handles four conversation flows end-to-end:

- **New appointment booking** — collects caller info, checks calendar, confirms slot
- **FAQ** — answers questions about hours, location, insurance, pricing
- **Urgent triage** — offers same-day slots, transfers to staff if needed
- **Reschedule / cancel** — verifies caller, modifies existing appointments

No human in the loop. Every call ends in either a booked appointment, an answered question, or a clean transfer.

## Stack

- **Voice platform:** Vapi (sub-second ASR + LLM + TTS pipeline)
- **LLM:** OpenAI GPT-4.1 with a custom 4-flow system prompt (200+ lines)
- **Phone:** Vapi-provisioned US number — `+1 (470) 568-2077` (real, callable, 24/7)
- **Workflow glue:** Make.com (HTTP webhooks ↔ Google Calendar)
- **Calendar:** Google Calendar
- **Voice:** Vapi built-in (ElevenLabs swap supported)

## How a call flows

1. Caller dials `+1 (470) 568-2077`
2. Aria answers in under one second: *"Thank you for calling Bright Smile Dental..."*
3. Caller asks for a cleaning. Aria collects name + phone + preferred day.
4. Aria calls `checkAvailability` (Make.com webhook) → receives 3 open 60-min slots
5. Aria offers slots aloud, caller picks one
6. Aria calls `bookAppointment` (Make.com webhook) → event written to Google Calendar
7. Aria reads back the confirmation aloud and ends the call

**Total time:** under 90 seconds.

## Outcomes

| Metric | Result |
|---|---|
| Production phone number | Live, callable 24/7 |
| End-to-end booking time | < 90 seconds per call |
| Cost per call | ~$0.04 |
| Equivalent human-receptionist cost displaced | $40k+/year per location |
| Concurrent calls supported | Unlimited (no queue) |

## Try it yourself

- 📞 **Call Aria:** +1 (470) 568-2077
- 🌐 **Live demo site:** https://brightsmile-dental-sooty.vercel.app
- 🎥 **Loom walkthrough:** https://www.loom.com/share/b322d9f69f984837b51ac3f387b39249
- 💻 **Code:** https://github.com/waseem253/brightsmile-dental

## About me

I'm **Waseem Iftikhar** — an AI Voice Agent engineer with 7 years of production Python backend experience.

- **Confiz** (current) — Principal Software Engineer building a Google Vertex AI image platform on FastAPI + GCP
- **PRG** — Principal Software Engineer / Team Lead on a HIPAA-compliant US healthcare practice management system on AWS
- **10Pearls** — Senior Software Engineer on Appraise Connect (Nationwide Appraisal Network), onboarded 3,000+ appraisers in month one

I build voice receptionists, lead-qualification agents, and HIPAA-compliant medical voice AI for clinics, agencies, and SaaS companies.

**Hire me on Upwork:** https://www.upwork.com/freelancers/~0166938f759e168a91
