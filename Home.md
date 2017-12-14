Explanation
-----------

In the metadata block, specific set of classes can be defined to decorate `div` or `codeblock` elements by admonition generated from the `mdframed` LaTeX package

The metadata block add information using the `pandoc-latex-admonition` entry by a list of definitions:

~~~
pandoc-latex-admonition:
# order is important
  - color: firebrick
    classes: [admonition, danger]
  - color: gray
    classes: [admonition]
~~~

The metadata block above is used to add a `red` admonition to `div`s or `codeblock`s which have `admonition` and `danger` classes and a `gray` admonition to `div`s or `codeblock`s that have only a `admonition` class.

Each entry of `pandoc-latex-admonition` is a YAML dictionary containing:

* `classes`: the set of classes of the `div`s to which the transformation will be applied. This parameter is mandatory.
* `color`: the color name taken from the [X11 color collection](https://www.w3.org/TR/css3-color/#svg-color).
* `position`: the position of the admonition (`left` by default or `right`)
* `liwewidth` the line width (2 by default)
* `margin` the margin from the text (-4 by default. See <https://www.ctan.org/pkg/mdframed>)
* `innermargin` the innermargin from the text (5 by default. See <https://www.ctan.org/pkg/mdframed>)
* `localfootnotes` use local footnotes inside the admonition (`false` by default)

It's also possible to set an admonition on a specific `div` or `codeblock` element using these attributes:
* `latex-admonition-color`: the color name taken from the [X11 color collection](https://www.w3.org/TR/css3-color/#svg-color). This attribute is mandatory.
* `latex-admonition-position`: the position of the admonition (`left` by default or `right`)
* `latex-admonition-liwewidth` the line width (2 by default)
* `latex-admonition-margin` the margin from the text (-4 by default. See <http://ctan.mirrors.hoobly.com/macros/latex/contrib/mdframed/mdframed.pdf>)
* `latex-admonition-innermargin` the innermargin from the text (5 by default. See <http://ctan.mirrors.hoobly.com/macros/latex/contrib/mdframed/mdframed.pdf>)
* `latex-admonition-localfootnotes` use local footnotes inside the admonition (`false` by default)

For correct LaTeX output, figures (an image with nonempty alt text, occurring by itself in a paragraph) must be shifted after the `div`.

The following LaTeX packages are required:

* `mdframed`

Example
-------

Demonstration: Using [pandoc-latex-admonition-sample.txt] as input gives output file in [pdf]. You must have the [Markdown-mark.svg.png] image for correct testing.

[Markdown-mark.svg.png]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-admonition/images/Markdown-mark.svg.png
[pandoc-latex-admonition-sample.txt]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-admonition/images/pandoc-latex-admonition-sample.txt
[pdf]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-admonition/images/pandoc-latex-admonition-sample.pdf
