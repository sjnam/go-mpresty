# go-mpresty

A web server that turns MetaPost, Graphviz and TikZ source written inside an
HTML page into SVG images. It is a Go port of
[mpresty](https://github.com/sjnam/mpresty), which used OpenResty and Lua.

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
- Rendered images are cached. Add `cache="no"` to an element to rebuild that
  image, or `?debug` to the page URL to rebuild them all.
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
make doc      # typeset the programs as PDFs (needs gweave and LuaTeX)
make tidy     # use instead of `go mod tidy`, which can empty go.mod
```

## License

Public domain, as the original.
