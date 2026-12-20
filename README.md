# go-mpresty

A web server that turns MetaPost, Graphviz and TikZ source written inside an
HTML page into SVG images, when the page is served.

## Why

Putting a geometric figure on a web page usually means a detour outside the
page: write the source, run `mpost`, `dot` or `latex`, convert the output to
an image format browsers understand, copy the file into the site, link it with
`<img>`, and do it all again after every change. mpresty takes the detour
away.

- **Write the figure where it goes.** The source sits in the HTML page, or in
  a file an `<img>` points at. There is no build step and no image file to
  keep in sync with its source: edit the source, reload the page, and the
  figure is redrawn.
- **Draw once, serve many times.** A rendered SVG is kept in `images/` under a
  name made from the command and a checksum of the source. Later requests
  find the file and serve it without running an engine, even after the server
  restarts. A changed source gets a new name, so a stale figure is never
  served.
- **No wasted work under load.** The figures of a page are rendered in
  parallel, and when several requests ask for the same new figure at once,
  the engine runs only once and they all share the result.

## Getting started

With Go, MetaPost, Graphviz, and LaTeX with TikZ and `dvisvgm` installed:

```bash
make run
```

Or with Docker, which brings the engines with it:

```bash
docker compose up -d --build
```

`--build` rebuilds the image from the current source; without it, Compose
reuses an image built earlier, which may lack newer engines.

Then visit <http://localhost:8080/tutorial.html>, or try your own source at
<http://localhost:8080/preview.html>.

Since Graphviz 14, `neato`, `fdp`, `sfdp`, `twopi` and `circo` need a separate
plugin package (`libgvplugin-neato-layout8` on Debian and Ubuntu).

## Writing a page

Put the source in a custom element, or point an `<img>` at a source file:

```html
<metapost width="200">
beginfig(1)
  draw fullcircle scaled 2cm;
endfig;
</metapost>

<img src="/source/dot.gv" cmd="neato" width="200">

<tikz width="200">
\begin{tikzpicture}
  \draw[->] (0,0) -- (1,1);
\end{tikzpicture}
</tikz>
```

| element | file extension | `cmd` (default first) |
| --- | --- | --- |
| `<metapost>` | `.mp` | `mpost`, `mpost-lua` |
| `<graphviz>` | `.gv` | `dot`, `neato`, `fdp`, `sfdp`, `twopi`, `circo`, `osage`, `patchwork` |
| `<tikz>` | `.tikz` | `latex`, `dvilualatex` |

- Source is passed to the engine exactly as written, so write `&`, not `&amp;`.
- TikZ source is placed in a LaTeX document that loads `tikz`. To load other
  packages, such as `pgfplots`, write `\usepackage` lines followed by
  `\begin{document}` ... `\end{document}`.
- Rendered images are reused as described above. Add `cache="no"` to an
  element to rebuild that image, or `?debug` to the page URL to rebuild them
  all. Do so after changing a file that a source `input`s, since only the
  source itself is checked for changes. Deleting `images/` is safe; its files
  are drawn again on demand.
- If a source fails to render, the engine log appears in place of the image.

Run `./mpresty -h` for the server's options.

## Security

`/preview.html` runs source submitted by visitors, and MetaPost can read any
file the server can. On Linux, mpresty uses Landlock to confine the engines to
the document root and the system and TeX directories. Where that is not
possible, it logs a warning at startup and runs them **unconfined**. This is
the case on macOS, and with `docker-compose.yml` under Docker Desktop for Mac.

## Development

The Go code is generated from [GWEB](https://github.com/sjnam/gweb) literate
programs. Edit the `.gw` files, not the `.go` files; they also explain the
design.

```bash
make tangle   # generate the Go files; do this first after cloning
make test     # run the tests
make doc      # typeset the programs as PDFs (needs gweave, LuaTeX and luamplib)
make tidy     # use instead of `go mod tidy`, which can empty go.mod
```

## License

Public domain.
