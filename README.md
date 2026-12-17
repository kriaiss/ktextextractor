<div align="center">
    <pre>
    __      __                   __                   __                        __                
    |  | ___/  |_  ____ ___  ____/  |_  ____ ___  ____/  |_____________    _____/  |_  ___________ 
    |  |/ /\   __\/ __ \\  \/  /\   __\/ __ \\  \/  /\   __\_  __ \__  \ _/ ___\   __\/  _ \_  __ \
    |    <  |  | \  ___/ >    <  |  | \  ___/ >    <  |  |  |  | \// __ \\  \___|  | (  <_> )  | \/
    |__|_ \ |__|  \___  >__/\_ \ |__|  \___  >__/\_ \ |__|  |__|  (____  /\___  >__|  \____/|__|   
        \/           \/      \/           \/      \/                  \/     \/                   
    </pre>
</div>
<p align="center">
    Offline macOS OCR screen region extractor for ktools.
</p>
<p align="center">
    <img src="https://img.shields.io/badge/python-3.9+-blue?style=flat-square" alt="Python">
    <img src="https://img.shields.io/badge/platform-macOS-lightgrey?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/ktools-2.0.0+-brightgreen?style=flat-square" alt="ktools">
</p>

⠀

## What is ktextextractor?
ktextextractor is a fast offline OCR tool for ktools that captures any selected screen region and copies recognized text straight to your clipboard.

## Screenshots section

<div align="center">
<table>
  <tr>
    <td align="center"><b>Light Mode</b><br><img src="ktextextractor_light.png" alt="Light Mode" width="420"></td>
    <td align="center"><b>Dark Mode</b><br><img src="ktextextractor_dark.png" alt="Dark Mode" width="420"></td>
  </tr>
</table>
</div>

## Features
- **100% On-Device Recognition:** Recognizes printed text locally on macOS with zero network requests or cloud uploads.
- **9 Languages Supported:** Works out of the box across English, Russian, Simplified Chinese, Spanish, German, French, Italian, Japanese, and Korean.
- **Instant Clipboard Copy & Shortcut:** Trigger anytime with `⌥⌘X` (`opt+cmd+x`) or from the ktools tray menu and paste the captured text right away.

## How to Use (For Users)
1. Install `ktextextractor` from Plugin Manager (ktools installs required dependencies automatically) and grant macOS Screen Recording permission when prompted.
2. Press `⌥⌘X` (`opt+cmd+x`) anywhere, or click `open ktextextractor (⌥⌘X)` in the ktools tray menu.
3. Drag across any region containing text — extracted text copies directly to your clipboard.
4. Customize the shortcut anytime in ktools Settings -> `hotkeys`.

---

## For Developers

### 1. Architecture & Implementation
`ktextextractor` runs headlessly and pairs `screencapture` with Apple Vision text recognition inside a `QThread`:

- **Capture Worker (`CaptureWorker`):** `Plugin.extract_text()` ignores re-triggers while `self.worker.isRunning()`. `CaptureWorker(QThread)` creates a temporary PNG via `tempfile.NamedTemporaryFile(suffix=".png", delete=False)`, launches `subprocess.Popen(["screencapture", "-i", tmp_path])`, waits for exit, and emits `finished_signal(tmp_path)` when `returncode == 0` and file size `> 0`, otherwise deleting the temp file and emitting `error_signal`.
- **Apple Vision OCR (`_recognize_text`):** `_on_capture_success(tmp_path)` runs `_recognize_text(tmp_path)` inside `objc.autorelease_pool()`: builds `Vision.VNImageRequestHandler.alloc().initWithURL_options_(NSURL.fileURLWithPath_(image_path), None)` and `Vision.VNRecognizeTextRequest` set to `Vision.VNRequestTextRecognitionLevelAccurate` for languages `["en-US", "ru-RU", "zh-Hans", "es-ES", "de-DE", "fr-FR", "it-IT", "ja-JP", "ko-KR"]`. Top candidates (`observation.topCandidates_(1)[0].string()`) are joined with `"\n"`, written via `QApplication.clipboard().setText(text)`, announced `200 ms` later (`ktools.notify`), and the temp PNG is deleted in `finally`.

### 2. Configuration, Dependencies & Hooks
- **Manifest (`inf.json`):**
  - `name`: `"ktextextractor"`
  - `ktools_version`: `"2.0.0"`
  - `dependencies`: `["pyobjc-framework-vision"]`
  - `preserve`: `[]`
- **Config File:** None; no state is stored on disk.
- **`hotkeys` & Tray Actions:** `hotkeys` binds `"extract_text"` (`"opt+cmd+x"`, callback `"extract_text"`). `get_actions()` returns `[self.action]` (`"open ktextextractor (⌥⌘X)"`).
- **Lifecycle & Cleanup (`unload()`):** Disconnects `finished_signal` / `error_signal`, invokes `worker.stop()` (terminates child `screencapture` with `timeout=1` fallback to `.kill()`, calls `quit()` and `wait()`), calls `worker.deleteLater()`, resets `self.worker = None`, and disconnects `self.action.triggered`.
