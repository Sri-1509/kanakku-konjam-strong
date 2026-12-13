# Kanakku Konjam Strong
**Track:** FinTech and Commerce | **Event:** iQOO Builders Cup – India Edition (2026)

> **One-Line Idea:** Offline AI voice and camera ledger for small shopkeepers.

---

## 1. The Problem & Who Has It
* **Target Users:** 63M+ Indian micro-merchants—kirana store owners, street vendors, and small traders—who handle rapid cash and credit (*udhaar*) transactions all day.
* **The Pain Point:** Typing entries into digital ledger apps during rush hours is too slow, crowded markets and basements suffer from mobile network drops that stall cloud apps, and merchants refuse to upload private daily turnover logs to external servers. Consequently, merchants lose 15–20% of margins to forgotten credit entries and unnoticed supplier bill errors.

## 2. What the App Does
**Kanakku Konjam Strong** is an offline-first, one-handed bookkeeping assistant that works 100% in **Airplane Mode**:
1. **Hands-Free Voice Credit & Sale Logging:** Merchants tap one mic button and speak naturally in English (*"Add 450 credit for Ramesh, two kilos of sugar"*). The app logs structured entries in under 1 second.
2. **Instant Physical Bill & Receipt Auditing:** Scanning a handwritten supplier slip or thermal receipt extracts line items and automatically flags arithmetic overcharges before cash is paid out.
3. **Spoken Balance Queries & Offline Reminder Cards:** Merchants ask spoken questions (*"What is Ramesh's pending balance?"*) for immediate audio readouts and generate high-contrast PNG payment reminder cards with embedded QR codes.

## 3. How Phone Hardware & On-Device AI Are Used
* **Voice (Microphone + Local ASR + TTS):** Uses Android `AudioRecord` with a quantized INT8 speech model (Whisper-tiny / Moonshine) for Indian-accented English transcription in noisy markets, plus offline Text-to-Speech for spoken balance confirmations.
* **Camera (50MP Optical Hardware + Local Vision AI):** Burst CameraX capture paired with Google ML Kit Text Recognition v2 scans crumpled handwritten bills in <80 ms without continuous GPU overheating.
* **Sensors (Ambient Light & Tap-Gating):** Uses the ambient light sensor to auto-trigger subtle torch fill on dimly lit paper bills while keeping idle processor drain near zero.
* **On-Device AI (NPU/GPU Accelerated SLM + Room SQLite):** A 4-bit quantized Small Language Model (Gemma-3-1B / Qwen2.5-1.5B via MediaPipe LLM Inference) converts raw speech and OCR text into strict JSON ledger records stored locally on the **iQOO 16**.
