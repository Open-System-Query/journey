# Journey documentation

This publication defines the Journey architecture, its requirements and its conformance model.

| Publication | Source |
| --- | --- |
| Core architecture specification | [`specification/journey-specification.tex`](specification/journey-specification.tex) |

Build the publication from its directory with `latexmk`:

```sh
latexmk -pdf journey-specification.tex
```

Generated PDFs are published outside `Source` in [`../../Docs`](../../Docs). Assets required to compile the document remain with the source.
