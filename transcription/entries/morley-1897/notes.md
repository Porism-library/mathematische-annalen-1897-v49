# Notes: morley-1897

F. Morley, "A construction by the ruler of a point covariant with five given points",
printed pages 596–600, PDF 600–604. English.

## What was done

- Pass 1: read PDF 600–604 (page images and OCR); manifest in `manifest.md`. The article
  starts at the top of PDF 600 and ends on PDF 604 with a closing rule; no following entry.
- Pass 2: prose from the OCR checked line by line against the images (OCR errors such as
  "conie", "eovariant", "projeetive", "invariaut" corrected to what the page prints);
  every formula read from 300-dpi zooms, the dense ones (the product in § 1, the
  director-circle displays on PDF 603) at 400–600 dpi.
- Pass 3: `./scan validate` clean; every reference has its target.
- Counts: 5 sections plus an introduction; 31 displays (PDF 600: 2, 601: 5, 602: 11,
  603: 10, 604: 3), checked against the page; equations (1), (2), (3) numbered
  (`number="yes"`, the article's own run); no figures, footnotes, tables or bibliography.

## Looks wrong in the original (kept as printed)

- PDF 600, introduction: "a point on each of four the five lines" (no "of" before
  "the five"). Confirmed on the image; kept.

## Judgments for the reviewer

- PDF 601, § 2: the page prints "the gi venfour" (a space set inside "given" and none
  before "four"). Transcribed "the given four", with a comment. This is a spacing slip and
  does not change the sense. A reviewer who wants the misprint kept should restore it.
- PDF 601 ("for any point y the polar line") and PDF 602 ("fifth point y", "at y"): the
  letter y is printed upright, in the text font, not italic. It is the point y, so it is
  written `<m>y</m>`, with a comment each time.
- PDF 600, § 1 product display: the index under the large Π and on t is α (open bowl
  with a tail, zoomed at 600 dpi), and is written `\prod_{\alpha}`, `t_\alpha`. Throughout,
  the Latin a of `a_x^2` and of `a_1 x_1^5` (PDF 601, 603, 604) has a different shape from the α of
  `\alpha_\xi^2` (PDF 603), so the two are kept apart.
- Small upright Π used as a product sign inline (PDF 601) and in the display
  `\xi^3\eta^3 \cdot \Pi(x - t_\alpha y)` (PDF 602): written `\Pi`. The large product in
  § 1 is `\prod`.
- PDF 602, the same display: the dot between `\eta^3` and Π is written `\cdot`.
- Σ (italic capital sigma, used for symmetric sums) is written `\Sigma`, not `\sum`, to
  match the printed size.
- PDF 602, end of § 3: the italic statement "given five points on a conic, … on the
  sought covariant line." follows "Therefore," inside the sentence, so it is `<em>` in the
  paragraph, not a `theorem`. A reviewer may prefer a theorem block.
- PDF 601, § 2 heading: a speck after "§ 2." is not transcribed (comment in the source).
- PDF 603: the fractions in the director-circle displays are printed small, so they are
  written `\tfrac`.
- The display `y_1 : y_2 : y_3 = 1 : t_5 + t_6 : t_5 t_6` (PDF 603) has a speck beside the +.
  It is read as a plain +.
- Line-end hyphens: "con-struction", "inter-sections", "con-jugate" are joined. "S-line"
  is kept hyphenated, as it is printed mid-line elsewhere.
- Byline "By F. Morley of Haverford (Pennsylvania)." is kept in a comment above
  `<author>`, following the book's conventions.

## External references (XREF comments, all outside the book)

Salmon, Higher Algebra § 455 (PDF 601); Clebsch, Binäre Formen (PDF 601); Gundelfinger,
Analytische Geometrie, p. 208 (PDF 601). "Euclid I, 47" and "Salmon's list" are plain text.

## Renumbered divisions

None. § 1–§ 5 are PreTeXt sections 1–5. The internal references "§ 3" and "§ 4" (PDF 604) are
`xref`s with `text="custom"`.

## Conventions to add

- Upright Π used as an inline product sign: `\Pi`; the large display product: `\prod`.
- Italic capital Σ used for a symmetric sum: `\Sigma`, not `\sum`.

## Macros

None added.
