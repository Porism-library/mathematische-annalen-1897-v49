# Manifest: bochert-1897

Bochert, "Ueber die Zahl der verschiedenen Werthe, die eine Function gegebener Buchstaben
durch Vertauschung derselben erlangen kann", part III. Printed pages 113–132, PDF 117–136.
Root element `chapter`, id `bochert-1897`.

## 1. Front matter

- Title as printed (PDF 117), three lines, ending "kann." (period dropped).
- Byline "Von Alfred Bochert in Breslau." → `<author>Alfred Bochert</author>`, full byline in a comment.
- "III." under a short rule below the byline: the part number of the series (Bd. 33, Bd. 40). Kept in the byline comment and in the `Original` comment before the chapter (main.ptx already has it).
- No abstract, date, keywords.

## 2. Divisions

None printed. The article is one run of text; short centred rules separate parts at
PDF 119 (after (3)'s proof), PDF 121 (after Theorem III), PDF 126 (after IV₁), PDF 135
(after V₃) and close the article (PDF 136). PreTeXt has no rule element: each is an XML
comment. No sections were invented.

## 3. Numbered items

| printed | PDF | class | id |
|---|---|---|---|
| (1) paragraph label | 118 | `p` | bochert-1897-par-1 |
| (2) paragraph label | 118 | `p` | bochert-1897-par-2 |
| (3) paragraph label | 119 | `p` | bochert-1897-par-3 |
| (4) paragraph label (restates Bd. 33 Satz 2; later "Satz (4)") | 120 | `p` | bochert-1897-par-4 |
| III. | 121 | theorem, title "III" | bochert-1897-thm-III |
| IV. | 125 | theorem, title "IV" | bochert-1897-thm-IV |
| IV₁. | 126 | theorem, title "IV<m>{}_1</m>" | bochert-1897-thm-IV1 |
| unnumbered "der Satz" (italic) | 127 | theorem | bochert-1897-thm-satz-u-prime |
| (5) italic statement, "als Folge desselben" | 128 | corollary, title "(5)" | bochert-1897-cor-5 |
| V. | 130–131 | theorem, title "V" | bochert-1897-thm-V |
| (6) italic statement, later "Satz (6)" | 132 | theorem, title "(6)" | bochert-1897-thm-6 |
| (7) display | 133 | md, `\tag{7}` | bochert-1897-eq-7 |
| (8) display | 133 | md, `\tag{8}` | bochert-1897-eq-8 |
| V₁. | 134 | theorem | bochert-1897-thm-V1 |
| V₂. | 134 | theorem | bochert-1897-thm-V2 |
| V₃. | 135 | theorem | bochert-1897-thm-V3 |

Footnotes: *) PDF 117 (earlier parts, errata), *) PDF 126 (Bd. 40, S. 164).

## 4. Numbering

One printed run (1)–(8) shared by paragraphs, statements and displays; theorems by Roman
numerals continuing the series. Displays (7), (8) are not the first in the article's own
display run, so they are hand-tagged. Theorems keep the bare numeral as `title`.

## 5. Macros and notation

No macros added. `[q]` (greatest integer) written as `\left[ ... \right]`. Letters
u₀, u′, u₀′, u₁′, x_i, z_i, k, k′, k₀, k₁, h, v (Werthezahl), P, s, r, m.
Relation signs: ⋜ (= stacked over <) and ≧ for "≤" and "≥", written `\leq`, `\geq`.
Multiplication dot printed as a period ("1 . 2 . . . x", "2 . 3") written `\cdot`.

## 6. Bibliography

None. Citations to Bd. 33 and Bd. 40 of the Annalen (not in this book) are inline, with XREF comments.

## 7. Figures and tables

None.

## 8. Render risks

Nested `\left[ \frac ... \right]` inside superscripts (PDF 135, 136); the long display of V₃ was broken into two rows.

## 9. Unreadable

Nothing unreadable.

## 10. Looks wrong in the original (kept as printed)

- PDF 121: "bei genügender Grösse von u" — u without subscript 0.
- PDF 124: in the list of letter counts, "[½(u − u₀)]" with u for n.
- PDF 134: "[(n−u₀)/(h+1))!^{h+1}" — square bracket closed by a round parenthesis.
- PDF 134 (V₂): "[n/(h+1)]^h!" — exponent before the factorial sign (cf. "[n/(h+1)]!^h" on PDF 135).

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1897).
