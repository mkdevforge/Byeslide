# Byeslide

Byeslide is a command-line tool that builds Reveal.js presentations. The source of a presentation is a folder of small files, called a deck. An AI agent can change one slide and edit only one file.

- Each slide is one HTML file in `slides/`.
- The words and speaker notes of each slide are in a Markdown file in `content/`.
- The design tokens are CSS custom properties in `theme.css`.
- `byeslide build` writes the deck to `dist/index.html`.

The documentation and the example decks are at https://byeslide.mkdevforge.com/.

## Create a deck

You need Node.js 22 or later and pnpm.

```sh
pnpm dlx byeslide init my-deck
cd my-deck
pnpm install
pnpm build
pnpm preview
```

`init` asks which starter deck to use. To skip the question, pass `--template`:

```sh
pnpm dlx byeslide init my-deck --template report
```

| Starter deck | Contents |
| --- | --- |
| `tour` (default) | Presents Byeslide itself. Each slide shows one technique, such as 3D, a chart, fragments, or video. |
| `report` | A quarterly review for the board of a made-up company. It has an executive summary, exhibits, risks, and decisions. |
| `lesson` | A science lesson for ages 10 to 12, "Why does the Moon have phases?". It has a live model, predictions, and an exit ticket. |

If `init` runs without a terminal, for example from an agent or a script, it does not ask. It uses `tour` and prints a message that says so. `byeslide templates` lists the starter decks.

Each starter deck has its own theme, pattern files, and content. The theme is an example. To make the deck your own, change `theme.css` and `styles.css`.

## Deck structure

```text
my-deck/
  deck.config.js    title, size, plugins
  theme.css         design tokens
  styles.css        layout classes
  content/          words and notes, one Markdown file per slide
  patterns/         example slides to copy
  slides/           one HTML file per slide
  assets/           fonts, images, video, scripts
  dist/             build output
```

File names set the slide order. `slides/01-title.html` comes before `slides/02-agenda.html`.

A content file holds the words and speaker notes of one slide. `content/01-title.md` goes with `slides/01-title.html`. A person who does not write HTML can edit the content file and ask an agent to update the slide file. A content file describes what the audience sees and hears, not how the slide looks.

Do not edit `dist/`. The next build replaces it.

## Write a slide

1. Write the words and speaker notes of the slide in `content/NN-name.md`.
2. Find the pattern file in `patterns/` that is closest to the slide.
3. Copy the pattern file to `slides/NN-name.html`.
4. Replace the content of the pattern with the content of the slide.
5. Change the structure only where the slide needs it.
6. Run `byeslide build`, `byeslide check`, and `byeslide screenshot`.

A slide file is an HTML fragment or a full HTML document. Most slide files are fragments. `build` puts each fragment in a Reveal.js `<section>` element.

Put speaker notes in `<aside class="notes">` in the slide file.

### Scripts in a slide file

A slide file can load a library and run its own setup script.

- `build` moves external scripts so that they run after Reveal.js starts.
- If many slide files load the same external script, `build` loads it one time.
- To run an external script one time for each slide file that loads it, add `data-byeslide-repeat` to the script tag.
- `build` keeps each inline script with its slide.

A setup script can get the slide that it came from:

- In a classic inline script, call `window.Byeslide.slideForScript(document.currentScript)`.
- In an inline module script, call `window.Byeslide.slideForScript(import.meta)` or read `import.meta.byeslideSlide`.

The `tour` starter deck has a Three.js slide and a Chart.js slide that use these calls.

## Commands

```sh
byeslide --version
byeslide version
byeslide init [dir] [--template tour|report|lesson] [--force]
byeslide templates
byeslide build [dir] [--out dist] [--no-clean]
byeslide preview [dir] [--host 127.0.0.1] [--port 4173] [--out dist]
byeslide check [dir] [--json] [--out dist] [--no-clean]
byeslide pdf [dir] [--output dist/<title>.pdf] [--out dist] [--no-clean]
byeslide screenshot [dir] [--slides 2,5-7] [--wait 1000] [--output dist/screenshots] [--out dist] [--no-clean]
byeslide bundle [dir] [--output dist/<title>.html] [--max-asset-mb 20] [--link-large-media] [--out dist] [--no-clean]
byeslide patterns [dir]
byeslide install-browsers [chromium]
```

| Command | What it does |
| --- | --- |
| `init` | Creates a deck from a starter deck. `--force` writes into a folder that is not empty. |
| `templates` | Lists the starter decks. |
| `build` | Writes the deck to `dist/index.html`, with a local copy of Reveal.js and the assets of the deck. |
| `preview` | Serves the deck. When a file changes, it builds the deck again and reloads the browser. |
| `check` | Opens the deck in Chromium and reports each slide with content that overflows the slide. |
| `pdf` | Writes the print view of the deck to a PDF file. |
| `screenshot` | Writes one PNG file per slide and a contact sheet, `sheet.png`, to `dist/screenshots/`. |
| `bundle` | Writes the whole deck into one HTML file that opens offline. |
| `patterns` | Lists the pattern files. |
| `install-browsers` | Installs the Chromium that `check`, `screenshot`, and `pdf` use. |
| `version` | Prints the Byeslide version. |

If `check`, `screenshot`, or `pdf` cannot find a browser, run this command:

```sh
byeslide install-browsers
```

### Preview

`preview` listens on `127.0.0.1:4173`. If the port is in use, `preview` tries the next ports and prints the URL that it uses. IPv6 hosts work. For example, `--host ::1` gives `http://[::1]:4173/index.html`.

The preview URL shows the deck as the audience sees it. These keys work in the deck:

| Key | What it does |
| --- | --- |
| `S` | Opens the Reveal.js speaker view, which shows the speaker notes. |
| `P` | In `preview`, writes `dist/deck.pdf`, the same file that `pnpm pdf` writes in a new deck. In a deck that `preview` does not serve, opens the print view and the print dialog of the browser. |
| `Esc` | In the print view, goes back to the deck. In a deck that `preview` does not serve, `P` also goes back. |

### Screenshots and PDF

The contact sheet shows every slide in one image. An agent can review the whole deck from that one file.

- `--slides` selects the slides to capture.
- `--wait` sets the time in milliseconds that each slide gets before the capture.

A screenshot shows the slide at its last fragment. Screenshots and PDF files show CSS animations at their end state.

The starter decks set `pdfSeparateFragments: false` in `deck.config.js`. With this setting, a PDF file has one page per slide and each page shows every fragment. Without it, Reveal.js makes one page for each fragment.

### Version of a built deck

A built deck has a `generator` meta tag, and `window.Byeslide.version` gives the version. Use them to find which Byeslide version built a hosted deck.

## Share a deck as one file

`byeslide bundle` builds the deck and writes it into one HTML file, the bundle. The default name is `dist/<title>.html`. A person can download the bundle, for example from Teams or SharePoint, and open it in a browser. The bundle works offline and needs no server. Animations, fragments, video, 3D scenes, charts, and the speaker view all work.

If people need the live deck, use `bundle`. If people need a document to print or annotate, use `pdf`. A PDF file opens anywhere, but it has no animation and no interaction.

The bundle contains these files:

- Stylesheets, fonts, and images, which includes `url()` in CSS and `srcset`.
- Scripts and ES modules with their imports. `bundle` puts the modules in an import map as `data:` URLs, so top-level await still works.
- Video and audio files up to the `--max-asset-mb` limit, which is 20 MB per file by default.
- Local iframes. `bundle` bundles each iframe page the same way and puts it in `srcdoc`. An iframe that points at `page.html#part` still opens at `#part`.
- The files in Reveal.js attributes such as `data-src`, `data-background-image`, and `data-background-video`.

If a video or audio file is larger than the limit, `bundle` stops and names the file. You can then do one of two things:

- Raise the limit with `--max-asset-mb`.
- Pass `--link-large-media`. The bundle then keeps a relative link to the file, and you send the file with the bundle.

Video makes the bundle large. Each megabyte of video adds about 1.33 MB to the bundle.

`bundle` cannot include two types of files, and it warns about each one:

- A file that a script loads while the deck runs, such as `fetch("assets/data.json")` or `new URL("./x.png", import.meta.url)`. The warning gives the file and the line.
- A file with a URL that starts with `http://`, `https://`, or `//`. This file still needs a network connection. `bundle` finds these URLs in HTML, CSS, and module imports.

`bundle` prints the size of the bundle and the largest files in it.

## Work on Byeslide

```sh
pnpm install
node src/cli.js --help
pnpm test
```

`node src/cli.js` runs the CLI from the source.

The starter decks are in `template/`:

- `template/tour`, `template/report`, and `template/lesson` are the three starter decks.
- `template/shared` has the files that every deck gets, such as `AGENTS.md`, the agent skills, and `package.json`.

`AGENTS.md` is a short guide for agents. `CLAUDE.md` imports it for Claude Code. `init` copies the shared files first and then the starter deck.

```sh
pnpm run build:template     # builds each starter deck into template/dist/<name>/, with an index page
pnpm run check:template     # checks each starter deck for overflow
node src/cli.js preview template/report
```
