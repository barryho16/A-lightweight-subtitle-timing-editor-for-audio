# Subber — Audio Subtitle Editor

A lightweight, audio-only subtitle timing editor with an Aegisub-style
S / D / F / G timing workflow, waveform scrubbing, and full tablet support.
Single-file HTML, zero frameworks, zero build steps, zero servers.

**English** | [繁體中文](#繁體中文)

<!-- TODO: replace USER/REPO and delete the badges you don't want -->
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live demo](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen)](https://USER.github.io/REPO/)
[![No build step](https://img.shields.io/badge/build-none-blueviolet)](#quick-start)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-orange)](CONTRIBUTING.md)

---

## Contents

| English | 繁體中文 |
|---|---|
| [Why Subber](#why-subber) | [簡介](#簡介) |
| [Try it online](#try-it-online) | [線上試用](#線上試用) |
| [Quick start](#quick-start) | [快速開始](#快速開始) |
| [Screenshots](#screenshots) | [畫面截圖](#畫面截圖) |
| [Keyboard shortcuts](#keyboard-shortcuts) | [鍵盤快捷鍵](#鍵盤快捷鍵) |
| [Mouse](#mouse) | [滑鼠操作](#滑鼠操作) |
| [Touch](#touch) | [觸控操作](#觸控操作) |
| [Features](#features) | [核心功能](#核心功能) |
| [Known limitations](#known-limitations) | [已知限制](#已知限制) |
| [Roadmap](#roadmap) | [路線圖](#路線圖) |
| [Privacy](#privacy) | [隱私](#隱私) |
| [Browser support](#browser-support) | [瀏覽器支援](#瀏覽器支援) |
| [Contributing](#contributing) | [參與貢獻](#參與貢獻) |
| [License](#license) | [授權](#授權) |
| [Acknowledgements](#acknowledgements) | [致謝](#致謝) |

---

# English

## Why Subber

Most subtitle editors assume you have the video. Subber assumes you only have
the audio — a podcast, an album, a radio rip, a narration track — and that you
want to time subtitles against it as fast as possible.

- **Nothing to install.** One HTML file. Double-click it. It runs.
- **No server, no build, no dependencies.** Works from `file://`, works offline,
  works from a USB stick.
- **Audio never leaves your machine.** Decoding, waveform rendering, and SRT
  export all happen in the browser.
- **Built for touch.** The whole workflow is usable on a tablet with no keyboard.

## Try it online

<!-- TODO: replace with your GitHub Pages URL, or delete this section -->
**https://USER.github.io/REPO/**

The online build is identical to `main.html` — it is the same file, just served
over HTTPS. Note that some browsers restrict local file access on `https://`
pages, so for heavy files the local copy may still be more comfortable.

## Quick start

No installation, no server, no build.

### Option A — just download it

Download [`main.html`](main.html) (or the repository as a ZIP) and open it in
Chrome, Edge, Firefox, or Safari.

### Option B — clone the repository

```bash
git clone https://github.com/USER/REPO.git
cd REPO
# then open main.html in your browser
```

### Then

1. Click **📂 音頻** and pick an audio file (`audio/*` — mp3, wav, m4a, ogg, and
   flac on browsers that can decode it).
2. Optionally click **📄 SRT** to load an existing subtitle file.
3. Click **📤 匯出** to save your work.

The editor boots with 4 demo subtitle lines so you can try the keyboard
workflow before loading anything.

## Screenshots

![Subber main interface](html%20print%20screen.png)

<!-- TODO: a short GIF of the S / D / G workflow is worth more than any paragraph -->

## Keyboard shortcuts

| Key | Action |
|---|---|
| <kbd>S</kbd> / <kbd>Space</kbd> | Play the selected line |
| <kbd>D</kbd> | Play the last 500 ms of the line (whole line if shorter) |
| <kbd>G</kbd> / <kbd>Ctrl</kbd>+<kbd>Enter</kbd> | Commit and jump to the next line |
| <kbd>A</kbd> / <kbd>F</kbd> | Pan the view left / right by 30 % |
| <kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo (up to 100 steps) |
| <kbd>Ctrl</kbd>+<kbd>I</kbd> | Insert a blank subtitle after the selection |
| <kbd>Delete</kbd> | Delete the selected subtitle (undoable) |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Previous / next line |

While the text box is focused, every single-key shortcut is disabled so typing
never triggers playback. Only <kbd>Ctrl</kbd>+<kbd>Enter</kbd> still commits.

<!-- TODO: verify this against the actual code before publishing -->
When an IME is composing (Chinese, Japanese, Korean input), shortcuts are
suppressed until composition ends, so typing 「字幕」 never fires playback.

## Mouse

| Action | Result |
|---|---|
| Left click on waveform | Set the start time of the selected line |
| Right click on waveform | Set the end time of the selected line |
| Drag within ±8 px of the red/blue line | Fine-tune that edge live |
| Left-drag elsewhere | Pan the view |
| Scroll wheel | Zoom horizontally, anchored at the cursor |
| <kbd>Ctrl</kbd> + scroll wheel | Vertical gain (0.5×–5×), synced to the right slider |

## Touch

Tablet mode turns on automatically when `pointer: coarse` and the viewport is
narrower than 1024 px; toggle it manually with the **📱 平板** button.

| Gesture | Result |
|---|---|
| Single tap | Set the start time |
| Double tap (within 300 ms) | Set the end time |
| Single drag on empty space | Pan the view |
| Drag near a marker line | Fine-tune that edge |
| Pinch | Zoom around the midpoint of the two fingers |

Nine on-screen buttons cover the actions that would otherwise need a keyboard:
pan, zoom, insert, play, play-last-500 ms, commit, and undo.

## Features

- **Waveform** — `decodeAudioData` renders a min/max envelope on Canvas, with a
  live playhead driven by `requestAnimationFrame`.
- **Timeline** — 1 s to 300 s visible range, cursor-anchored wheel zoom, pinch
  zoom, and adaptive ruler ticks.
- **SRT import** — UTF-8, tolerant of CRLF, BOM, missing indices, multi-line
  text, and `.` as the millisecond separator. Lines are re-sorted by start time.
- **SRT export** — standard UTF-8 with LF line endings and renumbered indices.
- **Text editing** — a multi-line textarea wired to the list and CPS readout in
  real time.
- **Subtitle list** — `# / start / end / CPS / text` grid with zebra striping,
  selected-row highlight, event-delegated clicks, and auto-resort on time changes.
- **CPS warnings** — characters per second, excluding whitespace. Above 20 turns
  yellow, above 25 turns red.
- **Undo** — snapshot stack, depth 100, covering timing, text, insert, and
  delete operations.
- **Dark mode** — always on, by design.

### Export behaviour by platform

The export path degrades gracefully so that no platform is ever left with a
dead button:

- **Desktop / Android Chrome** — direct `Blob` download.
- **iOS (Safari and Chrome)** — the direct download path crashes the tab on some
  iOS versions, so an export modal opens instead with three options: copy all,
  share/save, and download. If `navigator.share({files})` is unavailable it falls
  back to `share({text})`, then to a new tab the user can save from manually.

Clipboard writes always go through `navigator.clipboard.writeText()` with a raw
string (LF-only, never read back from the DOM), with a temporary-textarea
fallback. This avoids the doubled blank lines that WebKit's `execCommand`
serialization causes when pasting into Notes, WeChat, or Word.

## Known limitations

**Genuinely hard, for now:**

- Audio is decoded entirely in memory, so files over an hour are heavy.
- The subtitle list is not virtualized and may stutter above ~500 rows.
- The waveform is mono; stereo detail is not shown.

**Not built yet — pull requests welcome:**

- No FFT spectrum view.
- No drag-to-reorder or column sorting.
- No redo. (The undo stack already exists, so this is a small change — see
  [Roadmap](#roadmap).)
- No recent-files list. Chromium's File System Access API would make this
  possible; it is not a browser-sandbox limitation.
- No autosave / crash recovery.
- No search and replace.

**Out of scope, by design:**

- SRT only — ASS/SSA, styling, and word-level karaoke are not supported.
- No video, no translation, no speech recognition.

## Roadmap

Roughly in the order I would tackle them. If you want to take one, open an issue
first so we don't duplicate work.

- [ ] **Autosave to `localStorage` / IndexedDB** — the single biggest data-loss risk today.
- [ ] **Redo** — same snapshot stack, one extra pointer.
- [ ] **Virtualized subtitle list** — removes the ~500-row ceiling.
- [ ] Waveform mip-mapping for faster zoom.
- [ ] Global time shift (±ms) and frame-rate conversion.
- [ ] Configurable CPS thresholds (Chinese and English do not share one).
- [ ] VTT and plain-text export.
- [ ] Light theme, at least following `prefers-color-scheme`.
- [ ] Screen-reader accessibility pass.
- [ ] Installable as a PWA.

## Privacy

Subber is a static page with no backend, no analytics, no telemetry, and no
network requests of any kind after the page has loaded.

Your audio is decoded with the Web Audio API inside your browser. It is never
uploaded, never cached remotely, and never leaves your device. The same applies
to subtitle files, both imported and exported.

## Browser support

Tested on desktop Chrome, Edge, Firefox, and Safari; iPadOS 15+ Safari and
Chrome; and Android Chrome.

<!-- TODO: either confirm with a real device or delete this line -->
HarmonyOS browsers are reported to work but have not been systematically tested —
if you use one, please open an issue with your device and browser version.

See the compatibility matrix in [`Design Document.txt`](Design%20Document.txt)
(Traditional Chinese) for per-platform details.

## Contributing

Bug reports and pull requests are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md).

**Ground rules for pull requests:**

- Keep it a **single HTML file** with **zero runtime dependencies** and **zero
  build steps**. If a change requires a bundler, it belongs in a fork.
- Anything that must ship as a worker should use an inline Blob-URL worker, so
  that opening `main.html` from `file://` keeps working.
- Match the existing style and keep the Traditional Chinese UI strings intact.

**A good bug report includes:** OS, browser and version, audio format and
duration, subtitle file size, the steps to reproduce, and what you expected to
happen instead.

## License

Released under the **MIT License**. See [`LICENSE`](LICENSE).

Copyright © 2025 **barryho16**

You are free to use, copy, modify, merge, publish, distribute, sublicense, and
sell copies of this software, provided that the copyright notice and permission
notice are retained in all copies.

## Acknowledgements

The S / D / F / G timing workflow is inspired by
[Aegisub](https://github.com/arch1t3cht/Aegisub). Subber is an independent
project and is not affiliated with the Aegisub team.

---

# 繁體中文

Subber 是一個輕量的「僅音頻」字幕時間軸編輯器，具備 Aegisub 風格的
S / D / F / G 打軸工作流、波形可視化打點，並完整支援平板觸控操作。
單一 HTML 檔，零框架、零建置步驟、零伺服器。

## 簡介

大多數字幕編輯器都假設你手上有影片。Subber 假設你只有音頻——
 podcast、專輯、廣播錄音、旁白音軌——而你想要用最快的速度把字幕對上去。

- **不需要安裝。** 一個 HTML 檔，雙擊就能用。
- **沒有伺服器、沒有建置、沒有依賴。** `file://` 可用、離線可用、隨身碟可用。
- **音頻不會離開你的電腦。** 解碼、波形繪製、SRT 匯出全部在瀏覽器內完成。
- **為觸控而生。** 整套工作流在沒有鍵盤的平板上也能完整操作。

## 線上試用

**https://USER.github.io/REPO/**

線上版本與 `main.html` 完全相同——同一個檔案，只是改由 HTTPS 提供。
部分瀏覽器會限制 `https://` 頁面存取本機檔案，因此處理較大的檔案時，
本機版本可能還是比較順手。

## 快速開始

不需要安裝、不需要伺服器、不需要建置。

### 方法 A — 直接下載

下載 [`main.html`](main.html)（或整個 repository 的 ZIP），
用 Chrome、Edge、Firefox 或 Safari 開啟。

### 方法 B — clone

```bash
git clone https://github.com/USER/REPO.git
cd REPO
# 然後用瀏覽器開啟 main.html
```

### 接著

1. 點擊 **📂 音頻** 選擇音頻檔（`audio/*`，即 mp3、wav、m4a、ogg，
   以及瀏覽器可解碼時的 flac）。
2. 可選擇性點擊 **📄 SRT** 載入既有字幕檔。
3. 點擊 **📤 匯出** 存檔。

編輯器啟動時會載入 4 行示範字幕，方便在載入素材前先熟悉打軸手感。

## 畫面截圖

![Subber 主畫面](html%20print%20screen.png)

## 鍵盤快捷鍵

| 按鍵 | 功能 |
|---|---|
| <kbd>S</kbd> / <kbd>Space</kbd> | 播放選中行 |
| <kbd>D</kbd> | 播放該行最後 500 毫秒（不足則播放整行） |
| <kbd>G</kbd> / <kbd>Ctrl</kbd>+<kbd>Enter</kbd> | 提交並跳到下一行 |
| <kbd>A</kbd> / <kbd>F</kbd> | 視圖左移 / 右移 30% |
| <kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Z</kbd> | 撤銷（最多 100 步） |
| <kbd>Ctrl</kbd>+<kbd>I</kbd> | 在選中行之後插入空白字幕 |
| <kbd>Delete</kbd> | 刪除選中行（可撤銷） |
| <kbd>↑</kbd> / <kbd>↓</kbd> | 上一行 / 下一行 |

文字框獲得焦點時，所有單鍵快捷鍵一律失效，避免打字誤觸發播放；
此時仍可用 <kbd>Ctrl</kbd>+<kbd>Enter</kbd> 提交。

<!-- TODO: 與程式碼對照後再發布 -->
使用輸入法組字（中文、日文、韓文輸入）時，快捷鍵會暫停直到組字結束，
因此輸入「字幕」不會誤觸發播放。

## 滑鼠操作

| 操作 | 結果 |
|---|---|
| 左鍵點擊波形 | 設定選中行的開始時間 |
| 右鍵點擊波形 | 設定選中行的結束時間 |
| 在紅／藍線 ±8px 內拖曳 | 即時微調該端點 |
| 在其他位置左鍵拖曳 | 平移視圖 |
| 滾輪 | 以游標為錨點水平縮放 |
| <kbd>Ctrl</kbd> + 滾輪 | 垂直增益（0.5×–5×），與右側滑桿同步 |

## 觸控操作

當裝置符合 `pointer: coarse` 且視窗寬度小於 1024px 時，平板模式會自動開啟；
也可透過 **📱 平板** 按鈕手動切換。

| 手勢 | 結果 |
|---|---|
| 單指輕觸 | 設定開始時間 |
| 雙擊（300 毫秒內） | 設定結束時間 |
| 空白處單指拖曳 | 平移視圖 |
| 標線附近拖曳 | 微調該端點 |
| 雙指捏合 | 以兩指中心為錨點縮放 |

九個螢幕按鈕涵蓋了原本需要鍵盤的操作：平移、縮放、插入、播放、
播放最後 500 毫秒、提交、撤銷。

## 核心功能

- **波形** — 以 `decodeAudioData` 解碼後在 Canvas 繪製 min/max 包絡，
  白色虛線播放頭由 `requestAnimationFrame` 驅動。
- **時間軸** — 可視範圍 1 秒至 300 秒，游標錨點滾輪縮放、雙指縮放，
  刻度間隔依視窗寬度自動調整。
- **SRT 匯入** — UTF-8，容錯 CRLF、BOM、缺序號、多行文本，以及以 `.` 作為
  毫秒分隔符；解析後依開始時間重新排序。
- **SRT 匯出** — 標準 UTF-8、LF 換行、序號自動重排。
- **文字編輯** — 多行 textarea，即時同步字幕清單與 CPS 數值。
- **字幕清單** — `# / 開始 / 結束 / CPS / 文本` 網格，斑馬紋、選中高亮、
  事件委派點擊，時間變更後自動重排且選中行跟隨移動。
- **CPS 警告** — 去除空白後每秒字元數，超過 20 轉黃、超過 25 轉紅。
- **撤銷** — 快照堆疊，深度 100，涵蓋時間、文本、插入與刪除操作。
- **暗黑模式** — 全域強制開啟，設計上不提供開關。

### 跨平台匯出行為

匯出路徑會逐級降級，確保任何平台都不會出現「按了沒反應」：

- **桌面 / Android Chrome** — 直接以 `Blob` 下載。
- **iOS（Safari 與 Chrome）** — 部分 iOS 版本上直接下載會導致分頁崩潰，
  因此改為開啟匯出彈窗，提供「複製全部 / 分享儲存 / 下載檔案」三途徑。
  若 `navigator.share({files})` 不支援，則降級為 `share({text})`，
  再降級為開啟新分頁由使用者手動儲存。

剪貼簿一律以 `navigator.clipboard.writeText()` 寫入原始字串
（純 LF，不從 DOM 讀回），並備有臨時 textarea 降級方案。
這可避免 WebKit 的 `execCommand` 序列化導致貼到備忘錄、微信或 Word 時
每行之間多出空行的問題。

## 已知限制

**目前確實難解：**

- 音頻需整檔解碼至記憶體，超過一小時的檔案會有壓力。
- 字幕清單未做虛擬化，超過約 500 行可能卡頓。
- 波形為單聲道繪製，不顯示立體聲細節。

**尚未實作，歡迎送 PR：**

- 無 FFT 頻譜模式。
- 無拖放排序與欄位排序。
- 無重做（Redo）。撤銷堆疊已經存在，這其實是很小的改動，詳見路線圖。
- 無最近檔案清單。Chromium 的 File System Access API 可以做到這件事，
  這並非瀏覽器沙盒的限制。
- 無自動暫存與當機復原。
- 無搜尋與取代。

**設計上不做：**

- 僅支援 SRT；不含 ASS/SSA、樣式與逐字卡拉 OK。
- 不處理影片、翻譯與語音辨識。

## 路線圖

大致依我會動手的順序排列。想認領的話，請先開 issue 以免重複工時。

- [ ] **自動暫存到 `localStorage` / IndexedDB** — 目前最大的資料遺失風險。
- [ ] **重做（Redo）** — 同一個快照堆疊，多一個指標而已。
- [ ] **字幕清單虛擬化** — 直接解掉 500 行上限。
- [ ] 波形 mipmap，加快縮放時的重繪。
- [ ] 全域時間偏移（±毫秒）與影格率轉換。
- [ ] CPS 閾值可設定（中文與英文不共用同一組標準）。
- [ ] VTT 與純文字匯出。
- [ ] 淺色主題，至少跟隨 `prefers-color-scheme`。
- [ ] 無障礙與螢幕閱讀器支援。
- [ ] 可安裝為 PWA。

## 隱私

Subber 是純靜態頁面，沒有後端、沒有分析、沒有遙測，
頁面載入完成後不會發出任何網路請求。

音頻是以 Web Audio API 在你的瀏覽器內解碼的，不會上傳、不會被遠端快取、
也不會離開你的裝置。字幕檔（無論匯入或匯出）同樣如此。

## 瀏覽器支援

已實測：桌面 Chrome、Edge、Firefox、Safari；iPadOS 15+ 的 Safari 與 Chrome；
Android Chrome。

<!-- TODO: 若無實機驗證請刪除這行 -->
HarmonyOS 瀏覽器據回報可用，但未經系統性測試——若你是 HarmonyOS 使用者，
歡迎開 issue 附上裝置與瀏覽器版本。

各平台細節請見 [`Design Document.txt`](Design%20Document.txt)（繁體中文）的相容性矩陣。

## 參與貢獻

歡迎回報 bug 與提交 PR，詳見 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

**提交 PR 的基本原則：**

- 維持**單一 HTML 檔**、**零執行期依賴**、**零建置步驟**。
  若某個改動必須用到打包工具，那它應該屬於 fork。
- 若必須使用 worker，請用 inline Blob URL 的方式，確保從 `file://`
  開啟 `main.html` 依然可行。
- 沿用既有風格，並保留繁體中文介面字串。

**一份好的 bug 回報應包含：** 作業系統、瀏覽器與版本、音頻格式與長度、
字幕檔大小、重現步驟，以及你預期會發生的結果。

## 授權

本專案以 **MIT License** 釋出，完整條文見 [`LICENSE`](LICENSE)。

Copyright © 2025 **barryho16**

你可以自由使用、複製、修改、合併、出版、散布、再授權與販售本軟體的副本，
但必須在所有副本中保留版權聲明與許可聲明。

## 致謝

S / D / F / G 打軸工作流的靈感來自
[Aegisub](https://github.com/arch1t3cht/Aegisub)。Subber 是獨立專案，
與 Aegisub 團隊沒有任何隸屬關係。
