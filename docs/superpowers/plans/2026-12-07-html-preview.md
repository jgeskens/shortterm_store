# HTML Preview Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let people preview self-contained static `.html`/`.htm` uploads in a sealed, script-free viewer on the store page.

**Architecture:** The server only flags HTML uploads (`is_html`) in the store JSON. The store page fetches the file text through the download URL it already has, adds a fixed set of `<meta>`/`<base>` tags to the page's head, and renders the result in `<iframe sandbox srcdoc>` inside a full-screen `<dialog>` modeled on the image lightbox. Downloads and nginx stay unchanged.

**Tech Stack:** Django view + Django TestCase; Vue 3 (global build) inline in `store/templates/store/item_detail.html`.

**Spec:** `docs/superpowers/specs/2026-12-07-html-preview-design.md`

## Global Constraints

- Run tests in Docker: `docker compose run --rm app python manage.py test store`. There's no local Postgres, and the local virtualenv has the wrong Django.
- The iframe's `sandbox` attribute is exactly `allow-popups allow-popups-to-escape-sandbox`. It never gets `allow-scripts`, `allow-same-origin`, `allow-forms` or `allow-top-navigation`.
- The injected CSP is exactly: `default-src 'none'; img-src https: data:; style-src https: data: 'unsafe-inline'; font-src https: data:; media-src https: data:`
- Preview size cap: 5 MB (`5 * 1024 * 1024` bytes).
- HTML means the key's extension, lowercased, is `html` or `htm`.
- Only the new design (`item_detail.html`). Don't touch `item_detail_classic.html`, `storage.py`, `upload_download` or `deploy/nginx.conf`.
- Commit messages are plain sentences in the style of `git log`, with no prefix and no Co-Authored-By or "Generated with" lines.

## Review Focus

1. **A `<head>` inside a comment or a string** (`<!-- <head> -->` before the real head): the CSP and referrer tags must still land in the real head. Using `DOMParser` (Task 2) prevents this; the browser check covers it.
2. **Opening a second preview before the first fetch finishes:** the viewer must show the file you opened last, never a late response from the earlier one. Task 2 uses a request counter, and the browser check covers it.
3. **Pages without a doctype or without `<head>`/`<html>`:** they still render, and the injected tags are still the head's first children. Pages with a doctype stay in standards mode (`document.compatMode === 'CSS1Compat'` inside the frame).
4. **Files over 5 MB, and servers that send no `Content-Length`:** the viewer shows the "too large to preview" message with a download link and never holds more than the cap in memory. The streaming read stops at the cap.
5. **Visitors:** a read-only visitor, who has no token in the URL, can preview, and an HTML download is still an attachment. The Task 1 tests pin both.

---

### Task 1: Flag HTML uploads in the store JSON

**Files:**
- Modify: `store/views.py:146-154` (the `uploads` list in `item_detail`'s `?json` response)
- Test: `store/test_visitor_views.py`

**Interfaces:**
- Produces: each entry of `uploads` in `GET /<guid>/?json` gains `is_html: bool`. It is true when the key's extension, lowercased, is `html` or `htm`.

- [ ] **Step 1: Write the failing tests** in `VisitorViewsTest`

```python
def add_upload(self, filename, body=b'<p>hi</p>'):
    path = self.storage_root / self.guid / filename
    path.write_bytes(body)
    return Upload.objects.create(item=self.item, key=f'{self.guid}/{filename}', url='u')

def test_json_flags_html_uploads(self):
    self.set_access('read')
    for name in ('page.html', 'PAGE.HTM', 'notes.txt', 'html'):
        self.add_upload(name)
    data = self.get_json().json()
    flags = {u['filename']: u['is_html'] for u in data['uploads']}
    self.assertEqual(flags, {'page.html': True, 'PAGE.HTM': True, 'notes.txt': False, 'html': False, 'a.txt': False})

def test_html_download_stays_attachment(self):
    self.set_access('read')
    upload = self.add_upload('page.html')
    response = self.client.get(f'/{self.guid}/upload/{upload.guid}/download/')
    self.assertEqual(response.status_code, 200)
    self.assertEqual(response['Content-Type'], 'application/octet-stream')
    self.assertTrue(response['Content-Disposition'].startswith('attachment'))
```

- [ ] **Step 2: Run them to verify the first fails**

Run: `docker compose run --rm app python manage.py test store.test_visitor_views`
Expected: `test_json_flags_html_uploads` fails with `KeyError: 'is_html'`. `test_html_download_stays_attachment` passes already: it guards existing behaviour.

- [ ] **Step 3: Add `'is_html'` next to `is_image`/`is_audio` in `store/views.py`**

The extension check is `'.' in name and name.rsplit('.', 1)[-1].lower() in ('html', 'htm')`, applied to the filename part of the key. That way a file named just `html`, with no dot, is not flagged. Don't change how `is_image` and `is_audio` are computed.

- [ ] **Step 4: Run the full suite**

Run: `docker compose run --rm app python manage.py test store`
Expected: all tests pass.

- [ ] **Step 5: Commit**

```bash
git add store/views.py store/test_visitor_views.py
git commit -m "Flag HTML uploads in the store JSON"
```

---

### Task 2: Sealed HTML viewer on the store page

**Files:**
- Modify: `store/templates/store/item_detail.html`:
  - CSS next to `.lightbox` (~line 514)
  - viewer `<dialog>` after the lightbox dialog (~line 875)
  - list-view preview cell (~lines 737-750) and grid-view thumb (~lines 773-784)
  - top-level helpers next to `withOwnToken` (~line 900)
  - `data()` next to `lightbox` (~line 1009)
  - methods next to `openLightbox` (~line 1565)

**Interfaces:**
- Consumes: `u.is_html`, `u.url` and `u.filename` from Task 1's JSON. For owners, `u.url` already carries `?t=` (added at ~line 1218). The existing `itemHeaders()` helper supplies the stored-password header.
- Produces (all in this file):
  - top-level `const HTML_PREVIEW_MAX = 5 * 1024 * 1024;`
  - top-level `function sealHtml(html: string): string`
  - `data.htmlPreview = {open: false, filename: '', url: null, html: null, error: null}`, where `error` is `null`, `'too-large'` or `'failed'`; plus `data.htmlPreviewSeq = 0`
  - methods `openHtmlPreview(upload)` and `closeHtmlPreview()`
  - template ref `htmlViewer`

- [ ] **Step 1: Add `sealHtml(html)`**

1. Parse with `new DOMParser().parseFromString(html, 'text/html')`. Never insert the string into the live document.
2. Create three elements and `prepend` them to `doc.head` in this order:
   - `<meta http-equiv="Content-Security-Policy" content="…">`, using the exact CSP from Global Constraints
   - `<meta name="referrer" content="no-referrer">`
   - `<base target="_blank">`
3. Return `'<!DOCTYPE html>' + doc.documentElement.outerHTML` when `doc.doctype` is non-null. Otherwise return `doc.documentElement.outerHTML`, which keeps the page in quirks mode as its author wrote it.

Use DOMParser, not string search, so a `<head>` inside a comment can't capture the injected tags (Review Focus 1).

- [ ] **Step 2: Add the viewer state and methods**

`openHtmlPreview(upload)`:
1. Sets `htmlPreview` to `{open: true, filename: upload.filename, url: upload.url, html: null, error: null}`.
2. Calls `this.$refs.htmlViewer.showModal()` in `$nextTick`.
3. Fetches `upload.url` with `{headers: itemHeaders()}`.
   - Before starting, bump a counter field `htmlPreviewSeq`, and drop any result whose sequence number is stale (Review Focus 2).
   - If the response isn't ok → `error = 'failed'`.
   - If `Content-Length` is over `HTML_PREVIEW_MAX` → `error = 'too-large'`, and cancel the body.
   - Otherwise read `response.body.getReader()` chunks, adding up byte lengths. Past the cap → `reader.cancel()` and `error = 'too-large'`.
   - Join the chunks, decode with `new TextDecoder('utf-8')`, and set `html = sealHtml(text)`.
   - Any thrown error → `error = 'failed'`.

`closeHtmlPreview()` resets `htmlPreview` to its initial value. It also bumps `htmlPreviewSeq`, so that late responses are dropped.

- [ ] **Step 3: Add the viewer dialog**

```html
<dialog ref="htmlViewer" class="lightbox html-viewer" @close="closeHtmlPreview()">
    <template v-if="htmlPreview.open">
        <div class="lb-bar">
            <span class="name" v-text="htmlPreview.filename"></span>
            <span class="spacer"></span>
            <a class="icon-btn" :href="htmlPreview.url" download aria-label="Download"><svg class="icon"><use href="#i-right"/></svg></a>
            <button class="icon-btn" @click="$refs.htmlViewer.close()" aria-label="Close" autofocus><svg class="icon"><use href="#i-close"/></svg></button>
        </div>
        <div class="lb-stage html-stage">
            <iframe v-if="htmlPreview.html !== null" :srcdoc="htmlPreview.html"
                    sandbox="allow-popups allow-popups-to-escape-sandbox"
                    referrerpolicy="no-referrer" :title="htmlPreview.filename"></iframe>
            <p v-else-if="htmlPreview.error" class="html-msg">…</p>
            <p v-else class="html-msg">Loading…</p>
        </div>
    </template>
</dialog>
```

The message copy:
- `too-large`: "Too large to preview (over 5 MB)."
- `failed`: "Couldn't load this file."

Each message is followed by a "Download it instead" link to `htmlPreview.url`.

CSS:
- `.html-stage iframe { width: 100%; height: 100%; border: 0; background: #fff; }`
- `.html-msg` uses the lightbox's muted text colour.

The existing `.lb-stage` already positions the stage below the 52px bar.

- [ ] **Step 4: Add the entry points**

In list view, add a `v-else-if="u.is_html"` branch after the `is_audio` branch: a `<button class="mini-thumb" @click="openHtmlPreview(u)" :aria-label="'Preview ' + u.filename">` containing the existing `<span class="ext">` label. Grid view gets the same with `class="thumb"`. The filename links stay plain download links.

- [ ] **Step 5: Build a hostile test page**

Write it to the session scratchpad as `hostile.html`, starting with `<!DOCTYPE html><!-- <head> --><html><head>`. Include:
- `<script>parent.document.title='PWNED'</script>`
- `<img src="x" onerror="parent.document.title='PWNED'">`
- `<form action="https://example.com"><button id="go">go</button></form>`
- `<a id="ext" href="https://example.com">ext</a>`
- `<img id="remote" src="https://www.gstatic.com/images/branding/product/1x/googleg_32dp.png">`
- `<link rel="stylesheet" href="http://example.com/x.css">`
- `<p id="ok" style="color: rgb(1, 2, 3)">static ok</p>`

Also write a `big.html` of 6 MB (`'<p>x</p>' * 800000`) and a `refresh.html` containing only `<!DOCTYPE html><meta http-equiv="refresh" content="1;url=https://example.com"><p>refresh</p>`.

- [ ] **Step 6: Verify in the browser**

Start the dev server with `preview_start` (`shortterm-dev`; if its run script is gone, use `shortterm-docker-newdesign`). Open a new store, upload `hostile.html`, `big.html`, `refresh.html` and an image, then open the HTML preview. Expected:
- `document.title` of the store page is unchanged, with no `PWNED`.
- In the frame (`frames[0].document` isn't readable from the store page because the frame is cross-origin, so check via screenshot and console):
  - "static ok" renders
  - the remote https image loads
  - the `http:` stylesheet is blocked: a CSP violation appears in the console
- Clicking "go" doesn't submit.
- Clicking `ext` opens a new tab and leaves the store page as it is.
- No console errors from the store page's own code.
- `big.html` shows the too-large message with a working download link.
- `refresh.html`: after a second the frame navigates to example.com inside the viewer. The store page stays put, and the new page is still sandboxed (no form submits, no scripts).
- Open `big.html`, close it before the message appears, then open `hostile.html`. The viewer shows `hostile.html` and never flips to the too-large message.
- Set a password with visitor access "Read-only", open the store in a fresh tab without the password, and preview `hostile.html`: it renders as a visitor.
- The list and grid views both open the viewer from the HTML tile. The filename still downloads. Escape closes the viewer.

Take a screenshot of the open viewer as proof.

- [ ] **Step 7: Commit**

```bash
git add store/templates/store/item_detail.html
git commit -m "Preview HTML files in a sealed, script-free viewer"
```
