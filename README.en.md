<p align="center">
  <img src="docs/icon.png" width="176" alt="Librae Lens icon">
</p>

<h1 align="center">Librae Lens</h1>

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

---

　　Librae Lens is a photo viewer for macOS. Find a photo, open it, put two side by side, compare up to four at once, favorite, delete, rename — all in one window, without bouncing back and forth between Finder and Preview.

　　It doesn't go online and doesn't need an account. AI prompts and generation details embedded in an image are read locally on your Mac and shown to you.

## The photo wall, up close

<p align="center"><img src="docs/screenshots/picw.png" width="960" alt="The photo wall: landscape, portrait, and tall images arranged by their real proportions"></p>

　　Don't crop good photos into tidy little squares. The photo wall lays them out as an equal-width masonry in their real aspect ratios, each image going into the currently shortest column — landscapes, portraits, and tall images all stay intact, never cropped.

　　It stays tidy even when the window fills the screen: widen or narrow the window or the preview sidebar, and it reflows on its own. Hover for a moment to see the file name; ↑/↓ moves within the current column, ←/→ follows list order. Hold ⌘ and scroll, or pinch on a trackpad, to change column width; the slider in the bottom bar works too.

　　Travel shots, portraits, screenshots all mixed together? Let them each keep their own proportions, so finding a picture isn't a headache.

## Finding photos: stop digging through folders

<p align="center"><img src="docs/screenshots/llq.png" width="860" alt="Librae Lens browser: folders and favorites on the left, photos in the middle"></p>

　　The sidebar holds Favorites, Pictures, Downloads, Desktop, and your disks. Drag your own folders in to add them, drag them out to remove them. The “⍰ Shortcuts” button at the bottom lists the handy shortcuts — take a peek whenever you forget one.

　　Opening the app drops you straight into the browser: locations and favorites on the left, photos in the middle, preview on the right. The address bar at the top splits the path into segments — click one to jump there; the input at the end lets you paste a path. In the top-right corner are three small buttons: Dual View, Compare Mode, and Preview Sidebar. ⌘R toggles the info panel; ⇧⌘P toggles the preview sidebar.

## Compare mode: up to four photos, made for nitpicking — and number keys

　　Don't want to zoom through a burst one by one? Press **⌘B** or **⌥B** to enter Compare Mode, with up to four photos side by side. Or select the shots you want to compare in the thumbnail grid, then click the scales button in the top-right corner. You can enter from the browser, photo wall, viewer, Dual View, or full screen.

<p align="center"><img src="docs/screenshots/d1.png" width="760" alt="Selecting photos to compare in the photo wall and clicking the scales button in the top-right corner"></p>

<p align="center"><img src="docs/screenshots/d2.png" width="900" alt="Four photos side by side in Compare Mode, with candidates to pick from on the right"></p>

- Two photos sit side by side; three puts one large photo on the left and two stacked on the right; four makes a 2×2 grid.
- When an image doesn't fill its cell, it aligns toward the center divider or center cross, pushing the empty space outward.
- Cells have ①②③④ badges. Press **1–4** or click a badge to lock that cell; locked cells won't be replaced by candidates. If all four are locked and you click a candidate, the badges wiggle to let you know.
- If you entered with two or more images selected in the browser, those are pinned to the top and the rest are dimmed for now. Click the lock at top right to allow all. With just one selected or none, every image in the folder can be a candidate. When there are lots to choose from, pick from the candidate column; once four are full, new picks take the highest-numbered unlocked slot, and locked cells stay put.
- Hover a photo and a quick bar pops up near the center-bottom: prev/next arrows, a favorite star, Move to Trash, remove from Compare, 1:1, info (⌘R). The arrows gray out when the cell is locked.
- ⌘R also brings up compact info cards: resolution, megapixels, size, shooting data or AI details, tucked into their outward-facing bottom corners so they don't cover the badges. Prompts don't show here — open the info panel in single view for those.
- Zoom and pan are linked; in Compare Mode the wheel always zooms. Double-click toggles 100% / Fit just like in single view.
- **⌫** only removes that cell from the comparison; it does not delete the file. To really delete, use the trash icon in the quick bar or **⌘⌫**.

　　Press **Esc / Return** to leave Compare Mode. While comparing, the background stays dark gray even with a light theme.

## Camera photos: the shooting details are right there

<p align="center"><img src="docs/screenshots/picinfo.png" width="330" alt="Photo info panel: camera, lens, focal length, ISO, aperture, shutter, and white balance"></p>

　　A photo is more than its pixels. The info panel on the right lists what the camera recorded: make and model, lens, focal length, 35mm equivalent, ISO, aperture, shutter speed, capture time, metering mode, exposure program, exposure compensation, flash, and white balance. File format, size, dimensions, megapixels, and color space are in the same column.

　　RAW camera files work too. No need to open another app just to check the settings.

## Viewing: whatever feels natural

　　Double-click a photo to open the viewer. Small images start at 1:1; larger ones fit the window first — it decides for you.

- **↑ / ↓**: Zoom in / out.
- **⌘0**: Actual pixels 1:1; **⌘9**: Fit to window.
- **Double-click**: Toggles between 1:1 and the whole image, centered on the pointer.
- **← / →**: Move to the previous / next image in the strip; with only one image, these zoom instead.
- **Space**: Show or hide the file info capsule.
- **Esc / Return**: Leave the viewer. Done looking? Just go — no hunting for a close button.

　　The wheel zooms by default. **View ▸ Viewer Wheel** can make the plain wheel turn pages; hold **⌘** or **⌥** while scrolling to temporarily switch to the other action. Two-finger scrolling on a trackpad follows the same setting; pinch always zooms.

　　Wheel zoom has one little quirk: when the image lands exactly at **100% actual pixels** or fits the window exactly, it pauses for about half a second before letting you roll on past. This applies to single view, full screen, and Dual View; with two images, whichever one hits its point triggers the pause. Not a fan? Turn off **View ▸ Sticky Wheel Zoom** (it's on by default). Keyboard, buttons, and pinch zoom are unaffected.

　　Press **⌥⌘F** to view full screen; after selecting an image in the browser, the same shortcut opens it full screen directly. **The middle mouse button** works too. In full screen, only the photo remains; move the pointer near the bottom to reveal the control bar, or near the right edge for the filmstrip. The Dock can't cover them, either. **⌃⌘F** is macOS's native full screen, if that's what you're after.

## Dual view: two photos side by side

<p align="center"><img src="docs/screenshots/st.png" width="860" alt="Dual view: two images side by side, a shared control bar below, and a strip of thumbnails on the right"></p>

　　Press **⇧⌘D** while viewing to toggle Dual View; you can also enter from the top-right button in the browser or by right-clicking while two images are selected. Two images share one window, with linked zoom and pan; paging moves to the next pair.

- Each side has its own favorite star and trash can, affecting only that image.
- The bottom bar shows two filenames: the left image on top, the right image below.
- **Window ▸ Dual View** offers two pairing modes:
  - **Portrait Pairs**: only portrait images get a partner; landscape images stay single.
  - **All Images**: pair images in order regardless of orientation.

　　In Dual View, full screen and slideshows still work.

## Slideshow: slow, shuffled, hands-off

　　**Window ▸ Slideshow** (start with **⇧⌘F**) flips through your photos for you. You can even run Dual View as a slideshow and enjoy the slow shuffle. Choose 1 / 3 / 5 seconds or type your own interval; play in the current order or shuffle. You can start it from full screen too; Esc stops it.

## The AI details hidden in your images

<p align="center"><img src="docs/screenshots/ai.png" width="620" alt="AI image details: model, steps, sampler, and prompt"></p>

　　If you've generated images with ComfyUI, Stable Diffusion WebUI, or similar tools, you know the pain of “where did the prompt go?” If those settings are embedded in the image, the info panel on the right lists them: positive prompt (with a **Copy Prompt** button), model, steps, CFG, sampler, seed, and the LoRA details currently in use (up to three). Newer ComfyUI sampler nodes and LoraManager nodes are supported too.

　　This is all read from the file — nothing is changed, and nothing goes online.

## Three ways to look

- **⌘1 List**: one row per image — handy when you know the filename.
- **⌘2 Icons**: a grid with bigger thumbnails.
- **⌘3 Photo wall**: a masonry layout built from real aspect ratios; covered separately above.

## Find photos without leaving the keyboard

　　With the browser focused, type the start of a filename (letters or numbers), or the pinyin prefix of a Chinese filename, and the selection jumps there and scrolls into view. For example, type `jiu` to find 九寨沟. Keep pressing the same letter to cycle through matches; after about a second without typing, the prefix clears and you can start again.

- ⌘A Select All, F2 Batch Rename
- Select several images to cut, copy, favorite, rotate, batch rename, or move to Trash together
- List, Icons, and Photo wall all support type-to-find

## Tidying up: stay in the app and get it done

　　One quick note: “cut” here means move a file, not crop an image.

- **⌘X**: Selected images dim while waiting to be pasted. Go to the destination folder and press **⌘V** to move them there. After pasting, the cut state clears; use **⌘Z** to undo a mistake, **⇧⌘Z** to redo.
- **⌘C**: Copy. Pasting creates another copy; the original stays put.
- With only a folder selected, ⌘V drops the images into that folder; otherwise they go into the current folder.
- Drag images onto another folder to move them; hold **⌥** while dragging to copy.
- Select several files and press **F2** for batch rename; **⌫** moves them to the Trash.

　　Files cut or copied with ⌘X / ⌘C can also be pasted in Finder, and images copied from Finder paste right back into Librae Lens. Between Librae Lens and QuadCut, Cut works as a true move; other apps that only understand file URLs treat it as a copy. See the FAQ below for why.

　　Press **⌘D** to favorite. The Favorites section in the sidebar gathers favorites from different folders; open it to browse, use Dual View, or enter Compare Mode. Favorites remember file paths: moved files disappear until they come back.

## Batch rename: select a bunch, press F2, just like ACDSee

<p align="center"><img src="docs/screenshots/F2.png" width="780" alt="The batch rename window opened by pressing F2 after selecting several photos"></p>

　　Select several photos and press **F2** to batch rename them, just like in ACDSee. Use `#` for the number of digits: `Photo###` becomes `Photo001`, `Photo002`…; `2026-##-Trip` becomes `2026-01-Trip`… . Without any `#`, the sequence number is appended to the end. If a target name is already taken, the number skips ahead instead of overwriting a file.

## Six color themes for a change of mood

<p align="center"><img src="docs/screenshots/s.png" width="309" alt="The six color themes in the Appearance menu"></p>

　　**Window ▸ Appearance** has six themes: A – Aurora Matte, B – Graphite Night, C – Mint, D – Sand, E – Blossom, F – Editorial. Four are light and two are dark; a click switches the whole interface, no restart needed. Full-screen and slideshow backgrounds always stay dark gray, so a light theme can't wash them out.

## Seven interface languages, switched in a click

<p align="center"><img src="docs/screenshots/lg.png" width="130" alt="Language menu: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, French, German, and Follow System"></p>

　　The **Language** menu offers seven interface languages — Simplified Chinese, Traditional Chinese, English, Japanese, Korean, French, and German — plus Follow System. Pick one and the menus and window text switch immediately. No restart.

## A few small details

　　**Supported formats**

　　`JPG / JPEG / JPE / PNG / GIF / BMP / TIFF / HEIC / HEIF / WebP / AVIF / ICO / ICNS / JP2 / PSD / SVG / EXR / HDR`

　　RAW camera files: `DNG / CR2 / NEF / ARW / RAF / ORF / RW2`

　　**Appearance and settings**

- **View ▸ Folder at Launch**: always start in your Pictures folder, or remember the last folder.
- **View ▸ Viewer Wheel**: whether the plain wheel zooms or turns pages; **View ▸ Sticky Wheel Zoom**: whether to pause for half a second at 100% / Fit. Both settings are remembered.
- To make it the default viewer: **Librae Lens ▸ Set as Default Image Viewer**.
- The window can be dragged past any screen edge; as long as a grab-able piece remains, it won't be snapped back.

　　**Cache and performance**

　　Folder scans and sorting happen in the background. Aspect ratios and thumbnails are cached locally so the next visit to the same folder is quicker. Once the thumbnail cache reaches 512MB, older entries are evicted; delete the cache folder and it will rebuild itself.

　　RAW files use the camera's embedded preview for photo-wall thumbnails, falling back to decoding the full image only when the preview is too small. JPEG and PNG files are still read in full so you never get a blurry little thumbnail. Aspect ratios are read in parallel, so large folders fill in faster.

## Shortcuts: just remember these

　　Most actions live in the menus too. These are the ones with a Librae Lens flavor:

| Shortcut | Action | Shortcut | Action |
| --- | --- | --- | --- |
| ⇧⌘D | Dual View | ⌘B / ⌥B | Compare Mode |
| ⇧⌘P | Preview Sidebar | ⌘R | Show / Hide Info |
| ⌥⌘F / Middle click | View Full Screen | ⇧⌘F | Slideshow |
| ⌘D | Favorite / Unfavorite | F2 | Batch Rename |
| ⌘X / ⌘C / ⌘V | Cut / Copy / Paste | ⌘Z / ⇧⌘Z | Undo / Redo |
| ⌥⌘R | Reveal in Finder | ⌃⌘F | Enter system Full Screen |

## If something looks off, check here first

　　**Double-clicking an image still opens Preview?**

　　macOS sometimes blocks a change of default app. Set it by hand: right-click any image in Finder → Get Info → Open With → choose “Librae Lens” → Change All.

　　**What happens to a favorite if the file moves?**

　　Favorites store the path. The image disappears while it's gone, but the record stays; put it back and it reappears.

　　**Why does cutting in Librae Lens become a copy when I paste into Finder?**

　　macOS's file clipboard only carries file URLs and has no standard “this is a cut” flag; Finder only supports copy / paste. To move files in Finder, press ⌘C then ⌥⌘V. QuadCut understands Librae Lens's cut marker, so those two apps can truly move files between each other; once the cut leaves Librae Lens, it's handed off as a copy and the dimmed state goes away.

　　**Why does zoom pause at 100% or fit?**

　　On purpose: at 100% actual pixels or exactly Fit, wheel zoom pauses for about half a second, giving you a moment to release the wheel and stay at a standard size. Single view, full screen, and Dual View all do it; in Dual View, either image reaching its point triggers it. Keyboard, buttons, and pinch zoom don't pause. Not your thing? Turn off **View ▸ Sticky Wheel Zoom**.

　　**The app opens to an empty folder?**

　　Choose **View ▸ Folder at Launch → Pictures** to always open the system Pictures folder, or “Remember Last” to return to where you left off.

　　**Will the photo wall be slow the first time a big folder opens?**

　　It doesn't wait for everything to finish. Scans run in the background, and the wall measures aspect ratios and loads thumbnails as it goes; folders with a cache fill in much faster. Images without a known ratio get a 4:3 placeholder and reflow when the real ratio arrives. You can adjust column width or double-click a photo right away.

## About

　　GitHub: <https://github.com/dungeonlee/LibraeLens/>

　　**Free software · Copyright © 2026 Michael**

　　Librae Lens is closed-source free software.

　　Free to use, and you may distribute the complete, unmodified copy of this software for free as long as this notice and the complete program are kept.

　　Without written permission from the author, no modification, decompilation, reverse engineering, derivative works, or distribution for a fee.

　　This software is provided “as is”, without any express or implied warranty, including but not limited to merchantability or fitness for a particular purpose.

　　The author is not liable for any loss arising from the use or inability to use this software.

---

## Installation

[**Download the latest version →**](https://github.com/dungeonlee/LibraeLens/releases/latest)

　　**Requirements**: macOS 13 Ventura or later, Apple Silicon (M series). Only the arm64 build is published — the file name carries `arm64`, and it **will not run on an Intel Mac**, so check your machine before downloading.

1. Download and drag `LibraeLens.app` into Applications.
2. If the first launch says "LibraeLens is damaged and can't be opened" — that is because the app is not signed with an Apple Developer certificate; the app itself is fine. Open Terminal and run once:
   ```bash
   xattr -cr /Applications/LibraeLens.app
   ```
   Then double-click again. (If it instead says the developer cannot be verified, go to System Settings → Privacy & Security and click "Open Anyway".)
3. On first run, enable LibraeLens under System Settings → Privacy & Security → **Full Disk Access**. Without it the app cannot read Desktop, Downloads or Documents.
