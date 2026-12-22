![Trefoil · A TeX and LaTeX engine written in Rust, illustrated by a turquoise and violet wireframe knot.](images/trefoil.png)

**Trefoil** is a TeX and LaTeX compiler written in Rust. Build PDFs **offline on macOS and Windows** with the fonts and packages bundled with the engine.

## Download Trefoil v0.1.0

<p align="center">
  <strong><a href="https://github.com/ChristosBouronikos/Trefoil-Downloads/releases/download/v0.1.0/trefoil-0.1.0-local-macos-arm64.tar.gz">Mac (Apple silicon)</a></strong> · <strong><a href="https://github.com/ChristosBouronikos/Trefoil-Downloads/releases/download/v0.1.0/trefoil-0.1.0-windows-x64.msi">Windows MSI</a></strong> · <strong><a href="https://github.com/ChristosBouronikos/Trefoil-Downloads/releases/download/v0.1.0/trefoil-0.1.0-windows-x64.zip">Windows ZIP</a></strong>
</p>

<p align="center">
  <a href="https://github.com/ChristosBouronikos/Trefoil-Downloads/releases/tag/v0.1.0">Notes &amp; checksums</a> · <a href="#compile-your-first-pdf">Try an example</a> · <a href="https://cbouronikos.com/posts/trefoil-engine.html">Why I built it</a>
</p>

> Windows requires x64. All builds are unsigned, and the Mac build is unnotarized. Review of redistribution rights for bundled packages and fonts is pending.

## Benchmarks

**182.1 ms for a 10-page article** on an Apple M2. Trefoil had the shortest median compile time of the five engines on this test. Tectonic led on the 108-page document and pdfLaTeX on the image-heavy report.

![Median time in milliseconds for a ten-page article. Trefoil 182.1, Tectonic 254.9, XeLaTeX 791.4, pdfLaTeX 871.3, LuaHBLaTeX 1,067.1.](images/article.png)

<details>
<summary><strong>Compare all five documents and see how we measured them</strong></summary>

Across five documents, **15 of 15 sampled pages** matched XeLaTeX pixel for pixel at 100 dpi. The tests measured command-line builds on 22 November 2026. Each run included startup, two passes, PDF output and SyncTeX.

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

[Explore the interactive benchmark charts](https://cbouronikos.com/trefoil/#performance)

</details>

## Compile your first PDF

Save [knot.tex](https://raw.githubusercontent.com/ChristosBouronikos/Trefoil-Downloads/main/examples/knot.tex) and open a terminal in its folder. After an MSI install, use a new PowerShell window. If Trefoil is on your PATH, run the following command.

```sh
trefoil --synctex knot.tex
```

<details>
<summary><strong>Using the Mac archive or Windows portable ZIP?</strong></summary>

Extract the archive and keep its contents together. Save `knot.tex` beside the `bin` folder. Open a terminal in the folder containing `knot.tex`.

**Mac · Terminal**

```sh
./bin/trefoil --synctex knot.tex
```

**Windows · PowerShell**

```powershell
.\bin\trefoil.exe --synctex knot.tex
```

</details>

Trefoil draws the knot with TikZ and typesets the equations below it. Open [knot.pdf](examples/knot.pdf) to see the result. SyncTeX lets your editor jump from the PDF back to the source.

<p align="center">
  <a href="examples/knot.pdf"><img src="images/trefoil-knot.webp" width="310" alt="Trefoil PDF output with a three-colour knot crossing itself three times and the parametric equations for x, y and z."></a>
</p>

Prefer an editor? [Torus for Mac](https://github.com/ChristosBouronikos/Torus-Downloads#download-torus-10) includes Trefoil and a PDF preview.

<details>
<summary><strong>Which LaTeX projects will compile?</strong></summary>

Trefoil uses XeLaTeX mode by default. It bundles common document classes, math packages and TikZ. Some projects require extra fonts or packages. Trefoil has no Lua runtime.

A separate compatibility run with an expanded package collection matched the reference output within the test tolerances on **64 of 64 XeLaTeX documents** and **6 of 13 pdfLaTeX documents**. The bundled core covers fewer packages. [Read about compatibility](https://cbouronikos.com/trefoil/#compatibility)

With `trefoil` on your PATH, use these commands.

| Project | Use |
| :--- | :--- |
| A paper with Unicode text and OpenType fonts | `trefoil paper.tex` uses XeLaTeX mode by default. |
| A document written for pdfLaTeX | `trefoil --program pdflatex paper.tex` selects pdfLaTeX mode. |
| A thesis with several chapters | `trefoil --synctex --log thesis.log thesis.tex` compiles the main file and saves diagnostics. |

</details>

[Report a compilation problem](https://github.com/ChristosBouronikos/Trefoil-Downloads/issues) with your version, operating system, engine mode and a minimal example.

Trefoil is proprietary software by [Christos Bouronikos](https://cbouronikos.com/). Third-party fonts and packages retain their respective licences.

---

<p align="center">
  <a href="mailto:cbouronikos@uth.gr"><img src="assets/email.svg" width="4%" height="20" align="absmiddle" alt="">&#8239;Email</a>&nbsp;
  <a href="https://www.linkedin.com/in/christosbouronikos"><img src="assets/linkedin.svg" width="4%" height="18" align="absmiddle" alt="">&#8239;LinkedIn</a>&nbsp;
  <a href="https://paypal.me/christosbouronikos"><img src="assets/paypal.svg" width="4%" height="20" align="absmiddle" alt="">&#8239;Support&#8239;my&#8239;work</a>
</p>
