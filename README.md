# BloodLink 🩸 — urgent blood donor alerts, powered by DNotifier

## The problem

When a patient urgently needs blood — after an accident, during surgery or childbirth, or for the regular
transfusions thalassaemia patients depend on — families scramble through WhatsApp forwards and phone calls.
Messages reach the wrong blood groups, the wrong cities, and people who donated last week. Willing donors never
hear about the patient who needed them, and when nobody answers, families don't know what to do next.

## What BloodLink does

| | Feature | How it works |
|---|---|---|
| 1 | **AI fills the request** | Paste the WhatsApp message (English, Urdu or Roman Urdu: *"B+ chahiye 2 bottle Civil Hospital"*) or take a photo of the doctor's slip. DNotifier AI reads it and fills the form. |
| 2 | **Smart matching** | Only compatible blood groups, only donors marked available, only donors past their 90-day rest, and only within **10 km** of the hospital (by GPS; falls back to the city name). |
| 3 | **Instant alerts** | Matching donors get a live alert with a sound and a desktop notification, delivered over **DNotifier realtime**. |
| 4 | **Smart escalation (AI agent + workflow)** | If too few donors say yes, the search widens to **25 km**, then **50 km**. Non-responders are reminded, and an **AI coordinator agent** tells the family what to do next (blood banks to contact, replacement donors). The requester can also press **Find more donors** to escalate straight away. |
| 5 | **Private chat** | Donor and family chat inside the app over DNotifier. Phone numbers stay hidden unless the donor allows sharing. |
| 6 | **Maps** | Hospital pin, distance to each donor, and donors' approximate positions (blurred to ~1 km). |
| 7 | **Donation confirmation, badges & Hall of Fame** | The family confirms who actually donated. Those donors get credit, a rest period, a thank-you message and badges (First Drop → Lifesaver → Hero → Legend). |
| 8 | **Thalassaemia mode** | Regular-transfusion schedules (every 14–35 days). BloodLink posts each request 3 days ahead and alerts the patient's **regular donors** first. |
| 9 | **"You can donate again" reminders** | Donors are told live, and shown a banner, when their rest period ends. |
| 10 | **Urdu / English** | Full Urdu interface with right-to-left layout. The assistant and coordinator reply in Urdu when DNotifier AI is on. |
| 11 | **Live impact dashboard** | Requests, fulfilment rate, average time to first donor, lives helped, requests vs donors by blood group, 7-day trend, activity feed. Updates every 10 s. |
| 12 | **Trust & safety** | Phone sign-in codes (OTP), verified hospitals, a 2-open-request limit for unverified accounts, donor reports, and an admin panel. |
| 13 | **"Can I donate?" assistant** | Eligibility Q&A grounded in a knowledge base (DNotifier AI + RAG). |

## How DNotifier is used

| Feature | DNotifier API | Where |
|---|---|---|
| Live alerts, replies, close updates, reminders | `new DNotifier({ transport: "ws", userId })`, `connect()`, `send({ senderId, receiverIds, data })` | `server/dnotifier.js` (`RealtimeHub`), `server/requests.js` |
| Private chat | `send(..., { saveHistory: true })` | `POST /api/chats/...` in `server/index.js` |
| Receiving | `onMessage` → `msg.metadata` + `msg.payload.toJSON()`, de-duplicated by `metadata.id` | `RealtimeHub` |
| Reading slips & messages | `sendAI` with multimodal content (`{ type: "text" }` + `{ type: "image", base64 }`) | `parseRequestWithAI()` in `server/dnotifier.js` |
| Eligibility assistant | `addDocument()` (knowledge base) + `sendAI({ input: { useKnowledgeBase: true, messages } })` | `startAI()`, `askAssistant()` |
| Escalation | `new Workflow({ name: "blood-request-escalation", entry })`, `ctx.recordStep()`, `ctx.runAgent("coordinator")`, `runWorkflow()` | `server/escalation.js` |
| Coordinator agent | `defineAgent({ instructions, tools, permissions })` with tools from `notifier.tools.register()`: `request.status`, `bloodbanks.list` | `server/escalation.js` |

Every escalation run, step and tool call appears in the **DNotifier portal → Observe → Traces**. That's a great
thing to show the judges.

**The DNotifier secret never reaches the browser.** The server opens a DNotifier client for each signed-in person
and relays their incoming messages to the browser over Server-Sent Events.

```
 Requester browser ──REST──▶ BloodLink server ──DNotifier send()──▶ DNotifier realtime
                                  ▲                                        │
 Donor browser ◀──SSE── server relays donor's onMessage ◀──────────────────┘
```

Every AI feature has a fallback, so the app keeps working without AI: a keyword reader for pasted messages, built-in
guidelines for the assistant, and template advice for escalation.

## Run it

Requires **Node.js 18+**.

```bash
npm install
copy .env.example .env      # Windows   (Mac/Linux: cp .env.example .env)
notepad .env                # paste your App ID + Secret, and choose an ADMIN_KEY
npm start                   # → http://localhost:3000
```

The badge at top right shows **Live · DNotifier** when your keys work.

### Demo script for judges (about 3 minutes)
Tip: set `ESCALATION_MINUTES=1,2` in `.env` so automatic escalation happens during the demo.

1. **Tab 1 → I can donate.** Register *O−, Karachi*, tap **Use my location**, and enter the code shown on screen.
2. **Tab 2 → I need blood.** Register a hospital. Paste *"Urgent B+ chahiye 2 bottle Civil Hospital ward 4 Karachi"*,
   press **Fill form**, press **I'm at the hospital**, choose **Critical**, then **Alert compatible donors**.
3. **Tab 1** gets the alert instantly, with the distance and a map. Click **I can donate**, then **Message**.
4. **Tab 2** shows the donor coming and the chat message. Press **Find more donors** twice to show the escalation
   and the AI coordinator's advice.
5. **Mark fulfilled**, tick the donor, and confirm. Tab 1 gets a thank-you and the **First Drop** badge.
6. Show the **Dashboard**, the **Hall of Fame**, the **Regular transfusions** tab, and switch to **اردو**.
7. Open the DNotifier portal → **Traces** to show the workflow and agent runs.

## Project layout

```
server/
  index.js          REST API, SSE stream, routes
  dnotifier.js      DNotifier clients: realtime hub, AI (assistant + slip/message reader)
  escalation.js     DNotifier Workflow + coordinator Agent with tools
  requests.js       Create / respond / close (donation confirmation, badges)
  jobs.js           Background: escalation checks, thalassaemia plans, reminders, expiry
  matching.js       Who to alert (blood group, distance, rest period), badges, views
  auth.js           Phone OTP, tokens, admin key, rate limits (plug an SMS provider into sendSms)
  parser.js         Offline keyword reader for pasted messages
  geo.js, compat.js, banks.js, knowledge.js, store.js, mockDnotifier.js
public/
  index.html, styles.css
  js/app.js (router), core.js, i18n.js (English/Urdu), map.js, chat.js
  js/views/home.js, signup.js, donor.js, requester.js, dashboard.js, heroes.js
```

## Before using this with real patients
- **Medical review:** have a doctor or your partner blood bank review `server/knowledge.js` (eligibility text).
- **Blood bank list:** `server/banks.js` is a short sample list without contact details. Replace it with verified local data.
- **SMS:** connect a real SMS provider in `sendSms()` (`server/auth.js`) and set `OTP_DEV_MODE=false`.
- **Storage:** replace `store.js` (a JSON file) with a database.
- **Offline donors:** live alerts reach donors who have the app open. For everyone else, add SMS, WhatsApp or mobile push
  (DNotifier has Flutter, Android and iOS SDKs).
