![Trefoil, a wireframe trefoil knot in turquoise and violet](images/trefoil.png)

# Trefoil · A LaTeX engine written in Rust

Trefoil turns a `.tex` project into a PDF on your own computer. It reads the macros, lays out each page, shapes the text, draws the figures and writes the PDF. The compiler runs offline with a bundled collection of LaTeX packages and fonts.

<p align="center">
  <a href="#get-trefoil"><strong>Get Trefoil</strong></a> &nbsp; · &nbsp;
  <a href="examples/knot.tex">Example source</a> &nbsp; · &nbsp;
  <a href="examples/knot.pdf">View PDF</a> &nbsp; · &nbsp;
  <a href="#benchmarks">Benchmarks</a> &nbsp; · &nbsp;
  <a href="https://cbouronikos.com/posts/trefoil-engine.html">Why I built it</a>
</p>

## A knot in one page

Follow the blue strand through all three crossings. The curve is a TikZ drawing, and the equations underneath describe the same knot in three dimensions. Trefoil typeset the entire page from [one LaTeX file](examples/knot.tex).

<p align="center">
  <a href="examples/knot.pdf"><img src="images/trefoil-knot.webp" width="510" alt="Trefoil knot with three crossings in navy, copper and teal, above its parametric equations for x, y and z"></a>
</p>

## Get Trefoil

**Use it today in [Torus 1.0](https://github.com/ChristosBouronikos/Torus-Downloads#download-torus-10).** The Mac editor and the iPad Simulator build include Trefoil. Open the [example source](https://raw.githubusercontent.com/ChristosBouronikos/Trefoil-Downloads/main/examples/knot.tex), save it as `knot.tex` and choose **Compile** in Torus.

**Standalone command line.** The first Apple silicon Mac and Windows x64 packages are in preparation. [Follow standalone releases](https://github.com/ChristosBouronikos/Trefoil-Downloads/releases) for binaries and SHA-256 checksums.

### Compile from the terminal

With `trefoil` on your PATH, run this in the folder containing the example.

```sh
trefoil --synctex knot.tex
```

Trefoil runs the passes needed to settle references and writes `knot.pdf` beside the source. The accompanying `knot.synctex.gz` lets an editor trace a position on the page back to a source line.

| For this project | Use |
| :--- | :--- |
| A paper with Unicode text and OpenType fonts | `trefoil paper.tex` uses XeLaTeX mode by default. |
| A document written for pdfLaTeX | `trefoil --program pdflatex paper.tex` selects pdfLaTeX mode. |
| A thesis with several chapters | `trefoil --synctex --log thesis.log thesis.tex` compiles the main file and saves diagnostics. |

## Benchmarks

Trefoil compiled a **10-page article in 182.1 ms** on an Apple M2. That was the shortest median time for that article across five engines. Tectonic led on the 108-page document, and pdfLaTeX led on the image-heavy report.

![Median time in milliseconds for a ten-page article. Trefoil 182.1, Tectonic 254.9, XeLaTeX 791.4, pdfLaTeX 871.3, LuaHBLaTeX 1,067.1.](images/article.png)

Across five documents, **15 of 15 sampled pages** matched XeLaTeX pixel for pixel at 100 dpi. The tests measured command-line builds on 22 November 2026. Each run included startup, two passes, PDF output and SyncTeX.

<details>
<summary><strong>Compare all five documents and see how we measured them</strong></summary>

Median elapsed time in milliseconds. **Bold** marks the shortest time for each document.

| Document | Trefoil | XeLaTeX | pdfLaTeX | LuaHBLaTeX | Tectonic |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Article · 10 pages | **182.1** | 791.4 | 871.3 | 1,067.1 | 254.9 |
| 14 OpenType fonts · 13 pages | **1,028.2** | 1,327.3 | — | 2,541.8 | — |
| Images · 32 pages | 2,395.3 | 63,790.5 | **2,105.8** | 2,755.8 | 62,354.6 |
| TikZ · 3 pages | 1,111.8 | 1,545.7 | 1,702.3 | 1,931.1 | **940.7** |
| Long document · 108 pages | 1,321.9 | 1,182.0 | 1,137.0 | 2,524.7 | **625.4** |

**Method.** Trefoil revision `d5e649d51`, Release build, 8-core Apple M2, 16 GB RAM, macOS 27.2.1. Each median covers 3–9 runs under low system load, with six runs per engine for the article. Each run started a fresh process with a warm OS file cache and no auxiliary files. The times include startup, two passes, PDF output and SyncTeX. We compared three rendered pages per document.

**What affected the results.** XeLaTeX times include PDF conversion with `xdvipdfmx`, which alone took 63.17 seconds on the image test. The font test requires `fontspec`, so we skipped pdfLaTeX. Tectonic lacked that package in its offline cache. Each engine used its own packages and compression defaults. Output varied across engines, and Trefoil produced larger PDFs than XeLaTeX on all five inputs.

</details>

[Explore the interactive benchmark charts](https://cbouronikos.com/trefoil/#performance)

## Will my project compile?

The core collection includes packages for equations, TikZ graphics and common document classes. A project can still depend on a particular font, package or external tool. Trefoil has no Lua runtime.

A separate compatibility run with an expanded package collection matched the reference output within the test tolerances on **64 of 64 XeLaTeX documents** and **6 of 13 pdfLaTeX documents**. The bundled core covers fewer packages. [Read about compatibility](https://cbouronikos.com/trefoil/#compatibility)

## Report a compilation problem

[Open an issue](https://github.com/ChristosBouronikos/Trefoil-Downloads/issues) with the version, operating system, engine mode and smallest example that shows the problem. Include the first error or point out the difference in the PDF.

Trefoil is proprietary software by [Christos Bouronikos](https://cbouronikos.com/). Third-party fonts and packages retain their respective licences.
