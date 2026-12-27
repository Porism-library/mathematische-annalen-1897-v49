# Notes: kneser-1897

Adolf Kneser, "Einige Sätze über die asymptotische Darstellung von Integralen linearer
Differentialgleichungen", printed pp. 383–399, PDF 387–403.

## What was done

- Pass 1: read all 17 pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/kneser-1897.ptx`. Prose from the OCR checked
  against 300-dpi zooms of every paragraph; every formula read from zooms, with 600-dpi
  zooms where a subscript or exponent was in doubt. A page comment marks the start of each
  printed page 383–399.
- Structure: chapter with an `introduction` (opening text), `section` § 1 and § 2, three
  `theorem` blocks for the italic statements without heading (PDF 392, 400, 402–403),
  equations (1)–(40) numbered by PreTeXt (each is the next number in the run), (A) and (B)
  hand-tagged. Seven footnotes, each with an `Original: footnote *)` comment.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added. No figures.
- Process slip: early on I ran some shell commands that are not in `job.yml` (`cat`,
  `ls`, `grep`, `head`, `tail`, one `cd`) to read the job file, the conventions, the
  skill's references and a finished entry. They only read files; nothing was changed
  with them.

## Displays per page

Every display set on its own line is an `md`. I wrote the displays page by page from the
zooms and checked them against the page images while writing. I made one change in that
check: on PDF 389 the σ′ display and the σ − σ₀ display had been run together, and they
are now two `md`s, as printed. I did not do a separate mechanical recount of each page
afterwards, so a reviewer may want one. Where the page sets
two labelled lines one below the other ((11)/(12), (26)/(27)) or a display of two
lines, they are one `md` with an `mrow` for each line.

## What looks wrong in the original (each confirmed on a 600-dpi zoom, kept as printed)

- PDF 388 and 393: in f(x) and in (16) the third term is printed a²/x² (a raised 2,
  not a subscript); a₂ is probably meant (φ₁ = a₂/x + a₃/x² + … on PDF 393).
- PDF 393, (17): `u'' + (a + ϱ/x) u' + …`. The factor 2 of the line above is missing
  (P = 2(a + ϱ/x) on PDF 395, and the restatement on PDF 402 has the 2).
- PDF 394, (18): the last term on the left is printed α_n / x_n (x with a subscript n).
  x^n is meant (the same sum on the same page has x^n).
- PDF 395: in the expansion of Θ(w) the numerator is printed b₁ + n(n+1). In Q on the
  same page it is b₂ + n(n+1).
- PDF 400, foot: lim ȳ e^{ax} x^ϱ = lim ū, printed with no minus signs in the exponents.
- PDF 401: in (ye^{-ax}x^{-ϱ})' = u' = −α₁/x³ − 2α₂/x³ − …, the first denominator is
  printed x³. The next display and ℜ′ have x².
- PDF 401: in y₁ + Cȳ = …, the fourth term's numerator is printed α_{a₁}. α_{n₁} is meant
  (the denominator is x^{n₁}). See the judgments below.
- PDF 402: in the second display, −(b₂/x + b₃/x³ + …)ℜ, the first denominator is printed
  x with no exponent. x² is meant, as in the line above and in (39).

## Judgments for the reviewer

- **PDF 396, first integral of ±v**: the numerator is read as S₃. Its subscript has the
  rounded open foot of this font's 3 (compare Γ₃ in (26) on the same page), not the flat
  foot of its 2. The mathematics wants S₂ (the term comes from −Y₁∫Y₂…). It is kept as S₃,
  but the glyph is small: **please check**.
- **PDF 401, α_{a₁}**: the subscript looks like this font's italic a, not n. Kept as printed;
  the reading changes the mathematics, so **please check**.
- PDF 401, ℜ′ = … − 3α₃/x⁴: the exponent is faint and broken. Read as 4, which is the
  sensible reading (a comment in the source says so).
- Small marks dropped as specks, each with a comment in the source: a dot after "lg" in
  (9) (PDF 390), a dot under the denominator of Φ′/Ψ′ (PDF 399), a dot after the exponent
  n in x^{n.} (PDF 401).
- PDF 396, (25) ends with a comma before "Da ferner": as printed.
- PDF 397: one upper limit is printed ∞ without + (in (S₂x^{-γ})_m ∫_x^∞). Kept.
- ϱ is set as `\varrho` throughout, as the page's glyph is the looped ϱ. Γ is upright on
  the page, written `\Gamma`.
- The three italic statements without a heading are marked up as `theorem` (standing
  rule). PreTeXt prints a heading ("Satz") that the original does not print. Theorem 3
  holds both italic paragraphs (PDF 402–403). The paragraph that follows ("Auf die
  Gleichung (A) reducirt sich …") is upright, so it stays outside the theorem.
- Article titles in the footnotes are plain text, as printed (not italic, no quotation
  marks). Journals and books (American Journal of Math., Traité d'analyse, Crelle's
  Journal, Annales de l'école normale supérieure, Acta math., Math. Ann., Ges.
  Abhandlungen) are `pubtitle`.
- "wie ich a. a. O. gezeigt habe" (PDF 400) points to the paper of the second footnote,
  Kneser, Crelle CXVI. It is marked with an `XREF` comment, outside the book.
- The section title of § 1 keeps "(1)" as plain text, since a title holds no `xref`.

## Renumbered divisions

None. § 1 and § 2 are PreTeXt sections 1 and 2.

## Conventions to add

- Hand-tagged lettered equations (A), (B) are written `\tag{A}` inside an `mrow` with an
  `xml:id`, and cited with `xref text="custom"`. This matches what other entries do.
