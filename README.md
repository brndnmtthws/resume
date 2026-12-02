# Brenden Matthews | Résumé

[View the PDF](resume.pdf). The source is [resume.tex](resume.tex).

## Build

Use a TeX distribution with LuaLaTeX, such as [MacTeX](https://www.tug.org/mactex/) or TeX Live. On Debian or Ubuntu:

```sh
sudo apt-get install texlive-luatex texlive-latex-extra lmodern
```

Run `just build` or compile directly:

```sh
lualatex --interaction=nonstopmode --halt-on-error resume.tex
```

The original template class and photo are retained in the repository but are not required to build the current résumé.
