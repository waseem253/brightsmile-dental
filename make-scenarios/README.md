# Make.com Scenarios

This folder holds JSON blueprints for the two Make.com scenarios that power Aria's tool calls.

## Files

- `check-availability.blueprint.json` — returns 3 open appointment slots
- `book-appointment.blueprint.json` — writes a Google Calendar event and confirms

> **Status:** placeholders — exports to be added. Until then, this README documents the scenario shapes.

## How to export from Make.com

1. Open the scenario
2. Click the ⋮ (three-dots) menu in the bottom toolbar
3. Click **Export Blueprint**
4. Save the JSON here under the filenames above

## How to import into your own workspace

1. New Scenario → ⋮ → **Import Blueprint** → upload the JSON
2. Reconnect Google Calendar (and Twilio if extending) to your own accounts
3. Update Vapi tool URLs to point at your scenarios' webhook URLs

## What each scenario does

### `checkAvailability`

| | |
|---|---|
| Trigger | Custom webhook (called by Vapi tool) |
| Input | `{ day: string, timeOfDay: string }` |
| Output | `{ slots: string[] }` |
| Demo behavior | Returns hardcoded slots |
| Production behavior | Query Google Calendar free/busy on "Bright Smile Dental Demo" calendar; return up to 3 open 60-min slots within M–F 9 AM–5 PM Central |

### `bookAppointment`

| | |
|---|---|
| Trigger | Custom webhook (called by Vapi tool) |
| Input | `{ callerName, callerPhone, visitType, chosenSlot, startTimeISO }` |
| Action | Google Calendar → "Create an Event" (Detail mode, **not** Quickly mode — natural-language date parsing was unreliable) |
| Output | `{ success: true, eventId }` |
| Optional next step | Twilio SMS to `callerPhone` with confirmation text |
