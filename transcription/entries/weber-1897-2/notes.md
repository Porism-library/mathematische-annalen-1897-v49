# Notes: weber-1897-2 (E. v. Weber, Involutionssysteme, Erste Abhandlung)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md) and conventions.md.
- Pass 1: manifest.md.
- Pass 2: transcribed the whole entry, PDF 547–576 (printed 543–572), into `source/entries/weber-1897-2.ptx`. The prose comes from the OCR, checked against zooms. All mathematics was read from zooms at 300–900 dpi. Each printed page has a `<!-- page N (PDF M) -->` comment.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF was built.
- No macros were added to `main.ptx`. No figures.

## Structure decisions

- The four "Capitel" are `section`s, with the Roman numeral kept in the `<!-- Original -->` comment. They are not renamed: PreTeXt numbers them 1–4 where the page prints I–IV. The text's references "Cap. III" and "Cap. IV" (PDF 547) are `xref text="custom"` with the printed numeral.
- Articles 1–37 are `paragraphs` titled with the number. References "Nr. N" are `xref text="custom"`.
- **Nr. 18 is printed twice** (PDF 562 and 563). Both are kept as "18", with ids `weber-1897-2-art-18` and `weber-1897-2-art-18b`.
- The equation numbers start again in each Capitel, and Nr. 19 (PDF 564) prints a second (6) and (7) after those of Nr. 17/18. Every label is a hand `\tag`, and references use `text="custom"`.
- Italic statements (some in „…“) are marked up as unnumbered `theorem` blocks (the reviewers' standing rule). PreTeXt will add a heading, "Theorem", that the page does not print. The quotation marks around such statements are dropped and recorded in comments. Where only part of a sentence is italic (thm-psi, PDF 574: "Dann bilden … wieder ein Involutionssystem,"), the theorem holds the italic part and the sentence goes on in the next paragraph.
- Italic definitions inside a running paragraph (Normalsystem, Charakteristik, …) are `<em>`/`<term>` rather than blocks.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Capitel I | section 1 | weber-1897-2-cap-1 |
| Capitel II | section 2 | weber-1897-2-cap-2 |
| Capitel III | section 3 | weber-1897-2-cap-3 |
| Capitel IV | section 4 | weber-1897-2-cap-4 |

## Conventions to add

- Weber prints some capitals in a sans-serif face: M, P, N (Nr. 6 on), H (Nr. 17), sans H with a subscript in (H_ϰ). These are written `\mathsf{M}`, `\mathsf{P}`, `\mathsf{N}`, `\mathsf{H}`. In Nr. 12, 13 and 35 the matrix entries L and P are roman upright: `\mathrm{L}`, `\mathrm{P}`. The upright sans Greek capitals (Λ, Θ, Π, Φ, Ψ, Ω) are written as plain `\Lambda` etc.
- ϰ: the index in Λ^{(ϰ)}, (G_ϰ), (H_ϰ), ψ^{(ϰ)} (PDF 564–576) is written `\varkappa`. Its glyph differs from the italic x of x_1 on the same pages (zoom: PDF 564, "(ϰ = 1, 2 ··· n − ν)" compared with "x_1, x_2 … x_{m-1}" lower on the same page). conventions.md leaves x/ϰ open, so **this needs a reviewer's decision**. Every occurrence from PDF 564 to the end is affected.
- ν: written `\nu` throughout, beside μ (N = μn + ν). conventions.md leaves v/ν open. Here ν is always the Greek partner of μ, in every formula from PDF 548 to the end. **This needs a reviewer's decision** (one decision for all occurrences).
- Ditto marks in the table of Nr. 8 (PDF 554) are set as „ inside `\text{}`.

## Unreadable

- PDF 565, equation (6), first fraction: the subscript of p is broken in the print (it shows as a colon). I supplied l, as the next fraction ∂p^k_j/∂x_l requires, and left an `UNREADABLE` comment.

## What looks wrong in the original (kept as printed)

Each was zoomed and confirmed on the page.

- PDF 548, (A'): the third column prints "−p^b_μ + p^b_μ = 0" (p, not φ) in all three rows.
- PDF 553, (4): the last fraction is ∂u_j/∂x_k (one would expect x_h). Also "∂²u_i/∂x_k ∂u_l" (one would expect ∂x_l).
- PDF 554: "in den Ausdrücken φ^k_{ij}" (ψ elsewhere); "Functionen von x_1 … x_n" (x_m expected).
- PDF 556, (8): the last argument is printed x_ω (or an italic w), where x_m is expected.
- PDF 555: "zwei benachbarte.Elemente": a full stop with no space.
- PDF 559: the second line prints P^{lh}_{as} (P^{bh}_{as} expected).
- PDF 564: "die Punktmannigfaltigkeit M der Nr. 22": the manifold M was defined in Nr. 12. Kept without a link. Also "λ_{μ+1}, λ_{μ+2} … λ_μ" (λ_m expected), and "Λ_3^{(ϰ)} λ_2" in the factorisation of K (λ_3 expected).
- PDF 557, (A''): the superscript of the first ψ_1 looks like t or l; read as b, as in the rest of the line.
- PDF 572, (25), (26): there is no dx_1 on the right side.
- PDF 574: "vermöge der Relationen (3), pag. 6": there is no page 6; probably Nr. 6, whose (3) is linked.
- PDF 570: "K zerfällt dann in n − 1 Linearfactoren Λ_1 … Λ_{n−ν}" (n − ν expected).
- PDF 576: "für die Grössen x , z¹…": a gap after x, as if a subscript were missing.

## Judgments for the reviewer

- Title: the printed "Veränderlichen" is used, not the "Variabeln" of job.yml/survey.yml/main.ptx comment (PDF 547). The comment in main.ptx was not changed (only macros may be added there).
- Intro, PDF 547: the page prints the footnote mark **) twice, after "lassen" and after "Bourlet". The one footnote is attached to "lassen" (its subject, König's and Bourlet's work, fits both). The second mark is recorded in a comment.
- fn-8 (PDF 552), "Vgl. die Anmerkung pag. 547": linked to the footnote on printed p. 547 (fn-6, "Bourlet, l. c. pag. 36").
- "(D) p. 554" (PDF 568) is linked to the display (D) on printed p. 554.
- (C) is printed in two braces, both labelled (C), across PDF 550/551. Both are kept, with two tags. References point to the first.
- (B) and (C) are set as `array`s with their internal labels (1), (2), (3) written into the lines. The line breaks follow the page.
- Equation (B), PDF 550: a speck before K^{bt}_{aa'r} is not transcribed. A stray mark after the first "+" of (15) (PDF 568) and after p^b_1 in (2) (PDF 574) is not transcribed either.
- Article 11, PDF 557: "in dən" (the e of "den" is damaged in the print) is written "den". PDF 571: "allgemein:n" is written "allgemeinen".
- Spaced type for names (König, Bourlet, Lie, Mayer) and for "allgemeine Integral", "Normalsystem", "eins" is not marked as emphasis. "allgemeine Integral", "Normalsystem", "Charakteristik" are `<term>`.

## Display count

Each page's displays were counted against the file while transcribing (one `md` per printed display; a display of several lines is one `md` with several `mrow`s).
