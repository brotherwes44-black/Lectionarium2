# Lectionarium
### RCL Exegesis & Sermon Preparation Tool
**A Wesley J. Morris LLC Tool**

---

## What This Is

Lectionarium is a web-based sermon preparation and exegesis tool built on the Revised Common Lectionary (Years A, B, C). Select a lectionary year, season, Sunday, and focus text — then choose a homiletical style — and the tool generates a deep, substantive sermon preparation resource including:

- Historical & cultural context
- Original language word study (Hebrew/Greek)
- Theological themes
- Cross-lectionary connections
- Full sermon development in your chosen style
- A grounding story seed

---

## Deploying to Netlify (Step-by-Step)

### Step 1 — Push to GitHub

1. Create a new repository on GitHub (e.g. `lectionarium`)
2. Upload this entire folder as the repository contents
3. Make sure the structure looks like this:
   ```
   lectionarium/
   ├── index.html
   ├── netlify.toml
   ├── README.md
   └── netlify/
       └── functions/
           └── generate.js
   ```

### Step 2 — Connect to Netlify

1. Go to [netlify.com](https://netlify.com) and log in (or create a free account)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** and select your `lectionarium` repository
4. Build settings:
   - **Build command:** *(leave blank)*
   - **Publish directory:** `.` (a single dot)
5. Click **Deploy site**

### Step 3 — Add Your API Key (REQUIRED)

The tool calls the Anthropic API through a secure serverless function. You need to add your API key as an environment variable — it is never exposed in the browser.

1. In Netlify, go to your site → **Site configuration** → **Environment variables**
2. Click **Add a variable**
3. Set:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** your Anthropic API key (starts with `sk-ant-...`)
4. Click **Save**
5. Go to **Deploys** and click **Trigger deploy** → **Deploy site** to apply the new variable

### Step 4 — Visit Your Site

Your Lectionarium is now live at your Netlify URL (e.g. `https://your-site-name.netlify.app`).

You can set a custom domain in Netlify under **Domain management** if desired.

---

## Getting an Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account or log in
3. Go to **API Keys** and create a new key
4. Copy it — you'll only see it once
5. Add it to Netlify as described above

API usage is pay-as-you-go. Each sermon preparation generation costs roughly $0.02–$0.05 depending on length.

---

## Local Development (Optional)

If you want to run the tool locally before deploying:

1. Install the Netlify CLI: `npm install -g netlify-cli`
2. Create a `.env` file in the project root:
   ```
   ANTHROPIC_API_KEY=sk-ant-your-key-here
   ```
3. Run: `netlify dev`
4. Visit `http://localhost:8888`

---

## Customization

- **Add lectionary texts:** Edit the `RCL` object in `index.html` to add more Sundays or complete Years B and C
- **Add homiletical styles:** Edit the `STYLES` array in `index.html`
- **Adjust the AI prompt:** Find `buildPrompt()` in `index.html` to customize what the tool generates
- **Branding:** Colors and fonts are defined in CSS variables at the top of the `<style>` block

---

*Wesley J. Morris LLC · wesleyjmorrisllc.com*
