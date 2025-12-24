# Roadmap: AI & Automation

This document outlines the strategy for integrating on-device AI (Gemini Nano / ML Kit) to reduce friction in the expense tracking flow.

**Guiding Principle:** AI should never block the user. It acts as a "smart assistant" that pre-fills data, which the user then confirms.

## Feature 1: Smart Receipt Scanning
**Problem:** Currently, adding an expense requires manual entry of Amount, Date, and Merchant.
**Solution:** A "Scan Receipt" button that uses GenAI to parse crumpled/messy receipts instantly.

### Architecture Changes
1.  **UI/UX:**
    * Add a camera button to the header of `AddExpenseScreen`.
    * **Flow:** Tap "Scan" -> Camera -> Preview -> AI Processing Overlay -> Form pre-fills.
2.  **Tech Stack:**
    * **Google ML Kit (Document Scanner API):** To capture the high-quality image and crop it.
    * **Gemini Nano (Multimodal Prompt):** To extract structured JSON from the image.
    * *Prompt:* "Extract the 'merchant', 'date' (ISO format), and 'total_amount' from this receipt image. Ignore subtotal and tax."

### Implementation Plan
* **Phase 1 (MVP):** Use ML Kit Text Recognition (OCR) + Regex parsing. (Lower accuracy, widely supported).
* **Phase 2 (Nano):** Use Gemini Nano for semantic extraction on supported devices (Pixel 8+, Galaxy S24+).

---

## Feature 2: Auto-Categorization
**Problem:** Selecting a category is a micro-friction point that users often skip (defaulting to "Other").
**Solution:** Predict the category based on the expense description.

### The "Fuzzy" Logic
Hardcoded keywords (`"Uber" -> "Transport"`) are brittle. AI understands context (`"Lyft to airport"`, `"Train ticket"`, `"Gas station"` are ALL "Transport").

### Implementation Details
* **Trigger:** `onBlur` event of the Description Input in `AddExpenseScreen`.
* **Input:** User text (e.g., "Sushi with mom").
* **Context:** List of available Category Names + Emojis.
* **Output:** The predicted `categoryId`.

**UX Pattern:**
The UI updates the Category Picker automatically but highlights it briefly (e.g., a "magic sparkle" animation) so the user notices the change and can override it if wrong.

---

## Feature 3: Diplomatic Settlement Messages
**Problem:** Asking friends for money is socially awkward.
**Solution:** Generate friendly, context-aware settlement texts.

### Logic
* **Input:** Settlement JSON (`From: Alice, To: Bob, Amount: $50, Trip: Summer Road Trip`).
* **User Control:** A slider for "Tone":
    * *Formal:* "Please remit $50 for the Summer Road Trip expenses."
    * *Casual:* "Hey! The road trip math is done. Looks like you owe $50. Venmo works!"
    * *Pirate:* "Ahoy matey! Cough up yer 50 doubloons or walk the plank!"
* **Tech:** Gemini Nano (Text Rewriting API).

---

## Technical Constraints (Local-First)
* **Offline Only:** These features must work without a server.
* **Privacy:** Receipt images are processed in the temporary cache and discarded (unless we decide to store them). Data never leaves the device.
* **Fallback:** If the AI model isn't downloaded or the device is too old, the UI simply hides the "Scan" button or skips the auto-suggest. The app degrades gracefully to manual entry.