# Manifest: pincherle-1897

S. Pincherle, *Mémoire sur le calcul fonctionnel distributif*, Mathematische Annalen 49 (1897),
printed pages 325–382, PDF pages 329–386. In French. Root element `chapter`, `xml:lang="fr-FR"`.

## 1. Front matter

- Title (PDF 329): "Mémoire sur le calcul fonctionnel distributif."
- Byline (PDF 329): "Par S. Pincherle à Bologne." → `<author>S. Pincherle</author>`, full byline in a comment.
- Running head of odd pages: "Sur le calcul fonctionnel distributif." → `shorttitle`.
- No abstract, date line at the end: "Bologne, février 1897." (PDF 385), kept as a paragraph.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| Introduction (unnumbered) | section 1 | `pincherle-1897-introduction` | 329 |
| Chapitre I. Les opérations distributives dans une variété à un nombre fini de dimensions | section 2 | `pincherle-1897-chapitre-1` | 336 |
| I. Généralités | 2.1 | `pincherle-1897-chapitre-1-generalites` | 336 |
| II. Racines des opérations | 2.2 | `pincherle-1897-chapitre-1-racines` | 340 |
| III. Variétés invariantes pour une opération donnée | 2.3 | `pincherle-1897-chapitre-1-invariantes` | 344 |
| IV. Détermination des variétés invariantes dans un cas particulier remarquable | 2.4 | `pincherle-1897-chapitre-1-cas-remarquable` | 350 |
| Chapitre II. Propriétés générales des opérations distributives | section 3 | `pincherle-1897-chapitre-2` | 353 |
| I. Opérations distributives appliquées aux séries. — Quelques opérations particulières. — | 3.1 | `pincherle-1897-chapitre-2-series` | 353 |
| II. Dérivation fonctionnelle. — Développement fonctionnel de Taylor | 3.2 | `pincherle-1897-chapitre-2-derivation` | 356 |
| III. Exemple de détermination d'une classe d'opérations fonctionnelles au moyen d'une équation symbolique | 3.3 | `pincherle-1897-chapitre-2-equation-symbolique` | 360 |
| Chapitre III. Expression des opérations distributives par des séries | section 4 | `pincherle-1897-chapitre-3` | 363 |
| I. Séries ordonnées suivant les puissances de D | 4.1 | `pincherle-1897-chapitre-3-puissances-d` | 363 |
| II. Séries de première et de deuxième espèce | 4.2 | `pincherle-1897-chapitre-3-especes` | 368 |
| III. Puissances négatives de D. — Séries ordonnées suivant ces puissances | 4.3 | `pincherle-1897-chapitre-3-puissances-negatives` | 370 |
| IV. Interpolation fonctionnelle | 4.4 | `pincherle-1897-chapitre-3-interpolation` | 375 |
| Chapitre IV. Applications | section 5 | `pincherle-1897-chapitre-4` | 379 |
| I. Sur les dérivées à indices quelconques | 5.1 | `pincherle-1897-chapitre-4-indices` | 379 |
| II. Sur les équations différentielles linéaires non homogènes | 5.2 | `pincherle-1897-chapitre-4-non-homogenes` | 381 |
| Table des Matières (unnumbered) | section 6 | `pincherle-1897-table-des-matieres` | 385–386 |

Numbered articles 1–114 (cited "§ 19", "§§ 44–46"), running through the whole memoir:
`paragraphs` titled with the bare number (PreTeXt adds the period), `xml:id="pincherle-1897-art-N"`.
§ 49 is split around its theorem: `pincherle-1897-art-49`, `pincherle-1897-theorem-49`,
`pincherle-1897-art-49-suite` (empty title).

## 3. Numbered items

- Displays: numbered (1), (2), ... restarting in each chapter, label at the left. Hand-labelled
  throughout with `\tag{}`; ids `pincherle-1897-chK-eq-N`.
  - Chapitre I: (1)–(20) and (10') (`ch1-eq-10p`); (11) printed again in § 39 (tag, no id).
  - Chapitre II: (1)–(25); (8) printed again in § 60 (tag, no id; second coefficient differs).
  - Chapitre III: (1)–(32); (1) printed again in §§ 75 and 84 (tag, no id).
  - Chapitre IV: (1)–(17), (13') (`ch4-eq-13p`), (14') (`ch4-eq-14p`).
- Theorem-like blocks: one unnumbered theorem in § 49 (set off as its own statement after "le théorème suivant:") → `theorem`.
- Footnotes: marks *), **), ***), †), †† ) restarting on each page; 38 footnotes, ids `pincherle-1897-fn-*`.
- No figures, no tables except the printed Table des Matières (a `tabular`).

## 4. Numbering

The book's publication file is used unchanged; divisions number to level 2. Articles are
`paragraphs` so that their printed numbers show as titles. Equations hand-tagged.

## 5. Macros and notation

No macros added. Operations are upright/italic capitals (A, B, D, E, F, M_α, S_α, J, T, W, Z, Φ, Γ);
functions Greek; numbers Latin (the author's rule, § 3). Tailed z is plain z (conventions). Binomials
`\binom`; determinants `vmatrix`; braces `\left\{ ... \right.`.

## 6. Bibliography

No bibliography; references are in footnotes. Journal and book titles in `pubtitle`. No DOIs (1880s–1890s, none looked up: no network).

## 7. Figures and tables

None, except the Table des Matières (PDF 385–386) as a `tabular` with links to the divisions and the printed page numbers.

## 8. Render risks

`vmatrix`, `\binom`, `\left\{ ... \right.` arrays with `\displaystyle` sums (ch4 (16)); superscript text `^{\text{ème}}`.

## 9. Unreadable

Nothing unreadable.

## 10–11. See notes.md (what looks wrong in the original; judgments).

## 12. Advice for the authors

None.
