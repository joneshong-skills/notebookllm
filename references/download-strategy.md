# Flow H — Download Strategy

Playwright cannot interact with macOS native save dialogs, and `page.waitForEvent('download')`
times out on NotebookLM's download mechanism. Use the URL + Cookies + Python approach.

## Strategy: Extract URL → Cookies → Python urllib

### Step 1: Find Content Image URL

```bash
npx @playwright/cli -s=${SID}-nblm run-code "async (page) => {
  const imgs = await page.\$\$eval('img', els =>
    els.filter(i => i.naturalWidth > 500).map(i => ({ src: i.src, w: i.naturalWidth, h: i.naturalHeight }))
  );
  return JSON.stringify(imgs);
}"
```

Infographic images are hosted on `lh3.googleusercontent.com/notebooklm/`.

For slide decks: click the generated slide deck → each slide is rendered as an image.
Extract all slide image URLs from the DOM.

### Step 2: Extract Cookies

```bash
npx @playwright/cli -s=${SID}-nblm run-code "async (page) => {
  const cookies = await page.context().cookies('https://lh3.googleusercontent.com');
  const googCookies = await page.context().cookies('https://google.com');
  return JSON.stringify([...cookies, ...googCookies]);
}"
```

### Step 3: Download via Python

```python
import urllib.request, ssl
req = urllib.request.Request(url, headers={
    'User-Agent': 'Mozilla/5.0 ...',
    'Accept': 'image/avif,image/webp,image/apng,image/*,*/*;q=0.8',
    'Referer': 'https://notebooklm.google.com/',
    'Cookie': cookie_string,
    'Sec-Fetch-Dest': 'image',
    'Sec-Fetch-Mode': 'no-cors',
    'Sec-Fetch-Site': 'cross-site',
})
with urllib.request.urlopen(req, context=ssl.create_default_context()) as resp:
    data = resp.read()
    with open(target_path, 'wb') as f:
        f.write(data)
```

Verify: `file` command to confirm PNG/PDF header.

## Required Headers

| Header | Value | Required |
|--------|-------|----------|
| `Referer` | `https://notebooklm.google.com/` | Yes |
| `Sec-Fetch-Dest` | `image` | Yes |
| `Sec-Fetch-Mode` | `no-cors` | Yes |
| `Sec-Fetch-Site` | `cross-site` | Yes |
| `Cookie` | Full cookie string from Playwright | Yes |
| `User-Agent` | Chrome-like UA string | Recommended |

## What Does NOT Work

| Approach | Why It Fails |
|----------|-------------|
| `page.waitForEvent('download')` | macOS native dialog blocks the event |
| `fs.writeFileSync` in `run-code` | CLI sandboxes Node.js execution |
| `page.evaluate(() => fetch(url))` | CORS blocks cross-origin fetch |
| Canvas `toDataURL` | Cross-origin image taints the canvas |
| `curl` without `Referer`/`Sec-Fetch-*` | Returns HTML instead of image |

## Alternative A: Native Save Dialog via macos-ui-automation

When the CLI browser is disconnected but Chrome is logged into Google:
1. Find and click download button via Chrome AppleScript
2. Handle native save dialog via System Events (set filename, select location, click save)
3. Batch download: loop through content items, one save dialog per item

## Alternative B: Verify URL First (Playwright context.request)

```bash
npx @playwright/cli -s=${SID}-nblm run-code "async (page) => {
  const resp = await page.context().request.get('<imgUrl>');
  return 'Status: ' + resp.status() + ', Type: ' + resp.headers()['content-type'] + ', Size: ' + (await resp.body()).length;
}"
```

`page.context().request` carries all cookies automatically and bypasses CORS.
