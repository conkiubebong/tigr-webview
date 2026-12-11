# tigr-webview

Embed a web-content window in a Tigr application. The Windows backend launches Microsoft Edge or Google Chrome in `--app` mode; each call to `webview_create` produces an independent browser instance.

## Install

```
daomai install tigr-webview
```

## Quick start

```tigr
import webview

# Open a URL in a webview window
cfg = webview.WebviewConfig(url="https://example.com", width=1024, height=768,
                            title="My App")
h = webview.webview_create(0, cfg)
webview.webview_wait(h, 0)   # 0 = block until the user closes the window
webview.webview_destroy(h)

# Display inline HTML
cfg = webview.WebviewConfig(html="<h1>Hello from Tigr!</h1>",
                            width=800, height=600, title="Hello")
h = webview.webview_create(0, cfg)
webview.webview_wait(h, 0)
webview.webview_destroy(h)
```

## API

### `webview_create(hwnd: int, cfg: WebviewConfig) -> int`
Open a webview window. `hwnd` is accepted for API compatibility but is currently ignored. Returns a handle > 0 on success, 0 when no supported browser is found.

### `webview_wait(handle: int, timeout_ms: int) -> int`
Block until the user closes the webview window. `timeout_ms` 0 means wait forever. Returns the browser exit code, or -1 on timeout or invalid handle.

### `webview_destroy(handle: int) -> None`
Close the webview window and release all resources. Safe to call on invalid handles.

### `webview_navigate(handle: int, url: str) -> None`
Navigate to a URL. Not supported in the browser-spawn backend; silently ignored.

### `webview_eval(handle: int, script: str) -> None`
Inject JavaScript. Not supported in the browser-spawn backend; silently ignored.

### `webview_set_html(handle: int, html: str) -> None`
Replace the page with new HTML. Not supported after creation; silently ignored.

### `webview_poll_message(handle: int, timeout_ms: int) -> str`
Poll for a JavaScript `window.ipc.postMessage` payload. Always returns `""` in the current backend.

### `WebviewConfig`
Parameters for a new webview window.
- `url: str` — URL to load (default `"about:blank"`)
- `html: str` — inline HTML content (`html` takes precedence over `url` when both are set)
- `width: int` — window width in pixels (default 800)
- `height: int` — window height in pixels (default 600)
- `title: str` — window title
- `devtools: bool` — open developer tools (default False)

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ❌ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
