<p align="center">
  <a href="https://zineit.app"><img src="docs/assets/covers.jpg" alt="Sixteen of the front cover designs in MakeZines"></a>
</p>

<h1 align="center">MakeZines</h1>

<p align="center">
  Lay out a zine in your browser, print it at home, fold it and hand it to someone.
</p>

<p align="center">
  <a href="https://zineit.app"><img alt="Open MakeZines" src="https://img.shields.io/badge/Open%20MakeZines-zineit.app-F6D76B?style=for-the-badge&labelColor=1A1A1A"></a>
</p>

<p align="center">
  Free. No account. Your photographs never leave your device.<br>
  Made to support <a href="https://thisiswherewearefrom.com/"><b>This is where we're from</b></a>, a photography project about the places that shaped us.
</p>

<br>

<img src="docs/assets/editor.jpg" alt="The editor: photos on the left, a spread in the middle, layouts on the right and every page along the bottom">

## One sheet of paper is enough

<img src="docs/assets/sheet.png" width="46%" align="right" alt="Eight pages arranged on one side of A4, half of them upside down, ready to fold">

The smallest zine here is eight pages on one side of A4. MakeZines turns the pages the right way up for folding. You print the sheet, fold it, make one cut, and it becomes a book.

For something longer, choose a stapled booklet from A6 pocket size to A4, or a photobook up to 12 × 8 inches. There are 20 formats, and you can change size later without starting again.

[How to print, fold and bind](docs/PRINTING.md)

<br clear="all">

## Start with a design, then change everything

<img src="docs/assets/templates.jpg" alt="The template gallery, showing whole zines with the user's own photographs in them">

| | |
|---|---|
| **28 whole zines** | Photo essay, recipes, travel diary, poetry, mixtape, field guide, interviews, comic, exhibition catalogue, workshop zine and more. Every page is laid out and has a prompt telling you what to write. |
| **30 front covers, 16 back covers** | From a quiet centred title to seventies stripes, riso ink and photocopied punk. |
| **81 page designs** | Single photos, grids, contact sheets, film strips, quotes, chapters, profiles, lists, timelines and comic panels. |
| **32 quick layouts** | One click rearranges the photos already on the page. Your words stay. |
| **29 themes** | Change the type and colour of the whole zine at once. |
| **18 photo looks** | Black and white, photocopy, faded, warm and two-ink prints, plus light, contrast and colour. |

The gallery previews designs with your own photos. When you make a page you like, save it as a template and use it in the next zine.

## Keep several zines on the go

<img src="docs/assets/home.jpg" alt="The home screen with six zines in progress">

Open zines sit side by side in tabs, each with its own undo history. Copy a photo or a text block from one and paste it into another. Everything saves as you work, and the zines you close are waiting on the home screen.

Save any zine to a single `.makezines` file, photos included, to move it to another computer or keep it safe. You can also save all of them to one zip.

## Print it or send it

| Export | What you get |
|---|---|
| **One folded sheet** | A PDF with all eight pages placed for folding |
| **Booklet** | A PDF in printing order. Print both sides, fold, staple |
| **Single pages** | A PDF for a print shop, with bleed and crop marks if they ask for them |
| **Facing pages** | A PDF that reads like an open book on screen |
| **Flipbook** | One web page file that opens on any phone or computer, with no internet needed |
| **Images** | JPG or PNG, one per page |

PDFs are made from your original photos at 300 DPI. Before you print, a check lists empty frames, text you have not written yet and photos that are too small for the size you gave them.

<img src="docs/assets/flipbook.jpg" alt="An exported flipbook open at a spread">

## On a phone or a tablet

<img src="docs/assets/phone.jpg" alt="MakeZines on a phone: starting a zine, choosing a cover, editing a page and the tools panel">

The same app rearranges itself for iPhone, iPad, Android and desktop. Install it from the browser and it opens without a connection. Fonts are kept after the first time they load.

## Where your work lives

MakeZines is one HTML file. There is no server behind it, no sign-up and no tracking. Photos and zines are stored in your browser, on your device.

That also means nobody else has a copy. Clearing your browser's site data removes your zines, so save the ones you care about to a file. MakeZines reminds you once a week.

Files from ZineIt, the earlier name of this app, still open (`.bak` and `.zineit`).

<details>
<summary><b>Keyboard shortcuts</b></summary>

<br>

On a Mac, use Cmd in place of Ctrl.

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd> <kbd>S</kbd> | Save |
| <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>S</kbd> | Save to a file |
| <kbd>Ctrl</kbd> <kbd>Z</kbd> | Undo. Add <kbd>Shift</kbd> to redo |
| <kbd>Ctrl</kbd> <kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd> | Copy, cut and paste, also between zines |
| <kbd>Ctrl</kbd> <kbd>D</kbd> | Duplicate |
| Arrow keys | Nudge what is selected, or turn the page |
| <kbd>Shift</kbd> and drag | Move a photo inside its frame |
| <kbd>F</kbd> / <kbd>Shift</kbd> <kbd>F</kbd> | Fit or fill the frame |
| <kbd>P</kbd> | Preview |
| <kbd>\</kbd> | Hide or show the side panels |
| <kbd>?</kbd> | All shortcuts |

</details>

## For developers

There is no build step. Clone the repo and serve the folder.

```bash
git clone https://github.com/storitellah/zineit.git
cd zineit
python3 -m http.server 8080      # http://localhost:8080
```

Run the tests with Node. They load the real `index.html` and drive it.

```bash
cd tests && npm install && node run-tests.js
```

| Path | Contents |
|---|---|
| `index.html` | The whole app |
| `sw.js`, `install.js`, `manifest.webmanifest` | Offline use and installing |
| `tests/` | Test suite |
| `lightroom/` | [Lightroom Classic plug-in](docs/LIGHTROOM.md): send a selection to MakeZines with captions |
| `android/` | [Android app](docs/ANDROID-BUILD.md) wrapper |
| `docs/` | [Architecture](docs/ARCHITECTURE.md), [deployment](docs/DEPLOY.md) and [printing](docs/PRINTING.md) |

Pushing to `main` publishes the site. Changes are listed in the [changelog](CHANGELOG.md).

## Support and contact

MakeZines is made by [Storitellah](https://storitellah.com) in Nairobi. If it is useful to you, support the work on [Ko-fi](https://ko-fi.com/kiberastories) or [Patreon](https://www.patreon.com/c/kiberastories), and follow [@thisiswherewearefrom](https://instagram.com/thisiswherewearefrom).

Found a bug, or made a zine you want to show? Write to hello@storitellah.com.

<sub>The pictures in these screenshots are illustrations made for this page.</sub>
