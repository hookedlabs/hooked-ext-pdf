# PDF for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-pdf`.

A PDF lens in sessions (key `9`): the PDFs a session worked on, rendered in place, and comments on
a passage or a zone of a page sent to the agent, who answers in the margin. It is a **web lens**
(hooked's `docs/extensions.md`): the desktop app draws the tab, the menu and the web view from
`items` alone, with no code of this extension's. A hooked without web lenses loads the extension
(its tools and routes work) but shows no tab.

Off by default: its two tools join the tool list of every session launched or resumed after it is
switched on, which costs each of them one re-cache.

## What it does

- **Which PDFs** (`lib/pdfs.js`): every PDF a tool call of the transcript names, whatever the
  tool and the engine: `Read` / `Write` (`file_path`), pi's tools and `show_pdf` (`path`),
  `SendUserFile` (`files`). A relative path resolves against the row's `cwd`. A PDF a Bash command
  wrote is seen once a tool names it: ask the agent to `show_pdf` it. Ordered by last mention, so
  showing a PDF again brings it to the end of the list.
- **`show_pdf`** (`tools.cjs`): the agent opens a PDF in the lens. The call itself only checks the
  file; the lens finds it in the transcript like any other.
- **The viewer** (`viewer/`, `server/viewer.js`): PDF.js draws the pages near the screen and lays
  their text over them, so selecting text works. Select a passage and press Comment, or press
  Zone (`Z`) and drag over a page. Comments wait as drafts in the side column (edit, delete) until
  Send hands them to the agent in one message. Then each one is a thread: the agent answers with
  `reply_pdf_comment`, your reply goes to it at once, and only you archive a thread.
- **What the agent gets**: the PDF's path, then per comment its thread id, page and quote (or the
  path of the zone's picture, cropped from the rendered page into the extension's data dir), and how
  to answer: the reply tool under the engine's name (`mcp__hooked__reply_pdf_comment` for Claude
  Code, which finds a deferred tool only by its full name), the literal session id, and a curl
  fallback for a session without hooked's MCP server.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
