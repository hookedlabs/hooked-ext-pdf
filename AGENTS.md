# AGENTS.md for PDF

This repository is the `pdf` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

None of this extension's own: it is a **web lens** (hooked's `docs/extensions.md`). The desktop app
draws the tab, the menu and the web view from `items` alone. A hooked without web lenses loads the
extension (its tools and routes work) but shows no tab.

`show_pdf` and `reply_pdf_comment` have no `after`: they come after the core tools, so adding them
moved no other tool. Keep it that way.

## Routes (`api.js`)

| Route | |
|---|---|
| `GET items?id=` | `{ items: [{ id, name, detail, url }] }`, the web lens's list: the PDFs still on disk |
| `GET view?id=&path=` | the viewer page |
| `GET file?id=&path=` | the PDF |
| `GET assets/<name>` | `viewer.js`, `viewer.css`, PDF.js's `pdf.min.mjs` and `pdf.worker.min.mjs`, nothing else |
| `GET comments?id=&path=` | `{ threads, alive }` |
| `POST comments` | `{ id, action, … }`: `add` (`path`, `page`, `quote` + `rects` or `zone` + `image`, `text`), `edit`, `delete` (drafts only), `send` (`path`), `reply` (`threadId`, `text`, `author`), `archive` (`threadId`, `archived`) |

Threads are kept in `extension-data/pdf/comments/<session>.json`, zone pictures in
`extension-data/pdf/zones/<session>/`. Rectangles are `[x, y, width, height]` in fractions of the
page, so they hold at any zoom.

## Traps

- **A PDF is served only if the session's transcript names it**, compared by realpath. hooked may
  listen on the LAN: a request never picks an arbitrary file, and `..` or a symlink leads nowhere
  else. Every route that takes a `path` checks it (`sessionPdf` in `api.js`).
- **The viewer runs on hooked's origin**, with its API, and renders a file an agent may have
  written. Its CSP runs only its own two files, by nonce (PDF.js comes in as a module they import,
  which inherits the nonce), and no eval: PDF.js gets `isEvalSupported: false`, which is what kept
  CVE-2024-4367's font trick from running code. PDF scripting and XFA stay off. Text from the PDF
  and from the threads goes in with `textContent`, never as HTML. Never loosen that CSP to make a
  feature work.
- **The PDF route answers `Content-Security-Policy: sandbox`**: opened on its own, the file is a
  document of no origin, never one of hooked's pages.
- **A comment is sent only while the session runs in hooked and waits for no answer**: free text
  would answer a pending question instead (the core's `/api/reply` does that). The route says so
  with a 409, and the viewer greys Send out while the session is not running.
- **A PDF rewritten after a comment**: the comment keeps its page and rectangles. When its quote is
  no longer in that page's text, the viewer dims its mark and says the PDF changed; it does not
  look for the passage elsewhere.
- **Canvases are let go** past three screens from the view: a Retina page is tens of megabytes.

## PDF.js

`vendor/pdfjs/` holds `pdf.min.mjs`, `pdf.worker.min.mjs` and `LICENSE` (Apache-2.0) of
`pdfjs-dist` **6.5.438**, as published on npm. hooked has one runtime dependency and an extension may
import nothing outside its folder, so the build is copied here. Left out: the wasm decoders (JPX and
JBIG2 images do not draw), the CMaps (CJK text of fonts that are not embedded) and the standard
fonts (the browser's stand in). To update: `npm pack pdfjs-dist@<version>`, copy the three files,
check that `TextLayer`, `getDocument` and the text layer CSS in `viewer/viewer.css` (from the
package's `web/pdf_viewer.css`) still match, and change the version above.

## Testing

`test/pdf.test.mjs`: PDFs read from transcript rows (Claude Code and pi) and from a growing file,
every route against a stand-in `ctx`, what the agent receives, and the tools. The viewer has no unit
test (no DOM in the suite): check it in a browser, on a session that read a PDF.

An ACP session's journal (`agent-sessions/<provider>/<id>.jsonl`) is not read yet: its PDFs do not
show in the lens.
