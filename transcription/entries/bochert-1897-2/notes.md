# Notes: bochert-1897-2

Alfred Bochert, "Ueber die Classe der transitiven Substitutionengruppen" (II), printed pages
133-144, PDF 137-148. The whole entry is transcribed from the heading (PDF 137) to the date line
"Breslau, im August 1896." (PDF 148). The next entry (staeckel-1897) begins on PDF 149, so this
entry shares no page with it.

## What was done

- Pass 1: read every page image with the OCR beside it. The manifest is in `manifest.md`.
- Pass 2: prose from the OCR, checked against the page; every formula read from 300-600 dpi zooms
  (in `zoom/`). Page comments `<!-- page N (PDF M) -->` at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: 0, 0, 5, 1, 4, 9, 6, 9, 8, 7, 7, 4 (PDF 137-148).
  The file has the same counts.

## Structure and numbering

- One run of labels (1)-(19), shared by statements and displays.
- (1) and (2) are italic statements with no heading ("Satz", PDF 137, 138). They are `theorem`s,
  and PreTeXt numbers them Theorem 1 and Theorem 2, which matches the printed labels. The printed
  "(1)" and "(2)" are not repeated in the text.
- The closing italic "Satz" (PDF 147-148) has no printed number. It is a `theorem`, and PreTeXt
  prints it as **Theorem 3**: a number the page does not have. Reviewer: check that this is acceptable.
- (3) and (4) (PDF 138) are upright and run on in the prose ("die bekannten Umstände, dass (3) ...,
  und (4) ..."). Each is a `p` with an `xml:id` and keeps its label in the text.
- **(17) (PDF 146)** is the "Ergebniss". It is set **upright**, like (3) and (4), not italic like
  the Sätze, so it is a `p` (`bochert-1897-2-p-17`) with "(17)" in the text, not a theorem. If it
  were a theorem, PreTeXt would number it Theorem 3 and the closing Satz Theorem 4. Reviewer: check
  this choice.
- Displays (5)-(16), (18), (19): the first display label is (5), not the next number of a display
  run, so every one is hand-labelled with `\tag{N}`. References to them are `xref text="custom"`.
- A short centred rule on PDF 138 (before "Es sei nun irgend eine ...") is kept as a comment. No
  division was made, since the article has no headings.
- The part number "II." under the byline is kept in a comment. The survey's title, with no "II.",
  stays the title.

## Renumbered divisions

None.

## References outside the book

Part I (Math. Annalen Bd. 40) is not in this book. Each reference has an XREF comment saying so:
footnote "Bd. 40, S. 176 ff." (PDF 137), "Satz (1')" (PDF 137), "Satz 2" (PDF 138),
"Thl. I, Bd. 40, S. 182 unter (I)" (PDF 146), "Bd. 40, S. 182, Satz I" (PDF 148).

## Looks wrong in the original (kept as printed)

- **PDF 145**, first line of the "(wodurch ...)" display: "+ z u²/n²". The next line, and the
  value Σ_z m = z u²/n, give + z u²/n. Checked at 600 dpi: the page prints the exponent 2 on that
  denominator.
- **PDF 145**, the display before "d. h.": two expressions stand side by side, separated only by a
  space, with no relation sign. The second is the left side of (15). It is transcribed with a
  `\quad` between them and a comment. Checked at 600 dpi: no sign is printed.

## Glyph and reading judgments (for the reviewer)

- ≥ is printed throughout with a double bar (≧). It is written `\geq`, as the conventions direct.
  ≦ is printed the same way (PDF 145, 146, 147) and is written `\leq`.
- **"=" set above "<"** (PDF 146: "⅓u selbst ≤ 1" and "u ≤ 3"; PDF 147: "⅙n ≤ u < ⅓n") means
  "equal or less". It is written `\leq`, with a comment at each place. → Conventions to add.
- Σ is an italic capital sigma with a subscript (Σ_x m, Σ_z m, Σ_k y). It is written `\Sigma_x m`,
  upright in the output, following the "clarity over typography" rule.
- (⅓u), with tall parentheses, is the author's notation for "⅓u itself or the least integer not
  below ⅓u". It is written `\left(\frac{1}{3}u\right)` everywhere, inline too.
- z is the tailed italic z (conventions: z). In the footnote correction „z u“ (PDF 137), the
  second reading is italic, so it is `<m>z u</m>`, and the first („zu“) is roman.
- PDF 140, "insgesammt zu/n(n−1) · u(n−u) = z u²(n−u)/n(n−1) mal.": the formula begins a line,
  flush left, and "mal." follows on the same line. It is a line of the sentence, not a centred
  display, so it is inline `<m>`.
- PDF 148, √(7/16 n): the bar of the radical covers only 7/16. The inequality before it,
  (⅓n − u)² < 7/16 n, requires the radical to cover 7/16 n, so it is written that way, with a
  comment. The other radicals (√n, √(2n)) are short bars over what they plainly cover.
- PDF 144, last display: the subscript of the second Σ is a blurred mark. It is read as z, as in
  the same expression in (9), with a comment.
- PDF 144, (12): after the closing semicolon there is a small raised dot, probably a stray mark.
  It is left out, with a comment.
- Faint marks that change nothing, each kept at its sensible reading with a comment: a speck
  before "höhere" (PDF 137), and a speck over the a of "arithmetischen" (PDF 143).
- (7), (13), (15), (19) and two unnumbered displays end in a point set at mid-height. They are
  written as ordinary full stops.
- "Paar-Vertauschungen" (PDF 141) is hyphenated at a line end, and the second part begins with a
  capital. It is kept as a hyphenated compound.
- The footnote has two lines on the page ("Bd. 40, ..." and "Daselbst ..."). They are joined,
  since `fn` holds no `p`. Its three-dot ellipses are `<ellipsis/>`, and its quotation marks are `<q>`.

## Conventions to add

- "=" set above "<" (equal-or-less, PDF 146, 147): write `\leq`.
- Italic capital Σ used as a summation sign with a subscript: write `\Sigma_x`.
- Bochert's (⅓u) with tall parentheses: write `\left(\frac{1}{3}u\right)`.

## Unreadable

Nothing.
