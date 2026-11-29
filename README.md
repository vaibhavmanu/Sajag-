# Sajag – first-hour fraud response voice agent

Sajag is a real-time, voice-first financial fraud first-responder built to reside directly inside everyday payment apps (such as Google Pay and other UPI or mobile banking apps) for Indian banking customers. The moment a victim notices an unauthorized UPI debit, card swipe, or net-banking transfer, Sajag activates with a tap or hands-free voice wake, calmly captures the five essential fraud facts in the caller's own Indian language or dialect, connects them to their linked bank's Fraud Officer desk with their dossier pre-loaded, enforces explicit consent-backed Maker-Checker channel blocking, and coordinates National Cyber Crime Helpline 1930 reporting—automatically saving every reference number inside Sajag so a distressed victim never has to write anything down.

---

## The Problem

- **The Golden Hour (first 60 minutes):** In digital payment and UPI fraud, recovery depends on freezing compromised channels and flagging beneficiary trails within the first hour before fraudsters layer funds across mule accounts. Every minute lost drastically reduces the chance of lien-marking stolen money.
- **Language and dialect barriers:** Panicked victims across India naturally speak in Hindi, Bhojpuri, Marathi, Tamil, Telugu, Bengali, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu, or Hinglish—often from noisy streets or crowded markets—yet traditional banking helplines expect scripted English or rigid keypad selections.
- **Call-center queues and repeated trauma:** Victims waste precious minutes searching for bank toll-free numbers, navigating multi-layer IVR menus, waiting in hold queues, repeating the same ordeal to multiple agents, and then separately dialing 1930 while trying to scribble down long complaint numbers under distress.

---

## How a Call Works Step by Step

1. **Instant Launch Inside the Payment App:** The customer taps **Call Sajag — Report Fraud** or uses hands-free multilingual voice wake (such as *"Help Google"* or *"गूगल मदद करो"* in any Indian language).
2. **Safety Disclosure & Masked Account Lookup:** Sajag immediately looks up the customer's linked bank accounts from their signed-in account context using strict privacy masking (bank name and last four digits only) and opens with a transparent recording safety notice.
3. **Hindi-First Opening & Dynamic Language Switching:** Sajag begins cleanly in warm, natural Indian Hindi by default and switches immediately to whichever Indian language, regional dialect, or Indian English the caller speaks or prefers—keeping one steady female voice throughout the call.
4. **Distress-Aware Five-Fact Intake:** Asking one short question at a time—and tolerating street noise, short one-or-two-word replies, and natural interruptions—Sajag records five structured facts:
   - Affected linked bank account
   - Compromised channel (UPI, Debit Card, Credit Card, Internet Banking, or Mobile Banking)
   - Exact amount debited (INR)
   - Approximate time the fraud occurred
   - How the fraud happened (fake collect request, KYC/OTP scam, phishing link, screen-sharing app, or unauthorized swipe)
5. **Consent-Gated Forwarding & Auto-Connect:** Sajag summarizes the recorded dossier and asks explicit verbal permission to forward the call. Once approved, a calming 10–20 second forwarding tone plays and the call auto-connects directly to the linked bank's Fraud Officer desk with the customer's verified registered mobile number and full fraud dossier already on screen.
6. **Bank Officer Confirmation & Consent-Backed Blocking:** The Bank Officer verbally confirms every pre-loaded detail (no repetition needed) and asks explicit spoken permission to block the affected channel—and optionally all available channels. Blocking executes immediately upon the customer's explicit *"haan"* / *"yes"* through Maker-Checker governance; without explicit consent, the bank API refuses the block with `HTTP 403 Consent Required`.
7. **1930 Cyber Crime Reporting & Zero Note-Taking:** The Bank Officer next seeks explicit permission to share the verified dossier and lodge a 1930 (NCRP) complaint via the bank's internal cybercrime API (with a direct 1930 API option also available in Sajag). Both the Bank CRM Complaint Reference Number and the 1930 Acknowledgement Number are saved automatically inside Sajag for follow-up.
8. **Respectful Call Closing & Inactivity Safeguard:** When finished, the Bank Officer confirms all references are saved and asks permission to disconnect—waiting for the caller's spoken approval before disconnecting automatically. Explicit hang-up requests end the call immediately, and if a caller stops replying for 40 seconds, Sajag delivers gentle check-ins, says a polite goodbye, and disconnects automatically.

---

## How Google Gemini Is Used

Sajag uses the `@google/genai` SDK on the server side to power real-time voice conversations with the **Gemini Live API**:

- **Native Real-Time Audio (`gemini-3.8-live`):** Full-duplex 16 kHz PCM microphone audio streams from the browser (processed through a 20 ms Web Audio `AudioWorklet` Street-Noise & Disturbance Shield) via a server-side WebSocket bridge to the Gemini Live API, which returns 24 kHz native audio chunks scheduled for gapless playback with natural barge-in interruption support and a consistent female voice (`Kore`).
- **Real-Time Function Calling:** Structured tool declarations let the live voice agent invoke backend actions mid-conversation (`get_google_linked_accounts`, `record_fraud_details`, `advise_1930_complaint`, `transfer_to_bank_care`, `bank_officer_execute_block`, `submit_1930_report`, and `end_fraud_call`), keeping the fraud case record, bank desk panel, and Golden Hour workflow synchronized in real time.
- **Bidirectional Live Transcription:** `inputAudioTranscription` and `outputAudioTranscription` stream live transcripts to the UI and bank interaction log while powering deterministic server-side disconnect safeguards.
- **Multilingual Indian Languages & Dialects:** Starts strictly in natural Indian Hindi without multi-language overlap and seamlessly switches on customer speech across Indian English, Hinglish, Hindi, Bhojpuri, Marathi, Tamil, Telugu, Bengali, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Maithili, Rajasthani, and Urdu.

---

## Safety Rules

- **Never asks for secrets:** Sajag and the Bank Officer never ask for OTPs, UPI PINs, ATM PINs, CVVs, MPINs, full card numbers, or banking passwords, and never read full account numbers aloud (last 4 digits only).
- **Explicit customer consent (*"haan"* / *"yes"*):** Sajag never blocks any banking channel on its own. Only the Bank Officer desk can block channels, and only after the customer's explicit spoken confirmation. Any block attempt without confirmed consent is rejected by the banking API with `HTTP 403 Consent Required`.
- **Maker-Checker dual control:** Bank-side channel blocks follow strict Maker-Checker separation with distinct Maker and Checker identities, approval records, and an immutable event audit trail.
- **Two-turn disconnect protection:** The server blocks premature call disconnection in the same turn the officer asks permission to end the call, disconnecting automatically only after the caller actually approves—or when the caller explicitly requests hang-up or remains unresponsive for 40 seconds.
- **Server-side credential isolation:** `GEMINI_API_KEY` and optional gateway keys are read exclusively on the server via `process.env` and never exposed to browser code.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS 4, Web Audio API (`AudioWorklet` 20 ms street-noise DSP shield), Web Speech API (multilingual voice wake), Lucide React
- **Backend:** Node.js 22, Express, WebSocket (`ws`), `@google/genai` (Gemini Live API)
- **Testing & Verification:** Node built-in test runner (`node:test` with `tsx`), TypeScript strict type-checking (`tsc --noEmit`)
- **Deployment:** Multi-stage Docker container on Google Cloud Run

---

## How to Run Locally

### Prerequisites
- Node.js 22+
- A Google Gemini API key (`GEMINI_API_KEY`)

### Steps

1. Install dependencies:
   ```bash
   npm install
   ```
2. Set `GEMINI_API_KEY` (either copy `.env.example` to `.env` and fill in your key, or export it in your shell):
   ```bash
   cp .env.example .env
   # Edit .env and set GEMINI_API_KEY="your_actual_key"
   ```
   Or export directly:
   ```bash
   export GEMINI_API_KEY="your_actual_key"
   ```
3. Start the local server:
   ```bash
   npm run dev
   ```
4. Open `https://sajag-studio.ai.studio` in Chrome, Edge, or Safari and grant microphone access when starting a call.

---

## Deployment (Google Cloud Run)

Sajag ships with a production multi-stage `Dockerfile` that compiles the React/Vite frontend into `dist/` and runs the Express + WebSocket server (`node server.ts`) on port `8080`.

To deploy to **Google Cloud Run**:

```bash
gcloud run deploy sajag \
  --source . \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars NODE_ENV=production \
  --set-secrets GEMINI_API_KEY=GEMINI_API_KEY:latest
```

Ensure `GEMINI_API_KEY` is stored in Google Cloud Secret Manager (or configured as a Cloud Run environment variable) and never committed to source control.

---

## Links

- **Live app:** [https://sajag-studio.ai.studio]
- **Demo video:** [https://www.youtube.com/watch?v=oap-01X4kjo]

---

## Disclaimer

All customer profiles, Google accounts, phone numbers, linked bank names, masked account numbers, Bank Officer rosters, Bank CRM references, and 1930 acknowledgement Numbers in this repository are **completely fictional** and created solely for demonstration and testing purposes.


