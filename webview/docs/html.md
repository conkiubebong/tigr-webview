# HTML content

Set `html` in `WebviewConfig` to show your own page. The module writes it, encoded as UTF-8, to `page.html` in the window's temporary folder and opens it as a `file:///` URL.

## Full document

Pass a complete document to control the title and the character set:

```tigr
import webview

def main() -> None:
    page: str = ("<!DOCTYPE html><html><head><meta charset=\"utf-8\">"
        + "<title>Hello</title></head>"
        + "<body><h1>Hello from Tigr!</h1></body></html>")
    cfg = webview.WebviewConfig(html=page, width=800, height=600)
    h: int = webview.webview_create(0, cfg)
    if h == 0:
        print("no window")
        return
    webview.webview_wait(h, 0)
    webview.webview_destroy(h)

main()
```

## Fragment

A fragment is wrapped in a document with a UTF-8 `meta` tag and your `title` (or `tigr_webview` when the title is empty):

```tigr
import webview

def main() -> None:
    cfg = webview.WebviewConfig(html="<p>Hello from Tigr!</p>", title="Hello")
    h: int = webview.webview_create(0, cfg)
    if h == 0:
        print("no window")
        return
    webview.webview_wait(h, 0)
    webview.webview_destroy(h)

main()
```

## How the two are told apart

The check looks only at the first two characters. Text that starts with `<!`, `<h` or `<H` is treated as a full document and written unchanged. This includes fragments such as `<h1>...`, `<header>...` and `<hr>`: they get no wrapper, so `title` is ignored and no character set is declared. Wrap such content in a full document yourself. The `title` text is inserted without HTML escaping.
