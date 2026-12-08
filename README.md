# Meet Dusty: AI Support Agent Demo

Dusty is a working AI support agent for Dustin Industries, a made-up invoicing app. It answers from a 15-article help center, follows 6 escalation rules, and grades itself with a quality dashboard and a 20-question test suite.

**Files**
- `index.html`: the whole web page (chat, quality dashboard, help center, how it works). Host it on GitHub Pages.
- `worker.js`: the small Cloudflare Worker that holds your Claude API key and calls Claude.

The page works right away in **Demo mode**, which uses a simple built-in matcher instead of Claude, so you can publish it before you set up the Worker. Turn on **Live mode** to use real Claude answers.

---

## Step 1: Put the page on GitHub Pages (about 5 minutes)

1. On GitHub, click **New repository** and name it `ai-support-agent-demo`. Make it Public.
2. Click **Add file > Upload files**, drag in `index.html` and `README.md`, then click **Commit changes**.
3. Go to **Settings > Pages**. Under "Branch," pick `main` and `/ (root)`, then click **Save**.
4. After a minute your page is live at `https://dustineiler.github.io/ai-support-agent-demo/`.

## Step 2: Create the Cloudflare Worker (about 10 minutes)

This is the same setup as your health score tool.

1. In the Cloudflare dashboard, go to **Workers & Pages > Create > Create Worker**. Name it `support-agent-demo` and click **Deploy**.
2. Click **Edit code**, delete everything in the editor, paste in all of `worker.js`, and click **Deploy**.
3. Go to the Worker's **Settings > Variables and Secrets** and add:
   - `ANTHROPIC_API_KEY`: your Claude API key. Choose type **Secret**.
   - `ALLOWED_ORIGIN`: `https://dustineiler.github.io` (type Text). This stops other websites from using your key.
   - `MODEL` (optional): the same model name your health score Worker uses. If you leave it out, it uses `claude-sonnet-4-5`.
4. Copy the Worker's URL, which looks like `https://support-agent-demo.YOURNAME.workers.dev`.

## Step 3: Switch the page to Live mode

1. In your GitHub repo, open `index.html` and click the pencil icon to edit.
2. Near the top of the script, find this line:
   `const WORKER_URL = "";`
   and paste your Worker URL between the quotes.
3. Click **Commit changes**. Refresh your page and the badge should change from **DEMO MODE** to **LIVE · CLAUDE**.

## Step 4: Test it

1. Open the **Quality dashboard** tab and click **Run test suite**. It sends all 20 questions to Claude and grades each one.
2. Try a few of your own questions in the **Chat** tab and mark the answers Correct or Wrong.
3. Screenshot the dashboard for your website and LinkedIn.

## Costs and safety

- Each question is one short Claude call, so a full test run costs a few cents.
- Your API key only lives in Cloudflare as a secret. It never appears in the web page.
- To limit spending, set a monthly spend limit in your Anthropic console.

## Notes

- Demo mode uses keyword matching tuned to the built-in questions, so it scores well on the test suite. Live mode is the real test of the agent.
- The help center and rules are written into both files. If you change an article, change it in both places (or ask Claude to regenerate both).
- Dustin Industries is fictional. Logs stay in each visitor's browser.
