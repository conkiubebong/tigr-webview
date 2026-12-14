# Windows and waiting

Each window is a separate browser process started in `--app` mode with its own temporary profile folder. You refer to it by an integer handle.

## Open, wait, close

This program opens a page, gives the user 10 seconds, then closes the window itself:

```tigr
import webview

def main() -> None:
    cfg = webview.WebviewConfig(url="https://example.com", width=1024, height=768)
    h: int = webview.webview_create(0, cfg)
    if h == 0:
        print("no window")
        return
    code: int = webview.webview_wait(h, 10000)
    if code == -1:
        print("still open after 10 seconds")
    else:
        print("closed by the user, exit code " + str(code))
    webview.webview_destroy(h)

main()
```

## Configuration

`WebviewConfig` takes these keyword arguments:

| Field | Default | Meaning |
|---|---|---|
| `url: str` | `"about:blank"` | Page to load |
| `html: str` | `""` | HTML to show; when not empty it is used instead of `url`. See [HTML content](html.md) |
| `width: int` | `800` | Passed to the browser as `--window-size` |
| `height: int` | `600` | Passed to the browser as `--window-size` |
| `title: str` | `""` | Used only as the `<title>` of a wrapped HTML fragment. It has no effect with `url` or with a full document |
| `devtools: bool` | `False` | Adds `--auto-open-devtools-for-tabs` |

## Functions

| Function | Behaviour |
|---|---|
| `webview_create(hwnd: int, cfg: WebviewConfig) -> int` | Opens a window and returns a handle greater than 0. `hwnd` is ignored. Returns 0 when neither Edge nor Chrome is found or the temporary folder or page cannot be written. Raises `OSError` when the browser is found but cannot be started |
| `webview_wait(handle: int, timeout_ms: int) -> int` | Waits for the browser process to exit and returns its exit code. `timeout_ms` of 0 or less waits forever. Returns -1 on timeout or for an invalid handle |
| `webview_destroy(handle: int) -> None` | Terminates the process if it is still running and tries to delete the temporary folder. Does nothing for an invalid handle |
| `webview_navigate(handle: int, url: str) -> None` | Does nothing |
| `webview_eval(handle: int, script: str) -> None` | Does nothing |
| `webview_set_html(handle: int, html: str) -> None` | Does nothing |
| `webview_poll_message(handle: int, timeout_ms: int) -> str` | Always returns `""` immediately |

The last four exist so that code written against them compiles; they are not supported by this backend. To change what a window shows, destroy it and create a new one.

A handle is invalid after `webview_destroy`. A later `webview_create` can return the same number again, so do not keep old handles.

## Browser choice

The module looks for Edge under `Program Files (x86)`, `Program Files` and `LOCALAPPDATA`, then for Chrome under `Program Files` and `Program Files (x86)`. The first one found is used. A Chrome installed only for the current user is not searched for.
