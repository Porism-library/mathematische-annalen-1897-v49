# Notes: bochert-1897

Entry: A. Bochert, "Ueber die Zahl der verschiedenen Werthe, die eine Function gegebener
Buchstaben durch Vertauschung derselben erlangen kann" (III), printed pp. 113–132, PDF 117–136.
File: `source/entries/bochert-1897.ptx`. Model: claude-opus-5-5.

## What was done

- Pass 1: I read the OCR text and the page image of all 20 pages, and wrote the manifest (`manifest.md`).
- Pass 2: The prose comes from the OCR, checked against the page images. Line-end hyphens are joined; there are no mid-line hyphenated compounds. All mathematics was read from 300-dpi zooms, and the doubtful glyphs from 600-dpi zooms (zooms are in `zoom/`). Each printed page starts with a page comment. I checked the display count on every page against the file: PDF 121: 2, 123: 8, 124: 9, 125: 6, 126: 5, 129: 7, 130: 3, 131: 4, 132: 5, 133: 8, 134: 6, 135: 6, 136: 1. PDF 117–120, 122, 127 and 128 have no displays.
- Pass 3: `./scan validate` is clean, and every reference has its target. I did not build HTML or PDF.
- No macros were added to `main.ptx`. There are no figures.

## Structure and judgments (check these)

1. **Paragraph labels (1)–(4)** (PDF 118, 118, 119, 120). They are printed at the left margin before ordinary upright paragraphs, and the text cites them ("nach (1)", "unter (3)", "Satz (4)"). Each is a `p` with an `xml:id`, its label kept as text "(1) ...", and every citation is an `xref text="custom"`. (4) is called "Satz (4)" on PDF 122 and 136, but it is set upright and only restates Satz 2 of Bd. 33, so it stays a paragraph.
2. **(5) and (6)** (PDF 128, 132) are set in italic. (5) is introduced "als Folge desselben", so it is a `corollary` titled "(5)". (6) is later cited as "Satz (6)", so it is a `theorem` titled "(6)". The build will show "Corollary (5)" and "Theorem (6)", where the page prints only "(5)" and "(6)".
3. **Theorems III, IV, IV₁, V, V₁, V₂, V₃** each have the bare numeral as `title`. The subscripted ones are written `IV<m>{}_1</m>`, `V<m>{}_1</m>` and so on. Please check how the build shows a title that contains math.
4. **The unnumbered italic "Satz"** on PDF 127 is a `theorem` with no title.
5. **Displays (7) and (8)** (PDF 133) share the run (1)–(8) with the paragraphs and statements, so they are hand-tagged `\tag{7}` and `\tag{8}`, and cited with `xref text="custom"`.
6. **Horizontal rules** (PDF 119, 121, 126, 135, 136). Short centred rules divide the article into parts, but nothing heads the parts. They are kept as comments only, and no sections were created. A reviewer may prefer unnumbered divisions instead.
7. **Words set in roman inside the italic theorems.** In III, IV, IV₁, V, V₁, V₂ and V₃, the words Function, Werthe, Werthezahl, Null and (in V₁) Zahlen are set in upright type. This follows the capital letters F, W, N, Z and not the sense, so I took it for a shortage of italic sorts and did not mark it as `<em>`. There is a comment before Theorem III. If a reviewer reads it as emphasis, `<em>` would reproduce it.
8. **The line "und (wegen [½[½(n−u₀)]] = [1/2²(n−u₀)])"** (PDF 123) begins at the left margin with "und", so it is treated as a text line with inline math, not as a display.
9. **The long display in V₃** (PDF 135, second inequality) is printed on one line. I broke it into two `mrow`s so that it fits; this is a typographic change only.
10. **The multi-line display "x_k! = 0! = 1, / [...] = [...]"** (PDF 126) is printed as two centred lines. It is one `md` with two rows.
11. **The aligned column of Grundzahlensummen** (PDF 132) is aligned at "=" as printed. Its first row has no left-hand side.
12. **The footnote on PDF 117** prints its errata one per line. A PreTeXt `fn` holds no line breaks, so they run on, separated by semicolons as printed. The last quoted phrase is in italic and is marked `<em>`.
13. **The reference to the next article** (PDF 136): "in der folgenden Untersuchung über die Classe der transitiven Gruppen" is an `xref` to `bochert-1897-2` (custom text). A `<!-- XREF -->` comment names the theorem it most likely means, the n/3 − √n bound; I did not check that against that entry.
14. **v (Werthezahl), PDF 133–136.** It is Latin italic v: a rounded v with a curl at the top left, in a Latin context ("mit v ... bezeichnet"). conventions.md still lists v/ν as open. I see no reason to read ν anywhere in this entry.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 124: the exponent in "[1/2²(n−u₀)]", after "x₂ durch", is small and worn. It reads 2 (consistent with x₂ = [½]−[1/2²] just before).
- PDF 130: the exponent in "3(2¹ − 1)" is worn. It reads 1, as the run 2¹, 2², 2³ requires.
- PDF 130: a hairline bar is printed above "Werthezahl" in Theorem V. It is not transcribed.
- PDF 132: in the last exponent of the second display, the first k is broken and looks like an l. It is read "k + k₀".
- PDF 133: a speck in "h(h+|1)". It is not a sign.
- PDF 135: the ">" in "ferner > 0" has a speck at its foot. It is read ">".
- PDF 135: an ink blot before "Function" in V₃.
- PDF 136: a speck between "Classe" and "der". It is not a hyphen.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 121: "bei genügender Grösse von u": u is printed without the subscript 0.
- PDF 124: in the list of letter counts, the third item is "[½(u − u₀)]", with u for n. The same list in Theorem IV (PDF 125) has n.
- PDF 134: the second display ends "[(n−u₀)/(h+1))!^{h+1}": a square bracket closed by a round parenthesis. Written `\left[ ... \right)`.
- PDF 134, V₂: "v ≥ [n/(h+1)]^h !", with the exponent before the factorial sign. PDF 135 has "[n/(h+1)]!^h" for the same bound.

## Conventions to add

- **⋜ (an equals sign stacked over "<", U+22DC)**, PDF 121–135, everywhere for "not greater than" (the text says "nicht mehr als q" on PDF 120). Written `\leq`, by the "plain, standard rendering" rule. One comment at its first occurrence (PDF 121) and one at PDF 122. On PDF 135 (V₃) the same meaning is printed as an ordinary ≤ with the bar below.
- **≧ (two bars under the angle)**, PDF 126 onward. Written `\geq` (existing rule).
- **A period used as a multiplication dot** ("1 . 2 . . . x", "2 . 3", "· " between factorials). Written `\cdot`.
- **Greatest-integer brackets [q]** written `\left[ ... \right]`. They are not floor signs.
- **Words set in roman inside italic statements** are not emphasis when the choice follows the initial letter (see judgment 7).
- **Printed margin labels "(1)" before ordinary paragraphs** are kept as text at the head of a `p` with an `xml:id`.

## Renumbered divisions

None.

## References out of the book

- Bd. 33, S. 584 ff.; Bd. 40, S. 157 ff. (PDF 117, footnote).
- Bd. 33, S. 588, Satz 2 (PDF 120).
- Satz 5 in Theil II = Bd. 40, S. 164 (PDF 126, with its footnote).

All of these are marked `<!-- XREF: ..., not in this book -->`.
