# tigr-webview

Embed a web-content window into a Tigr application.

**Windows**: spawns Microsoft Edge (or Google Chrome) in `--app` mode with an
isolated profile.  Each call to `webview_create` launches a fresh browser
instance, so `webview_wait` reliably blocks until the user closes the window.

**macOS / Linux**: not yet implemented (stubs only).

## Install

```sh
daomai install tigr-webview
```

Requires Microsoft Edge (Windows 10 version 1803+) or Google Chrome.

## Import

```python
import webview
```

## Usage

### Open a URL

```python
import webview

cfg = webview.WebviewConfig(url="https://example.com", width=1024, height=768,
                            title="My App")
h = webview.webview_create(0, cfg)
webview.webview_wait(h, 0)   # 0 = block until the user closes the window
webview.webview_destroy(h)
```

### Open HTML content

```python
import webview

html = "<h1>Hello from Tigr!</h1><p>Loaded from memory.</p>"
cfg = webview.WebviewConfig(html=html, width=800, height=600, title="Hello")
h = webview.webview_create(0, cfg)
webview.webview_wait(h, 0)
webview.webview_destroy(h)
```

### Non-blocking open

```python
import webview

cfg = webview.WebviewConfig(url="https://example.com")
h = webview.webview_create(0, cfg)
# ... do other work ...
code = webview.webview_wait(h, 5000)  # wait up to 5 seconds
webview.webview_destroy(h)
```

## API

### `WebviewConfig`

| Field | Type | Default | Description |
|---|---|---|---|
| `url` | `str` | `"about:blank"` | URL to open |
| `html` | `str` | `""` | HTML content (takes precedence over `url`) |
| `width` | `int` | `800` | Window width in pixels |
| `height` | `int` | `600` | Window height in pixels |
| `title` | `str` | `""` | Window title (shown as the page `<title>`) |
| `devtools` | `bool` | `False` | Open the browser dev tools panel |

### Functions

| Function | Description |
|---|---|
| `webview_create(hwnd, cfg) -> int` | Open a webview; returns a handle > 0 or 0 on failure |
| `webview_wait(handle, timeout_ms) -> int` | Wait for the window to close (0 = forever) |
| `webview_destroy(handle)` | Close and clean up (safe to call twice) |
| `webview_navigate(handle, url)` | _Not supported in this backend_ |
| `webview_eval(handle, script)` | _Not supported in this backend_ |
| `webview_set_html(handle, html)` | _Not supported in this backend_ |
| `webview_poll_message(handle, ms) -> str` | _Not supported; always returns ""_ |

## Limitations (browser-spawn backend)

- **No IPC / JS injection**: `webview_navigate`, `webview_eval`,
  `webview_set_html` and `webview_poll_message` are silently ignored.
  Use `WebviewConfig.url` or `WebviewConfig.html` at creation time.
- **No parent-window embedding**: the `hwnd` argument is accepted but ignored.
  The browser creates and owns its window.
- **Multi-process browsers**: the spawned process is the browser's main
  process.  On some configurations Edge may hand off to a background
  broker; `webview_wait` returns when that process exits, which is
  typically when the last app-window is closed.

## Origin

Inspired by the [`wry`](https://github.com/tauri-apps/wry) crate (MIT or
Apache-2.0).  The upstream license text is in `LICENSE-UPSTREAM`.  This
module does not embed or link any upstream code; it drives the platform's
browser executable directly.

## Run tests

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run_tests.ps1
# Headless / CI (skip browser-launch tests):
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run_tests.ps1 -NoLaunch
```
