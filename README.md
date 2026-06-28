# pdf-extract-md-figs

> Give [MarkItDown](https://github.com/microsoft/markitdown) an eye.
> 给 MarkItDown 补上一只「眼睛」。

MarkItDown turns a PDF into clean Markdown and saves you 60–80% of the tokens — but it **throws away every figure**. For a scientific paper, that's where the data lives (calibration curves, bar values, flow charts). The naive fix — feeding the whole PDF to a vision model — burns tokens on *every* image, including logos, ads, and TOC thumbnails you never wanted.

This skill splits the difference: **text stays cheap, figures stay on disk, and you only ever read the one figure you actually ask for.**

---

## What it produces

Running the splitter on `paper.pdf` gives you three cheap-to-read artifacts plus an on-disk figure library:

| Artifact | What it is |
|---|---|
| `paper.md` | Body text via MarkItDown (tables/lists/citations preserved). |
| `paper_figs/` | Every **real** figure saved as a PNG at native resolution — **never auto-read**. |
| `paper_figs/_misc/` | Junk (logos, ads, TOC thumbnails) shunted aside. |
| `paper_figs/MANIFEST.txt` | A few-line index: page · file · size · **Figure number**. |

### Core principle: never read a figure unless asked

Figures are pixels, and pixels are tokens. After running the script, an agent reads only the **Markdown** and the **MANIFEST** (both tiny), analyzes the text, and opens a figure **only** when you name one — *"看 Fig 3"* / *"read the calibration curve"* — resolving its filename from the manifest and opening **only that one**.

### How figures are classified (so you can trust the split)

Separation is by **caption presence, not size**. An image is a "real figure" only if its page contains a `Figure N.` / `Figure N:` caption. This is what keeps ads and TOC graphics — which sit on caption-less pages — out of the main folder. Pure size filtering can't do that (an ad can be 1028×1382). Vector figures with a caption but no embedded raster are auto-rendered as a full-page PNG fallback.

---

## Usage

```bash
pip install 'markitdown[all]' pymupdf            # once
python scripts/pdf2md_figs.py "/path/to/paper.pdf" -o OUTDIR
```

The script prints the manifest to stdout.

| Option | Default | Meaning |
|---|---|---|
| `-o DIR` | `<stem>_out/` | output directory |
| `--min-px N` | `120` | drop images smaller than N px (logo/icon filter); lower it if a small legit figure gets dropped |
| `--dpi N` | `200` | resolution when rasterizing a vector-figure page |

### Use it as a Claude Code skill

Drop this folder into `~/.claude/skills/`. Then upload a PDF and say *"用这个 skill"* (or just *"analyze this PDF"*). The agent runs the split, reads only text + manifest, and opens a figure only when you point at one.

---

## Known limits (stated honestly)

- **Headings** — MarkItDown flattens `#` / `##` to plain paragraphs (no layout model). Text is complete; hierarchy isn't marked.
- **Equations** — in-PDF equations come out garbled/split. For exact formulas, open the figure/page or the source.
- **Data inside figures** — calibration slopes, bar values etc. live in the images, absent from the Markdown — that's *why* they're extracted as PNGs to read on demand.
- **Header/footer cruft** — download watermarks and running heads can leak into the Markdown; ignore or strip when summarizing.

## Dependencies

`markitdown[all]` (text) · `pymupdf` (figures). The script is self-contained in [`scripts/pdf2md_figs.py`](scripts/pdf2md_figs.py).

## License

[MIT](LICENSE). Built on top of Microsoft's MarkItDown (also MIT).
