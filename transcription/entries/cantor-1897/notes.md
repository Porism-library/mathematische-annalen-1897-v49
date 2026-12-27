# Notes: cantor-1897

Entry: Georg Cantor, *Beiträge zur Begründung der transfiniten Mengenlehre (Zweiter Artikel)*,
printed pp. 207–246, PDF 211–250. File: `source/entries/cantor-1897.ptx`.

## What was done

- Pass 1: read the OCR text of all 40 pages and every page image, wrote `manifest.md`.
- Pass 2: transcribed page by page. Prose came from the OCR, checked against zooms of every page
  (at least two zooms per page at 300 dpi). Mathematics came from the zooms (400–600 dpi where it was
  dense). Every page begins with a `<!-- page N (PDF M) -->` comment, 207 to 246.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- `source/main.ptx`: one macro added, `\Lim` (= `\mathop{\mathrm{Lim}}\limits`), for Cantor's
  "Lim" with the index set under it.
- Counts in the file: 9 sections, 68 lettered theorems, 41 proofs, 1 footnote, 327 `md` elements,
  71 displays hand-tagged with their printed labels, and a 2-item `dl` for conditions I and II.
- No figures, no tables, no bibliography.

## Renumbered divisions

The sections continue the first article's numbering (§§ 1–11 are in Math. Ann. 46, not in this
book). PreTeXt numbers them from 1:

| printed | PreTeXt | xml:id |
|---|---|---|
| § 12 | Section 1 | cantor-1897-art-12 |
| § 13 | Section 2 | cantor-1897-art-13 |
| § 14 | Section 3 | cantor-1897-art-14 |
| § 15 | Section 4 | cantor-1897-art-15 |
| § 16 | Section 5 | cantor-1897-art-16 |
| § 17 | Section 6 | cantor-1897-art-17 |
| § 18 | Section 7 | cantor-1897-art-18 |
| § 19 | Section 8 | cantor-1897-art-19 |
| § 20 | Section 9 | cantor-1897-art-20 |

- Every reference in the entry to §§ 12–20 is an `xref text="custom"` with the printed "§ n".
- The ids use the `-art-<n>` pattern. With `porism.section-number = printed` in `project.ptx`,
  `xsl/porism-*.xsl` would show "§ 12" and so on. A reviewer may want to switch that on for this
  book; that is not this job's file to change.
- References to §§ 1–11 (§ 2, 6, 7, 8, 10) are printed text followed by
  `<!-- XREF: Cantor, Erster Artikel, Math. Ann. Bd. 46, § n, not in this book -->`.

## Judgments a reviewer should check

1. **Title** (PDF 211). The page prints "Beiträge zur Begründung der transfiniten Mengenlehre." and
   puts "(Zweiter Artikel.)" below the byline. PreTeXt's schema has no `subtitle` on a chapter (I
   tried it: invalid), so the title is "… Mengenlehre (Zweiter Artikel)", as in `main.ptx`. A
   comment records the printed layout.
2. **Lettered theorems.** The statements "A. „…“", "B. „…“", … restart in each section. Each is a
   `theorem` with the bare letter as its `title`, and references use `xref text="title"`.
   - **Problem with the stylesheet:** `xsl/porism-*.xsl` treats a title made only of the letters
     I, V, X, L, C as a Roman numeral. So the theorems titled C, I and L show as "Satz C." with no
     number. All other letters show as "Satz n (A)." with a running number. This affects §§ 12–16,
     19 and 20.
   - A reviewer should decide a book-wide way to show lettered theorems.
3. **"Beweis folgt aus …"** (PDF 217, three times in § 13). Here the spaced word "Beweis" begins a
   sentence. These are plain paragraphs with `<em>Beweis</em>`, because a `proof` element would print
   "Beweis." before "folgt". Every other "Beweis." is a `proof`.
4. **Quotation marks around the statements.** A statement is kept as `<q>…</q>` when it is a
   single paragraph. Where the quotation encloses displays or runs over several paragraphs, the
   marks are `<lq/>` and `<rq/>`, because `md` is not allowed inside `q`.
5. **Equations restart in each section**, so all labels are written by hand with `\tag{n}`. The ids
   are `cantor-1897-s<§>-eq-<n>`.
6. **ϰ / x** (conventions.md, not settled). The letter is read as ϰ (`\varkappa`) throughout:
   - p. 212 (PDF 216): the subscripts of a_{ϰ+1}, …;
   - p. 231 (PDF 235): ϰ₀ … ϰ_τ, and "falls ϰ eine … endliche Zahl";
   - pp. 235–241 and 242 (PDF 239–245, 246): ϰ₀, ϰ₁, …, ϰ', ϰ'', the subscripts ϰ and ϱ_ϰ, and
     "eine endliche Zahl ϰ" on PDF 244–245.

   Cantor introduces the letter as a finite number. At this resolution the scan does not separate
   it from italic x, so a reviewer decides.
7. **ν / v** (conventions.md, not settled). The index of sequences, "endliche Zahlen ν" (PDF 211)
   and μ/ν in Sätze I and K (PDF 243) are read as ν (`\nu`) throughout. The glyph is the heavy
   Greek form, and the entry prints no Latin italic v in mathematics to compare it with. It appears
   on almost every page (PDF 211–250).
8. **Sign shapes** (each zoomed):
   - ≺ ≻ with curved arms are used for the rank of elements and sets (§§ 12–13, 15).
   - Straight < > are used for the size of segments (A' < A, p. 210, and later) and for numbers.
9. **≦ and ≧**, printed with two bars (several on PDF 221 to 250). They are written `\leq` and
   `\geq`, following conventions.md's rule for these signs.
   - Some are printed with the two bars *above* a "<": PDF 230 ("ν ≦ ϱ_ν"), 234 ("σ ≦ μ"),
     236 ("ξ ≦ α"), 238 and 239. These are also `\leq`.
   - Comments mark each place. Conventions to add: see below.
10. **Product dot.** It is printed as a low dot, "α . β" (§ 14, PDF 221–222), and written `\cdot`.
11. **Similarity sign.** It is printed as a tilde over a short bar and written `\simeq`.
12. **Cardinal and order type.** A double bar over a letter (cardinal number) is written
    `\overline{\overline{…}}`, and a single bar (order type) `\overline{…}`. A single bar over ω
    and α in (4) and (6) of § 15 (PDF 225) was checked at 600 dpi: it is single.
13. **Second (5) in § 19** (PDF 240). The page prints two displays labelled (5). Both carry
    `\tag{5}`, with ids `s19-eq-5` and `s19-eq-5-repeat`. The "(5)" in "die Gleichungen (3), (5),
    (6), (7)" (PDF 241) is linked to the second one, which is the one combined there.
14. **Cross-references that name the wrong section** (kept as printed, *without* a link, with a comment):
    - PDF 231: "Satz H, § 14". The theorem meant is § 15 H.
    - PDF 232: "Satz C, § 14". The theorem meant is § 15 C.
    - PDF 250: "Satz F, § 19". The theorem meant is § 18 F.

    A reviewer may prefer to link these to the intended theorem.
15. **Short rules** printed between blocks (PDF 212, 214, 215, 224, 226, 230, 231, 236) are
    recorded only as comments.
16. **A reader's pencil marks** "1, 2, 3, 4 …" in the margin of PDF 225 are not transcribed (comment there).

## What looks wrong in the original (kept as printed, each zoomed)

- PDF 213: "einer wohlgeordnete Menge" (Satz E, § 12) and "znsammengenommen".
- PDF 216: "uud" (Satz E, § 13).
- PDF 217: Satz H, § 13 has an opening quotation mark and no closing one. Only `<lq/>` is written.
- PDF 232: Satz E, § 16, the same: no closing quotation mark.
- PDF 219: "einen bestimmten Abschnitt B₁ von B": one would expect G.
- PDF 230: "α_{ϱ_{ν+1}} = α_{ν+1}". The left-hand α has no prime (zoomed).
- PDF 234: "+ ⋯ + ϱ_μ)" in the comparison of φ and ψ, where ϱ_λ would be expected (here μ = λ).
- PDF 238: "α₁ > β₀" in the second condition of Satz D, § 19.
- PDF 240: "α₀ = β_{−1}". This is Cantor's printed form for the predecessor, written \underline{β}_1
  on the previous page.
- PDF 242: in Satz A, § 20 the Fundamentalreihe is printed "{γ }", with no subscript.
- PDF 247: "d. h. ε' > ω₁". The subscript is small and blurred. Since ω^ω = ω₂, ω₂ would be
  expected. **This one changes the mathematics if misread: please check the scan.**
- PDF 228 (p. 224 in the print, § 15 G proof): a stray vertical stroke in "(ν₀ +|α)". It is not
  transcribed and a comment records it. Also as printed: the second and third brackets are
  joined by "⋯" without "+".
- Faint or broken marks kept at their sensible reading, each with a comment:
  - "B." with a speck (PDF 215);
  - "f''" with blurred primes (PDF 215);
  - "denjenigen" (PDF 235) and "Bewiesenen" (PDF 239), each with a damaged e;
  - a speck at the vertex of ">" (PDF 238);
  - a speck before ω (PDF 248).

## Conventions to add

- ≦ / ≧ printed with two bars, below or above the < or > (Cantor): write `\leq`, `\geq`.
- Cantor's similarity sign (tilde over a bar): `\simeq`. His "zusammengehörig" sign ∥: `\parallel`.
- Cantor's product dot (low dot, "α . β"): `\cdot`.
- "Lim" with the index under it: the macro `\Lim` (`\Lim_\nu \alpha_\nu`).
- A lettered statement ("A. „…“"): `theorem` with the letter as `title`. See judgment 2 for the
  stylesheet's Roman-numeral rule, which conflicts with the letters C, I and L.

## Not done here

No HTML or PDF build: that belongs to the worker and the reviewer. The book-wide `\Lim` macro is new.
