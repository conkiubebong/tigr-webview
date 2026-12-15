# Troubleshooting and limits

## `webview_create` returns 0

Neither Edge nor Chrome was found in the searched folders (see [Browser choice](windows.md#browser-choice)), or the temporary folder could not be written.

## The import of `win32` fails

Install the dependency: `daomai install tigr_win32`.

## `webview_wait` returns at once when two programs use the module

The temporary profile folders are named `tigr-wv-<n>` in `%TEMP%`, numbered from 1 inside each program. Two programs running at the same time can therefore use the same folder. The browser then treats the second launch as part of the first instance, so the second program cannot wait on or close its window reliably. Windows opened by one program do not collide.

## Folders remain in `%TEMP%`

`webview_destroy` deletes the folder immediately after terminating the browser and ignores failures. Files still locked by the browser stay behind. A window that was never destroyed also leaves its folder. You can delete `%TEMP%\tigr-wv-*` when no window is open.

## Not supported

- Embedding the page inside your own window (`hwnd` is ignored).
- Navigating, running JavaScript or replacing the HTML after creation.
- Messages from the page to the program.
- Platforms other than Windows.

The window is a browser window: its look and behaviour come from the installed Edge or Chrome.
