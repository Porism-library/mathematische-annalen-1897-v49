# Notes: ahrens-1897

W. Ahrens, "Ueber das Gleichungssystem einer Kirchhoff'schen galvanischen Stromverzweigung",
printed pp. 311–324, PDF 315–328. The whole article, from its heading (top of PDF 315) to the
closing rule on PDF 328. The next article starts on a new page (PDF 329), so no page is shared.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR, read against the page images line by line; every formula and
  every inline symbol read from 300–600 dpi zooms (in `zoom/`).
- Markup: `xml:lang="de-DE"` on the chapter (as enriques-1897 does), a `shorttitle` from the
  running head, the byline in a comment (conventions). Opening text in an `introduction`;
  § 1–§ 8 as `section`s with empty titles (PreTeXt numbers them 1–8, as printed).
  Statements I.–X. are `theorem`s titled with the bare numeral. The unheaded corollary to IX
  (PDF 321) and the two closing summaries printed in quotation marks (PDF 326, 328) are
  `corollary`/`theorem` blocks without titles, under the standing rule for unheaded statements.
  The arguments after VI. and X. have no printed "Beweis" and stay plain paragraphs.
- 11 footnotes, 5 labelled equations, 9 more unnumbered displays, 1 figure.
- Pass 3: `./scan validate` clean; every reference has its target.

Display count per page (page / file): PDF 316 4/4 ((1), (2), (1ᵃ)+(2ᵃ) as one `md` of two
rows); 317 1/1; 319 1/1; 321 2/2; 322 1/1; 325 5/5; other pages 0.

## Judgments for the reviewer

1. **Sum signs (PDF 316, 317, 319, 321).** The summation letter (i, p) is printed small at the
   upper right of Σ, with the limits above and below. Written `\sum_{3}^{l}{}^{i}\, k_i`, which
   reproduces that layout; on PDF 321 `\sum{}^{i}` (no limits printed).
2. **Comma inside the numerator of (1)** (PDF 316): the page sets "e + Σ ik_i," over the
   fraction bar with the comma; kept there.
3. **Hand labels** (1ᵃ), (2ᵃ), (1ᵇ): `\tag{$1^{\mathrm{a}}$}` etc. The reference "§ 1 (1ᵇ)"
   (PDF 319) is two xrefs, the second with custom text `(1<m>^{\mathrm{b}}</m>)`.
4. **≧ on PDF 316** ("n ≧ 3"): this page prints a double bar, unlike the single bar the
   conventions record elsewhere; written `\geqq`. (See conventions to add.)
5. **The determinant on PDF 325** is transcribed as an `array` with a frame; the page's frame
   is heavy and its inner partitions dotted; here all are plain solid rules (comment in the file).
   Placement of entries read from a 450 dpi zoom: ε stands in the μ-th column of the lower-left
   block (the footnote confirms "in der μten Colonne des Gebietes III … ausser ε").
6. **The scheme of D on PDF 323** ("wie in der nachstehenden Figur") is a figure, cropped
   (`assets/ahrens-1897-figure-1`), with an empty caption since none is printed.
7. **G_l** (PDF 319–321): the subscript is read as italic l (the group of lines l₁ … l_μ),
   matching G_k for the lines k₁ … k_μ on PDF 321.
8. **ε** is written `\varepsilon` (the page's ε shape); no Latin/Greek ambiguity arose:
   μ, δ, λ, ε are clear on the zooms.
9. **Two dots for three** (faint, meaning unchanged), set as `\ldots` with a comment:
   "K₁, K₂ .., K_μ" (PDF 320), "l₁, l₂, .. l_μ" (PDF 320, VII), "1, 2 .., μ" (PDF 324).
10. "Kirchhoff-|schen" divided at a line end (PDF 322) is written Kirchhoff'schen, the entry's
    spelling elsewhere.
11. Letter-spaced names (Kirchhoff, Lippich, Listing, Durège, Hierholzer, Cayley, Polignac,
    Lucas) are typography: plain text, as in enriques-1897. Journal and book titles in the
    footnotes are `pubtitle`; quoted article titles are `q`.
12. Roman numerals I, II, III naming points of the tree (PDF 324) and the regions I–IV of D
    are plain text.
13. A faint dot after "die obige." (PDF 317) and a broken c in "nicht" (PDF 315) are specks;
    not transcribed / read as "nicht".

## Looks wrong in the original (kept as printed, each confirmed on a 600 dpi zoom)

- PDF 319: "könuen" for "können".
- PDF 320: "uud" for "und".
- PDF 325: "nnd" for "und".
- PDF 316 footnote cites Lippich "l. c. pag. 98", PDF 318 footnote "l. c. pag. 93" for related
  matter; both read clearly as printed.
- PDF 327: "das Glied der der Linie 1 entsprechenden Verticalen" — the doubled "der" is
  grammatical, not an error.

## Unreadable

None.

## References

- Within the entry: all §, theorem and equation references are `xref`s with custom text.
- Outside the book: Hierholzer, Math. Annal. Bd. 6 (PDF 317) and Kirchhoff, Lippich, Listing,
  Durège, Cayley, Polignac, Lucas in footnotes — plain citations, no XREF comments needed
  (no reference to another entry of this volume).

## Renumbered divisions

None (§ 1–§ 8 keep their numbers as sections 1–8).

## Conventions to add

- **≥ with a double bar (≧)**: Ahrens PDF 316 prints ≧; written `\geqq`. A reviewer may prefer
  to fold it into `\geq`.
- **Summation letter printed at the upper right of Σ**: `\sum_{lower}^{upper}{}^{i}`.
- **Hand labels with a superscript letter** ((1ᵃ)): `\tag{$1^{\mathrm{a}}$}`.
- **Ordinal superscripts** (μ^ten, (n−2)^ter): `\mu^{\text{ten}}` inside the math.
- **German article**: `xml:lang="de-DE"` on the chapter.
