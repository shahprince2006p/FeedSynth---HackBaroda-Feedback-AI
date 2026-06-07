# FeedSynth - Community Feedback Synthesizer

FeedSynth is a premium, AI-powered feedback analysis and synthesis application designed specifically for **HackBaroda** events. 

The core innovation is its **AI Memory System**, which aggregates participant, mentor, and judge submissions into a structured, chronological memory graph. This allows the AI to track satisfaction velocity, identify repeating chronic bottlenecks, and compare trends over time without losing context.

---

## 🌟 Key Features

- **Futuristic Cyber Theme:** A gorgeous dark mode UI with translucent glassmorphic components, neon indigo/teal accents, and custom animated states.
- **AI Memory Ingestion Engine:** Connects directly to **Google's Gemini API** (`gemini-1.5-flash`) for real-time sentiment analysis and timeline updates. If no API key is provided, the app falls back to a high-fidelity local rules-based compiler.
- **Chronological Memory Timeline:** Logs key event periods, tracking how operational events (e.g. food delays, network outages) affect satisfaction scores.
- **Chronic Issues Registry:** Monitors repeated issues, measuring risk severity and generating actionable recommendations.
- **Ask AI Memory Console:** A conversational chat interface allowing team managers to ask analytical queries regarding event histories.

---

## 🚀 Local Execution

No complex build setups are required. You can launch FeedSynth locally using any of the following methods:

### Option 1: Python Launcher (Recommended for Windows)
If you have Python installed, run the server runner script from PowerShell/CMD:
```powershell
python run_server.py
```
This automatically spins up an HTTP server and opens `http://localhost:8000` in your default web browser.

### Option 2: Node.js Serve
If you have Node.js installed, install the lightweight static server utility:
```bash
# Install dependencies
npm install

# Start the dev server
npm run dev
```

### Option 3: Double-Click
You can double-click `index.html` to open it in a browser. *(Note: Some browsers block external script CDNs and API fetch requests under the `file:///` protocol due to local security policies. Hosting via Option 1 or 2 is highly recommended).*

---

## 📦 Deploying to Production

FeedSynth compiles to a pure, client-side static page bundle, making it extremely cost-effective and easy to deploy.

### 1. Deploy to GitHub Pages (Automated)
A automated GitHub Actions workflow is pre-configured in `.github/workflows/deploy.yml`.
1. Initialize a git repository and push to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initialize FeedSynth Feedbacks AI"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```
2. In your GitHub Repository:
   - Go to **Settings** > **Pages**.
   - Under **Build and deployment** > **Source**, select **GitHub Actions**.
3. On every push to the `main` branch, the workflow will build and publish your site automatically.

### 2. Deploy to Vercel
We have included a custom routing config in `vercel.json` for seamless static deployments.
- **Method A (Vercel CLI):**
  Run `vercel` in the project root directory and follow the prompts.
- **Method B (Git Import):**
  Push your project to GitHub/GitLab, import the repository into your Vercel Dashboard, and click **Deploy**. Vercel will automatically detect the static project.

### 3. Deploy to Netlify
- **Drag-and-Drop:**
  Zip the contents of this folder (or drag the folder itself) into the Netlify Drop box on [app.netlify.com](https://app.netlify.com).
- **Git Import:**
  Import your repository, leave the build command blank, set the publish directory to `.`, and click **Deploy Site**.

---

## 🛠️ Configuration & Database Reset

- Click the **Settings Gear Icon** in the top right to configure your **Google Gemini API Key**.
- In the settings panel, you can also perform database maintenance:
  - **Reset to Presets:** Restores the default 10-item timeline dataset modeling registration, food delays, and WiFi crashes.
  - **Delete All Data:** Wipes the database clean for a fresh hackathon instance.
