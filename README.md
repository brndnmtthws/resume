# Brenden Matthews | Résumé

[View the PDF](resume.pdf). The [LaTeX source](resume.tex) uses a
[modified res class](resume.cls) and a [portrait](myface.jpg). If you use
this résumé as a template, replace the portrait with your own.

## Build

Use LuaLaTeX from TeX Live or MacTeX. With TeX Live's package manager,
the source requires these packages and their dependencies:

```sh
tlmgr install hyperref pgf enumitem fontawesome5 microtype fancyhdr
```

Run the included [just](https://github.com/casey/just) recipe from the
repository root:

```sh
just build
```

The same recipe can be run directly:

```sh
lualatex --interaction=nonstopmode --halt-on-error resume.tex
```
