# Website Summarizer (Lab 1)

## Project Overview

This repository contains a single Jupyter notebook, `lab-1-website-summarizer.ipynb`, that demonstrates how to build a simple website summarizer using basic web scraping with BeautifulSoup and an LLM backend (via the `ollama` client). The notebook shows how to:

- Fetch a web page
- Clean and extract the page text
- Construct prompts for an LLM to summarize the site
- Display the summary in Jupyter using Markdown

This lab is targeted at learners who are new to web scraping and prompt engineering. It focuses on practical, minimal code while highlighting where you can extend and improve the solution.

## Quick start

- Create a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/bin/activate  # bash on Windows WSL or macOS/Linux
```

- Install the required packages:

```bash
pip install requests beautifulsoup4 ollama ipython
```

- Open the notebook in Jupyter Lab / Notebook:

```bash
jupyter lab lab-1-website-summarizer.ipynb
```

Notes:
- The notebook uses the `ollama` client library to talk to a local/hosted model. Ensure you have Ollama configured and the model named in `MODEL` (default: `llama3.2`) available.
- If you don’t have `ollama`, you can adapt the `summarize` function to use another API client.

## Files

- `lab-1-website-summarizer.ipynb`: The main instructional Jupyter notebook with step-by-step code cells.
- `README.md`: This file — overview and detailed explanations.

## Dependencies

- `requests` — fetch pages
- `beautifulsoup4` — parse HTML
- `ollama` — LLM client used in this lab
- `ipython` (for `IPython.display.Markdown` and `display`)

Install with: `pip install requests beautifulsoup4 ollama ipython`.

## In-depth explanation: Notebook cells (by number)

Below each notebook cell is explained in depth so a new learner understands both what the code does and why it is written that way.

**Cell 1 — Imports**:
- **Purpose:** Import the libraries required for the rest of the notebook.
- **Code:**
  - `requests` for HTTP requests to fetch page HTML.
  - `BeautifulSoup` from `bs4` to parse and navigate the HTML DOM.
  - `Markdown, display` from `IPython.display` to render LLM output as formatted Markdown inside the notebook.
  - `ollama` is used as the LLM client; it provides `ollama.chat(...)` in the notebook.
- **Notes & Tips:**
  - `requests.get()` may raise network-related exceptions (timeouts, DNS failure). For production or robust demos, wrap requests in try/except and set `timeout=`.
  - `ollama` requires correct installation and running agent/model; otherwise replace with your preferred client.

**Cell 2 — Constants**:
- **Purpose:** Define configuration constants used by the notebook.
- **Code:** `MODEL = "llama3.2"`
- **Why:** This makes it simple to switch models by editing a single line. If you change models, ensure the model exists in your Ollama setup.

**Cell 3 — `Website` class**:
- **Purpose:** Encapsulates fetching and cleaning a webpage’s visible text and title.
- **Key operations:**
  - `requests.get(url)` fetches the page HTML and stores the response.
  - `BeautifulSoup(response.content, 'html.parser')` parses the HTML into a navigable tree.
  - `soup.title.string` extracts the `<title>` tag if present; otherwise uses a fallback.
  - The loop `for irrelevant in soup.body(["script", "style", "img", "input"]): irrelevant.decompose()` removes elements that commonly contain non-visible or non-content data (scripts, styles, images, inputs) so they don't pollute the extracted text.
  - `soup.body.get_text(separator="\n", strip=True)` extracts readable text from the page body, using a newline as separator to preserve simple structural boundaries.
- **Important details and improvements:**
  - The class assumes `soup.body` exists; some pages (or responses like 404s) may lack a `body`. Add a guard: `if soup.body is None: self.text = ''`.
  - Consider handling redirects, non-HTML responses, or large pages (split or truncate before sending to the LLM).
  - You may want to remove navigation elements more intelligently (using CSS selectors for `nav`, `.menu`, or by heuristics).

**Cell 4 — Quick test: instantiate `Website`**:
- **Purpose:** Demonstrates the `Website` class by fetching `https://edwarddonner.com`, printing the title and the extracted text.
- **Why run it:** Quick verification step to ensure the scraper can fetch and parse a real site.
- **Caveats:** Running this will perform an actual HTTP GET; be mindful of rate limits and remote server etiquette.

**Cell 5 — `system_prompt` definition**:
- **Purpose:** Define the system-level instruction for the LLM. `system_prompt` guides the model’s overall behavior.
- **Content:** It tells the model to analyze a website, provide a short summary, ignore navigation-related text, and respond in Markdown.
- **Why it matters:** System prompts shape the assistant persona and the style it uses. Changing `Respond in markdown.` to `Respond in markdown in Spanish.` changes output language.

**Cell 6 — `user_prompt_for(website)`**:
- **Purpose:** Build the user-level prompt that includes the website title and the page text. This is combined with the system prompt to create the message history sent to the model.
- **How it works:**
  - It starts with a contextual sentence like `You are looking at a website titled {website.title}`.
  - It then concatenates a short instruction asking for a short summary and for news/announcements to be summarized.
  - Finally, it appends the raw page text extracted earlier.
- **Important considerations:**
  - Sending very long pages may exceed model context. Consider truncation, extracting relevant sections, or chunking the page and summarizing in stages.
  - Always sanitize or remove any sensitive data before sending to a remote model.

**Cell 7 — `messages_for(website)`**:
- **Purpose:** Format the chat message list expected by the `ollama.chat` function.
- **Structure:** Returns a list with two items: a system message and a user message. Example:

```python
[
  {"role": "system", "content": system_prompt},
  {"role": "user", "content": user_prompt_for(website)}
]
```

This structure conforms to common chat-style APIs.

**Cell 8 — `summarize(url)`**:
- **Purpose:** High-level function that ties everything together: creates a `Website` object, builds messages, calls the LLM, and returns the summary text.
- **Key code flow:**
  1. `website = Website(url)` — fetch and clean the page.
  2. `messages = messages_for(website)` — build prompt messages.
  3. `response = ollama.chat(model=MODEL, messages=messages)` — call model.
  4. `return response['message']['content']` — extract the textual content from the model response.
- **Notes and improvements:**
  - The notebook assumes `response['message']['content']` exists; check the actual `ollama.chat` response shape, and add error handling.
  - Add try/except around the `ollama.chat` call to handle connection issues or API errors.
  - If summaries are long or the model truncates, consider asking for concise output explicitly or using streaming.

**Cell 9 — `summarize("https://edwarddonner.com")` (call)**:
- **Purpose:** Demonstrates calling `summarize` directly (runs the whole pipeline and returns the model output).
- **What to expect:** The cell will return a string (the summary) or raise an exception if fetching or model calls fail.

**Cell 10 — `display_summary(url)`**:
- **Purpose:** Helper to display a returned summary inside the notebook as rendered Markdown.
- **Code:**

```python
def display_summary(url):
    summary = summarize(url)
    display(Markdown(summary))
```

- **Why use this:** Rendering the summary with `IPython.display.Markdown` preserves headings, lists and formatting the LLM returns in Markdown, leading to nicer notebook output.

## Recommended next steps and extensions

- Add error handling around network and model calls (timeouts, non-HTML responses, model errors).
- Implement text-chunking + hierarchical summarization for large pages.
- Improve content selection to filter navigation and repeated elements more robustly (e.g., using Readability or boilerplate-removal libraries).
- Add unit tests for the `Website` class and the prompt builder.

If you'd like, I can also:
- Add a `requirements.txt` and a simple test harness.
- Update the notebook to include exception handling and truncation logic.

---

README created for the `lab-1-website-summarizer.ipynb` notebook. If you want changes to tone, level of detail, or extra sections (such as a `contributing` or `license` section), tell me which ones to add.
