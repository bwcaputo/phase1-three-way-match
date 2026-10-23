# How to Run the Three-Way Match Agent — Step by Step

Plain-English walkthrough. Follow the steps in order. Total time: about 20 minutes, mostly waiting for downloads.

---

## What you're about to do

You're going to install three things, set one file with your secret key, start a fake company's ERP system on your laptop, load fake invoices into it, then tell the agent to check those invoices. The agent will approve the clean ones and block the bad ones. That's the whole demo.

---

## Step 1: Install Docker Desktop

**What Docker is:** a program that runs "containers." A container is a sealed box with pre-installed software inside. You're going to run Odoo (an open-source ERP) and Postgres (its database) as two containers. This way you don't have to install Odoo directly on Windows, which is a nightmare.

**What to do:**

1. Download Docker Desktop from https://www.docker.com/products/docker-desktop/
2. Run the installer. Accept defaults.
3. Restart your computer if it asks.
4. Open Docker Desktop from your Start menu. Wait for the whale icon in your system tray (bottom-right) to stop animating — that means Docker is ready.

**Check it worked:**

```
docker --version
```

You should see something like `Docker version 25.0.3`. If you get "command not recognized," Docker either didn't install or isn't running yet.

---

## Step 2: Get your Anthropic API key

**What this is:** The agent calls Claude to narrate its decisions. Each call costs a few pennies. You need a key that authenticates you.

**What to do:**

1. Go to https://console.anthropic.com
2. Sign in with your Anthropic account
3. Click API Keys in the left sidebar
4. Click Create Key
5. Copy the key. It starts with `sk-ant-`.
6. Paste it somewhere safe (password manager). You will not see this key again after closing the page.

If you don't have credits yet, add $5 under Billing. That's enough for a few thousand agent runs.

---

## Step 3: Set up your .env file

**What .env is:** a file that holds secrets (like your API key) that should never get committed to git. The repo ships with a template called `.env.example`.

**What to do:**

In PowerShell, from inside the `phase1-three-way-match` folder:

```
copy .env.example .env
notepad .env
```

Notepad opens. Find the line:

```
ANTHROPIC_API_KEY=
```

Paste your key right after the equals sign. No spaces, no quotes. It should look like:

```
ANTHROPIC_API_KEY=sk-ant-abc123...
```

Save (Ctrl+S) and close.

---

## Step 4: Start Odoo and Postgres

**What this does:** Docker reads `docker-compose.yml` and starts two containers: Odoo on port 8069 and Postgres underneath it. First time you run this, Docker downloads both images from the internet. That's a 3 to 5 minute wait.

**What to do:**

```
docker compose up -d
```

The `-d` means "run in the background so your terminal stays usable."

When the command finishes, **wait another 60 seconds** before going further. Odoo has to initialize its database schema on first boot. If you open the browser too early you'll see an error page.

**Check it worked:**

Open http://localhost:8069 in your browser. You should see the Odoo login screen. Username `admin`, password `admin`. Log in. You're now inside a real ERP running on your laptop.

---

## Step 5: Install Python libraries

**What this does:** the agent code uses Python libraries (the Anthropic SDK, Pydantic, rich for pretty output, etc.). They're listed in `requirements.txt`. pip reads that file and downloads each one.

**What to do:**

```
pip install -r requirements.txt
```

If pip complains it doesn't exist, try:

```
python -m pip install -r requirements.txt
```

Expect a minute or two of output. When it ends with no red error text, you're good.

---

## Step 6: Load the test data

**What this does:** the seed script logs into Odoo as admin and creates five test scenarios — five purchase orders, five goods receipts, five vendor invoices — so the agent has something to check.

**What to do:**

```
python scripts/seed_odoo.py
```

You should see log lines like "Created PO...", "Received goods...", "Created invoice..." repeated five times.

**If it errors:** the most likely problem is that Odoo has renamed a field between versions and the seed script hits it. Copy the full error message into a new Cowork session and say "fix this field mapping in seed_odoo.py." The error almost always points to the exact line.

**Check it worked:** in your browser, go to Accounting → Vendors → Bills in Odoo. You should see bills numbered BILL/2026/0001 through BILL/2026/0005.

---

## Step 7: Run the agent on the clean invoice

**What this does:** you're handing the agent one invoice number. It fetches the invoice from Odoo, fetches the PO it references, fetches the goods receipt, checks the vendor's history for duplicates, runs the match, and prints the result.

**What to do:**

```
python -m scripts.run_agent BILL/2026/0001
```

You'll watch the agent narrate each step. The final output will show:

- A green **APPROVE** badge
- A rationale sentence explaining why
- An empty discrepancy table (nothing went wrong)
- An audit trail showing every comparison it ran

This is the clean match scenario.

---

## Step 8: Run the other four

Do each one in turn. These are the interesting ones — the agent is supposed to catch different kinds of problems.

```
python -m scripts.run_agent BILL/2026/0002
```
Expected: **ROUTE FOR REVIEW** — vendor is billing 15% over the PO unit price.

```
python -m scripts.run_agent BILL/2026/0003
```
Expected: **BLOCK** — vendor billed 12 units but the receipt only shows 10 arrived.

```
python -m scripts.run_agent BILL/2026/0004
```
Expected: **BLOCK** — there's no goods receipt at all, so no proof anything arrived.

```
python -m scripts.run_agent BILL/2026/0005
```
Expected: **BLOCK** — vendor submitted the same invoice twice under different numbers.

If any of those don't come out as expected, the match logic has a bug. Copy the output into a new Cowork session.

---

## Step 9: Stop cleanly when you're done

To stop the Odoo and Postgres containers (without losing data):

```
docker compose stop
```

To start them again later:

```
docker compose start
```

To completely wipe everything and start fresh (only if you want to re-seed):

```
docker compose down -v
```

The `-v` deletes the database volumes. Use it only when you want a clean slate.

---

## What to do if something breaks

**"docker: command not found"** — Docker Desktop isn't running. Open it from your Start menu.

**Browser shows "This site can't be reached"** — you opened it before Odoo finished booting. Wait 60 seconds and refresh.

**Seed script crashes on a field name** — Odoo 17 vs earlier versions sometimes rename fields. Copy the error into a new Cowork session.

**Agent says "no invoice found"** — you probably ran `run_agent` before the seed script finished. Re-run the seed and try again.

**Agent gets stuck in a loop** — press Ctrl+C to stop it. Check the `max_turns=12` setting in `src/agent.py`. If the model is thrashing on a bad tool response, the fix is usually in `ToolDispatcher`'s error handling.

---

## What you're actually watching

When the agent runs, it's calling Claude five times in a row. Each call, Claude reads the conversation so far, decides which tool to call next, and the Python code runs that tool against Odoo. Claude never does arithmetic. The `run_three_way_match` tool is a pure Python function that makes the actual decision. Claude's job is to string the tool calls together and write the English summary at the end.

That design choice — math in Python, narration in Claude — is what makes this trustworthy enough for a real finance team. You can't hallucinate a dollar amount you never add up.
