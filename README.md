# Local LLM Chat

A single web page that runs large language models entirely in your browser, on your own
GPU (via WebGPU and the WebLLM library). After a model downloads once it's cached, and your
chats never leave your computer. Only the optional tools you turn on (web search, weather,
reading a page) contact the internet, straight from your browser, with no relay or helper
program in between.

Everything is in `index.html`. Libraries load from the jsDelivr CDN: WebLLM, marked (Markdown),
DOMPurify (sanitising) and highlight.js (code colours).

## Run it

Either double-click `index.html`, or serve the folder (more reliable in some browsers):

    python3 -m http.server 8000

and open http://localhost:8000. Use a recent Chrome or Edge on desktop, or Safari 26+.

## Where models come from

- **Model files** come from Hugging Face (`huggingface.co/mlc-ai/…`), and each model's compiled GPU
  library (a small `.wasm`) comes from GitHub (`raw.githubusercontent.com/mlc-ai/binary-mlc-llm-libs`).
  Both are cached in the browser after the first download.
- **The model list is fixed** by the WebLLM version this page uses (0.2.89). New models appear when
  the page is updated to a newer WebLLM, not automatically, because new model libraries are built for
  the newer runtime.
- **Your own model**: in the model library, use **Import folder…** with a folder of MLC files on your
  computer, or paste a web address (a Hugging Face repo, or any folder of MLC files that allows browser
  access) into the library's search box and choose *Add as your own model*. A folder is copied into the
  browser's model storage, never uploaded, and works whether the page is served or opened as a file.
  The model must be in MLC format (converted with `mlc_llm convert_weight` + `gen_config`). It also
  needs a model library: a fine-tune can use the library of the built-in model it came from (same
  family, size and quantization, which the page tries to guess), or you can supply your own `.wasm`
  (a `.wasm` inside the folder is used automatically). Your models appear under *Your models* in the
  library; **Remove** takes one out and deletes its stored files.

## Layout

All settings live in the sidebar: model, history, Chat/Group mode, persona or members,
tools, and options. Drag its right edge to make it wider or narrower (double-click the edge to
reset); the width is remembered. On narrow screens it slides in from the **Settings** button. The
conversation reads like a transcript, with the speaker in the left column.

## Features

**History**: every chat saves automatically after each reply (in this browser only, up to 60
chats). Open one from **History** to keep going where you left off, with the same model,
persona or group members. Delete chats one by one, or all at once (confirmations are shown in the
page itself, because embedded views often block the browser's own pop-ups).

**Models**: click the model button at the top of the sidebar to open the model library. Search,
group by family, size, type or thinking, and filter by any of these (plus *Downloaded only*).
Each model is one row; its variants (quantization, short-context builds) are the small buttons in
it. **Download** adds a model to the download queue: downloads run one after another in the
background while you keep chatting, show progress in the sidebar, can be cancelled, and resume
when you reopen the page. **Use** switches to a model (downloading it if needed). Downloaded models
can be deleted again. **Save to device** (on a downloaded model's row in the library) copies the model's files out of the browser onto your disk: into a folder you choose in Chrome/Edge, or as one `.zip` in other browsers (up to about 4 GB). The result is a normal MLC model folder plus `local-llm-model.json`, which records where each file belongs. **Import folder…** / **Import .zip…** at the bottom of the library put it back, on this or another computer, without downloading it again (handy as a backup, for offline machines, or after Clear storage). **Clear storage** (under the model button in the sidebar, and at the bottom of the model library, which also shows how much space the site uses) removes every downloaded model at once, whether the page was opened as a file or served; chats and settings are kept. Downloaded (or used) models stay saved in this browser across restarts until you delete them or clear the site's data; note that opening the page as a file and from `localhost` counts as two different sites with separate storage. Models your GPU can't run (16-bit shaders missing) are marked. The model you
used last loads automatically when you open the page. If loading fails, the page explains why
(blocked download, out of memory, missing GPU feature, storage full) and offers a fix. Background
downloads work both when the page is opened as a file (models are kept in the browser's Cache Storage either way) and when it is
served (`python3 -m http.server`, models are kept in Cache Storage).

**Replies**: Markdown is rendered (headings, lists, tables, links), with syntax-highlighted
code blocks. Each code block has **Copy**. JavaScript blocks have **▶ Run**: plain code runs in
a sandboxed worker and shows its output; code that uses the page (document, canvas, animation)
runs in a visible sandboxed page instead, and elements it looks up but nobody wrote (like a
`#myCanvas`) are created for it. HTML and CSS blocks have **Preview**, which combines the reply's
HTML, CSS and matching scripts into one page. Console output and errors (with line numbers)
appear under the code, with **Ask the model to fix it**. While a reply is streaming you can
scroll up to read; it stops following the output until you scroll back down (or press ↓ Latest).

**Files pane**: code the model writes becomes files in a pane on the right (**Files** at the top
right). Names come from the reply itself (`<!-- index.html -->` / `// app.js` on the first line, or
"save this as `style.css`" just before the block), otherwise `index.html`, `style.css`, `script.js` and
so on. When the model writes a file again, the newest version replaces it (shown as *v2*, *v3*).
The pane has a large live preview of the webpage, with `<link href="style.css">` and
`<script src="app.js">` wired to the other files, plus its console output. You can edit, add, rename,
delete and download files; your edits are saved with the chat. On wide screens the pane opens by
itself the first time a reply contains a webpage (close it and it stays closed). Each code block
also has **Files ↗** to open it there. Long code blocks are folded (*Show all N lines*), and their
buttons stay at the top while you scroll through them.

**Package app**: turns the chat's files into an installable web app (PWA). Choose a name, icon
letter or emoji, colours, how it opens and whether it works offline, then download:
- **Web app (.zip)**: your files plus `manifest.webmanifest`, generated icons (SVG, 192 and 512 px PNG),
  an offline service worker `sw.js` and a README. Serve the unzipped folder over https or from
  `localhost` and choose *Install* in the browser.
- **Single HTML file**: everything inlined into one file that opens anywhere (not installable or offline).
- **Plain files (.zip)**: just the files.

**Persona**: edit the system prompt, or pick an example personality (pirate captain, Socratic
tutor, sarcastic friend, Shakespearean bard, senior engineer, storyteller, cheerful coach),
and optionally give it a name.

**Group chat**: switch to **Group** and open **Members**. 1–6 members reply in list order and
see each other's replies. Click a member to edit its name, personality and model. While everyone
shares one model, picking a model at the top of the sidebar switches the whole group to it. **Continue**
lets them keep going without you. **Vote** asks every member to vote for the best answer since
your last message (with 3+ answers nobody can vote for their own) and give a one-line reason; the
tally is shown, and the winner then writes the group's answer, folding in the best points of the
others. Member model choices only list downloaded models; *Browse and download more models…*
opens the library to get more. Different models per member all have to fit in GPU memory at
once (the panel shows the total); sharing one model is much lighter.

**Thinking**: reasoning models (Qwen3, DeepSeek-R1, SmolLM3, …) show their thinking live in a
collapsible section. **Show thinking** expands or collapses these sections. **Allow thinking**
blocks thinking: Qwen3/MiniCPM5/SmolLM3 then answer straight away, and DeepSeek-R1 (which
can't skip it) has its thinking hidden.

**Suggested replies / Auto mode**: after each answer the model suggests 3 next messages.
Click one, or press Tab to edit the first. Auto mode sends the top suggestion after a
3-second countdown, so the conversation runs by itself. It stops after 10 turns, when you
type, or when you press Stop.

**Tools**: the model can use these (each can be switched off):

| Tool | What it does | Contacts |
|---|---|---|
| Ask you questions | Pauses the reply and shows a form: single/multiple choice (with "other"), yes/no, slider, star rating, number, ranking, date/time, short or long text. Type a normal reply instead, Skip, or Stop | nothing (local) |
| Web search | DuckDuckGo Instant Answers + Wikipedia, or Stack Overflow, Hacker News, GitHub | those sites, with only your search terms |
| Read a web page | Reads Wikipedia articles, and sites that allow pages to read them | that site |
| Weather | Current weather + 3-day forecast | open-meteo.com |
| Calculator | Exact maths | nothing (local) |
| Run JavaScript | Runs model-written code in a sandboxed iframe + worker, 8 s limit | nothing (local) |
| Date & time | Today's date, time and time zone | nothing (local) |

Every search card also has *Check it yourself* links to Google, Bing and DuckDuckGo.

### Why Google/Bing results can't be read by the model

Browsers don't let a web page read another site's content unless that site allows it, whether
through `fetch` or through an iframe. Google, Bing and DuckDuckGo's normal results pages don't
allow it, and also refuse to load inside iframes. So a page-only app can't read them; that
would need a separate program or an online relay, which this app deliberately doesn't use.
The search tool therefore uses services that allow it. DuckDuckGo's Instant Answer API is
loaded inside a sandboxed iframe, so its script never runs in this page.

## Version

The version of the page and of the WebLLM library it uses are shown at the bottom of the sidebar
(for example `Local LLM 1.0.0 · WebLLM 0.2.89`). `APP_VERSION` near the top of the script in
`index.html` holds the page's version. A saved model records both versions, and importing it under
a different WebLLM version shows a note.

**Package app** also has a version field: it goes into the app's manifest, README and file names, and
into the offline cache name, so raising it makes installed copies pick up the new release. Each chat
remembers the last version you packaged and suggests the next one (1.0.0 → 1.0.1).

### Changes

- **1.2.2**: fixes downloads stalling or failing when the page is opened as a file. In that mode
  models were kept in IndexedDB, which refuses any single file over ~127 MB, so bigger models
  (for example Qwen3 1.7B q4f32) kept retrying and then failed. Models now go to Cache Storage
  in both modes; anything downloaded by an older version is moved across once on first start.
  Also undoes the 8 MB pieces from 1.2.1: measured on real Hugging Face downloads they were
  slower (about 75 MB/s against 120–170 MB/s for whole files), because every piece pays for a
  redirect and a wait before its first byte. Whole files, 6 at a time, largest first, are back.
  If Hugging Face asks the page to slow down (429), it waits as long as asked before retrying.
- **1.2.1**: downloads no longer slow down near the end: the ~32 MB weight files are fetched as 8 MB
  pieces (HTTP range requests) so all 6 connections stay busy until the last piece (whole files if a
  server doesn't support ranges). The speed and time left now reflect the last few seconds, not the
  average since the start.
- **1.2.0**: faster, sturdier downloads: 6 files at a time (largest first) instead of 3, written
  straight to storage, with automatic retries when a connection drops; speed and time left are shown;
  **Use** on a model that isn't downloaded goes through the same downloader. Review fixes: Clear storage
  stops a download started by Use; Save to device handles one file at a time; removing your own model
  keeps a model library it shares with a built-in model; duplicating the tab no longer shows a false
  "page restarted" notice; a tool tag mentioned in plain text isn't run as a tool call.
- **1.1.1**: deleting the only remaining chat in History works (it used to stay until Delete all).
- **1.1.0**: "Use your own model" moved into the model library: **Import folder…** takes any MLC
  model folder as well as saved models, a web address can be pasted into the search box, and your
  models have **Remove** on their row. Adding a folder now also works when the page is opened as a file.
- **1.0.0**: first numbered version. Chat, group chat with voting, tools (including questions to
  you), files pane with previews, web-app packaging, model library with background downloads,
  Clear storage, Save to device / import, and notices when the browser reloads the page.

## If the page reloads by itself

Browsers don't let a page ask for more memory. When a model needs more than the browser will give the
tab, the browser kills the page and reloads it; Chrome/Edge's Memory Saver can also put a background
tab to sleep. The page notices both: it explains what happened, doesn't automatically load the model
again (so it can't get stuck in a loop), and puts your unsent or interrupted message back in the box.
To avoid it: use a smaller model, give group members the same model, close other GPU-heavy tabs and
apps, start a new chat when one gets very long, and in Chrome/Edge add the site under Settings →
Performance → Memory Saver → *Always keep these sites active*.

## Speed notes

- The model runs in a background Web Worker, so the page stays responsive.
- Conversation history is sent back exactly as the model produced it, so WebLLM reuses its
  cache and processes only your new message each turn.
- Long chats are trimmed to fit the model's context window (old thinking first, then the
  oldest messages) instead of failing.
- Things that make the next reply start slower: suggested replies, persona changes and group
  chat (each member has its own instructions) all make the model re-read the conversation.
- Small models (≤1B) are fast but use tools and personas poorly. 3B+ models are much better.
