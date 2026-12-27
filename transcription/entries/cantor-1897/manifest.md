# Manifest: cantor-1897

Georg Cantor, *Beiträge zur Begründung der transfiniten Mengenlehre* (Zweiter Artikel),
Mathematische Annalen 49 (1897), printed pages 207–246, PDF pages 211–250 (PDF = printed + 4).
German. The entry begins with its own heading on p. 207 and ends on p. 246 with "Halle, März 1897."
The next entry (basset-1897) begins on a new page (p. 247).

## 1. Front matter

- Title (p. 207): "Beiträge zur Begründung der transfiniten Mengenlehre." Byline "Von Georg Cantor
  in Halle a/S." Below the byline: "(Zweiter Artikel.)". A chapter has no `subtitle` in this
  schema (tried: invalid), so the title is "Beiträge zur Begründung der transfiniten Mengenlehre
  (Zweiter Artikel)", as in `main.ptx`'s comment; the printed arrangement is in a comment.
- Author: Georg Cantor (`<author>`), byline kept in a comment.
- Running heads: "G. Cantor." (even), "Zur Begründung der transfiniten Mengenlehre II." (odd). Not transcribed.
- No date, abstract or acknowledgement; closing line "Halle, März 1897." (p. 246) kept as a paragraph.
- Signature marks "Mathematische Annalen. IL." and "15", "15*", "16", "16*", "17" at page feet: not transcribed.

## 2. Divisions

The sections continue the numbering of the first article (§§ 1–11, Math. Ann. 46, not in this book).

| printed | page (PDF) | title | xml:id |
|---|---|---|---|
| § 12 | 207 (211) | Die wohlgeordneten Mengen | cantor-1897-art-12 |
| § 13 | 210 (214) | Die Abschnitte wohlgeordneter Mengen | cantor-1897-art-13 |
| § 14 | 216 (220) | Die Ordnungszahlen wohlgeordneter Mengen | cantor-1897-art-14 |
| § 15 | 221 (225) | Die Zahlen der zweiten Zahlenclasse Z(ℵ₀) | cantor-1897-art-15 |
| § 16 | 226 (230) | Die Mächtigkeit der zweiten Zahlenclasse ist gleich der zweitgrössten transfiniten Cardinalzahl Alef-eins | cantor-1897-art-16 |
| § 17 | 229 (233) | Die Zahlen von der Form ω^μ ν₀ + ω^{μ−1} ν₁ + ⋯ + ν_μ | cantor-1897-art-17 |
| § 18 | 231 (235) | Die Potenz γ^α im Gebiete der zweiten Zahlenclasse | cantor-1897-art-18 |
| § 19 | 235 (239) | Die Normalform der Zahlen der zweiten Zahlenclasse | cantor-1897-art-19 |
| § 20 | 242 (246) | Die ε-Zahlen der zweiten Zahlenclasse | cantor-1897-art-20 |

PreTeXt numbers these sections 1–9 (renumbered; see notes). The ids follow the `-art-<n>` pattern
that `xsl/*.xsl` (`porism.section-number = printed`) can show as "§ 12".

## 3. Numbered items

Theorem-like statements: lettered "A.", "B.", … in quotation marks and italics, restarting in each
section; marked up as `theorem` with the letter as `title`; ids `cantor-1897-s<§>-<letter>`.
Proofs headed "Beweis." are `proof`; "Beweis folgt aus …" (three times in § 13) are plain paragraphs.

| § | letters (page) |
|---|---|
| 12 | A (208), B (208), C, D, E (209) |
| 13 | A, B (211), C, D, E (212), F, G, H, I, K (213), L, M (214), N, O (215) — no J |
| 14 | A, B (216), C, D, E, F (217), G, H (218), I (220) |
| 15 | A, B (221), C (222), D, E, F (223), G, H (224), I, K (225) — no J |
| 16 | A, B, C, D (227), E, F (228) |
| 17 | — |
| 18 | A (231–232), B, C, D, E (233), F (234) |
| 19 | A (236), B (237), C, D, E, F, G, H (238), I, K (239) |
| 20 | A, B (242), C, D (243), E, F (244), G, H (245) |

Conditions I and II of the definition of a well-ordered set (§ 12, p. 207): a narrow `dl`,
ids `cantor-1897-condition-I`, `-II`, cited "Bedingung II" with `xref text="title"`.

Equations: numbered at the left, (1), (2), … restarting in each section, so all hand-labelled
with `\tag{n}`; ids `cantor-1897-s<§>-eq-<n>`.

| § | labels (page) |
|---|---|
| 13 | (1)–(3) (210), (4)–(6) (210) |
| 14 | (1)–(7) (217), (8)–(14) (218), (15)–(22) (219), (23), (24) (220) |
| 15 | (1)–(8) (221), (9)–(11) (222) |
| 17 | (1)–(4) (229), (5)–(7) (230), (8), (9) (231) |
| 19 | (1) (235), (2)–(7) (236; (5) printed twice: `s19-eq-5`, `s19-eq-5-repeat`), (8)–(16) (237) |
| 20 | (1), (2) (242), (3), (4) (244) |

Footnotes: one, *) on p. 207 (`cantor-1897-fn-wohlgeordnet`). Figures, tables: none.

## 4. Numbering scheme

Journal volume, `porism.numbering="article"`. Displays hand-tagged; theorems carry letters as titles.

## 5. Macros and notation

- Added to `docinfo/macros`: `\Lim` = `\mathop{\mathrm{Lim}}\limits` (Cantor's "Lim" with ν set under it).
- ≺ ≻ (rank) `\prec \succ`; < > (size of segments and numbers) `\lt \gt`; ≃ (similarity,
  printed as a tilde over a bar) `\simeq`; ∥ (zusammengehörig) `\parallel`.
- Order type: single bar `\overline{M}`; cardinal number: double bar `\overline{\overline{M}}`.
- Predecessor: underlined `\underline{\alpha}_1`.
- Gothic 𝔞 (cardinal number) `\mathfrak{a}`; ℵ `\aleph`.
- Product printed as a low dot "α . β": `\cdot`.
- ϱ `\varrho`, φ `\varphi`, ε `\varepsilon`, ϰ `\varkappa` (see notes).

## 6. Bibliography

None. One footnote cites Math. Ann. XXI and the *Grundlagen* (pubtitle); § 17 cites Bd. XXI, pag. 585.

## 7. Figures and tables

None.

## 8. Render risks

`\overbrace` with numbers (p. 224); `\ddots` continued fraction (p. 241); `\Lim` macro.

## 9. Unreadable

Nothing unreadable. Faint readings listed in notes.

## 10. Looks wrong in the original (kept)

See notes.md, "What looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (historical text).
