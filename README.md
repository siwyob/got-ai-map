# Game of Thrones — AI-Powered Interactive Map

An interactive, high-resolution map of **Westeros and Essos** powered by Google's Gemini AI. Ask about any scene, battle, or character moment from *Game of Thrones* / *A Song of Ice and Fire* in **any language**, and the map will automatically fly to the location with a pin, a short summary, and the episode reference.

👉 **[Open the Live Interactive Map](https://siwyob.github.io/got-ai-map/)**

---

## Features
- **Ask Anything, in Any Language:** Type a scene from memory (even if you mix up a character or detail) — the AI will gently clarify it and pinpoint the right location on the map.
- **Full Known World:** Smoothly zoom and pan across Westeros, the Free Cities, Slaver's Bay, and the Far East.
- **100% Free & Serverless:** Runs entirely in your browser with no account registration or subscription required.
- **Built-in Map Tools:** Toggle **📍 All Locations** to browse major landmarks, or use **🗺️ Reset View** to zoom back out.

---

## How to Use (Beginner's Setup Guide)

Because this app has no paid backend server, it connects directly from your browser to Google's AI using your own **free Gemini API key**. Think of an API key as a personal free pass from Google — **no credit card is required**, and setup takes less than 2 minutes.

### Step 1: Get Your Free Gemini API Key
1. Go to **[Google AI Studio](https://aistudio.google.com/apikey)** and sign in with any regular Google (Gmail) account.
2. If it is your first time visiting, accept the terms of service when prompted.
3. Click the **"Create API key"** button.
   - If Google asks you to select or create a project, simply choose the default option (or create a new project) and confirm.
4. A long string of characters (starting with `AQ.Ab...` or `AIza...`) will appear on your screen. Click **Copy** to copy it to your clipboard.
   - *Tip: Keep this key private and do not post it publicly.*

### Step 2: Connect the Key to the Map
1. Open the **[Live Interactive Map](https://siwyob.github.io/got-ai-map/)**.
2. Click the **⚙️ (Settings)** button next to the search bar at the top of the screen.
3. Paste your copied key into the **Gemini API Key** box.
4. Leave the model set to **`gemini-3.5-flash-lite`** (recommended for the fastest responses and highest free daily quota).
5. Click **Save**. You only need to do this once — your browser will remember it for future visits.

### Step 3: Start Exploring!
Type any question into the search bar (for example, *"Where did the Red Wedding happen?"* or *"Where did Daenerys get the Unsullied?"*) and click **Locate**, or click one of the example buttons below the search bar.

---

## Frequently Asked Questions

**Is it really free? Will I be charged?**
Yes, it is completely free. Google AI Studio provides a generous free tier for personal use without asking for a credit card.

**Is my API key safe?**
Yes. This project is **100% client-side**. Your API key is saved *only* inside your own browser's local storage (`localStorage`) and is sent directly to Google's official API when you ask a question. Neither the creator of this site nor any third-party server ever sees your key. You can remove it anytime by clicking **⚙️ Settings → Clear Key**.

**What happens if I see a "quota exceeded" message?**
Google's free tier has per-minute and daily request limits. If you hit the limit, simply wait a minute and try again, or open **⚙️ Settings** and switch to another free model from the dropdown menu.

---

## Built With
- HTML, CSS, and Vanilla JavaScript (single-file architecture)
- [Leaflet.js](https://leafletjs.com/) for smooth map zooming and markers
- [Google Gemini API](https://ai.google.dev/) for lore understanding and location
