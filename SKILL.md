---
name: notebooklm-automation
description: Use when automating NotebookLM interactions — uploading documents, querying chat for structured data extraction, managing auth on headless servers via Playwright browser automation
---

# NotebookLM Automation

Automate Google NotebookLM via Playwright browser automation. No official API exists — all interaction is through the web UI.

## When to Use

- Uploading documents (PDF, text) to a NotebookLM notebook programmatically
- Extracting structured data from notebook sources via chat prompts
- Managing NotebookLM auth sessions on headless servers
- Building pipelines that feed content into NotebookLM and query it

## Core Architecture

```
Content → PDF → Playwright Upload → NotebookLM Chat Query → Structured JSON
```

**Key constraint:** NotebookLM has no API. All automation uses Playwright to drive the web UI with a persistent Chrome profile for session management.

## Auth & Session Management

### Persistent Chrome Profile

Store Chrome profile to persist Google login across runs:

```python
CHROME_PROFILE = os.path.expanduser("~/.notebooklm-automation/chrome-profile")

browser = playwright.chromium.launch_persistent_context(
    user_data_dir=CHROME_PROFILE,
    headless=True,
    args=["--disable-blink-features=AutomationControlled"],
    user_agent=random.choice(USER_AGENTS),
    viewport={"width": random.randint(1280, 1920), "height": random.randint(800, 1080)},
)
```

### Pre-Flight Auth Check

Always validate session before pipeline work:

1. **URL check:** Navigate to notebook URL, detect Google login redirect
2. **DOM check:** Verify "Add source" button is visible (proves authenticated + notebook loaded)

```python
page.goto(notebook_url, wait_until="networkidle")
# Stage 1: redirect check
if "accounts.google.com" in page.url:
    raise AuthExpired()
# Stage 2: DOM landmark
if not page.query_selector('button:has-text("Add source")'):
    raise AuthExpired()
```

### Headless Server Auth Recovery (xvfb + noVNC)

When auth expires on a headless server (no display):

```bash
# 1. Virtual display
Xvfb :99 -screen 0 1280x800x24 &
# 2. VNC server
x11vnc -display :99 -nopw -listen 0.0.0.0 -forever -shared &
# 3. Web-accessible VNC
websockify --web /usr/share/novnc/ 6080 localhost:5900 &
# 4. Run headed recovery script
DISPLAY=:99 python recover_auth.py
# 5. Open in browser: http://<server-ip>:6080/vnc.html?autoconnect=true
# 6. Complete Google login manually, then kill Xvfb/x11vnc/websockify
```

**Why:** `recover_auth.py` launches headed Chrome for Google OAuth. Server has no display — xvfb provides a virtual one, noVNC exposes it via browser.

## PDF Upload

Upload files via the NotebookLM "Add source" dialog:

```python
page.goto(notebook_url, wait_until="networkidle")
page.click('button:has-text("Add source")')
page.wait_for_selector('[role="dialog"]')
page.click('button:has-text("Upload files")')

with page.expect_file_chooser() as fc_info:
    page.click('button:has-text("Upload files")')
file_chooser = fc_info.value
file_chooser.set_files(pdf_path)

# Wait for server-side processing
page.wait_for_timeout(8000)
```

## Chat-Based Data Extraction

Query NotebookLM's chat to extract structured data from uploaded sources.

### Prompt Design

Request JSON output explicitly with schema:

```python
PROMPT = """Scan the most recently added source for stock catalysts.
Respond ONLY with a JSON array. Each object must have:
{ticker, catalyst_description, direction (-2 to +2), timeframe, source_title, confidence_level}"""
```

### Submit & Wait for Response

```python
# Submit query
textarea = page.wait_for_selector("textarea.query-box-input")
textarea.fill(prompt)
page.keyboard.press("Enter")

# Wait for response (poll for new message, 90s timeout)
# Watch for thinking indicator: div.thinking-message
# Response appears in: .to-user-container .message-text-content
```

### Parse Response

NotebookLM wraps JSON in markdown code fences — strip them:

```python
text = response_text.strip()
if text.startswith("```"):
    text = re.sub(r"^```(?:json)?\n?", "", text)
    text = re.sub(r"\n?```$", "", text)
data = json.loads(text)
```

**Retry logic:** If JSON parse fails, submit a retry prompt once:
```python
RETRY_PROMPT = "Please respond with ONLY valid JSON, no other text."
```

### Response CSS Selectors (with fallbacks)

NotebookLM's DOM changes — use multiple selectors:

```python
SELECTORS = [
    ".to-user-container .message-text-content",
    "[data-message-author='bot']",
    "[data-message-author='assistant']",
]
```

## Anti-Detection

- Randomized User-Agent strings (Chrome 130/131 variants)
- Random viewport sizes (1280x800 to 1920x1080)
- `--disable-blink-features=AutomationControlled`
- Random sleep intervals between actions (3.5–6.0s)
- Fresh browser context per query batch (prevents chat history bleed)

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Reusing browser context across queries | Fresh context per batch — chat history bleeds and confuses responses |
| Hardcoding CSS selectors | Use multiple fallback selectors — NotebookLM DOM changes |
| No auth pre-flight check | Always validate session before doing work |
| Parsing response without stripping fences | NotebookLM wraps JSON in ```json ... ``` |
| Fixed viewport/user-agent | Randomize to avoid detection |

## Quick Reference

| Operation | Key Selectors / APIs |
|-----------|---------------------|
| Add source button | `button:has-text("Add source")` |
| Upload files button | `button:has-text("Upload files")` |
| File upload | `page.expect_file_chooser()` + `set_files()` |
| Chat input | `textarea.query-box-input` |
| Bot response | `.to-user-container .message-text-content` |
| Thinking indicator | `div.thinking-message` |
| Auth redirect | `accounts.google.com` in `page.url` |
