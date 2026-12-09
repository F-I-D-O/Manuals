# Introduction

- [Wikipedia](https://en.wikipedia.org/wiki/Quarto_(software))
- [Official Website](https://quarto.org)

Quarto is a software for scientific writing. Its format is based on jupyter notebooks and markdown, and its putpose is close the LaTeX, i.e., to provide scientific documentation. Unlike LaTeX, Quarto enables interactive documents, and the figure and table elements can be generated inline.

The Quarto files have the extension `.qmd`.

To compile quarto documents, use the `quarto render` command followed by the file name:
```bash
quarto render <file.qmd>
```

By default, Quarto will generate the output in the same directory as the source file, with the appropriate file extension based on the output format specified in the YAML header. The output format can be specified in the YAML header using the `format` key., the default is `html`.


# VS Code Integration

Quarto has an official VS Code extension that provides support for editing `.qmd` files, rendering documents, and previewing outputs. You can install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=quarto.quarto).

There are two ways how to rander the preview of a Quarto documents:

- **In-editor preview**: initiated by clicking the preview button
    - does not watch the changes, you need to click the button again after each change, similarly to TeX editors.
- **Live in-browser preview**: initiated by `quarto preview` command in the terminal, which watches for changes and updates the preview automatically.


# YAML Header
Each document can have a YAML header that specifies metadata and configuration options for the document. Mosst importantl fields are:

- `title`: the title of the document
- `format`: dictionary specifying the output format configuration. Each key represents a format (e.g., `html`, `pdf`), and its value is a dictionary of options for that format.

## Format Options
Some options are shared across formats, most notably:

- `toc`: true or false, indicating whether to include a table of contents in the output.


# Math
[Tutorial](https://quarto.org/docs/authoring/markdown-basics.html#equations)

Math can be wrapped in `$...$` for inline math or `$$...$$` for display math. Note that for inline math, the **`$` cannot have spaces surrounding it from inside** - in that case, it will not be recognized as math.


# Output Formats

## HTML

HTML is the default output format for Quarto documents. When rendering to HTML, Quarto generates 

- `<document name>.html`: the generated HTML file corresponding to the Quarto source file.
- `<document name>_files/`: a directory containing supporting files for the HTML output, such as images, CSS, and JavaScript files. Note that these files are necessary for the proper rendering of the HTML document and should be kept alongside the HTML file.