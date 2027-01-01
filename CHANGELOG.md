# Changelog / Nhật ký thay đổi

All notable changes to OhMyShot will be documented in this file.

## [2.1.0] - 2027-01-01

### New
- **Region to clipboard**: press `Cmd+Option+5` on Mac or `Ctrl+Alt+5` on Windows and Linux, select an area, then paste it into the app you're using. The editor stays out of the way. For Quick Access, add `Shift` to that shortcut.
- In **Settings > After capture**, choose **Open**, **Copy and open**, or **Copy only** for region, window and fullscreen captures.
- In **Settings > Capture**, set **Region selection** to **Adjust**. Move the selection, drag its edges or type its width and height. Press `Enter` to capture or `Esc` to cancel. Choose **Quick** to capture as soon as you finish dragging.
- On a multi-monitor desktop, choose a display from a preview or capture all displays in one picture. On Wayland, the desktop handles the choice.

### Changes
- Click the number beside a slider to type an exact value. Use the arrow keys for small adjustments.
- Open several pictures at once, or copy image files in your file manager and paste them into OhMyShot.
- Compare can line up two captures of the same page. Zoom in and drag the divider to inspect a change without an outline covering the text.
- The recording bar shows elapsed time and can be dragged between its buttons. Screenshot and recording names use your local time.

### Fixes
- Windows: a slow capture could briefly show an empty editor. OhMyShot now waits for the preview before bringing the editor back. If the selection screen cannot load, you can retry the shortcut without reopening the editor.
- Windows: fullscreen capture could join every monitor when you wanted just one. After updating, press `Ctrl+Alt+1` and pick a preview. If you prefer a fixed choice, set **Fullscreen** to **Primary**, **Cursor** or **All** in **Settings > Capture**.
- Windows: after a copy-only capture, the editor stays in place and the keyboard returns to the app you were using.
- Mac: selecting a region over a full-screen app no longer takes you away from that app. You can paste a filename in the Save dialog again.
- Privacy masks cover the full drag. In Compare, areas hidden in either picture are hidden in both, including when you save them separately or automatically copy or upload a new capture.
- If a GIF or MP4 fails to save, you can try again. A late save no longer marks newer edits as saved, and a late upload link no longer replaces a newer copy.

## [2.0.2] - 2026-12-25

### New
- Storyboard: set how wide the frame and the gaps between shots are, down to zero for shots that sit edge to edge.
- Storyboard: switch the arrows off, and pick the size of the titles or hide them.

### Changes
- Callout (`K`) now works the way PDF apps do: press on the thing you want to point at, drag to where the text goes, let go and type. A single click still places a callout right away.
- Storyboards start with a slimmer frame, closer shots and smaller titles. A shot without a title shows only its number.

### Fixes
- Windows: a capture shortcut no longer turns the screen white. Before, OhMyShot's own window could cover the display, so you could not see what you wanted to capture. Now your screen stays as it is until you can select on it, and OhMyShot comes back only when it can show the new picture. Install the update and use your shortcuts as before.
- A quick drag now selects exactly from where you pressed to where you let go. Before, the region could start late or end short.
- A callout's bubble and pointer are now one smooth shape with the text in its middle. The bubble grows with your text and never covers what it points at.
- A message that appears or fades while you draw or type, such as "Copied", no longer cancels the drag or takes the keyboard away from your text.
- When nothing could be captured, Windows and Linux no longer show a message about the Mac's Screen Recording permission.

## [2.0.1] - 2026-12-24

### New
- Added Polyline tool (`P`) to draw continuous multi-segment lines without lifting, with Shift 45-degree angle snapping, Backspace to undo the last vertex, Enter or double-click to finish, and per-vertex editing in Select mode.
- Added Size slider (`20–80 px`) for Step Number badges, configurable for both new and selected badges and persisted across restarts.

### Fixes
- Fixed Callout (`K`) so clicking or dragging directly on the canvas immediately places the speech bubble and opens inline text editing with Vietnamese IME support, Shift+Enter multiline, Size adjustment (`14–72 pt`), double-click re-editing, and a draggable pointer tail handle.
- Fixed multiline vertical centering inside Callout bubbles.

## [2.0.0] - 2026-12-24

OhMyShot 2.0 is rebuilt from scratch as a native app. It replaces 1.26.3 in place and brings your settings, shortcuts and templates with it.

### New
- Turn on Auto-privacy to find emails, phone numbers, API keys, card numbers, IP addresses and file paths on your device and hide them in everything you export.
- Storyboard puts several shots into one numbered guide. Compare shows two shots side by side or under a sliding divider, with the changes marked.
- Press Cmd+K or Ctrl+K to find any action.
- Record a region as MP4 video, with optional zoom that follows the pointer.
- Measure gaps on screen with the pixel ruler.

### Changes
- Scrolling capture follows the page as you scroll. The shortcut is now Cmd+Option+8 (Ctrl+Alt+8 on Windows and Linux).
- Record GIF is now Cmd+Option+0 (Ctrl+Alt+0).
- Regions, recordings and scrolling captures are picked on the display your pointer is on, also above full-screen apps.
- Enter finishes a text label. Shift+Enter or Ctrl+Enter starts a new line.
- Exported images carry a small, faint "ohmyshot.app" in a corner. You can turn it off for free in the Export panel.

### Fixes
- Scrolling captures no longer lose the last lines when the final scroll was short, or a section when a short scroll was followed by a long one.
- Text recognition on Mac switches to a backup reader when the system's main one fails, so copying text and Auto-privacy keep working. The backup reads Latin letters without accents.

### Good to know
- Image watermarks and wallpapers you added in version 1 need to be added again.
- There is no .msi or .rpm package for 2.0. Use the .exe installer on Windows, and the AppImage or .deb on Linux.

## [1.26.3] - 2026-10-25

### Improvements
- Copy and Close now uses the app's hide-to-tray handling and records failures in the post-copy window step without treating a successful copy as failed.
- macOS text recognition can recover when the system recognition service fails. The offline backup currently recognizes English; normal system recognition retains its existing language support.

### Follow-up verification
- Installed Windows checks passed repeated copy, hide, reopen and copy-again actions, including after the same session had been running for more than 3.5 hours. The intermittent lockup did not reproduce in this environment; a recurrence can still be reported with a fresh support trace.
- Follow-up verification no longer reproduces the earlier Windows Security alert when retesting official builds with updated Defender. Keep antivirus protection enabled and report any new threat alert rather than bypassing it.

## [1.26.2] - 2026-09-09

### Fixes
- Fixed rectangle and ellipse fill transparency so it matches the selected level, including fully transparent fills, while outlines remain visible.

## [1.26.1] - 2026-08-29

### Improvements
- Callout annotations can now be placed by dragging from the pointer tip to the bubble, while a click keeps the familiar automatic placement.
- Rectangle and ellipse tools now provide separate fill color and opacity controls.

### Fixes
- Fixed capture shortcuts sometimes needing an extra press or becoming unavailable after a picker, Quick Markup, or Copy & Close action.
- Fixed long single-line text wrapping while typing and preserved edits, manual line breaks, and native input-method text when editing annotations.
- Fixed horizontally resized text annotations snapping back instead of keeping their chosen width.
- Fixed callouts becoming difficult to select or reposition after being released near a canvas edge.

## [1.26.0] - 2026-08-11

### New Features
- Added Quick Markup from the global shortcut, tray, and capture toolbars so a selected area can be cropped, annotated, copied, or saved without opening the full editor.
- Added a fixed-source macOS Quick Markup picker that captures the selected image without first writing it to the clipboard.
- Added a dedicated Quick Markup surface with Select, Arrow, Rectangle, Pen, Text, and Blur/Pixelate tools plus contextual color/width controls.
- Added Quick Markup Undo, Redo, Cancel, Save, and Copy & Close actions with keyboard shortcuts and the same annotation document behavior used by the full editor.
- Added a configurable Quick Markup global shortcut and surfaced it consistently in Settings, shortcut help, tray actions, and capture entry points.
- Added localized Quick Markup labels, messages, tooltips, and shortcut copy across all supported app locales.

### Improvements
- Copy and Save now flatten the current crop and annotations exactly once, with Quick Save using the same destination and filename settings as the main editor.
- Capture cancellation, timeouts, helper failures, and unexpected window closure now retain one owned session until native work and private temporary data are cleaned up.
- Quick Markup now shares the editor's annotation rendering/export core so text, shapes, arrows, freehand marks, blur effects, crops, and history stay visually and behaviorally consistent.
- Quick Markup text editing now preserves drafts and selection/history state across tool changes, interaction locks, cancelled gestures, and undo/redo boundaries.
- Quick Markup controls now use compact adaptive placement that avoids the selected image, keeps action/tool rows separated, and maintains stable tooltip spacing near screen edges.
- Capture admission is now coordinated across region, window, screen, OCR, Quick Capture, Translate, Beautify, GIF, Scroll, and Quick Markup so only the exact active workflow owns capture state.
- macOS OCR, Quick Capture, and Quick Markup native pickers now run under one supervised worker boundary with exact request/session/action ownership, bounded terminal watching, and deterministic reaping.
- Image clipboard writes now run through a supervised helper process with private operation-scoped payloads, bounded progress/timeout handling, and identity-safe cleanup.
- If a capture window closes unexpectedly, OhMyShot can finish cleaning up temporary capture and clipboard data when you next take a screenshot.
- Capture completion restores the previous focus only after the exact terminal cleanup has finished, including Quick Markup Copy, Save, Cancel, and window-destruction paths.
- Support tracing now records terminal macOS picker, worker, clipboard, finalization, cleanup, retry, and reconciliation outcomes without logging screenshot bytes, clipboard payloads, or private file paths.

### Fixes
- Fixed repeated macOS OCR, Quick Capture, and Quick Markup shortcuts so pressing the same shortcut again cleanly cancels the active picker and the next capture starts immediately.
- Prevented a different capture shortcut from interrupting an already active native picker.
- Fixed Quick Markup Copy & Close leaving a capture lease behind after clipboard delivery, so OCR, Quick Capture, Quick Markup, and standard capture can start immediately afterward without restarting the app.
- Fixed terminal-proven macOS picker timeouts retaining capture ownership after the native child had already been reaped; unreaped timeouts now keep the exact lease until backend terminal proof arrives.
- Fixed late native picker terminals, pre-bind cancellation, and cancellation races so stale or duplicate completion cannot release a newer capture or surface a false failure.
- Fixed pending native worker cancellation so the latest cancellation intent is preserved, watched for a bounded period, and reconciled at the next capture boundary if terminal proof arrives late.
- Fixed Quick Markup cleanup retries being tied to broad clipboard state; Copy now waits only for its own clipboard operation, while Save/Cancel no longer wait for unrelated clipboard work.
- Fixed exhausted Quick Markup cleanup retries permanently blocking future capture; the next capture now resumes the exact retained cleanup reservation before admission.
- Fixed transient failures in overlay/window cleanup, clipboard payload cleanup, focus restoration, or terminal settlement from replaying an already-completed Copy/Save side effect.
- Fixed Quick Markup window-destruction races so the same terminal cleanup is reserved once and duplicate destruction/finalization callbacks cannot double-clean the session.
- Fixed clipboard helper post-delivery failures being reported as retryable copy failures after the image was already written; acknowledged delivery now stays delivered and unreaped helper cleanup reconciles without copying again.
- Fixed clipboard payload cleanup so a finished unreaped helper is reaped only for its exact operation and unrelated clipboard operations remain untouched.
- Fixed non-macOS window auto-copy changing an already-delivered terminal into `deliveryFailed` when cleanup or a later UI step failed.
- Fixed missing `capture.macos.picker_finished` support traces on supervisor error branches, including timeout/error outcomes, while keeping terminal details sanitized.
- Fixed annotation export readiness and fallback handling so decorated Quick Markup output stays source-relative and editor-only controls do not leak into copied/saved images.
- Fixed Quick Markup history and selection edge cases, including orphaned selections, stale snapshots, text-settlement races, and cancelled gesture state.
- Fixed Quick Markup toolbar overlap, compact action spacing, and tooltip geometry near constrained crop/window layouts.

## [1.25.9] - 2026-07-30

### Fixes
- Fixed macOS OCR and Quick Capture shortcuts so region selection starts only after the shortcut keys are released, including repeated captures.
- Kept macOS OCR and Quick Capture results distinct: OCR copies extracted text, while Quick Capture copies the selected image.
- Fixed Windows region capture losing its screenshot while the selection overlay closes, which could show “Screenshot data unavailable” on repeated captures.

### Improvements
- Made capture diagnostics safe for concurrent shortcut and capture events so support logs remain readable during repeated attempts.

## [1.25.8] - 2026-07-28

### Fixes
- Fixed macOS capture shortcuts sometimes requiring another press or starting before the app had fully hidden.

## [1.25.7] - 2026-07-19

### Fixes
- Fixed a blank window that could appear when OhMyShot opened automatically after signing in, especially on macOS.
- Fixed Windows capture being blocked by an incorrect permission check.
- Prevented overlapping copy requests from leaving export stuck or unresponsive.
- Kept screenshot, GIF, and clipboard work from blocking the app, with recovery when an operating-system operation takes too long.

### Improvements
- Added lightweight support diagnostics to help investigate rare capture or copy freezes without recording screenshot content.

## [1.25.6] - 2026-07-13

### Fixes
- Fixed GIF recording so the app stays responsive while the recording is being finished and prepared for copying or saving.
- Canceling a GIF recording no longer makes the app appear frozen while captured frames are being released.

## [1.25.5] - 2026-06-28

### Improvements
- Added left, center, and right alignment controls for text annotations.
- Improved text background styling so highlighted text has clearer padding and stays readable.
- Added translucent fill control for rectangles and ellipses, making it easier to mark an area while keeping the content underneath visible.

### Fixes
- Fixed editor copy so pasted screenshots include the annotations and markings users added before copying.
- Fixed a Windows 11 issue where Select Monitor could stay stuck on "Loading..." when Windows had not returned screen capture access.
- Monitor selection now times out with a clear retry path instead of leaving the app stuck.

## [1.25.4] - 2026-06-18

### Fixes
- Preserved text box width when editing existing text annotations so long sentences and manual line breaks no longer wrap unexpectedly.
- Includes the Windows capture recovery from the 1.25.3 test build that was confirmed by a Windows 11 user.

## [1.25.3] - 2026-06-17

### Fixes
- Improved Windows capture recovery so the app comes back if the region-selection overlay fails to open.
- Fixed a case where screenshot hotkeys could stop responding after one capture attempt on Windows.

## [1.25.2] - 2026-06-16

### Fixes
- Fixed a Windows issue where Window Capture could stay stuck on "Loading windows..." and force users to end the app from Task Manager.
- Window Capture now times out cleanly if Windows does not return the open-window list, so Cancel, Escape, and Close keep working.
- Fixed a Windows issue where screenshot hotkeys could stop working after updating to v1.25.0 or v1.25.1.

## [1.25.1] - 2026-06-16

### New Features
- Added a native screenshot combiner in Export so users can add multiple screenshots and make one combined image without switching to Paint or another editor.

### Fixes
- Fixed a copy/export issue where copying a beautified screenshot with a background could stay stuck in a loading state.
- Improved screenshot combining reliability for pasted screenshots from different apps.

## [1.25.0] - 2026-06-16

### ✨ New Features
- Added annotation style defaults so users can save current text, shape, and arrow styling for the next annotation
- Added solid, dashed, and dotted line styles for arrows, lines, rectangles, and ellipses
- Added curved arrows with an adjustable control point
- Added a canvas watermark tool for text and image watermarks with resize, rotation, opacity, and reposition controls

### 🔧 Improvements
- Watermark position now carries through templates, batch export, and regular export
- Copy buttons now make it clear when the window will close after copying
- Added Vietnamese copy for the new annotation, line style, and watermark controls

### 🐛 Fixes
- Export now hides editor-only handles and transformers so watermark and curved-arrow controls do not appear in saved images

## [1.24.0] - 2026-05-07

### ✨ Improvements
- New capture options: choose how full-screen capture behaves and whether region capture happens instantly or lets you adjust first
- Added a subtle, localized auto-bot.io credit line in the app

### 🐛 Fixes
- Improved Linux/Wayland window capture so picking and returning to the app works more reliably

## [1.23.0] - 2026-04-08

### ✨ New Features
- Adjustable notification duration: Control how long save/copy notifications stay on screen
- 8 new background presets: Forest Breeze, Deep Space, Golden Hour, Chrome, Electric, Warm Stone, Rose Velvet, and Slate
- Auto-Balance Padding: Smart content-aware padding that adjusts based on your screenshot content
- Hover-to-enlarge thumbnail: Floating screenshot thumbnail now zooms in when you hover over it
- Region capture resize & reposition: After drawing a capture region, drag to move or use handles to resize before confirming (#77)

### 🐛 Bug Fixes
- Fixed close (X) button not working on certain Linux desktop environments like KDE Wayland (#76)

### 🌐 Translations
- All new features fully translated across all 19 supported languages

## [1.22.0] - 2026-04-07

### 🐛 Bug Fixes
- Fixed images appearing blank on certain systems when saving or copying
- Fixed screenshot capture failing on some Linux desktop environments
- Fixed annotations not being drawable on top of existing ones
- Fixed right-click context menu not working correctly in the editor

### 🔧 Improvements
- Translation popup now remembers its size between sessions

## [1.21.0] - 2026-04-03

### 🐛 Bug Fixes
- Fixed screenshot capture status message showing incorrectly on Linux
- Fixed images appearing blank or black when saving or copying screenshots
- Fixed image export reliability across all export paths

### 🔧 Improvements
- Translation popup can now be resized for longer translations
- Added resize handle for better discoverability
- Improved translation popup scrolling for long text

## [1.20.0] - 2026-03-23

### ✨ New Features
- Shift-constrain for drawing: Hold Shift while drawing shapes or arrows to constrain proportions
- Easier annotation selection: Shapes, arrows, freehand, and highlighter now have larger click targets
- Duplicate shortcut & selection feedback: Duplicate annotations with a keyboard shortcut

### 🐛 Bug Fixes
- Fixed pin window stability issues that could cause crashes or freezes
- Fixed translation popup language always defaulting to English
- Fixed capture+translate getting stuck on Windows
- Fixed close-to-tray behavior and macOS activation
- Added upload retry logic and improved error messages
- Fixed memory leak from accumulated event listeners
- Fixed clipboard retry on Linux and scroll-capture error messages
- Fixed background padding regression
- Fixed Ctrl+S/Cmd+S quick save closing editor unexpectedly
- Fixed QR code detection in certain environments
- Fixed Save button edge case

### 🔧 Improvements
- Monitor picker dialog now translated across all 19 languages
- Improved pin window state consistency
- Improved capture flow robustness and window-restore behavior
- Updated "Close after copy" label for clarity
- Strengthened app startup, shutdown, and window-management reliability

## [1.19.1] - 2026-03-07

### 🐛 Bug Fixes
- Fixed an issue where the app could freeze and become unresponsive on Windows when using Capture & Beautify or Scrolling Screenshot
- Fixed notification preferences not being respected after turning off "Show notifications" in Preferences
- Improved Scrolling Screenshot stability on macOS, including non-fullscreen windows
- Fixed button spacing in toast notifications

## [1.19.0] - 2026-03-06

### ✨ Features
- **Scrolling Screenshot Capture** — Automatically capture and stitch long pages, documents, and scrollable content into a single seamless image
- **Floating Translation Popup** — Translation results now appear in a floating popup right at your selection, no need to switch windows
- **Translation Language Selector** — Quick language picker with show-all toggle directly in the translation popup
- **Complete Localization** — Full translation coverage for all 19 supported languages

### 🎨 Improvements
- Redesigned GIF recording toolbar with modern visual style
- Improved fullscreen mode compatibility on macOS
- Enhanced translation popup design with better readability and positioning
- Optimized app logging for better performance in production

### 🐛 Bug Fixes
- Fixed app stability issues during scroll capture operations
- Fixed fullscreen overlay and toolbar display on macOS
- Fixed "Start minimized to tray" not working correctly
- Fixed border artifacts in transparent background mode
- Fixed translation popup not visible in fullscreen mode
- Fixed display issues on Linux Wayland sessions
- Fixed first-run setup reliability on Windows
- Fixed checkerboard pattern overflow in transparent mode
- Fixed translation popup closing unexpectedly

## [1.18.0] - 2026-03-03

### ✨ New Features
- **Translation** — Capture and translate text from any screen with a single hotkey
- **Translation Provider Settings** — Choose your preferred translation engine in Settings
- **Translation UI** — Beautiful translation modal with skeleton loading, inline error handling, and one-click language switching
- **Recording Indicator** — Red border around recording region during GIF capture

### 🔧 Improvements
- **Pin Window** — Pin screenshots now perfectly match your beautified image with no extra space. Modern floating controls appear on hover
- **Translation Hotkey** — Translates in the background without interrupting your workflow (no app window popup)
- **Language Detection** — Translation target language automatically matches your system language
- **GIF Recording Toolbar** — Refined floating toolbar with consistent rounded design
- **Background Toggle** — "No Background" now removes all padding, rounded corners, and shadows for a clean transparent output
- Improved consistency across all image rendering paths
- **Translation Languages** — Full list of supported languages with native names (日本語, 한국어, Tiếng Việt, etc.)
- **Localization** — Expanded translations across 18 languages

### 🐛 Bug Fixes
- Fixed pin window showing extra whitespace around images
- Fixed recording toolbar appearing with white background
- Fixed translation target language not following system language
- Fixed transparent exports showing checkered pattern
- Fixed Windows border artifact on borderless windows
- Fixed capture toolbar being included in OS-level recordings
- Fixed transparent background showing visible edge artifacts around the image
- Fixed Windows installer failing when network restricts downloads
- Fixed blank screen issue on some Linux configurations (Fedora 42)

## [1.17.0] - 2026-02-27 (Combined Release: v1.15.0 → v1.17.0)

> This release combines all features and fixes developed since v1.14.0.

### ✨ New Features

#### GIF Screen Recording
- Record any area of your screen as an animated GIF
- Select a region, press Record, and save as GIF when done
- Floating toolbar shows elapsed time with Stop and Cancel buttons
- Available from tray menu, keyboard shortcut (Shift+G), or main screen
- Configurable frame rate and maximum duration in Settings
- Shows encoding progress while the GIF is being created
- GIF Preview with Save, Save As, Edit First Frame, Re-record, and Discard actions
- File size and dimensions shown in the preview
- Smart fallback: GIF with annotations automatically saves as static image to preserve quality

#### Pin Screenshot
- Keep any screenshot floating on top of other windows
- Press P or use the toolbar to pin the current image
- Stays visible while you work in other apps — perfect for reference images

#### Template Library
- Save your current beautifier settings as a reusable template
- Apply any saved template with one click
- Includes built-in presets to get started

#### Annotation Layers Panel
- View all your annotations in a layer panel
- Toggle visibility of individual annotations
- Drag to reorder which annotations appear in front

#### Callout Annotation Tool
- Add speech-bubble callouts with a leader line pointing to any part of your screenshot
- Real-time leader line preview while positioning

#### Watermark Image/Logo Support
- Use your own logo or image as a watermark
- Support for tiling to cover the entire image
- Adjustable rotation and opacity

#### Export Enhancements
- **Modern compressed export format** — save screenshots in a smaller, web-optimized format
- **Custom filename templates** — set your own filename pattern with date, time, and counter variables

#### Annotation Copy & Paste
- Duplicate any annotation — select it, copy, and paste a new copy

#### 17 New Languages (19 Total)
- Added: Chinese, Japanese, Korean, Spanish, French, German, Portuguese, Russian, Turkish, Arabic, Italian, Thai, Hindi, Indonesian, Dutch, Polish, Ukrainian
- System tray menu fully localized
- Automatic language detection based on system settings

### 🔧 Improvements
- Recording toolbar supports all 19 languages
- Drag-to-reposition the recording toolbar during recording
- Memory usage estimate in GIF settings panel
- Improved undo/redo reliability and performance
- Enter key now correctly creates a new line in text annotations (instead of finishing editing)

### 🐛 Bug Fixes
- Fixed floating toolbar and overlays not responding to first click on macOS
- Fixed export format getting stuck after GIF operations
- Fixed toolbar Stop button requiring double-click on macOS
- Fixed GIF preview button text wrapping on smaller screens
- Fixed annotation tool preferences not persisting between sessions
- Fixed missing Highlighter translations
- Fixed callout tool positioning and anchor scaling
- Fixed panel position not clamping to viewport edges
- Fixed recording region coordinate handling across monitors
- Fixed GIF encoding crash with certain color palettes
- Improved Linux Wayland compatibility

## [1.14.0] - 2026-02-25

### Added
- **Capture Timer**: Set a delay before screenshots (3, 5, or 10 seconds) — gives you time to arrange windows or menus
- Animated countdown overlay shows remaining seconds before capture
- Press Esc or the same shortcut key to cancel the countdown at any time
- Press a different capture shortcut during countdown to switch capture mode
- Timer works with all capture types: Full Screen, Region, Window, Scrolling, Recording, and Text Recognition
- Timer can be triggered from both keyboard shortcuts and the tray menu

### Fixed
- Settings dropdowns now display correctly above other content
- Settings dropdown options are easier to read with improved contrast
- Countdown overlay now appears with a transparent background instead of a white box

### Changed
- All dropdowns in Settings (Language, PrintScreen Action, Capture Delay) have improved layering behavior

## [1.13.0] - 2025-02-25

### Fixed
- **Vietnamese Input**: Resolved keyboard conflict with Vietnamese input methods (EVKey, UniKey) that caused typing issues
- **Screenshot Quality**: Improved screenshot capture quality for sharper, pixel-perfect results
- **Text Editing**: Better support for Vietnamese, Chinese, Japanese, and Korean text input in annotations
- **Edit Panel**: Fixed panel position jumping when editing annotations

### Added
- **Text Background**: Add background color and opacity settings for text annotations
- **Reset Defaults**: New option in Settings to restore all tool settings to defaults

### Changed
- Callout annotation tool temporarily hidden (under development)

## [1.12.1] - 2026-02-23

### 🐛 Fixed
- Fixed small white gap at screen edges during region capture on Windows (#48)
- Fixed "Show in Folder" not working on Windows — Explorer now opens correctly (#44)
- Fixed Settings dropdowns unreadable in dark mode on Windows (#49)

### ✨ Improved
- Updated default border settings for better out-of-box experience — white border, width 11, opacity 21 (#50)

## [1.12.0] - 2026-02-23

### ✨ New: Focus Blur Tool
- New annotation tool that blurs the background to highlight important content
- Draw focus areas to direct attention — everything outside gets blurred
- Press `D` to activate

### Added
- **PrintScreen Key Capture** (Windows/Linux) — capture with a single key press, configurable in Settings
- **Transparent Background Toggle** — quickly switch between transparent and your previous background with one click

### Improved
- Image automatically re-centers when Edit/Export panels open or close
- More accurate region capture on multi-monitor setups with different display scales
- Smoother Focus Blur preview while drawing and dragging

### Fixed
- Fixed black screen when loading images — a loading indicator now appears
- Fixed Focus Blur effect not appearing during the first drawing
- Fixed region selection not responding to clicks on Windows multi-monitor setups
- Fixed multiple app instances being able to run at the same time — launching again now focuses the existing window

## [1.11.1] - 2026-02-20

### Fixed
- Fixed region capture not showing screenshot on Windows (#38)
- Fixed number input spinners showing ugly native browser controls
- Fixed bottom bar content overflowing into "Select an annotation to edit" status text
- Fixed floating edit/export panels overlapping bottom settings bar

### Improved
- Added compact mode for slider controls in bottom toolbar (horizontal single-row layout)
- Added CSS overflow protections across toolbar components

## [1.11.0] - 2026-02-17

### ☁️ New: Cloud Upload (ImgBB)
- Cloud upload via ImgBB — one-click share screenshots as URLs
- Upload history panel with copy/delete/open actions
- Sharing settings — enable/disable upload, auto-copy link, custom API key
- Upload progress toast — real-time upload status feedback
- Auto-upload after beautify — automatically upload after Capture & Beautify
- System tray "Upload Last Screenshot" — quick upload from tray menu
- Auto-upload toggle in Sharing settings

### ✨ UX Improvements
- Floating panel position clamping — panels stay within viewport
- Upload history sidebar panel with search and auto-cleanup
- Slider control with direct numeric input
- Watermark auto-size toggle for dynamic font sizing
- Fixed social media preset dimensions incorrect

### 🐛 Bug Fixes
- Text not selectable when editing annotations (select-none removed from annotation layer)
- Windows DWM rendering issue — added 100ms delay for Windows DWM flush
- App icon missing on Windows — fixed installer/app icon configuration
- Collapsible panels accessibility — added keyboard support and ARIA attributes
- Number annotation counter not resetting between sessions

## [1.10.0] - 2026-02-13

### 🌐 New: Multi-Language Support
- Full English and Vietnamese language support
- Easy language switching in Settings
- System tray menu translates automatically
- Auto-detects your system language on first launch

### 📸 New: Floating Capture Preview
- After a quick capture, a mini preview window appears in the corner
- One-click actions: Edit, OCR, Save, or Copy — right from the preview
- Auto-dismisses after 5 seconds; hover to keep it visible
- Non-intrusive — never steals focus from your work

### 🎨 New: Smart Tool Settings
- Each drawing tool now remembers its own settings
- Switch between tools without losing your preferred size, color, and style
- Settings persist across sessions — your workflow, your way

### 📋 New: Auto-Copy Per Capture Mode
- Independent auto-copy toggles for Screen, Region, and Window captures
- Choose which capture modes automatically copy to clipboard
- Configure each mode separately in Settings

### 🔄 New: Cross-Platform Auto-Updates
- Seamless automatic updates now available on all platforms
- Background update checks with zero interruption
- "Check for Updates" available in the system tray menu
- Always stay on the latest version

### ⚡ Improved: Capture & Beautify
- Now supports region selection — beautify any part of your screen, not just fullscreen
- Window auto-hides after copying the beautified screenshot
- Smoother cross-platform notifications

### ✏️ Improved: Text Tool
- Text now scales correctly at all zoom levels — no more garbled or tiny text
- Font and color changes apply instantly while editing
- Font size slider always shows the correct value
- Smoother text input — no jumping or flickering while typing
- Cursor is always visible, even on light backgrounds
- Better default text appearance (larger, with outline)
- Removed placeholder text for a cleaner editing experience

### 🖥️ Improved: Windows Experience
- Fixed multi-screen capture on high-DPI displays
- Region selection overlay scales correctly on HiDPI screens
- Light tray icon for better visibility on dark taskbars

### 📦 Improved: Smaller & Faster (macOS)
- macOS download size reduced by 80% — from 24MB to under 5MB
- App uses native text recognition on macOS for faster, smaller builds

### 🐛 Bug Fixes — Community Reports

We fixed **20+ bugs** reported by the community. Thank you for your feedback!

**Capture & Display:**
- Fixed overlay mask persisting on screen after capture (#7)
- Fixed crop tool only working in the top-left quarter (#8)
- Fixed region capture flash on Windows (#10)
- Fixed "Show in Folder" being hidden behind the app window (#13)
- Fixed app not hiding properly on macOS after capture (#14)
- Fixed captures from the system tray not showing the editor
- Fixed background presets sometimes resetting after restart

**Annotations:**
- Fixed crash when double-clicking text to edit (#17)
- Fixed text display issues at non-100% zoom (#18)
- Fixed toolbar showing wrong message for selected annotations (#19)
- Fixed color picker not matching the selected annotation's color (#20)
- Fixed number annotations appearing tiny at low zoom (#21)
- Fixed blur tool border showing in exported images (#23)
- Fixed number annotations not being resizable (#11)
- Fixed multiple spotlights progressively darkening the image (#15)

**Shortcuts & Settings:**
- Fixed Ctrl/Cmd mapping on macOS shortcuts (#9)
- Fixed E key conflict — E now correctly selects Ellipse tool (#3)
- Fixed annotation settings not saving between sessions (#24)
- Fixed "Always on Top" covering other apps by default (#12)

### 🔧 Under the Hood
- Error reporting now works in production builds for faster issue resolution
- Improved build pipeline for Windows and Linux releases

## [1.9.0] - 2026-02-10

### ⚡ New: Capture & Beautify

One-click screenshot magic! Press **⌘⌥6** (Mac) or **Ctrl+Alt+6** (Windows/Linux) to capture your screen, auto-apply your favorite background style, and copy the result to clipboard — all in one step.

### 🚀 New: Launch at Startup

OhMyShot can now start automatically when you log in. Enable it in **Settings → Behavior**.

### 🎯 Improved: Shortcut Hints

New keyboard shortcut hints appear when the editor is empty.

### 🐛 Fixed

- **OCR text extraction** now works reliably on Windows and Linux
- **Multi-screen capture** on macOS correctly captures the active monitor
- **Empty OCR results** show a friendly message instead of an error
- **Linux compatibility** improved — runs on a wider range of distributions

### 📦 Smaller & Faster

Significantly reduced app download size.

## [1.8.0] - 2026-01-26

### ✨ Major UI Redesign

This release brings a completely reimagined editing experience. We've rebuilt the interface from the ground up to give you more space, more focus, and a more delightful workflow.

### Added
- **Floating Panel System** 🎨: Say goodbye to the cramped sidebar!
  - Panels now float elegantly over your canvas
  - Your screenshot gets the full stage it deserves
  - Panels appear when you need them, vanish when you don't
- **Minimal Mode** (Press `M`) 🧘: Ultimate distraction-free editing
  - Hide everything – just you and your canvas
  - Perfect for detailed annotation work
  - Press `M` again to bring UI back instantly
- **Smart Edit Panel** (Press `E`) ⚙️: All background & crop controls in one place
  - Quick access to gradients, colors, and wallpapers
  - Padding, corner radius, and aspect ratio settings
  - Auto-hides after 5 seconds of inactivity
- **Quick Export Panel** (Press `X`) 📤: Streamlined export workflow
  - One-click access to all export options
  - Copy, save, or share in seconds
  - Stays out of your way until you need it
- **Collapsible Toolbar** 📐: Double-click or press `[` to minimize
  - Reclaim even more canvas space when needed
  - Compact mode keeps essential tools accessible
- **Beautiful Empty State** 🎯: Helpful guidance for new users
  - Clear instructions for getting started
  - Drag & drop, paste, or capture – your choice
  - Quick action buttons to jump right in

### Improved
- **Smarter Panel Behavior**: Panels auto-hide when you start drawing
  - No more accidentally clicking UI while annotating
  - Seamlessly returns when you're done
- **Silky Smooth Animations**: Premium transitions throughout
  - Every panel, every hover, every interaction feels polished
  - Respects "Reduce Motion" accessibility preference
- **Cleaner Visual Hierarchy**: Less clutter, more clarity
  - Tools disabled until you have an image (no confusion)
  - Visual feedback on every interaction

### Changed
- Sidebar replaced with floating panel architecture
- Export and edit controls moved to dedicated smart panels
- Toolbar now collapsible for maximum workspace flexibility

---

## [1.7.0] - 2026-01-24

### Added
- **OCR Direct Capture** ⚡: New `⌘⌥4` shortcut for instant text extraction
  - Select any region on screen → Text copied to clipboard immediately
  - Perfect for grabbing text from images, PDFs, or non-selectable content
  - No editor needed – just capture and paste!
- **Quick Capture Mode** 📸: Lightning-fast screenshot workflow with `⌘⌥5`
  - Instant region capture straight to clipboard
  - Skip the editor when you just need a quick screenshot
  - Inspired by power-user workflows for maximum speed
- **Native Notifications**: Beautiful macOS notifications for all capture events
  - Click any notification to open OhMyShot instantly
  - Know exactly when your capture is ready

### Improved
- **Enhanced System Tray Menu**: Redesigned with icons and keyboard shortcut hints
  - Quick access to all capture modes at a glance
  - Visual shortcuts help you learn the app faster

## [1.6.0] - 2026-01-24

### Added
- **Lightning-Fast Text Recognition**: Completely reimagined OCR experience with dramatically improved speed and accuracy
  - Text extraction now feels instant, even with complex documents
  - Better recognition of diverse fonts and text styles
  - Seamless copy-to-clipboard workflow
- **Professional Toolbar Redesign**: New streamlined interface for power users
  - Left vertical toolbar with logically grouped annotation tools
  - New Highlighter tool for marking important content (press `H`)
  - Context-sensitive settings bar that adapts to your current tool
  - Cleaner, distraction-free workspace

### Changed
- Simplified top toolbar for a more focused editing experience
- New custom-designed icons for improved visual clarity
- Enhanced tool shortcuts for faster workflow

### Fixed
- Crop tool now handles edge cases more reliably
- Window capture works consistently across different app types
- Various UI polish and refinements

## [1.3.0] - 2026-01-23

### Added
- **Enhanced Gradient System**: Redesigned gradient picker with tabs, categories, and search functionality
- **Enhanced Wallpaper System**: New wallpaper picker with favorites, recents, and search capabilities

### Changed
- Updated domain and social links across the application
- Updated GitHub repository references

### Fixed
- Addressed customer feedback for OCR text extraction
- Fixed various settings-related issues based on user reports

## [1.2.0] - 2026-01-22

### Added
- **OCR Text Extraction**: Extract text from screenshots (Live Text style)
  - Press `Shift+T` to enter text selection mode
  - Word-level selection with blue highlight overlay
- **QR Code Detection**: Scan and decode QR codes from screenshots automatically
- **Keyboard Shortcuts Modal**: Press `?` to view all available shortcuts
- **Always on Top**: Keep window floating above others (Settings → General)
- **Background Corner Radius**: Adjust corner radius outside the screenshot (0-100)
- **Capture Sound Feedback**: Audio feedback when taking screenshots
- **Smooth Capture UX**: Coordinated transitions and visual feedback during screen capture

### Fixed
- Tool shortcuts (1-9, P, H, E, etc.) now properly switch between tools
- Fixed annotation color not applying correctly in some cases

### Changed
- Enhanced keyboard shortcuts with Space-to-Select (hold Space to temporarily switch to Select tool)
- Improved performance with lazy-loaded OCR worker

## [1.1.0] - 2026-01-21

### Added
- **Blur/Pixelate Tool**: Hide sensitive info with blur or pixelate effects
- **Enhanced Arrow Tool**: Double-headed arrows, 3 head styles (triangle, rounded, diamond)
- **Copy & Close**: CMD+C now closes window after copy (configurable in Settings)
- **Click-to-Record Shortcuts**: New keyboard shortcut capture UI in Settings
- **Dark Theme Menu Bar**: Native dark theme support for macOS title bar

### Fixed
- Toolbar overflow: Settings button no longer clips outside viewport
- Screen Recording Permission: Fixed Info.plist key typo (NSScreenCaptureUsageDescription)
- Shortcut Recording: New click-to-record interface replaces text input
- macOS Titlebar: Proper 32px safe area for traffic lights

### Changed
- Arrow tool now directly accessible in toolbar (not hidden in dropdown)
- Toolbar scrollable when space is insufficient

## [1.0.1] - 2026-01-21

### Fixed / Sửa lỗi
- Fixed Settings modal UI overflow on smaller screens
- Improved slider components layout in Settings panel

## [1.0.0] - 2026-01-19

### Added / Thêm mới
- Screenshot capture (fullscreen, region selection, window capture)
- Annotation tools (shapes, arrows, text, brush, spotlight)
- Beautification (gradients, wallpapers, solid colors, custom images)
- Image styling (blur, shadow, border radius, padding, border)
- Crop with 8 aspect ratio presets
- Export PNG/JPEG with 1x/2x/3x resolution
- Cross-platform support (Windows, macOS, Linux)
- System tray integration
- Global hotkeys
- Auto-update
