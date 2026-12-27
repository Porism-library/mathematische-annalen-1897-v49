# Manifest: baur-1897

Ludwig Baur, "Ueber den Zusammenhang zwischen der Dedekind-Weber'schen Normalbasis und dem
Hensel'schen absoluten Fundamentalsystem", Math. Ann. 49, printed pages 73-82 (PDF 77-86).
German. The entry begins at the top of PDF 77 and ends with "Darmstadt, August 1896." on
PDF 86; nothing of a neighbouring entry shares its pages.

## 1. Front matter

- Title as printed (three lines, PDF 77).
- Byline: "Von Ludwig Baur in Darmstadt." -> `<author>Ludwig Baur</author>`, full byline in a
  comment (conventions.md, Structure).
- No abstract, date line at the end: "Darmstadt, August 1896." (PDF 86), kept as a closing
  paragraph.

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| I. | 77 | section, empty title | baur-1897-sec-1 |
| II. | 80 | section, empty title | baur-1897-sec-2 |
| III. | 83 | section, empty title | baur-1897-sec-3 |
| IV. | 84 | section, empty title | baur-1897-sec-4 |

PreTeXt numbers them 1-4 (printed I-IV). References "unter I. und III." (PDF 84) and
"Nr. I" (PDF 85) become `xref text="custom"` with the printed label.

## 3. Numbered items

Equations (1)-(20), one run through the article: `number="yes"`, ids `baur-1897-eq-N`.

| eq | PDF | note |
|---|---|---|
| (1) | 77 | |
| (2)-(5) | 78 | |
| (6), (7) | 79 | |
| (8)-(12) | 80 | |
| (13) | 81 | two lines, one label (on first mrow) |
| (14)-(16) | 82 | |
| (17) | 83 | three lines with dotted row, label on dotted row |
| (18) | 84 | four lines, label on second row |
| (19) | 85 | |
| (20) | 86 | four rows, label on dotted row |

Unnumbered theorems (no heading printed; the text calls them "Satz"):

| PDF | statement begins | type | xml:id |
|---|---|---|---|
| 79 | Falls dieses Functionensystem ... (italic) | theorem | baur-1897-thm-normalbasis |
| 81 | Ist y bezw. ȳ ... (upright) | theorem | baur-1897-thm-exponent-dimension |
| 81 | Ist η' eine algebraische Form ... (upright, "Umkehrung") | theorem | baur-1897-thm-converse |
| 82 | Die aus einem absoluten Fundamentalsystem ... (italic) | theorem | baur-1897-thm-fundamentalsystem |
| 85 | Enthält weder Δ(...) ... (italic) | theorem | baur-1897-thm-special-case |

Page references: "des Satzes S. 75" (PDF 82) -> thm-normalbasis; "nach S. 77" (PDF 82) ->
thm-converse.

Footnotes: PDF 77 (1), 78 (1), 83 (2), 84 (2), 85 (1); marks *) and **), numbered per page.

## 4. Numbering

Journal volume, article numbering: equations 1-20 as printed. Theorems are unnumbered in the
original but PreTeXt numbers them; acceptable.

## 5. Macros and notation

- 𝔬, 𝔬̄: fraktur o for the systems -> `\mathfrak{o}`, `\bar{\mathfrak{o}}` (no macro needed).
- Θ, Ω, ω, ω̄ (`\overline{\omega}`), λ, μ, η, ϱ (`\rho`), φ (`\varphi`), Δ.
- x̄, ȳ, f̄_i, X̄_i: `\bar{}` / `\overline{}`.
- ≦ printed with double bar on PDF 78, 81 -> `\leq` (conventions: plain form).
- "=|=" (i ≠ k, PDF 78) -> `\neq`.
- Multiplication point, printed both raised and on the baseline -> `\cdot` throughout.

## 6. Bibliography

No bibliography; citations are in footnotes and in the text (Hensel, Acta math. Bd. 18).

## 7. Figures

None.

## 8. Render risks

`\mathfrak{o}` (standard in MathJax and amssymb). Nothing else.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept)

- PDF 78: determinant has ϑ_{ik}, the lines below δ_{ik}; index range "i, k = 0, 1, 2, ..., n".
- PDF 79: first line ω_1 = ω_1 · x̄^{r_1} = 1 without bar on the first ω_1.
- PDF 79: ω̄_α in "ω̄_1, ω̄_2, ..., ω̄_α" (n expected).
- PDF 82: u_i on both sides of (1/x_2^{ρ-e_i}) u_i(x_1,x_2) = u_i.
- PDF 85: exponent r(i−1)ϱ_i in ȳ_i = y_i x̄^{r(i−1)ϱ_i}, no sign between.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (historical document).
