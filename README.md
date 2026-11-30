# FeedSynth - Community Feedback Synthesizer

FeedSynth is a premium, AI-powered feedback analysis and synthesis application designed specifically for **HackBaroda** events. 

The core innovation is its **AI Memory System**, which aggregates participant, mentor, and judge submissions into a structured, chronological memory graph. This allows the AI to track satisfaction velocity, identify repeating chronic bottlenecks, and compare trends over time without losing context.

---

## 🌟 Key Features

- **Futuristic Cyber Theme:** A dark mode UI with translucent glassmorphic components, neon indigo/teal accents, and custom animated states.
- **AI Memory Ingestion Engine:** Connects directly to **Google's Gemini API** (`gemini-1.5-flash`) for real-time sentiment analysis and timeline updates. If no API key is provided, the app falls back to a high-fidelity local rules-based compiler.
- **Chronological Memory Timeline:** Logs key event periods, tracking how operational events (e.g., food delays, network outages) affect satisfaction scores.
- **Chronic Issues Registry:** Monitors repeated issues, measuring risk severity and generating actionable recommendations.
- **Ask AI Memory Console:** A conversational chat interface allowing team managers to ask analytical queries regarding event histories.

---

## 🧰 Prerequisites & Tech Stack

- **Frontend:** Pure client-side HTML, CSS, and JavaScript (no heavy build step required)
- **AI Engine:** Google Gemini API (`gemini-1.5-flash`) with local rule-based fallback
- **Optional Local Server:** Python 3.x (`run_server.py`) or Node.js (`npm`)
- **API Key (Optional):** Obtain a free Gemini API key from [Google AI Studio](https://aistudio.google.com/)

---

## 🚀 Local Execution

No complex build setups are required. You can launch FeedSynth locally using any of the following methods:

### Option 1: Python Launcher (Recommended for Windows)
If you have Python installed, run the server runner script from PowerShell/CMD:
```powershell
python run_server.py
