# Manifest: horn-1897

J. Horn, "Verwendung asymptotischer Darstellungen zur Untersuchung der Integrale einer
speciellen linearen Differentialgleichung. I", Math. Ann. 49, pp. 453–472 (PDF 457–476).

## 1. Front matter

- Title as printed (PDF 457), ending "I." (the full stop is dropped in `title`).
- Byline: "Von J. Horn in Charlottenburg." → `<author>J. Horn</author>`, full byline in a comment.
- No abstract, date line at the end: "Cronberg, 4. Januar 1897." (PDF 476), kept as a closing paragraph.

## 2. Divisions

| printed | element | id |
|---|---|---|
| text before § 1 (PDF 457–458) | `introduction` | — |
| § 1. (PDF 458) | `section`, `<title/>` | `horn-1897-section-1` |
| § 2. (PDF 468) | `section`, `<title/>` | `horn-1897-section-2` |
| § 3. (PDF 471) | `section`, `<title/>` | `horn-1897-section-3` |

PreTeXt numbers the sections 1, 2, 3, as printed; nothing renumbered.

## 3. Numbered and unnumbered items

Displays: (A) hand-labelled (`\tag{A}`, `horn-1897-eq-A`); (1)–(34) run consecutively and get
`number="yes"`, ids `horn-1897-eq-1` … `horn-1897-eq-34`. (15), (18), (23), (24) are brace
systems (one number for two lines); (27)–(30) are two-line formulas with one number.

| item | page (PDF) | class | id |
|---|---|---|---|
| unnumbered Satz "Das Integral η₁ … η₂ …" | 468 | theorem | `horn-1897-theorem-asymptotic-eta` |
| unnumbered italic statement "Das Integral η̄₁ von (A) …" | 471 | theorem | `horn-1897-theorem-asymptotic-eta-bar` |
| unnumbered Satz "Die Integrale η₁, η₂ besitzen …" | 471 | theorem | `horn-1897-theorem-zeros` |
| unnumbered Satz "Sind S₁, S₂ …" | 475–476 | theorem | `horn-1897-theorem-asymptotic-y` |
| Fig. 1 … Fig. 11 | 459, 460, 462, 465, 467, 468, 469 (7, 8), 471, 472 (10, 11) | figure | `horn-1897-figure-1` … `-11` |
| footnote **) of p. 465 (target of "die zweite Fussnote auf der vorletzten Seite", p. 467) | 469 | fn | `horn-1897-fn-zeros` |

Footnotes: 28 printed notes (marks *), **), ***), † per page).

## 4. Numbering

Journal volume (`porism.numbering="article"`): equations (1)–(34) by PreTeXt, (A) by hand.
Figures distinct (publication file); captions empty, PreTeXt prints Figure 1–11 as the page's
Fig. 1–11.

## 5. Macros and notation

No macros added. Notation: upright sans-serif binomial coefficients 𝖠_μ, 𝖡_μ → `\mathsf{A}`,
`\mathsf{B}` (distinct from italic A_μ, B_μ); Fraktur 𝔊, 𝔭, ℭ (path in the y-plane) and ℜ (real
part) → `\mathfrak`; ϑ → `\vartheta`; ϱ → `\varrho`; ε → `\varepsilon`; δ; asymptotic sign ∽ →
`\sim`; η̄ → `\bar{\eta}`; left prime 'η₂ → `{}'\eta_2`.

## 6. Bibliography

None as a list; citations in footnotes only (Poisson, Lipschitz, Hankel, Jordan, Weber,
Poincaré, Kneser, Picard (in text), Pochhammer). Journal and book titles as `pubtitle`.

## 7. Figures

Eleven line drawings, cropped from the scan (no caption text in the crop):
1 (PDF 459), 2 (460), 3 (462), 4 (465), 5 (467), 6 (468), 7 and 8 side by side (469), 9 (471),
10 and 11 (472). Each with a `description`.

## 8. Render risks

`\mathfrak`, `\mathsf` (standard amsfonts/LaTeX); `\text{,,}` for ditto marks; `vmatrix` in a footnote.

## 9. Unreadable

Nothing unreadable.

## 10. Looks wrong in the original (kept as printed)

See notes.md, "Kept as printed".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1897 publication).
