# Module map

## Capabilities

Distribution `tigr_webview` exposes `import webview`.

| Capability | Public API | Verified targets |
| --- | --- | --- |
| Open URL in app window | `webview_create(hwnd, cfg)` | windows-x64 |
| Open HTML content in app window | `webview_create(hwnd, WebviewConfig(html=…))` | windows-x64 |
| Wait for window close | `webview_wait(handle, timeout_ms)` | windows-x64 |
| Close and clean up | `webview_destroy(handle)` | windows-x64 |
| Navigate (stub) | `webview_navigate(handle, url)` | — |
| Inject JS (stub) | `webview_eval(handle, script)` | — |
| Set HTML (stub) | `webview_set_html(handle, html)` | — |
| IPC poll (stub) | `webview_poll_message(handle, ms) -> str` | — |

## Source ownership

| File | Role |
| --- | --- |
| `webview/__init__.tg` | Public API, handle table |
| `webview/_win.tg` | Windows backend (spawn Edge/Chrome in `--app` mode) |
| `webview/docs/` | User documentation |
| `tests/test_webview.tg` | Automated tests |
| `tests/run_tests.ps1` | Test runner |

## Dependencies

- `tigr_win32` — Win32 bindings used by `webview/_win.tg`
  (`win32.errors`, `win32.text`, `win32.path`, `win32.file`, `win32.process`)
