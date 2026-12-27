# Notes: sonin-1897

Entry: N. J. Sonin, *Ueber die Integration der partiellen Differentialgleichungen zweiter
Ordnung*, translated from the Russian by Friedrich Engel. Printed pp. 417–447, PDF 421–451.
File: `source/entries/sonin-1897.ptx`. `./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read all 31 pages and wrote `manifest.md`.
- Pass 2: took the prose from `./scan pagetext` and checked it against the page images. Read
  every display from zooms at 300–600 dpi (in `zoom/`). Wrote the introduction, §§ 1–25 and § 6a,
  67 numbered equations plus 6 hand-labelled ones, and 7 footnotes. Every printed page has a
  `<!-- page N (PDF M) -->` comment.
- Pass 3: `./scan validate` gives a clean result. I did not build HTML or PDF.
- No macros were added to `main.ptx`. There are no figures.

## Conventions to add (choices this entry made that conventions.md does not settle)

1. **Lower-stroke derivative notation** (Sonin). The y-derivatives z,, z,, are printed with a
   comma-like stroke at the foot of the letter. They are written `z_{\prime}`, `z_{\prime\prime}`,
   `z'_{\prime}`, `z_{\prime}^{n-1}`, `\lambda_{\prime}`, `\mu_{\prime}`, `F_{\prime}`,
   `f_{\prime}`, `\Phi_{\prime}`, `\varphi_{\prime}`. `z_{,}` would copy the glyph more literally;
   `\prime` reads better.
2. **Multiplication dot**: printed on the baseline (". ") or centred ("·"); both are written `\cdot`.
3. **Margin page numbers of a translated original** (here the page numbers of the Russian
   original, which the translator's footnote announces). Each is a comment
   `<!-- Russian original p. N -->` at the place where the number stands, so readers do not see
   it. **A reviewer should decide** whether they should be visible (for example as a bracketed
   marker) instead, since the footnote on PDF 421 tells the reader they are in the margin.
4. **Letter-spaced names** (Lagrange, Ampère, Darboux, …) are `<em>`, as in krazer-1897.
   heffter-1897 sets them as plain text, so the book is not consistent. The `<em>` covers only
   the spaced letters: `<em>Lagrange</em>sches`, `<em>Ampère</em>sche`.
5. **Translator line**: "aus dem Russischen übersetzt*) von Friedrich Engel" is kept as the
   first paragraph of the `introduction` ("Aus dem Russischen übersetzt … von Friedrich
   Engel."), so that it stays visible with its footnote. The full byline is also in a comment.
   Only Sonin is an `<author>`. Capitalising "Aus" at the start of a sentence is my change.

## Renumbered divisions

None renumbered. "[§ 6a.]" (PDF 428–429, added by the author for the translation) is a
`paragraphs` titled "[§ 6a.]" inside § 6 (`sonin-1897-section-6a`). It is not a section, so §§ 7–25
keep PreTeXt numbers equal to the printed ones. No text cites § 6a.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 441, eq. (51), first line, second term: `z'_{,}` (one accent). The parallel (36) and (37)
  have `z''_{,}` there.
- PDF 446, eq. (58), second line: begins `F_1` (subscript digit one, checked at 600 dpi). `F_{,}`
  would be expected.
- PDF 449, § 24, the display `μ z'_{n-1} + λ z_n − φ(x, y, z, …, z_{n-1}),`: the sign before φ is a
  single bar (minus), where "=" would be expected. **Reviewer: please check; this affects the
  mathematics.**
- PDF 450, eq. (67), second line, second term: `z_{,}^{n-1}` (one stroke). The second line of (58)
  has `z_{,,}^{n-1}`.
- PDF 442, eq. (54), last line: `(TR_1 - RT_1))`, with a doubled closing parenthesis.
- PDF 445, the display of the nth-order integral ends `= α` (Greek alpha, clearly the open form
  with a tail at 600 dpi). Every other integral in the article has the italic `a`. Kept as α.
- PDF 427, footnote: "Gleichung. nämlich" (full stop before a lower-case word). Kept.
- PDF 432: "betrachte man die Gleichung;" (semicolon). Kept.
- PDF 449, eq. (66): the last term in the braces is `∂F/∂z'_{n-1}`. Kept, not judged.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 426, the four equations after (13): a speck before "+" in the third line.
- PDF 427, footnote: "Verf," shows a comma-like mark; read as "Verf.".
- PDF 429, eq. (21): a speck after the final comma.
- PDF 430, eq. (23): a stray vertical stroke before the last denominator.
- PDF 442: "erhalten" has a broken n that looks like u.
- PDF 447: the subscript 4 in `Rν_4` is worn.
- PDF 449: a stray mark after the label "(66)".
- PDF 450, eq. (67): a speck before the last "+" of the second line.

## Judgments for the reviewer

- **v / ν** (conventions.md marks this unsettled): PDF 438 (`μ' = λ'·ν`, (α): `−νR` …) and
  PDF 447–448 (`ν_1 … ν_{n-1}`, the DF display). The letter is the heavy v-shape with a curved
  right stroke, and it appears among λ and μ. Written `\nu` throughout. No Latin italic v
  appears in this entry to compare with.
- **x / ϰ**: does not arise in this entry.
- **Footnote mark inside a display** (PDF 428): the *) of the author's note sits inside (19),
  after "= 0" and before "),". The note hangs on the first word after the display. The display
  keeps "= 0)," with `\text{),}`.
- **Footnotes with displayed formulas** (PDF 428 *), PDF 429): a `fn` cannot hold a display, so
  the formulas are inline `<m>`, with a comment. In the PDF 429 note the summation index i is set
  small beside Σ, between the limits 1 and 5; it is written `\sum_{1}^{5}{}^{i}`.
- **(9) and (10)** (PDF 425): in the original one right brace encloses both, followed by
  "für: z'' = α, z'_, = 0, z_,, = β". PreTeXt cannot draw a brace across two numbered rows, so
  the brace and "für …" are set with (10), with a comment.
- **Hand labels**: (α) `\tag{\alpha}`, (52') `\tag{52'}`, (44') (45') (44'') (45'') `\tag{…}` on
  unnumbered rows. They are cited with `xref text="custom"`.
- **Displays inside the running text** set on their own lines are `md`. This includes the short
  ones on PDF 446 ("(n+1)(n+2)/2", "(n−1)n/2") and on PDF 448 ("μ_1, … μ_n", twice).
- **The italic statements** in §§ 2, 3, 6, 7, 9, 16 (defining or concluding sentences, with no
  heading) are `<em>` runs in the paragraph, not theorem blocks. They are emphasis in the prose,
  not stated propositions. **Reviewer: check against the standing rule on unheaded statements.**
- **Book title**: Imschenetzkij, *Sur l'intégration des équations du premier ordre* (PDF 433) is a
  `pubtitle`. "Journal de l'École Polytechnique", "Comptes Rendus" and "Oeuvres" (PDF 421) are
  printed in roman as running text and left plain.
- A display count was taken page by page while writing. Every display on each page has its own
  `md` (or `mrow` of a shared `md`).

## References to other entries

None. Internal references (§ N, equation numbers, "Anm. zu § 7") are `xref`s.
