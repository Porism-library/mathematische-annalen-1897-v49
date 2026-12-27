# Manifest: staeckel-1897-3, "Biegungen und conjugirte Systeme"

Printed pages 255–310, PDF 259–314. Entry before: basset-1897 (ends PDF 258); entry after: ahrens-1897 (begins PDF 315). The article begins at the top of PDF 259 and ends on PDF 314 with "Berlin, im October 1896." and "(Schluss folgt.)"; the rest of PDF 314 is blank.

## 1. Front matter

- Title: "Biegungen und conjugirte Systeme." (PDF 259).
- Byline: "Von Paul Stäckel in Königsberg i. Pr." (small capitals), kept in a comment; `<author>Paul Stäckel</author>`.
- No abstract, date line at the end: "Berlin, im October 1896." (PDF 314), kept as a paragraph.
- Untitled introduction (PDF 259–260) → `introduction`.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| I. Ein Verfahren aus einem Paar von Biegungsflächen neue Paare von Biegungsflächen herzuleiten | section 1 | staeckel-1897-3-part-1 | 260 |
| § 1 – § 4 of I | subsections 1.1–1.4 | staeckel-1897-3-p1-s1 … p1-s4 | 260, 265, 271, 274 |
| II. Ueber die Biegungen der Schraubenflächen | section 2 | staeckel-1897-3-part-2 | 278 |
| § 1 – § 6 of II | subsections 2.1–2.6 | staeckel-1897-3-p2-s1 … p2-s6 | 278, 281, 287, 292, 297, 300 |
| III. Ueber neue Biegungen, die aus den Biegungen der Schraubenflächen hervorgehen | section 3 | staeckel-1897-3-part-3 | 303 |
| § 1 – § 3 of III | subsections 3.1–3.3 | staeckel-1897-3-p3-s1 … p3-s3 | 303, 305, 308 |
| numbered articles 1.–45. (one run through the article) | `paragraphs` titled "1" … "45" | staeckel-1897-3-n1 … n45 | |

The § numbers restart in each Part. Subsections have `<title/>`; PreTeXt prints 1.1, 2.3 … where the page prints § 1, § 3 (see notes, "Renumbered divisions").

## 3. Numbered items

- Equations (1)–(73), one run, all `number="yes"`, ids staeckel-1897-3-eq-N.
- Hand-labelled displays (`\tag`): (I.), (I^a.), (I^b.), (I^b) restated, (II.) (first at PDF 264, id eq-II; restated PDF 266, 271, 306 without id), (II_1.), (II'.), (III.), (2'), (1'), (3'), (6'), (7'), (12'), (F.) (PDF 269, id eq-F; restated with u, v at PDF 276), (a), (b), (24'), (24''), (22'), (A.) (PDF 274 id eq-A; restated PDF 287), (A'.), (S_a), (S_{a,b}), (S'_{a,b}.), (26) and (29) restated, (34'), (36'), (37'), (39'), (40'), (43'), (45), (46) restated, (B.), (B'.), (B''.), (C.), (C'.), (C''.), (D.) and (D'.) (restated PDF 296), (E.) (twice), (U.) (three times), (51'), (53'), (54'), (51''), (53''), (55'), (55''), (57'), (60'), (60''), (65'), (V.), (V'.), (W'.), (S_a.), (Σ_a.), (Σ_a'.), (S̄_a.), (Σ̄_a.), (𝔖_I.), (𝔖_I'.), (𝔖_II.), (S_{a,a}.), (M.), (M'.) (twice).
- Theorem-like statements (italic, in quotation marks, introduced as "Satz"/"Theorem"), all `theorem` without number in print: PDF 268, 270, 270, 306–307, 310 (ids thm-geodaetisch-conjugirt, thm-translationsflaeche, thm-fundamentalgleichungen, thm-hauptbiegungslinien, thm-geodaetisch-hauptbiegung).
- Footnotes: 27 (`fn`, ids staeckel-1897-3-fn-…), marks *), **), ***) restarting on each page.
- No figures, no tables.

## 4. Numbering

Book-wide publication file (not changed). Journal mode (`porism.numbering="article"`): equations (1)–(73) come out as printed.

## 5. Macros and notation

- Added `\Chr{#1}{#2}` = `\genfrac{\{}{\}}{0pt}{}{#1}{#2}` for the Christoffel symbols {ik over l}, with subscripts written after (`\Chr{12}{1}_S`).
- Second fundamental quantities of Σ printed as upright capitals Λ, M, N; Gauss curvature of Σ upright K; principal radii upright P → `\Lambda`, `\mathrm{M}`, `\mathrm{N}`, `\mathrm{K}`, `\mathrm{P}`.
- Fraktur: 𝔈 𝔉 𝔊 𝔄 𝔅 𝔘 𝔙 𝔚 𝔖, 𝔣 𝔤 𝔥 𝔦 𝔨 𝔩 𝔪, 𝔞 𝔟 𝔠 𝔡 𝔢 → `\mathfrak{…}`.
- Elliptic functions sn, cn, dn, tn (italic in print) → `\operatorname{…}`.
- ϰ (Greek kappa, open form) → `\varkappa`; ν, μ, λ in Greek company → `\nu`, `\mu`, `\lambda`.
- φ → `\varphi`, ϱ → `\varrho`.

## 6. Bibliography

None; references are in footnotes, kept as printed with `pubtitle` for journals and books.

## 7. Figures and tables

None.

## 8. Render risks

`\tag{I$^{\text{a}}$.}`, `\tag{S$_{a,b}$}`, `\tag{$\Sigma_a$.}`, `\tag{$\mathfrak{S}_I$.}` and similar tags with math inside `\tag`: to be checked in HTML (MathJax) and PDF builds. Wide determinants on PDF 282 (UN, UM) and long displays (47), (V.), (C.) may overflow the measure.

## 9. Unreadable

Nothing unreadable. Tiny glyphs settled at 600 dpi: the exponents of the catenary (PDF 308), read as z.

## 10. Looks wrong in the original (kept as printed)

See notes.md, "What looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (historical article).
