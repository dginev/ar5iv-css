# Changelog

All notable changes to `ar5iv-css` are documented here. The format is
loosely based on [Keep a Changelog](https://keepachangelog.com/), and
the project follows [semantic versioning](https://semver.org/).

## Unreleased

## 0.9.19 — 2026-12-31

A patch release for figures of several panels.

### Fixed

- **A panel's image no longer covers the next panel**: a square or tall image that stands deeper in its panel (in a paragraph, a
  `\resizebox`, a box with a drawn label) was shown at its file's own size, over its neighbour or in a column of its own (arXiv
  2011.06276, figure 6). It is held to its panel now, as a wide image always was. Photographs in table cells and pages at phone
  width are unchanged.
- **The one image of a panel's own block fills the panel** (arXiv 2205.09766, figure 2).

## 0.9.18 — 2026-12-31

A patch release for text that was too small to read: sized code listings and `\tiny` tables.

### Fixed

- **Code listings with a size of their own are readable** (ar5iv issue 268): the author's size was taken from a line that is already
  small, so `\scriptsize` code came out at 7.84px; it is 11.2px now. Algorithms and their formulas follow the same rule. Listings
  without a size, line numbers and code inside a drawing keep their size.
- **No text of a table is smaller than 0.6rem** (ar5iv issue 163): `\tiny` cells, notes and captions were 8px and are 9.6px, in
  tables scaled by `\resizebox` too. A table that just filled the column may break some of its cells over two lines.

## 0.9.17 — 2026-12-31

A patch release for tables in formulas, ready for the markup of latexml-oxide 0.8.1.

### Fixed

- **Matrices and `cases` have TeX's column gap in Chrome**: the browser's own cell padding, 0.8em between two columns; it was 0.2rem,
  a third of the gap in the PDF.
- **A matrix or `cases` inside `split` or `aligned` keeps its column gap**: the zero gap of the outer table is its own cells' only.
- **The author's gaps and alignments are read from the classes and custom properties of latexml-oxide 0.8.1** (`ltx_nocolsep`,
  `ltx_align_*`, `--ltx-colsep`, `--ltx-rowsep`), which replace attributes MathML Core does not have. Pages made before are drawn as
  the attributes say, in Firefox with the spacing they had.
- **A framed part of a formula stays on its line in Chrome** (`\fcolorbox` in math); its symbols stood one above the other.

## 0.9.16 — 2026-12-30

A patch release for two markup changes of latexml-oxide 0.8.1: the spanning cell of a display in a note, and cancelled text.

### Fixed

- **A text row of a display in a footnote or caption runs across the display** on pages of latexml-oxide 0.8.1 too, where
  the spanning cell says so by class (`ltx_colspan`) and no longer by a `colspan` attribute HTML allows only on table cells.
- **`\cancel`, `\bcancel` and `\xcancel` in running text are diagonal strokes**, in the colour of `\CancelColor`, each line of
  a broken passage with its own; they were a level strike. Needs the classes of latexml-oxide 0.8.1.

## 0.9.15 — 2026-12-30

A patch release for figures and tables: the panels of a figure have the PDF's proportions, and tables set side by side
stand in a row where they fit.

### Fixed

- **Figures have the PDF's proportions**: panels, images and tables in a figure take the share of the line the paper gives them,
  a row stays a row, galleries wrap into balanced lines, and what cannot shrink scrolls in its own figure. Needs the markup of
  latexml-oxide 0.8.1; pages made before it are drawn as they were.
- **Images in a table in a figure stand side by side**, on one baseline, and no longer cover each other; a figure wider than the
  window scrolls instead of the page. Works on every page.
- **Tables side by side in a box stand in a row where they fit**: each table of the row has a cell (the markup of
  latexml-oxide 0.8.1), keeps its own width, and shares what the row has left as the paper's shares; tables that do not
  fit one line stand one above the other, whole, and only a table wider than its box scrolls. Pages made before are
  drawn as they were.
- **No empty band under a bold line in Firefox**: a bold text that ends with a line break had a heading's margins there, up to
  three lines of blank space. Chrome never drew them.

## 0.9.14 — 2026-12-26

A patch release for algorithms, margin notes and tab stops: the steps of an algorithm wrap at any width of the window, and
notes in the margin no longer cover each other.

### Fixed

- **The texts of a `{tabbing}` stand at their tab stops**, a line is not broken inside a field, and a tabbing wider than the
  window scrolls in its own box. Needs the markup of latexml-oxide 0.8.1.
- **Notes in the margin no longer cover each other** where the author set the mark and the text of a footnote apart
  (`\footnotetext`): they stack like all other margin notes, and none is placed past the edge of the window.
- **A rule across a numbered algorithm starts at its left edge**, not where the steps' text starts.
- **A long step of an algorithm wraps**, on a phone as on a wide screen, and goes on under its own start instead of
  running out of sight. A remark set flush right stands beside its own step or under it, no longer beside the next one
  or over the text. Lines of code still scroll. On a phone an algorithm has a row of its own beside other panels. How
  far a step is indented is stated by latexml-oxide 0.8.1; on older pages a step goes on beside the line numbers.
- **A ruled algorithm has the PDF's three lines**, all as wide as the text: over the caption, under it and at the end. It
  had five, and the lower ones were as short as the longest step.

## 0.9.13 — 2026-12-25

A patch release for phones, Firefox and figures: wide formulas scroll in their own box, small letters in formulas have their
size in Firefox, drawings there show all their labels, lines and thin rules, and images in a row keep their proportions.

### Fixed

- **A footnote closed with Escape no longer covers the next mark in Firefox**: its preview came back over the line, and a
  click on the mark behind it did nothing. A second click on a mark now closes the note in every browser.
- **A wide formula no longer makes the whole page scroll sideways on a phone**: it scrolls in its own box, and a wide
  algorithm in its float. A centred formula uses the window's whole width before it scrolls.
- **Images of unequal width in one row keep their relative sizes**, where the page states them as weights
  (`--ltx-panel-weight`): a narrow colour bar beside a plot is no longer drawn as wide as the plot.
- **Small letters in formulas have their size in Firefox too**: an index of an index, the indices in a small table or an
  algorithm, and the fractions in a drawing's labels were up to two thirds too large there, because Firefox shrinks no
  such letter below 8pt; labels ran out of their boxes. The parts of a fraction in running text, which were smaller
  than in Chrome, have the text's size again. An error marker keeps its smaller size there. An index that the author
  sets in display style stays as large as its letter.
- **Small images keep their size.** An image in a heading stands in its line, and one in a heading, a caption or a
  table's cell has the width the page states: an icon of a title no longer fills a phone, a table's icons are no longer
  drawn at their file's own size. An icon in a sub-figure's caption is not stretched to the panel's least width.
- **Text in a drawing's boxes stays in them**: a wrapped label of a TikZ node has TeX's width, so its lines break and
  stand in the middle of the box instead of running over its edge. Labels scaled by the author keep to one line.
- **The last line of a table's caption is no longer cut** where the author takes back the space below it (a negative
  `belowskip`): the float scrolls sideways, so it hid what stood below its edge.
- A drawing alone in a centred minipage stands in the middle; two on a line stay side by side.
- Text before the first line of an algorithm wraps, as in the PDF.
- A drawn line whose source states no width, such as the indent lines of many algorithms, is a hairline as in the PDF, not
  a bar as wide as a space.
- Icons scaled to the text (`\scalerel`) are as high as the text in every size and in drawings, images from PDF files
  too, and no longer stretch a table in Firefox, which kept their full width in its columns.
- The panels of a figure with text around it stand side by side, as in the PDF, not one above the other.
- **Rows of formulas in a figure break their lines in Firefox too**: figures of inference rules ran out of the page, some
  by thousands of pixels, because Firefox ends no line before a formula or box that does not break itself.
- **Labels and lines missing from drawings in Firefox are back**: a label set in a box of no width has a frame of no
  width, which SVG does not draw; whole grids and all the numbers in a tree's nodes were gone.
- A centred box of no width in a formula, a drawing or a rotated label no longer widens the page in Firefox (one page
  was 31,000 pixels wide, and drawings left the screen).
- Words around a line end in such a box no longer vanish off the page's left edge.
- **Thin rules are drawn in Firefox**: about half of TeX's 0.4pt rules were missing there, because a line thinner than a
  pixel is painted only where it covers the middle of one.
- An icon from a vector file stays in its line of text, as one from an image file does.
- A stack of lines in a label of no width is no longer twice as high in Firefox.
- A table row without text, kept for its rules or its colour, is a line high in a boxed table too, and in a formula.
- **The lone panel of a figure's row**: in a figure of several rows, a panel that stands alone in its row keeps the width
  it states among the others. The third of three equal panels was drawn twice as large as the two above it.

## 0.9.12 — 2026-12-24

A patch release for hand-made reference lists: use it instead of 0.9.11, which printed their numbers over the text.

### Fixed

- A label set in a zero-width box, such as the numbers of a hand-made reference list in plain TeX, stands before its
  text. In 0.9.11 it was printed over the text, and before that it was broken into lines of its own.

## 0.9.11 — 2026-12-24

A patch release for drawings, underlined text and tables in boxes: centred drawings stand in the middle, underlined and
struck-out text shows its line, and pages from the next latexml-oxide may write a table in a box as a real table.

### Fixed
- **A centred drawing in the text is centred**: a TikZ picture alone in a `center` environment stood at the left margin, or
  inside a line of a list item, because margins on the picture did not move the box around it. It now has a line of its own
  in the middle of the column, at the same size.
- **Underlined and struck-out text shows its line**: the lines of the `ulem` package (`\uline`, `\uwave`, `\sout` and the others)
  and `\overline` in text had no rule here, so struck-out words read as plain text.
- **A fraction in a drawing keeps TeX's size**: numerators and denominators in the labels of a TikZ picture were drawn at
  full size, as they are in running text, and ran over their boxes, arrows and neighbours.
- **An underlined formula shows its line**: `\underline{$0.541$}`, as tables mark their best results, drew no line, because a
  text decoration does not reach a formula.
- **A coloured rule keeps its colour**: `\textcolor{red}{\rule{2cm}{4pt}}`, as tables use for small bar charts, was painted
  in the colour of the page's own lines. Rules without a colour of their own look as before.
- **A table in a box is ready to be a real table**: the next latexml-oxide writes a table inside a frame, a minipage or a scaled
  box as `<table>`, and the box around it as `<div>` instead of `<span>`. These rules let the new form stand where the old one
  did: same lines, margins and centring, cells of a row on one baseline, heads as bold as their text. Pages already served
  look as before.

## 0.9.10 — 2026-12-23

A patch release for latexml-oxide 0.8.1's drawings and boxes: labels of trees and diagrams stand where TeX sets them,
scaled pictures and images in boxes keep their size, shape and place, and turned or mirrored symbols in formulas keep
their turn.

### Fixed
- **A one-line label in a drawing stands on its baseline**: a tree, TikZ or commutative-diagram label without a descender
  stood 3-5px too high, across its box's upper edge or on its arrow. On pages that state the label's depth
  (`--ltx-fo-depth`) the line now stands where TeX sets it. Labels of several lines are unchanged.
- **A label of many lines stays inside its box in a drawing**: the rows of a node's text carried the padding of table cells,
  so a node of eight lines ran over its frame. They are now a line apart, as in the PDF.
- **Labels in a drawing no longer wrap into the next box**: a tree or flow-chart node whose text is set with `align=` holds a
  small table, and its one-line cells wrapped because the screen font is wider than the PDF's. Such cells stay on one line,
  as TeX sets them; paragraph columns still wrap.
- **An image in a margin note or footnote is shown whole**: one wider than its note ran out of it, or was cut by the
  note's scroll box. It is now as wide as the note at most, and an open note grows to its image.
- **Small text in a fraction keeps its size**: `\frac{\mbox{\scriptsize …}}{…}` was drawn at the size of the formula, because
  a rule for every part of a fraction overrode the size the page states.
- **Matrix rows no longer touch**: a row of dots, digits or small letters ran into the row above it. Rows of a matrix,
  an `array`, `cases` or `aligned` keep the browser's own space above and below, close to TeX's.
- **Mirrored and upside-down text and symbols stay so**: a `\reflectbox`, a box turned by 180 degrees and a turned symbol in
  a formula were drawn unturned, so a mirrored → (a left arrow) read as a right arrow.
- **A turned or scaled box in a formula stands as TeX sets it**, on pages from latexml-oxide 0.8.1 on: `\rotatebox{45}{$\to$}`
  was drawn as →, not ↗. Such a box now turns by any angle and is centred on the size the page states, as in the bundled
  LaTeXML.css. Earlier pages keep the reset for angles other than quarter and half turns.
- **A scaled picture stands on its line and keeps its size in a formula**: on pages from latexml-oxide 0.8.1 on, which state
  how far a TikZ picture hangs below its line, a `\scalebox` around one in running text was lowered twice. In a formula
  such a picture was also shrunk and stood off the middle.
- **A figure's single image is as wide as its author asked**: where the page states the image's fraction of the line
  (latexml-oxide's `--ltx-panel-width`), an image set directly in a figure or table is drawn at that fraction, at most
  1.5 times its printed size, on screens wider than 40rem. It was drawn at its file's own size, within the shape caps.
- **Images in scaled boxes and narrow boxes keep their shape and place**:
  - *An image in a `\resizebox` or `\scalebox` is no longer stretched or squeezed.* Its width followed the column and its
    height the caps for tall figures, each alone, so a row of plots was drawn at half its width or twice its height. The
    height now follows the width.
  - *In a table cell such an image has TeX's size*, as an unscaled one has there; it was drawn as wide as the column and
    pushed the table off the page.
  - *An image in a `\parbox` or `minipage` inside a figure panel fills that box*; the panel's minimum image width made it
    run over the next panel.
- **Images and labels inside drawings**:
  - *A transparent image no longer hides the drawing under it.* Every image got a white background, which also covered
    the lines and images below it in a TikZ picture or a `picture` environment. In dark mode the white stays.
  - *A `\makebox[W]` label keeps its width*, so its text is centred or aligned in `W` as TeX sets it.
- **A keywords or classification label prints one colon, not "Keywords: :"**: the `::after` rule that added ": " after
  `.ltx_title_keywords` and `.ltx_title_classification` is gone. It assumed brucemiller/LaTeXML#2767 had dropped the
  separator, but #2767 moved it from the XSLT into the label macro (`\lx@keywords@name` is `Keywords:~`; amsart's is
  `Key words and phrases:~`), and a class binding sets its own (IEEEtran's "Index Terms"), so every page with keywords
  showed the colon twice (ar5iv 2003.04755).
- **arydshln's dashed borders show on all four sides** (latexml-oxide #1021): a dashed side keeps its rule's width and
  colour, and pages converted before that change keep their hairline dashed rule.
- **A FontAwesome icon shows one glyph, online or offline** (latexml-oxide OD #1249): latexml-oxide links Font
  Awesome's stylesheet and writes an icon's Unicode stand-in as `data-standin` on an element classed `ltx_standin`.
  `:where(.ltx_standin)::before` draws the stand-in at zero specificity, so Font Awesome's own `::before` wins once its
  stylesheet loads; offline, the stand-in shows. `:where([role="img"])` keeps such an icon from taking a paragraph
  indent.
- **enumitem's description `style=nextline` and `style=multiline` are laid out** (latexml-oxide issue 1210):
  latexml-oxide marks such a list `ltx_description_nextline` or `ltx_description_multiline`. The item text starts at
  the list's indent (3em, or the list's own `leftmargin=`); a nextline label wider than the indent takes its own line
  above the text; a multiline label wraps inside a column of at most half the list, its words whole. The same rules
  ship in latexml-oxide's bundled LaTeXML.css.
- **A `smallmatrix`, `{subarray}` and `\substack` set their rows close to TeX's in Chrome; Firefox keeps its own row
  gap** (latexml-oxide issue 1254): latexml-oxide marks the `<mtable>` of these scriptstyle arrays (and
  of mathtools' and physics' small matrices and AMS-TeX's `\Sb`) with `ltx_scriptstyle_array`; its cells take 0.15ex
  of vertical padding and `line-height: 1`, and a table nested in such a cell (a `pmatrix` in a `smallmatrix`) keeps
  its own row height. Measured in Chrome, a 2×2 `smallmatrix`'s rows stand 0.64 em apart (0.70 before; pdflatex
  0.64), a `\substack`'s 0.72 em (0.82; pdflatex 0.62); in Firefox 1.61 em (1.92) and 0.85 em (1.08). Mirrors
  latexml-oxide's bundled LaTeXML.css.
- **The page no longer scrolls sideways where the PDF keeps its content on the page**, in three places:
  - *A shared affiliation spans the author block.* When only the last author carries an affiliation, it is set across
    the whole author row, as the PDF centres it under all the names. It was placed from the last author's column on
    narrow screens, which pushed it past the right edge. Its box is now the author block, or on wide screens the
    document, where the margin-note stack keeps its own box.
  - *A framed image in a gallery cell stays in its cell* (`\fbox{\includegraphics…}` in a subfigure): the frame is capped
    at the cell, border inside, and the image is capped at the frame; it had kept the image's natural width.
  - *A long unbreakable run in a bibliography entry breaks at the column's edge* (a URL printed as plain text).
- **An image inside a figure panel's table or picture keeps its size** (ar5iv issue 57): the rules that make a
  subfigure's image fill its panel (`width: 100%; height: auto`, and a 7-20rem `min-width` by panel count) matched any
  image under the panel, so the small framed insets of a tabular, or an image in a picture's `foreignObject`, lost the
  width and height LaTeXML gave them and painted at their natural size, covering the rest of the figure. They now apply
  only to an image that is not inside a table cell or a `foreignObject`; a panel's own image fills its cell as before.
  The caps that fit an article's images to the column skip a picture's images too: on a phone they gave an inset its
  file's own size, or 95% of its label's; and a formula's image in a picture is not squeezed to the height of a letter.
- **Verbatim and listing lines that TeX breaks wrap instead of widening the page** (ar5iv issues 130 and 341):
  latexml-oxide marks a verbatim whose spaces TeX may break at (spverbatim, latex.ltx `\@vobeyspaces`)
  `ltx_verbatim_breakspaces`, and a listings `breaklines=true` listing `ltx_lst_breaklines`; its LaTeXML.css wraps
  both, but ar5iv.css kept them `pre`, so a long prompt or code line ran past the page and the page scrolled
  sideways. The two classes now wrap here too: a breakspaces verbatim at its spaces, a breaklines line at its spaces
  and else inside a word, with `!important` and one more class than the `pre` rules for arXiv's later theme layer.
- **A listing line's label no longer overprints its code**: an algorithm line's `Require:` or `Ensure:` label (and a
  long line number) was clipped to a fixed 1.3rem box and ran into the code after it; the box now grows with its label
  (`min-width` instead of `width`), as LaTeX widens an item label wider than `\labelwidth`. Numbered lines are unchanged.
- **A one-line label of a drawing stays on one line**: a TikZ node text without `text width` is an `\hbox`, which TeX
  never breaks, but the browser wrapped it at the TeX width of its box, because the page's font is wider than the PDF's,
  and the second line printed over the neighbouring label or frame. Paragraphs, table cells, minipages and parboxes in a
  node still wrap. A `\vphantom` in a label keeps its zero width, where the width rule for labels gave it the whole
  label's and pushed the text to the right.
- **An aligned paragraph in a drawing's node is aligned, and its lists and formulas are laid out**: the rule that gives a
  label's parts the label's width made a node paragraph shrink to its text, so `align=right` or `\centering` had no
  effect; in a `\parbox` it gave every part the whole width, which spread a formula's symbols apart and put a list's
  text beyond the frame. A paragraph now fills its node, and what it holds has its own width.
- **A scaled picture is not cut off**: a TikZ picture in a `\scalebox` or `\resizebox` was set to its box's width and cut at
  the box's TeX height, so a panel that widened the box lost the lower part of the drawing, and a small icon in a line
  of text its lower half. The box is now as high as the picture, so the caption stays below it, and never wider than
  the column.
- **A turned or scaled label in a drawing is turned or scaled**: the stylesheet switches LaTeXML's transforms off, which
  suits a table squeezed into a column, but a node's frame has the turned label's size, so a `\rotatebox{90}{…}` label
  ran sideways out of it. Inside a drawing the transform now stands; a table among a `tcolorbox`'s text is still reset.
- **A picture in a figure panel is never wider than the panel**: three plots in an `adjustbox` row kept their full width in
  cells a third of the column wide and covered one another. A picture wider than its panel now shrinks to it, labels
  included.
- **An image in math or in a paragraph shows at its own size.** Such an image was forced to one letter's width, from when
  they were mostly missing symbols: a photo beside a paragraph or a plot in an `array` rendered 16 px wide. It now has
  the width the page states, capped by the column. On a phone, a row of images in a formula or table wider than the
  screen scrolls in its own box instead of widening the page.
- **A box narrower than its content shows it whole** (`\makebox[0pt]{…}`, `\hbox to 0pt`): the content was wrapped to the
  box, one letter per line, and an image in it vanished. It now keeps its lines and sticks out on the side the box's
  alignment leaves open, as in TeX, with images and minipages capped by the column. Boxes that latexml-oxide marks
  `ltx_overflowing` get the same.
- **An icon scaled with `\scalerel` has the height of its line**: an image inside it, as `\scalerel*{\includegraphics…}{X}`,
  rendered at the file's own size.
- **Boxes stand where TeX puts them**:
  - *A wrapped table no longer covers the text beside it.* The rules for a wrapped figure (gutter, no 4rem top margin,
    full width on a phone, panels confined to the float) now hold for a wrapped table or listing too. A wrapped table is
    as wide as its cells need, a second wrapped float on the same side stacks below the first instead of squeezing the
    text, and subtables have no 4rem gaps between them.
  - *An image, table or TikZ picture alone in `flushright` stands at the right margin* (latexml-oxide issue 1134), and one
    under a figure's `\raggedleft` or `\raggedright` at that side; it was at the left margin, or centred in the figure.
  - *A minipage's or `\parbox`'s text is justified in a centred figure or `center`*, as LaTeX resets it in the box, unless
    the box has an alignment of its own; it took over the centring around it (arXiv 2203.07814).

## 0.9.9 — 2026-12-20

A patch release for latexml-oxide 0.8.1's footnotes: a note's mark opens the note as a native popover,
without script, and a note inside a note runs inline in it.

### Added
- **A footnote mark opens its note as a native popover.** latexml-oxide 0.8.1 puts a `<button popovertarget>` in a
  note's mark and `popover="auto"` on its content, with no script: a click, Enter or Space opens the note in a
  centred box, Esc or a click outside closes it and gives the focus back to the mark. The browser's `[popover]` box is
  reset in the `base` layer and the button reads as the mark; in the `fixes` layer the open note shows below 96rem and
  in captions and table cells, a click on a mark reaches its button through the tap target and the hover preview, and
  while Esc's returned focus shows on the mark its preview stays hidden, so a screen reader does not read the note
  again. Pages without the button are unchanged.

### Fixed
- **A note inside a note runs inline in it** (A&A's table notes): its text follows its mark in the hovered, focused,
  margin or open note, where it floated or stayed hidden.

## 0.9.8 — 2026-12-18

A patch release. A note's pop-up opens on keyboard focus as it does on hover, and the lead-in line shown since 0.9.7 is
set in the text font.

### Fixed
- **A footnote opens on keyboard focus** as it does on hover: tabbing onto a note's mark shows the note on small
  screens, in table cells and captions at wide widths, and for affiliation and author notes. The `:focus-within`
  rules in `a11y.css` sit in the `base` layer and lost to the `components` layer's `display: none`; the focus
  selectors now sit beside the `:hover`/`:active` ones. They take effect once latexml-oxide marks are focusable
  (`tabindex="0"`, from its footnote ARIA change).
- **An author's lead-in line is set in the text font**: the line shown since 0.9.7 ("With an appendix by") rendered in
  the browser's default serif, while the names use `--text-font-family`.

## 0.9.7 — 2026-12-18

A patch release for latexml-oxide's 0.8.1 output. An author's lead-in line ("With an appendix by") is shown, a
multi-line author block keeps its line breaks and an author's note starts its own line; a portrait figure fits a phone's
width, a `\makebox` row of panels stays one row, and images on one aligned line sit side by side; text nested in a
typewriter or sans-serif run keeps its family, an unnumbered algorithm line lines up with the code, `\underline` is
underlined, and a figure's child wider than the column stays in reach.

### Fixed
- **An author's lead-in line is shown** (ar5iv issue 297): a line such as "With an appendix by" or "based on research
  in collaboration with" is the next author's `before` (latexml-oxide 0.8.1), and the stylesheet hides every
  `.ltx_author_before` because it is otherwise the ", " / " and " separator the author grid replaces. latexml-oxide
  now marks such an author `ltx_author_leadin`; its lead-in is shown centred on a line of its own above the name, and
  the separators stay hidden.
- **An author's note starts its own line after an affiliation or other contact** (ar5iv issue 483, 2312.11805): only
  affiliation after affiliation (or ORCID) broke the line, so "Google" and the note "See Contributions and
  Acknowledgments section …" ran together. A note contact after any contact is now a block, as an affiliation is.
- **A `\makebox[\textwidth]` row of panels stays one row** (ar5iv issue 293, 2211.09760 Figs. 3 and 43-46): TeX never
  breaks an `\hbox`, but the box (`ltx_text ltx_inline-block` with `--ltx-box-width`) wrapped at its spaces, so a row
  of four panels set as 3+1. A box holding only pictures, graphics, minipages and parboxes now keeps its row and
  overflows to the right; a box holding text still wraps, since the screen font is wider than the PDF's.
- **Text nested in a typewriter or sans-serif run keeps its family** (2112.05682 Fig. 1): the serif default on every
  `.ltx_text` reset a nested run without a family class of its own, so a listing's spaces and the words of a string
  after its first run were set in Noto Serif, and the code's columns drifted. Such a run now inherits the family.
- **An unnumbered line of a numbered algorithm lines up with the numbered lines' code** (2405.03553 Algorithms 1 and
  2): a `\Statex` line or the text after a hidden `\End…` has no line-number tag, so its code started at the
  listing's left edge, about 1.9rem left of the other lines'. It is now padded by the tag's box, as the PDF aligns it.
- **A portrait figure fits a phone's width** (ar5iv issue 263, 1706.03762 Fig. 1): the portrait image's cap of
  `--main-width / 1.33` outranked the narrow screen's `max-width: 95%`, so the figure ran past a 375 px viewport's right
  edge. Under 52rem the narrower of the two applies.
- **`\underline{…}` in text is underlined** (2405.04517): latexml-oxide writes it as `ltx_underline`, which had no rule
  here, so a table whose caption says the second-best results are underlined showed no underline. The rule is
  LaTeXML.css's `text-decoration: underline`.
- **A multi-line author block keeps every line break** (ar5iv issue 7, 1907.09358): the rule hiding a personname's
  `<br>` after another `<br>` also hid breaks with text between them (a sibling combinator skips text), so every line
  after the first ran into one. The rule is removed; its witness, 0709.4011, has no breaks in its names any more.
- **Images on one line of a `center`, `flushleft` or `flushright` sit side by side** (latexml-oxide issue 1134):
  latexml-oxide now sets the inline boxes of one TeX line in an aligning environment as one aligned paragraph
  (`ltx_p` with `ltx_align_center`, `ltx_align_left` or `ltx_align_right`), as TeX's `\leavevmode` paragraph sets them.
  An image there is an inline block, so the line's images share one row, centred or flush as the environment says.
  The small-icon rule for images in a paragraph, which sizes them as letter-high glyphs, skipped only centred
  paragraphs; it now skips flush-aligned ones too, where it had shrunk a line of figures to 1rem icons.
- **A figure's child wider than the column stays in reach** (latexml-oxide issue 1135): the figure is a column flexbox
  with `align-items: center`, so a too-wide child (a wide tabular or a `verbatim` block without `\centering`) was
  centred past the left edge of the page, where no scrollbar reaches it. Under `align-items: safe center` it starts at
  the figure's left edge and overflows to the right, as TeX's overfull box does; a child that fits is centred as before.

## 0.9.6 — 2026-11-26

A patch release for latexml-oxide 0.8.0. A display in a table cell, `\parbox`, minipage or note draws no scrollbar:
its box grows to fit it, and an aligned display's rows line up there as they do outside. The title page's margin notes
stay beside the text on very wide screens, and a text-mode `\vphantom` has zero width, as in TeX.

### Fixed
- **A display in a `p{}` cell, `\parbox` or minipage lays out its rows as outside** (latexml-oxide #972): there the
  equation table is written as spans, and each row became an anonymous table of its own, so an `aligned` display's
  rows sat apart (or side by side), not aligned at `&`. Its row groups are row groups again, the `align` column gap is
  keyed on classes, and the display's cells keep their own padding inside a tabular. A row of one spanning cell
  (`\intertext`) is a block across the display, since CSS tables ignore `colspan` (it wrapped in the first column).
  In a note or a minipage the span table is the same block as in a cell (an `\intertext` there wrapped).
- **A display in a `p{}` cell, `\parbox`, minipage or note draws no scrollbar; its box grows to fit it** (latexml-oxide
  #972, #76): the display was a horizontal scroll box, which also scrolls vertically, and MathML tokens' text boxes reach
  past their ink (w3c/mathml-core#349), so a vertical scrollbar appeared with nothing to scroll (the issue's longtable
  cell) and a `\raisebox`-lowered term was cut off. The display is no scroll box now: a box holding one is at least the
  display's min-content width and its centring pads give way, so a display too wide for its cell widens the cell
  instead of scrolling inside it or overprinting the next one; a table that grows past the page scrolls as a whole. A
  footnote is not widened: the note scrolls a too-wide display, as it scrolls any wide content.
- **A text-mode `\vphantom` is zero-width, as in TeX**: it kept its argument's width as a hidden gap. A
  `.ltx_phantom.ltx_vphantom` box is now a strut, an inline-block of zero width with its argument's height and depth
  (`overflow: clip`, so the baseline stays and nothing scrolls). Needs latexml-oxide's `ltx_vphantom` class on the
  phantom; `\phantom` and `\hphantom` are unchanged.
- **The title page's margin notes stay beside the text on very wide screens** (2301.01331): an author's or the title's
  note was placed from the viewport's edge, so past a 116rem screen it drifted away from the text (26rem of gap at 2560px).
  It now takes the body's margin-note column (4rem from the text, 27rem wide) and keeps the 1rem edge gap only where
  the margin is too narrow for that column.

## 0.9.5 — 2026-11-17

A patch release for latexml-oxide's frontmatter. Author notes live in one side-margin stack on wide screens — the
title's notes, the lifted publication metadata and every marked author note, each under the one before — and on narrow
screens each mark pops up its own note. Hover handles draw ⓘ instead of a footnote glyph, and a shared note's every mark
highlights it.

### Fixed
- **The title notes' hover handle draws ⓘ, not a footnote mark** (#67; latexml-oxide OD #1069): a CSS-drawn `†` beside
  a printed `†` was a second, false mark.
- **A one-author marked note shows its mark and goes to the margin, as a shared note does** (#68).
- **On narrow screens a marked author note is its mark's pop-up** (#69): the mark stays on the name, and hovering or
  tapping it shows the note, headed by its mark; affiliations stay under the name.
- **The title's notes join the side margin on wide screens** (#70): one margin stack for the title page, so a title note
  never covers an author's; a one-author unmarked note sits under its name.
- **Each mark of a shared author note pops up its own hidden copy on narrow screens** (#71; latexml-oxide OD #1052).
- **The publication metadata in the margin joins the margin stack** (#72): an author's note no longer covers a preprint
  number or conference line (arXiv 1607.07280).
- **A shared note's other marks highlight its margin note on wide screens** (#73; latexml-oxide OD #1075): each copy is
  laid over its note through a per-note CSS anchor the converter writes; inert without it.

### Added
- **`tools/margin-overlap.mjs`** (`npm run test:margins -- page.html …`, #74): fails on any two intersecting side-margin
  boxes of the wide layout at 1536/1800/2400 px.

## 0.9.4 — 2026-11-16

A patch release for latexml-oxide's author blocks. A note several authors share prints once, in the margin, with
its mark on every name it belongs to, and margin notes no longer overlap. Every mark the PDF prints on a name shows
on it, in order, parted by a superscript comma; a letter or digit (an affiliation label) links no other author's
note; a name with marks keeps its column; and an author note with no known mark shows no invented dagger.

### Fixed
- **A note several authors share prints once, and margin notes never overlap.** latexml-oxide now
  prints a shared author note (an authblk `\affil[*]`, a legend line's `*`, a `\thanks` repeated by
  `\footnotemark`) once, at its first author (`.ltx_note_shared`), and as a mark linked to it at
  each other author, every marked note right after its name in `.ltx_annotated_personname`.
  - A shared note shows its mark on every name and at its head, and sits in the side margin.
  - A marked note of one author sits on a row under the name, as affiliations do, with no mark.
  - An unmarked note (`.ltx_note_unmarked`) shows no mark: no glyph is known for it (IEEEtran's
    `\thanks` prints none: 1510.02728's Asilomar/NSF note; an unbound class's or a document's own
    `\maketitle` prints one latexml-oxide cannot know, so it no longer shows a dagger it invented,
    1807.01940). Its text follows its author's lines, in the margin on wide screens; a picture note
    stays on the name's column.
  - On wide screens the margin notes stack, each placed under the one before (CSS anchor
    positioning), so a tall note no longer runs over the next (1706.03762's "Equal contribution"
    notes did, through the fixed 10rem slots, which are gone). On phones, and in a browser without
    anchor positioning, a shared note stays under its first author and an unmarked one follows its
    author's lines, start-aligned as a note.
  - A name with notes is set as text, so a mark follows its last word wherever it wraps; an author
    block with a note under a name aligns its names on one baseline, as the PDF's top-aligned
    author tabulars do.
  Pages from older latexml-oxide releases, whose author notes all follow the name's wrapper, show
  them in the margin with no mark, as 0.9.3 did. Measured in Chrome
  and Firefox at 1800 and 375 px on 1510.02728, 2606.00446, 2407.07614, 2606.00397 and 1706.03762.
- **Every mark printed on a name shows on it, in the printed order.** latexml-oxide now keeps a
  name alone in its personname and every mark the PDF prints on it in a note after it, so
  `.ltx_annotated_personname` holds the name and then each mark: a mark-only note
  (`.ltx_role_footnotemark`: an affiliation letter, a `\footnotemark` no note answers) shows its
  mark, linked when its mark names a note of the block (0801.1438's "Kardoš", `a`, `*`, as the PDF
  prints it; it read "Kardoš* a").
  - A note's body under the name floats, full width, so a mark after it stays on the name's line.
  - Consecutive marks are parted by a superscript comma ("1,2", not "12"), as authors type them.
  - A name with marks keeps an un-noted name's column bounds, so a block of marked names keeps its
    columns (2602.18802's twelve names with affiliation numbers had squeezed into ten narrow ones).
  Measured in Chrome at 1800 and 375 px on 0801.1438, 2606.00446, 2407.07614, 1911.13299 and
  1706.03762.
- **A letter or digit on a name links no other author's note.** latexml-oxide links a mark-only
  note (`.ltx_role_footnotemark`) only when its mark is a symbol (`*`, `†`, …) or a LaTeXML
  `\footnotemark` leftover: an affiliation `1`, `a` or `α` is a plain glyph and no longer turns
  another author's own note `1` or `a` into a shared margin note. No rule changes here; the
  comment says so.

## 0.9.3 — 2026-11-16

A patch release mirroring latexml-oxide's CSS for its 0.8.0 release. Box widths, heights and depths become the
custom properties latexml-oxide now writes (`--ltx-box-width`, `--ltx-box-height`, `--ltx-box-depth`), and a skip
between paragraphs keeps its gap (`--ltx-skip-before`). Citations no longer break inside their brackets, numbered
one-row equations centre with their tag, verbatim and `breaklines` listings reflow on phones, and subfigure
captions, reference lists in `{quotation}`, aligned columns and `\thanks` notes render as in the PDF.

### Fixed
- **Every box's width is the custom property `--ltx-box-width`.** latexml-oxide now writes a
  minipage's, `\parbox`'s, `\makebox`'s, `p{}` cell's, transformed box's or wrapfigure's width as
  `style="--ltx-box-width:<w>"` instead of `style="width:<w>"`, and a section set inside a minipage
  or `\parbox` (lifted out as a real section carrying the box's class) keeps the box's width the
  same way, capped at its container like a minipage. An un-layered `!important` rule of zero specificity applies it at the inline style's
  rank, so every layered ar5iv rule ranks under it as before, every `!important` one over it, and a
  `width:` in the box's own style (varwidth's `max-content`) still wins: pages render as before
  (on 63 arXiv pages, every element's box identical in Chrome at 1280 and 375 px and in Firefox at
  1280 px; in Firefox at 375 px six glyph boxes on one page are 2 px shorter, nothing moved). Override one box with `.sel { --ltx-box-width: <w> !important }` or
  `.sel { width: <w> !important }`, reuse the value (`width: min(var(--ltx-box-width), 100%)
  !important`), or switch every box width off with
  `:where([style*="--ltx-box-width:"]) { --ltx-box-width: initial !important }`. The widths now
  need this rule: a page rendered without ar5iv.css or LaTeXML.css loses them.
- **A box's height and depth are `--ltx-box-height` and `--ltx-box-depth`.** latexml-oxide now writes
  a `\raisebox{y}[h][d]`'s or a rotated or scaled box's `height:<h+d>;vertical-align:<-d>` as TeX's
  own values, `--ltx-box-height:<h>;--ltx-box-depth:<d>`. Three un-layered rules beside the width's
  derive `height:` (h, or h+d) and `vertical-align:` (-d) at the inline style's rank, each off where
  the box's own style sets that property (a `\raisebox` shift's `bottom:`, an author's `height:`);
  on the 52 arXiv pages whose HTML moved, every element's box is identical in Chrome and Firefox at
  1280 and 375 px. Switch every box height off with
  `:where([style*="--ltx-box-height:"]) { --ltx-box-height: initial !important }`, or every depth
  with `--ltx-box-depth: 0pt` the same way.
- **A numeric citation keeps its brackets on its line in Safari.** WebKit has no `text-justify`,
  so a cite's refs stay inline-blocks there, and a line could break right after `[` or before `]`
  (#53). latexml-oxide marks a citation that shows only numbers or labels with `ltx_cite_numeric`
  (latexml-oxide#857); its refs stay inline, so the brackets stay glued. The trade-off: a numeric
  ref whose label has spaces (`\bibitem[Smith et al.(2000)]` under a plain `\cite`, arXiv 2003.13016)
  may be spread by justification in WebKit. Measured with the WebKit path forced in Chrome at 320 px
  (arXiv 1503.03017, 2504.12515, 2311.09782): 20 bracket splits → 2, a textual cite
  (`Wang et al. [98]`) and an author-year one (`Williams et al. (2019)`). Chrome and Firefox render
  unchanged.
- **Flush itemize bullets stay inside their container.** `itemize[leftmargin=*]`
  (`.ltx_itemize.ltx_leftmargin_flush`) zeroed the padding its hanging tag relies on, so bullets
  sat 2.5rem outside the text edge, and off-screen with clipped text on phones (arXiv 2610.06709).
  Bullets now land on the edge, as `leftmargin=*` does in LaTeX. Enumerate and description lists
  are unchanged.
- **`\thanks` notes in one creator no longer overprint in the wide margin.** Stacking counted only
  preceding creators, so several notes in one creator all landed in the same slot (one person with
  several `\thanks`, or `\author{A\thanks{} \qquad B\thanks{}}`; arXiv 2610.06709).
- **An aligned left column meets its relation in Chrome.** MathML Core dropped `columnalign`,
  and Chrome set a `columnalign="right"` cell flush left, so in `aligned` (inline, or inside
  `gather*`) the gap before `=` varied by row. `math mtd[columnalign]` now sets
  `justify-items`, and an `aligned`/`split` table (`columnspacing="0pt"`) drops the 0.1rem cell
  padding, so the columns meet at the relation. Both mirror latexml-oxide's LaTeXML.css (its
  issues 809, 755, 756). Chrome 155 on the issue-809 example, gap before `=` per row: 30.0,
  27.7, 26.2, 11.0 px before; 4.4, 4.4, 4.4, 7.8 px after (4.4 px = TeX's thick space; the
  fourth row's left column is a fraction).
- **Copying a numbered listing leaves its line numbers out.** `.ltx_listing
  .ltx_tag_listingline` is `user-select: none`: a select-all of a `numbers=left` lstlisting
  copied `1 for i in x: 2 print(i)`, now `for i in x: print(i)` (Chrome, 1280 px). Mirrors
  LaTeXML `95a77fc0` (#2850) via latexml-oxide PR #844. LaTeXML's other change there
  (`ee4b3640`, dark-mode colours on `body`, not `:root`) needs no mirror: ar5iv's `body`
  already carries the theme's colours.
- **A display of several text runs stays on one line.** A display equation's content cell
  (`td.ltx_eqn_cell.ltx_align_*`, no `ltx_td`) now gets the table-cell `white-space: nowrap`
  with its `ltx_wrap` opt-out, so `\[\text{The solution}\quad\text{is not valid}\]` no
  longer breaks between its runs (cell 58 → 34 px, two lines → one, Chrome at 1280 and
  375 px). Mirrors latexml-oxide #527 (PR #571).
- **fancyvrb `Verbatim` keeps its indentation and blank lines.** `.ltx_verbatim` (not inline
  `code`) is `white-space: pre`, and each fancyvrb line span is one block row with a line's
  height: `    return  0;` keeps its four-space indent and double space (was `return 0;`),
  a blank source line is 24 px (was 0), likewise inside a `frame=single` box. Inline `\verb`
  still wraps, and an fvextra `breaklines` line keeps wrapping (`.ltx_verbatim .ltx_parbox`
  is `normal`). Mirrors latexml-oxide #431 (PR #481).
- **The ORCID iD logo is a text-height glyph.** `.ltx_orcidlogo` is 1em square, set
  slightly below the baseline: LaTeXML's 1.7em badge (orcidlink `\orcidlink`) measured
  27.2 px on 16 px text, now 16 px. Mirrors latexml-oxide PR #737 (arXiv/html_feedback#6571).
- **A capped image in a minipage keeps its aspect ratio.** `.ltx_minipage > .ltx_graphics`
  adds `height: auto` to its `max-width: 100%`: a square image wider than its minipage
  (`ltx_img_square`, which sets no `height: auto` above 52rem) rendered 138 × 215 px
  (ratio 0.642) at 1280 px, now 138 × 138. Mirrors latexml-oxide PR #711
  (brucemiller/LaTeXML#2392).
- **An fvextra `breaklines` Verbatim reflows on a phone.** Each fancyvrb line, and the box
  `xleftmargin`/`xrightmargin` wrap it in (arXiv 2605.01024), is capped at its box and a
  `breaklines` line is a flex row whose `\parbox` shrinks to it, so at 375 px a
  `frame=single,breaklines` box no longer scrolls (scrollWidth 468 → 341 = clientWidth) and an
  unframed one no longer widens the page (476 → 375 px); the frame is a block, as a display.
  Its paragraph adds no blank row (a one-row line 48 → 24 px at 1280 px). Inline `\verb` keeps
  its spaces and breaks an unbroken run rather than widen the page (620 → 375 px). Mirrors
  latexml-oxide #702 (PR #718's rule capped nothing: the line carries an inline `width`).
- **A numbered, indented `breaklines` line reflows too, and every breaklines line keeps its
  spaces.** With ids an `ltx_text` wraps such a line's indent boxes and `\parbox`; it is now
  `display: contents`, so the parbox still shrinks in the line's flex row (375 px: a
  `numbers=left,frame=single` box's scrollWidth 464 → 341 = clientWidth, an unframed one's
  page 476 → 375 px). The line's paragraph is `pre-wrap`: it wraps and keeps the source's
  spaces (`        return   x` rendered `return x`), with no blank rows. Mirrors
  latexml-oxide #702.
  The `xleftmargin` wrapper is a flex row: its margin arrives as an em space (U+2003), kept
  beside the line rather than on a line box of its own.
- **A long identifier in a `breaklines` line breaks rather than widen a phone page.** The
  breaklines paragraph is `overflow-wrap: anywhere` (the shrink-to-fit paragraph needs
  `anywhere`, not `break-word`, to lower its min-content): a 35-character identifier pushed
  a 375 px page to 393 px, now 375. Desktop widths still break at spaces. An ar5iv addition
  beyond the latexml-oxide mirror.
- **Consecutive display equations are not spread apart under MathJax** (latexml-oxide issue 475).
  MathJax's display container carries a 1em margin, which inside the equation table cannot
  collapse with the table's own margin; it is zeroed there (MathJax 2.1 in Chrome: 54 px
  between two displays, 20 px natively, now 22 px).
- **A numbered one-row equation is centred in the full line, its tag beside it** (latexml-oxide
  issue 810). The 3em tag column centred the formula in the line less its tag (12 px left of
  centre for `(1)`, 74 px for a long `\tag`); a one-row centred equation is now a grid whose tag
  sits over the pad on its side with a 1em quad, so the formula moves only as far as its tag needs
  (tex.web §1202). A `p{}` cell's equation keeps to the column's width; multi-row tables are unchanged.
- **Subfigure panels captioned above align on their captions** (ar5iv-css#31). Flex
  subfigures were always bottom-aligned, which suits captions below. A panel whose caption
  comes first (the norm for subtables) now aligns to the top, so the captions share one
  line. On latexml-oxide main output (8060573111), the spread of caption tops within a row
  went 44 → 0 px (2510.22681v1 Table 1), 18–44 → 0 px (2111.00396 Tables 2–3, 5–6, 7–8),
  24 → 0 px (1712.01103 at 768 px; 2407.16893 Table 1 at 375 px) in Chromium, and likewise
  to 0 in Firefox and WebKit. Panels captioned below are unchanged. As with captions below,
  captions of different line counts now offset the bodies instead of the captions.
- **A reference list set in `{quotation}` reads as a reference list** (ar5iv-css#13). The JENAM
  2005 template's `\beginrefer` opens References with `\begin{quotation}\mbox{}\par`, and each
  `\refer` entry is an `\indent`-ed paragraph with a negative `\parindent`; it rendered as an
  italic pull-quote with a quote mark and a 2em first-line indent. A section-level quote led by
  that empty `\mbox{}\par` paragraph, then two or more entries and nothing else, is now upright,
  unruled and flush, each entry hung by 2.5em, 0.75em apart. Both latexml-oxide output (entries
  as `\indent`-ed paragraphs; main 8060573111 on astro-ph/0508157, 0507693, 0509231, 0509896,
  0510337, 0510538) and the served Perl LaTeXML page (bare paragraphs) match, in Chromium,
  Firefox and WebKit. Quotes without the empty lead, `\indent`-ed or not, are untouched. In
  print, the list may break across pages.
- **A citation no longer breaks right after `[` or right before `]`** (ar5iv-css#53), in
  Chromium and Firefox. `.ltx_cite > .ltx_ref` was an inline-block, and an atomic inline is a
  soft-wrap opportunity on both sides, so lines broke as `[` / `39]`. It is now an ordinary
  inline with `text-justify: none`, so lines break at the `; `/`, ` between cites while
  justification still leaves an author-year ref (`[Carron et al., 2023]`) unspread, which is what
  the inline-block was for. On latexml-oxide main output (8060573111, 12 papers), cites split at
  a bracket: Chromium 323 → 3 at 375 px and 222 → 1 at 1280 px, Firefox 490 → 0 and 370 → 0;
  refs spread by justification stay 0 of 1,908. The Chromium leftovers open with inline math,
  whose `<math>` is atomic. WebKit 26 has no `text-justify` and would spread such refs by up to
  2.35x on a phone, so `@supports not (text-justify: none)` keeps the inline-block there, and
  WebKit renders as before. Trade-off: older Perl LaTeXML output that leaves a space inside an
  unresolved key (`durfee:97 ;`, arXiv cs/0001008, 1810.10704) now shows it in Chromium and
  Firefox; latexml-oxide emits no such space.
- **A `\bigskip`, `\medskip` or `\vspace` between two paragraphs shows its gap.** latexml-oxide
  keeps the glue on the second paragraph as `--ltx-skip-before` (its OXIDIZED_DESIGN_DIVERGENCES
  #1050); `.ltx_para[style*="--ltx-skip-before:"]` adds it to the paragraph gap as `padding-top`
  (40 px for a 12pt `\bigskip` at 16 px, against 24 px before; Chrome and Firefox).

## 0.9.2 — 2026-11-05

A small patch release mirroring latexml-oxide perfect-kernel CSS: rules for
classes the engine now emits (its batches 56ej, 59o, 60i, 61p).

### Fixed
- **Trivlist proofs and doc.sty entries render flush, their label run in.** latexml-oxide
  now keeps a raw `\trivlist\item[label]` as a list (`ul.ltx_trivlist`; previously the label
  and the list were lost — e.g. `\trivlist\item[Proof.]` in 17 of 3,003 2605 papers). latex.ltx
  sets a trivlist's `\leftmargin` and `\labelwidth` to 0, so it is indented at no depth (doc.sty
  nests them twenty deep) and its first paragraph runs in after the label ("Proof. The …").
- **A letter's sender and addressee lay out as address blocks**, not centred author cards
  (`.ltx_role_sender`, `.ltx_role_addressee`; g-brief and similar letter classes).
- **`\makebox[w][s]` spread text is justified**: `.ltx_align_justified`, the schema-valid
  name latexml-oxide emits, aliases `.ltx_align_justify`.
- **Glossary sub-entries are indented by level** (`.ltx_glossary_level_1`/`_2`, glossaries'
  `\subglossentry`).

## 0.9.1 — 2026-08-23

A fix-focused patch release: frontmatter layout (shared affiliations,
ORCID iD badges, `\thanks` margin notes), algorithm & code-listing
layout (nowrap, indentation, scrollbars, `\hfill` leaders), and
containment of minipages, wrapped floats, and display math on narrow
viewports. Many entries are mirrors of latexml-oxide surpass-Perl CSS deltas (each fixes a rendering
gap shared with vanilla LaTeXML.css). Tracked here so a future re-sync
does not silently drop them; the engine side carries the matching
`OXIDIZED_DESIGN` divergence and a guard test.

### Fixed
- **A single affiliation shared by all authors renders once, below the author row.**
  latexml-oxide (OXIDIZED_DESIGN #159) normalizes a shared affiliation (LLNCS `\institute`
  with no per-author `\inst`) into one trailing name-less `.ltx_creator` instead of stranding
  it under the first author. This mirror breaks that trailing name-less creator out to full
  width, centered, below the authors — order-independent (so it carries a trailing shared
  `\email` along), unlike the pre-existing `:last-child .ltx_role_affiliation` rule which
  misses when an email follows the affiliation. Witness arXiv 2402.19043 (WDM, 5 authors).
- **acmart affiliation sub-entries no longer show a stray space before the comma.** The
  `.ltx_affiliation_institution/department/country` parts carried `margin-inline: 0.25rem`,
  whose right margin put a gap before the separator comma ("Basis Research Institute ,").
  latexml-oxide now joins the parts with a `, ` separator (OXIDIZED_DESIGN #158), so that
  margin is redundant and dropped; `white-space: nowrap` (keeping a part from breaking
  mid-phrase) is retained. Witness arXiv 2605.03143.
- **Author `\thanks` funding/pubnote renders as a side-margin note, not an affiliation.**
  A title/author `\thanks` (funding, grants, prior-presentation, corresponding-author) is
  document-level footnote metadata that the engine now emits as `<ltx:note role="thanks">`
  carrying `ltx_role_thanks` + `ltx_thanks_{funding,correspondence,contribution,address,note}`
  hooks. It shares the `.ltx_pubnotes_meta` responsive theme: an always-on block below the
  authors at narrow, and at ≥96rem a right-margin note (absolute-anchored to `.ltx_authors`,
  pushed out with the same `(100vw − --main-width)/2` calc, mark hidden, `.ltx_note_type`
  "thanks:" label hidden). Multiple notes stack into fixed 10rem slots via a `:has()`+`~`
  chain counting preceding thanks-bearing creators (no top:0 pile-up). Witness arXiv
  1510.02728 (NSF grant note stranded on the 2nd author), 2512.24601 ("Correspondence to").
- **Inline `\lstinline` no longer forces a line break.** `.ltx_lstlisting{display:block}`
  (added to contain block listings) also hit the inline `\lstinline` span
  (`.ltx_text.ltx_lstlisting`, e.g. an email typeset as code mid-sentence), breaking the
  line. The block rule is now scoped `:not(.ltx_text)` and the inline variant is explicit
  `display:inline`. Witness arXiv 2511.21969 (author-contact email `research@blocky.rocks`).
- **Side-by-side minipages split by `\hfill\vrule\hfill` align and separate correctly.**
  LaTeXML emits the inter-column `\vrule` as a dimensionless `.ltx_rule` trapped at the tail
  of the preceding minipage, so it rendered as a stray short bar below that column, and the
  default `align-items:flex-end` (which contradicts the source `[t]` minipages) dropped the
  last column lower. Gated on that exact trapped-rule pattern (`:has()`), the flex figure now
  top-aligns via `align-items:stretch`, hides the stray rule, and paints the `\vrule` as a
  real full-height inter-column border. Witness arXiv 2605.03143 Fig 1 (Choreography|Buyer|Seller).
- **`\hfill` leaders inside algorithm listings no longer trip a spurious horizontal scrollbar.**
  A `\hfill`/`\rule{W}{0pt}` leader (e.g. right-aligning a comment marker) is emitted as a
  fixed-width (TeX pt) zero-height inline-block calibrated to TeX's wider `\linewidth`, so in
  the narrower HTML column it overran and the listing's `overflow-x:auto` showed a scrollbar
  even though the visible code fit. Zero-height fillers are now capped `max-width:100%` — the
  leader fills only the available space (correct `\hfill` behavior). Witness arXiv 2511.21969
  Algorithms 2 & 3.
- **enumitem `leftmargin=<dim>` no longer mis-indents lists under a changed font.** The #559
  theming surface consumed both `leftmargin=*` (the `.ltx_leftmargin_flush` boolean, font-
  independent — kept) and `leftmargin=<dim>` (the `--ltx-enum-leftmargin` absolute length).
  Forcing an absolute TeX dimension as `margin-inline-start` under ar5iv's font mis-placed the
  marker and looked worse than the browser's natural list indent, so we no longer consume the
  explicit-length property (it stays on the surface for other themes; ar5iv defers to the UA
  default). Witness arXiv 2605.03143.
- **Full-line `\dashfill`/`\hrulefill` separators stack instead of overflowing.**
  Two `\hbox to \hsize{\dashfill}` separators flanking a centered label sit on one
  `nowrap` listingline; as `width:100%` inline-blocks laid side-by-side they summed to
  >200% and pushed the algorithm into a very wide horizontal scroll. The engine marks
  each `.ltx_leaderfill`; `.ltx_inline-block.ltx_leaderfill{display:block}` makes each
  own its line so they stack like the PDF. Witness arXiv 1510.02728.
- **A left-anchored pubnote popup no longer clips off the left edge on narrow viewports.**
  A `_meta` pubnote (e.g. a "Conference:" note lifted out of the title into a left-aligned
  block) sits at the left of the content column; the base `inset-inline-end:0` opened its
  hover popup leftward, off-screen, so only a fragment showed. `.ltx_pubnotes_meta` popups
  now anchor to the start edge and open rightward (still viewport-bounded). Witness arXiv
  2605.03143.
- **Adjacent-paragraph footnotes no longer overlap in the right margin on wide viewports.**
  Margin notes now keep their real height by default so `clear:both` stacks any two that
  would collide (footnotes in sibling paragraphs, arXiv 2511.21969), with `height:0` scoped
  to BFC carriers (list items, minipages) where a real-height float would inflate the
  carrier (arXiv 2605.00181). Same-paragraph stacking (arXiv 2605.00501) preserved.
- **Algorithm listings no longer collapse into stacked lines.** An algorithm
  listing — algorithmicx / algpseudocode in an `algorithm` float
  (`.ltx_float_algorithm`), algorithm2e (`.ltx_algorithm`), OR authored **outside a
  float** (e.g. the popular `breakablealgorithm` recipe, which wraps
  `\begin{algorithmic}` in a bare `center` → a bare `.ltx_listing` with neither
  wrapper class) — is laid out with markup (a line-number tag, math, statement text,
  per-line indentation), not the leading whitespace a code listing uses. The
  `.ltx_listingline{white-space:pre}` rule added for code (#6632) MISread the
  LaTeXML pretty-printer's newlines between a line's number and its statement as
  real breaks, stacking every "N:" onto its own line above wildly-spaced content —
  the commonly-reported "algorithm displayed wrongly / whitespace and indentation
  messed up" class (html_feedback#6080, #6236, #5492, #3450, #1998; witnesses
  arXiv:2501.13598 Algorithm 1, arXiv:2602.20153, arXiv:2408.07803). Algorithm
  listinglines now use `white-space:nowrap`: the formatting whitespace collapses so
  the number sits inline with its statement while each line stays intact — an
  algorithm is a fixed, incrementally-indented layout the author designed for the
  page, so reflow would void that intent; over-long lines scroll horizontally within
  the box (`overflow-x:auto`) exactly as code listings do. The selector is
  `.ltx_listing:not(.ltx_lstlisting)` — so it reaches bare algorithm listings
  regardless of wrapper class while excluding code listings, which carry
  `.ltx_lstlisting` (both lstlisting AND minted, verified). ar5iv-css-native fix: the
  bundled LaTeXML.css default already uses `nowrap`, so only this file's code-listing
  rule over-reached. Interim discriminator; the robust fix is a shared algorithm
  marker class + generic CSS for both LaTeXML.css and ar5iv.css, scheduled
  latexml-oxide 0.7.7. (algorithm2e `\Input`/`\Output` header lines still carry their
  number on a separate line — a structural quirk shared with vanilla LaTeXML, out of
  scope for this CSS fix.)
- **Wrapped floats no longer overlap the wrapped paragraph.** A `wrapfigure`
  (`.ltx_figure.ltx_align_float{left,right}`, e.g. `{r}{0.33\columnwidth}`) is
  intentionally narrow, but the `min-width:20/25rem` on `.ltx_flex_size_1` cells (meant
  for centered full-width figures) forced the inner content far wider than the 33% float
  box, so a minted/code panel overflowed leftward and painted over the body text. Float
  figures now stack their flex cells in a column and cap them at `max-width:100%` of the
  float, scrolling over-long code within the box. Witness arXiv:2605.03143 §2.1/§2.2.
- **Algorithm listings no longer show a phantom vertical scrollbar.** The
  `.ltx_listing:not(.ltx_lstlisting){overflow-x:auto}` containment left `overflow-y`
  visible, which the CSS Overflow spec promotes to `auto` on both axes, so tall inline
  math / full-height vline rules tripped an unwanted vertical scrollbar. Pinned
  `overflow-y:hidden` (as `.ltx_table` already does). Witness arXiv:2002.09766 Alg 1.
- **Side-by-side minipages keep their authored width.** `.ltx_align_middle` is a
  VERTICAL alignment, but the rule also forced `width:auto !important`, stripping a real
  `\begin{minipage}{0.48\textwidth}` width so paired algorithm minipages collapsed to
  content width and jammed into the running paragraph. The auto-center is now scoped to
  width-less minipages (`:not([style*="width"])`). Witness arXiv:2402.19043.
- **Framed code listings no longer push the page into horizontal scroll.** A
  `frame=single` `lstlisting` is boxed in a shrink-to-fit `.ltx_framed_rectangle` sized
  to its longest unwrapped line; a long line scrolled the whole page. `.ltx_lstlisting`
  is now `display:block; max-width:100%; overflow-x:auto` so over-long lines scroll
  within the box (markup unchanged). Witness arXiv:2512.24601. (The compounded
  `\tiny`×`0.7rem` font size is a separate, still-open item.)
- **Author name and ORCID iD badge share one line.** latexml-oxide's frontmatter now
  wraps an author's `ltx:personname` and its `ltx:contact[role=orcid]` iD badge in a
  `.ltx_annotated_personname` span, so the clickable iD sits right after the name
  instead of flushing onto its own line. This mirror sizes that wrapper as a
  baseline-aligned inline flex row (the name shrinks to its text, a `0.35em` gap before
  the badge) so the "Name  iD" pairing holds under ar5iv's block author layout. Mirrors
  the latexml-oxide `.ltx_annotated_personname` LaTeXML.css rule (PR #737); reported as
  arXiv/html_feedback#6571.
- **`\scalerel` inline icons render at text height.** latexml-oxide now binds the
  `scalerel` package (previously `\scalerel` was undefined, so a `\scalerel*` icon —
  e.g. the ORCID logo of arXiv:2608.12272 — rendered its picture unscaled, covering
  several lines). `\scalerel*{obj}{ref}` now wraps `obj` in `.ltx_scalerel`; this
  sizes that box to the line height and fills it with the picture/image child, so the
  icon is a text-height glyph. Mirrors the latexml-oxide `.ltx_scalerel` rule
  (KNOWN_PERL_ERRORS #103); reported as arXiv/html_feedback#6895.
- **Inline pictures scaled to text height stay small.** The transform
  reset that reverts figures/tables to natural sizing
  (`.ltx_transformed_outer{width:auto}` + `transform:none`) also caught a
  `\scalerel`-scaled inline `ltx_picture` — e.g. a custom `\orcidicon` tikz
  logo — whose only size came from that transform, so reverting ballooned it
  to the unscaled SVG viewport (a multi-line green ORCID "iD" in
  arXiv:2608.12272). Inline-block transform boxes whose content is an
  `ltx_picture` and not a figure/table
  (`:has(.ltx_picture):not(:has(.ltx_tabular,.ltx_figure,.ltx_table))`) are
  now excluded from the reset, and the picture fills its computed box, so the
  icon renders as a text-height inline glyph. Figures and tables are
  untouched — the reset's own witness papers (1504.02179, 2110.07681,
  0901.0489, 2006.13760, 1909.02255, 2111.15640, 2111.00396) have zero
  matches for the new selector. This is an ar5iv-css-native fix (the
  over-reach was in this file, not the engine), reported as
  arXiv/html_feedback#6895.
- **Code in listings keeps its indentation and line breaks.** arXiv's papers
  bundle imports this file into `layer(ar5iv)` and then
  `arxiv-html-papers-theme` into a *later* cascade layer that carries bare
  `.ltx_listingline{white-space:normal}` and `.ltx_text{white-space:normal}`
  resets. By cascade-layer order a later layer beats an earlier one regardless
  of specificity, so those resets silently overrode ar5iv's code-layout rules:
  every listing (`lstlisting`/`minted`) lost its leading-space indentation and
  wrapped its long lines (`arXiv:2605.03143`, especially inside figures). The
  `.ltx_listing .ltx_listingline` and `.ltx_lst_space` `white-space` rules are
  now `!important`, which inverts layer precedence so ar5iv wins and code
  renders `pre` again (`.ltx_listing` still scrolls over-long lines via
  `overflow-x`). This is an ar5iv-css-native defensive fix (the engine markup is
  correct; the over-reach is in arXiv's theme layer, not this file or the
  converter), reported as arXiv/html_feedback#6632.
- **Minipages don't overflow narrow viewports.** A `{minipage}` carries an
  absolute inline width from its `{width}` argument, so on a viewport narrower
  than that width the box overflowed its container and scrolled the whole page
  (the "impedance mismatch" of brucemiller/LaTeXML#1797). `.ltx_minipage` is now
  capped at its container (`max-width:100%`): a narrow screen shrinks the box and
  reflows its content, while wide viewports keep the intended print width, and
  flex-figure panels (already forced to `width:100%`) are unaffected. Witness:
  quant-ph/0510032 (51 of 53 minipages overflowed their container at 430px).
  Addresses the minipage-overflow case of ar5iv#83.
- **fancyvrb framed verbatim is responsive.** A `frame=single` box (an
  `ltx_framed_rectangle` carrying the new `.ltx_framed_verbatim` class)
  spans the print `\linewidth` and, being a shrink-to-fit inline-block of
  non-wrapping verbatim lines, would push its border off-screen and scroll
  the whole page on a phone. It is now capped at the viewport with over-long
  lines scrolling within the box (`max-width:100%; overflow-x:auto;
  box-sizing:border-box`). Mirrors latexml-oxide #525 (OXIDIZED_DESIGN #110).
- **Display math no longer escapes a width-constrained box.** A
  `.ltx_eqn_table` (`display:table; width:100%`) inside a `p{}` cell /
  `\parbox` / `minipage` (`.ltx_inline-block`) or a table cell (`.ltx_td`)
  could overflow the box and scatter across the page, because `overflow`
  is ignored on `display:table`. It is now re-boxed as a block scroll
  container under a constrained ancestor
  (`.ltx_inline-block .ltx_eqn_table, .ltx_td .ltx_eqn_table`), so it
  stays within its cell and scrolls horizontally when too wide; the
  `.ltx_eqn_row/cell` children regenerate an anonymous table so centering
  and eqno columns still lay out. Normal full-width display math is
  untouched. Mirrors latexml-oxide #533 (OXIDIZED_DESIGN #108).

### Added
- **enumitem `leftmargin` theming surface consumed.** `leftmargin=*`
  arrives as the `.ltx_leftmargin_flush` class (a boolean flush toggle)
  and `leftmargin=<dim>` as the `--ltx-enum-leftmargin` custom property
  (per the `--ltx-*` public surface, `docs/rfc_latexml_custom_properties.md`);
  both drop the list's UA left padding and set the left inset from the
  property. Mirrors latexml-oxide #559 (OXIDIZED_DESIGN #105).

## 0.9.0 — 2026-07-05

First public npm/CDN release of the "glowup" rework. Highlights:

### Added
- **Design-token layer** (`css/ar5iv/tokens.css`) — 44 documented
  custom properties (layout, spacing, typography, colours), with
  per-token WCAG contrast rationale. Reference in `docs/TOKENS.md`,
  drift-checked in CI.
- **Cascade layers** (`reset, tokens, base, structure, components,
  math, fixes`) for predictable, override-friendly ordering.
- **Theme system** — `light-dark()`-driven tokens honouring
  `data-theme="light|dark|sepia"`, OS `prefers-color-scheme`, and
  `prefers-contrast: more`. Author-supplied `--ltx-*` colours are
  inverted for dark mode via an override-friendly `--fn-*` surface
  (relative OKLCH, HSL fallback). See
  `docs/rfc_latexml_custom_properties.md` and `docs/THEMING.md`.
- **Accessibility** — tokenised `:focus-visible` ring, `:target`
  highlight, dedicated `::selection` colour, `prefers-reduced-motion`
  and `forced-colors` support, keyboard-accessible footnote popovers.
- **Print styles** — forced light theme, inline footnote content,
  external-URL expansion, block-integrity hints.
- **Minified bundle** — `dist/ar5iv.min.css`, committed and served via
  jsDelivr's `/gh/` endpoint straight from the tag; verified against a
  fresh build in CI on tag push.
- Docs: `THEMING.md`, `TOKENS.md`, `BASELINE_AUDIT.md`, `SVG_BOXES.md`;
  `CONTRIBUTING.md`; stylelint config; visual-regression harness.

### Fixed
- Sepia theme no longer inherits the OS-dark image filter and
  author-colour inversion when the OS is in dark mode (the OS-dark
  rules now gate on `:root:not([data-theme])`, excluding any
  explicitly-named theme).
- Corrected three dead `.ltx_mathvariant_*` selectors (were
  hyphenated) so sans-serif math variants receive their styling.
- Corrected the `.ltx_bib_article .ltx_bib_title` selector (was
  `.bib-title`) so article titles render upright, not italic.

### Notes
- **Browser baseline:** modern evergreen engines (~mid-2024:
  Chrome/Edge 123+, Firefox 120+, Safari 17.5+). Older engines render
  a readable, un-themed fallback. See `docs/BASELINE_AUDIT.md`.
