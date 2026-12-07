# Safe preview of HTML files

## Why

People put simple, self-contained static HTML pages in a store and want to see them rendered. Today an HTML upload always downloads, because `upload_download` serves anything outside `INLINE_TYPES` as an attachment, and nginx adds `Content-Security-Policy: sandbox`. The preview should show the page without giving it any way to act on shortterm.store: no reading the owner token, no calling store endpoints, and no hosting a page that can be opened directly on our domain.

## What it is

An `.html` or `.htm` file in the file list gets a preview, like images do. Clicking its thumbnail or preview cell opens a full-size viewer over the store page. The viewer has a header with the filename, a "download" button and a close button. The page renders inside a sealed frame.

```
┌──────────────────────────────────────────────┐
│ report.html                        ↓   ✕     │
├──────────────────────────────────────────────┤
│        (rendered page, sandboxed)            │
└──────────────────────────────────────────────┘
```

## Goals

- Owners and visitors with read-only or drop-box access can preview any HTML file they can already download.
- Scripts never run. Forms never submit. The page can't navigate the store page.
- Links in the page open in a new tab.
- Images, stylesheets, fonts and media load from `https:` and `data:` URLs, so pages look as their author intended. Every other kind of request is blocked.
- The page never sees a URL or a referrer that carries the store token.
- The filename link still downloads the raw file, as today.

## Non-goals

- Running JavaScript in previews.
- Pages that reference other files in the same store (relative `src`/`href`). Those references simply won't resolve.
- Previewing other script-capable types (SVG, XML).
- The classic design (`item_detail_classic.html`).

## Anti-goals

- Any URL that serves uploaded HTML as a rendered page on shortterm.store. That would turn the domain into a phishing host.
- Server or nginx changes that loosen the current attachment and sandbox handling.

## Approaches

- **A. Sealed srcdoc frame, client-side (chosen).** The store page fetches the file text through its existing download link and renders it with `<iframe sandbox srcdoc>`. The frame has no URL, nothing changes on the server, and the token never enters the frame. The cost: the whole file is read into memory, so previews are size-capped.
- **B. Server preview endpoint.** A new route serves HTML inline and nginx sandboxes it. Rejected because the URL can be opened directly, which enables phishing on our domain. The `?t=` token could also leak through the referrer. It would also need an nginx change and a redeploy.
- **C. Separate user-content domain.** This is the strongest isolation. Rejected as overkill for pages that never run scripts: it needs a new domain, a certificate and an nginx site.

## Design

- **Server:** the upload JSON in `item_detail` (`views.py`, next to `is_image` and `is_audio`) gets `is_html` for `.html` and `.htm` keys. Nothing else changes on the server.
- **Fetch:** the store page fetches the download URL with the same credentials it uses for other owner requests. It decodes the response as text.
  - Previews are capped at 5 MB. Above the cap, or when the fetch fails, the viewer shows a short message and a download link. It checks `Content-Length` first and stops reading if the body passes the cap.
- **Frame:** `<iframe sandbox="allow-popups allow-popups-to-escape-sandbox" srcdoc="…">`. The frame never gets `allow-scripts`, `allow-same-origin`, `allow-forms` or `allow-top-navigation`.
- **Injected head:** these tags go at the very start of the page's `<head>`. If the page has no `<head>`, they go right after the doctype, so that a page with a doctype never switches into quirks mode:
  - `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; img-src https: data:; style-src https: data: 'unsafe-inline'; font-src https: data:; media-src https: data:">`. A page's own CSP can only narrow this further, never widen it.
  - `<meta name="referrer" content="no-referrer">`
  - `<base target="_blank">`
- **Viewer:** a `<dialog>` modeled on the existing lightbox. It holds the header (filename, download, close) and the frame filling the rest of the dialog, with a white background behind the page. Escape closes it.
- **Entry points:** in list view, the preview cell of an HTML row becomes a button that opens the viewer and shows the `HTML` extension label. In grid view, the thumbnail does the same. The filename link keeps downloading.

## Left to the builder

- Exact styling of the viewer and the HTML thumbnail, matching the lightbox and the existing `.ext` thumbnails.
- How to splice the injected tags into the head: a small string insertion or `DOMParser` round-trip, whichever handles pages without `<head>`/doctype cleanly.
- Tests: a view test for `is_html`. Manually check that a test page with `<script>`, `<form>`, `onerror=` attributes, and a `fetch` attempt does nothing. Also check that a `<meta http-equiv="refresh">` to another site stays inside the frame and stays sandboxed: sandbox flags carry over when the frame navigates, so forms and scripts on the new page are still blocked.
