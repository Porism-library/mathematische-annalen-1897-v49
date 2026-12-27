# Manifest: weber-1897-2

E. v. Weber, *Theorie der Involutionssysteme partieller Differentialgleichungen erster Ordnung in beliebig vielen abhängigen und unabhängigen Veränderlichen (Erste Abhandlung)*, Math. Ann. 49, printed pages 543–572, PDF pages 547–576. The whole of each page is this entry: it starts at the head of p. 543 and ends with the closing footnote on p. 572.

## 1. Front matter

- Title as printed (PDF 547): "Theorie der Involutionssysteme partieller Differentialgleichungen erster Ordnung in beliebig vielen abhängigen und unabhängigen Veränderlichen. (Erste Abhandlung.)". `job.yml`, `survey.yml` and the comment in `main.ptx` say "Variabeln"; the page prints "Veränderlichen".
- Byline: "Von E. v. Weber in München." → `<author>E. v. Weber</author>`, with the full byline in a comment.
- Place and date at the end: "München, im Januar 1897." (PDF 576), kept as the last paragraph.
- No abstract. The unnumbered introduction (PDF 547–548) goes in `introduction`.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (introduction) | introduction | weber-1897-2-intro | 547–548 |
| Capitel I. Die Definitionsgleichungen und das allgemeine Integral des Involutionssystems | section 1 | weber-1897-2-cap-1 | 548–558 |
| Capitel II. Die charakteristische Matrix | section 2 | weber-1897-2-cap-2 | 558–564 |
| Capitel III. Die Charakteristiken | section 3 | weber-1897-2-cap-3 | 564–573 |
| Capitel IV. Reduction der Anzahl der Independenten | section 4 | weber-1897-2-cap-4 | 573–576 |

Numbered articles 1–37 (numbered straight through the chapters) are `paragraphs` titled with the bare number, `weber-1897-2-art-N`. The page prints "18." twice (PDF 562 and 563). The second one is `weber-1897-2-art-18b`, also titled "18".

## 3. Numbered items

Equations are numbered again from the start in each Capitel, so every label is set by hand with `\tag` (no `number="yes"`).

- Cap. I: (A) eq-A, (A') eq-A1, (1) eq-I-1, (B) eq-B, (B') eq-B1, (C) eq-C (printed twice, over two pages; the second part has no id), (C') eq-C1, (2) eq-I-2, (3) eq-I-3, (4) eq-I-4, (5) eq-I-5, (6) eq-I-6, (7) eq-I-7, (8) eq-I-8, (9) eq-I-9, (A'') eq-A2.
- Cap. II: (D) eq-D, (D') eq-D1, (1) eq-II-1, (α) eq-alpha, (β) eq-beta, (2)–(7) eq-II-2…eq-II-7, (γ) eq-gamma, (δ) eq-delta, (E_j) eq-Ej, a second (6) eq-II-6b and a second (7) eq-II-7b (Nr. 19, PDF 564).
- Cap. III: (1)–(27) eq-III-1…eq-III-27, plus (F_h) eq-Fh, (G_ϰ) eq-G, (H_ϰ) eq-H.
- Cap. IV: (1)–(8) eq-IV-1…eq-IV-8.
- Theorem-like statements (italic or in quotation marks, with no heading in the original), all `theorem` and unnumbered in print: thm-bourlet (Nr. 7), thm-allg-integral (9), thm-integral-m (10), thm-J0 (11), thm-reduction (11), thm-char-matrix (12), thm-C (22), thm-mu1 (23), thm-no-C (25), thm-normal (29), thm-schaar (30), thm-erzeugt (31), thm-Cm1 (32), thm-Cms (32), thm-reduction-normal (33), thm-psi (34), thm-general (36), thm-final (37).
- Footnotes fn-1 … fn-12.

## 4. Numbering

Journal volume (`porism.numbering="article"`). Equation labels are set by hand. The theorem blocks are unnumbered in print, and PreTeXt numbers them.

## 5. Macros and notation

No macros were added. Sans-serif capitals M, P, N, H are `\mathsf`. Roman L, P (Nr. 12, 13, 35) are `\mathrm`. The upright sans Greek capitals Λ, Θ, Π, Φ, Ψ, Ω are written plain. ϰ is `\varkappa` (see the notes).

## 6. Bibliography

None. The literature is cited in footnotes.

## 7. Figures

None.

## 8. Render risks

Large `array` matrices with `\left\|`. `\tag*{...}` holding two labels. `\tag{$\alpha$}`.

## 9–11.

See notes.md.
