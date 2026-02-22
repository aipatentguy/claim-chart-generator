# Patent Claim Chart Generator

Upload a patent PDF → AI extracts and parses the claim → generates a litigation-ready PPTX claim chart.

## Prerequisites

You need an **Anthropic API key**. Get one at: https://console.anthropic.com/settings/keys

---

## Option A: Deploy Free on Render.com (Recommended — No Coding)

1. **Create a GitHub account** (if you don't have one): https://github.com/signup

2. **Create a new repository:**
   - Go to https://github.com/new
   - Name it `claim-chart-generator`
   - Keep it **Private**
   - Click **Create repository**

3. **Upload the files:**
   - On the repo page, click **"uploading an existing file"**
   - Drag ALL files from this folder (`server.js`, `package.json`, `render.yaml`, and the `public` folder)
   - Click **Commit changes**

4. **Deploy on Render:**
   - Go to https://render.com and sign up (free) with your GitHub account
   - Click **New** → **Web Service**
   - Connect your `claim-chart-generator` repository
   - Render will auto-detect settings from `render.yaml`
   - Under **Environment Variables**, add:
     - Key: `ANTHROPIC_API_KEY`
     - Value: your Anthropic API key (starts with `sk-ant-`)
   - Click **Create Web Service**
   - Wait 2-3 minutes for deployment
   - Your app will be live at `https://claim-chart-generator-XXXX.onrender.com`

**That's it!** Bookmark the URL and use it from any browser.

> **Note:** Render free tier may spin down after inactivity. First load after idle takes ~30 seconds.

---

## Option B: Run Locally on Your Computer

1. **Install Node.js** (if not already installed):
   - Download from https://nodejs.org (LTS version)
   - Run the installer

2. **Open a terminal/command prompt** and navigate to this folder:
   ```
   cd path/to/claim-chart-app
   ```

3. **Install dependencies:**
   ```
   npm install
   ```

4. **Set your API key:**

   On Mac/Linux:
   ```
   export ANTHROPIC_API_KEY=sk-ant-your-key-here
   ```

   On Windows (Command Prompt):
   ```
   set ANTHROPIC_API_KEY=sk-ant-your-key-here
   ```

   On Windows (PowerShell):
   ```
   $env:ANTHROPIC_API_KEY="sk-ant-your-key-here"
   ```

5. **Start the server:**
   ```
   npm start
   ```

6. **Open your browser** to: http://localhost:3000

---

## How It Works

1. Upload a patent PDF
2. Enter the claim number, defendant, accused product, and list of accused instrumentalities
3. Click "Extract & Parse Claim" — AI reads the patent and breaks the claim into elements
4. Review/edit the parsed elements
5. Click "Generate PPTX" — downloads a litigation-ready claim chart

## Security

- Your Anthropic API key is stored **server-side only** and never exposed to the browser
- Patent PDFs are processed in memory and not stored on disk
- If deploying on Render, set the repository to **Private**
