# tigr-webview

Open a web page or your own HTML in an app window from Tigr. Windows only: the module starts Microsoft Edge or Google Chrome in `--app` mode. It does not embed a browser control inside your window, and there is no JavaScript bridge.

## Install

```
daomai install tigr-webview
daomai install tigr-win32
```

`tigr-win32` is required. The v0.1.0 release metadata does not list it as a dependency, so install it explicitly.

## Quick start

```tigr
import webview

def main() -> None:
    cfg = webview.WebviewConfig(url="https://example.com", width=1024, height=768)
    h: int = webview.webview_create(0, cfg)
    if h == 0:
        print("no window: Edge or Chrome was not found")
        return
    webview.webview_wait(h, 0)    # 0 = wait until the window is closed
    webview.webview_destroy(h)

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `webview` | `WebviewConfig` and the `webview_*` functions | [Windows and waiting](webview/docs/windows.md), [HTML content](webview/docs/html.md) |

Full index: [webview/docs/README.md](webview/docs/README.md). Licence: MIT or Apache-2.0.
