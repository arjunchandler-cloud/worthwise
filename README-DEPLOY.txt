WORTHWISE ONLINE — PUT IT ON THE INTERNET FOR $0 (no credit card)

You need 4 free accounts: GitHub, Google AI Studio, Groq, Render.
Takes about 20-30 minutes the first time.

STEP 1 — GET YOUR FREE AI KEYS (a key is just a long password)
  A. Go to https://aistudio.google.com/apikey and sign in with Google.
     Click "Create API key". Copy it somewhere safe. This is your GEMINI key.
     (Gemini is the main AI and the one that reads pictures.)
  B. Go to https://console.groq.com/keys and sign up.
     Click "Create API Key". Copy it. This is your GROQ key.
     (Groq is the backup when Gemini's free allowance runs out.)
  C. Optional: https://www.tavily.com — free key for more web searches.

STEP 2 — PUT THE FILES ON GITHUB
  1. Go to https://github.com and make a free account.
  2. Click "+" (top right) > "New repository". Name it worthwise. Choose Private. Create.
  3. Click "uploading an existing file".
  4. Drag in EVERYTHING from this folder (server.js, package.json, render.yaml, .gitignore and the public folder).
     Tip: unzip first, open the worthwise-online folder, select all, drag.
  5. Click "Commit changes".
  NEVER upload your keys to GitHub. You type them into Render in the next step.

STEP 3 — PUBLISH ON RENDER
  1. Go to https://render.com and sign up with your GitHub account.
  2. Click "New +" > "Web Service" > pick your worthwise repository.
  3. Settings: Runtime = Node, Build Command = npm install, Start Command = npm start,
     Instance Type = Free.
  4. Open "Environment Variables" and add:
        GEMINI_API_KEY = (your Gemini key)
        GROQ_API_KEY   = (your Groq key)
        TAVILY_API_KEY = (optional)
  5. Click "Create Web Service". Wait 3-5 minutes.
  6. Render shows your address, like https://worthwise.onrender.com. Share it!

WHAT TO EXPECT ON THE FREE PLAN
  - After 15 idle minutes the site sleeps. The next visitor waits about a minute for it to wake.
  - Free AI allowances are limited per day. WorthWise shows a friendly "try again tomorrow" when they run out.
  - Fair-use caps (change in Render > Environment): DAILY_LIMIT_PER_VISITOR (default 5),
    DAILY_LIMIT_GLOBAL (default 150 reports a day for everyone), MAX_PARALLEL (default 3).
  - If Gemini changes its free models, set GEMINI_MODEL (default gemini-2.5-flash) to a current free one.
  - Free plans can change. Check each company's pricing page now and then.
  - Google may use prompts sent through its free Gemini tier to improve its products (outside the EU/UK).
    The page already tells visitors not to include personal details.
  - The free web address ends in .onrender.com. A custom .com name costs money.
  - Reports are AI summaries of web pages. They can be wrong. The page says so.

TO TEST ON YOUR OWN COMPUTER FIRST (optional)
  Install Node 20+, then in this folder run:
     npm install
     set GEMINI_API_KEY=your_key      (Windows)  /  export GEMINI_API_KEY=your_key  (Mac/Linux)
     npm start
  Open http://localhost:8787
