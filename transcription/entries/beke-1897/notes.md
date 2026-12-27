# Notes: beke-1897

Emanuel Beke, *Zur Gruppentheorie der homogenen linearen Differentialgleichungen*,
printed pages 573–580, PDF 577–584.

## What was done

- Pass 1: read all eight page images beside the OCR (`./scan pagetext 577 584`); manifest
  in `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images. All mathematics was read
  from zooms (300–600 dpi), which are in `zoom/`. The file is `source/entries/beke-1897.ptx`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- I counted displays per page against the file: PDF 577: 2, 578: 3, 579: 6, 580: 5,
  581: 10, 582: 8, 583: 8, 584: 2. All match.
- No macros were added and there are no figures.

## Structure

- The byline "Von Emanuel Beke in Budapest." is kept in a comment, with `<author>Emanuel Beke</author>`.
- The five numbered articles have italic run-in titles. Each is a `section` with that title,
  following baur-1897's use of sections. PreTeXt numbers them 1–5, the same as the print.
  Nothing is renumbered.
- Equations (1)–(19) are numbered by PreTeXt (`number="yes"`). **(5) is printed twice**:
  on PDF 579 and again on PDF 580, as the same formula opening § 3. The second copy is
  hand-labelled `\tag{5}` (`beke-1897-eq-5-repeat`), so (10) onwards still number
  correctly. No reference in the text points to (5).
- Displays (9) and (10) have a second line, "i = 1, …, n", which is an unnumbered `mrow`.
  The label stays on the first line, as printed.
- On PDF 581 the words "die erste, von" and "vorkommende, von" stand to the left of a
  centred display, on the same line. I set them as text followed by the display, with a comment.
- The four footnotes are `fn`. Book and journal titles are in `pubtitle`: *Höhere Geometrie*,
  *Handbuch*, *Festschrift*, *Journal f. Math.* and *Math. Annalen*. "Thèse" is left as plain text.
- Letterspaced names (Galois, Picard-Vessiot, Klein, Kronecker, Vessiot, Lie, Picard,
  Budapest) are typography and are set as plain text. The closing line "Budapest, im December
  1896." is the last paragraph of § 5.

## Notation choices (reviewer, please check)

- **Upright sans-serif A and B** (PDF 582–584): the coefficients after substitution, in
  (15)–(19) and the text around them, are set as upright sans-serif capitals. They are
  clearly different from the italic *A*, *B* in the same formulas (for example
  𝖠ᵢ − *A*ᵢ = 0). Written as `\mathsf{A}` and `\mathsf{B}`.
- Upright capital Φ is `\Phi`. Bars: `\bar{y}`, `\bar{u}`, `\overline{R}`, `\overline{S}`,
  and the double bar is `\bar{\bar{y}}`.
- In (14) and the term after it, the derivative order and the exponent are stacked
  (y₁ with (k₁) and l₁ above it). Written `{y_1^{(k_1)}}^{l_1}`.
- **x / ϰ, PDF 580, display (10)**: the last argument is α followed by a subscript shaped
  like x, although the text speaks of *k* parameters α₁ α₂ … α_k, and (11) prints α_k.
  Following the conventions' rule for x/ϰ, I wrote `\alpha_{\varkappa}`. The shape alone
  does not settle it. Flagged for the reviewer.
- **v / ν, PDF 583**: the coefficients in the last display, ν_{i1}, ν_{i2}, …, are read as
  Greek ν because they continue the run λ (18), μ (the display before). The conventions
  leave v/ν open, so this is flagged.
- ϱ is `\varrho`, and φ is `\varphi` (the curly form is printed).

## What looks wrong in the original (all kept as printed, each confirmed on a zoom)

- PDF 578, the square (A)²: the coefficients printed in the line for ȳ̄₃ do not match the
  composition of (4) with itself. For example, the printed coefficient of y₁ is
  (b₁b₂ + a₁b₂), where the composition gives a₁b₂ + b₁b₃. The other three coefficients in
  that line are swapped in a similar way. Kept as printed, with a comment.
- PDF 583: the denominator of S prints B_{σ+1}, where the denominator of R on PDF 582
  prints A_{ϱ+1}. Kept as printed, with a comment.
- PDF 583: the list "R̄, R̄′, , . . ., R̄^{(n²−k−1)}, S̄" has a doubled comma. Kept, with a comment.
- PDF 584: "in welcher S^{(l)} nur im ersten Grade" is printed without a bar, though the
  list just above has S̄^{(l)}. Kept as printed.

## Unreadable

Nothing.

## Conventions to add

- Upright sans-serif capitals used as distinct symbols (Beke's 𝖠, 𝖡): write `\mathsf{A}`, `\mathsf{B}`.
- Derivative and power stacked on one letter: `{y_1^{(k)}}^{l}`.
- Numbered articles with italic run-in titles ("1. *Formale und numerische Invarianz.*") are
  `section`s titled with the italic words.

## Renumbered divisions

None.
