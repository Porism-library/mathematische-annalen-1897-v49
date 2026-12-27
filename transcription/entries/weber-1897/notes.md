# Notes: weber-1897

H. Weber, *Ueber Zahlengruppen in algebraischen Körpern (Zweite Abhandlung)*, printed
pp. 83–100, PDF 87–104. The file is `source/entries/weber-1897.ptx`.

## What was done

- Pass 1: I read every page image (PDF 87–104) beside the OCR (`./scan pagetext`) and wrote
  `manifest.md`. The entry fills its pages: it begins at the head of PDF 87, and the next
  entry (Heffter) begins on PDF 105.
- Pass 2: I took the prose from the OCR and checked it line by line against zooms. I read
  every display from 300 dpi zooms, and doubtful glyphs at 600 dpi. Running heads, page
  numbers and the signature line on PDF 101 ("Mathematische Annalen. IL." and "7") are left
  out. Every printed page starts with a `<!-- page N (PDF M) -->` comment.
- Pass 3: `./scan validate` is clean, and every reference has its target. I did not build
  HTML or PDF.
- Displays per page, counted on the scan and in the file: 87:1, 88:5, 89:9, 90:8, 91:3,
  92:7, 93:3, 94:3, 95:8, 96:6, 97:6, 98:5, 99:6, 100:4, 101:4, 102:6, 103:1, 104:0. They
  agree.

## Structure and markup

- The heading is printed in two lines, "Ueber Zahlengruppen in algebraischen Körpern." and
  "(Zweite Abhandlung.)*)". I kept the placeholder title, which joins the two. A title
  cannot hold a footnote, so footnote *) ("S. diese Annalen Bd. 48, S. 433.") hangs on
  "zweiten Abhandlung" in the first sentence (PDF 87).
- The byline "Von H. Weber in Strassburg." is kept in a comment, and `<author>H. Weber</author>`.
- The unheaded opening paragraph is the chapter's `introduction`. § 1–§ 4 are sections 1–4
  with their printed titles, so nothing is renumbered.
- **Equation numbers restart in each section** (§ 1: 1–19, § 2: 1–19, § 3: 1–11 with no (6),
  § 4: 1–4 and then a second (4)). So every label is a hand `\tag{N}`, with id
  `weber-1897-eq-S-N`. The repeated (4) of § 4 (PDF 103) is `weber-1897-eq-4-4b`. A display
  of several lines with one printed label carries the tag and the id on its first `mrow`.
- The italic hypotheses 1.–4. (PDF 87, 87, 88, 91) are `assumption`s titled 1–4. The italic
  conclusions I., II., III. (PDF 92, 93) are `theorem`s titled I, II, III. The italic
  statement "1. Unter einem System associirter Zahlen …" (PDF 96) is a `theorem` titled 1.
- Unheaded italic statements, marked up as blocks under the standing rule (PDF page):
  - the definition of 𝔭₁, 𝔭₂ (91): `definition`;
  - Dirichlet's theorem "dass durch jede primitive quadratische Form …" (100): `theorem`.
    It begins with "dass", because it finishes the sentence "giebt dies den Dirichlet'schen
    Satz:";
  - the generalisation of arithmetic progressions (101): `theorem`;
  - the result on the class equation (103): `theorem`.
- The three kinds of groups of § 3, a) (98), b) (99) and c) (100), are indented paragraphs
  in the print. They are plain `p`s keeping their printed letter, with ids
  `weber-1897-group-a/-b/-c`, so that "Falle a)", "Fall b)" and "§ 3 unter c)" can be xrefs.
  a) and b) are set upright and c) is italic, so c) is `<em>`. The indented italic sentence
  "Eine dritte Art harmonischer Gruppen O''' …" (100) is an `<em>` paragraph.
- References to the hypotheses ("Voraussetzung 1.", "1) bis 4)", "§ 1, 4)"), to III ("Satz
  III"), to II, and to the sections and equations are `xref`s with `text="custom"` and the
  printed label.
- References to the first Abhandlung (vol. 48, outside this book) keep the printed words and
  an `<!-- XREF: first Abhandlung, … not in this book -->` comment (PDF 94, 98, 99, 100).
- Book and journal titles in the text and footnotes (Algebra, Lehrbuch der Algebra,
  Nachrichten …, Festschrift …, Vorlesungen über Zahlentheorie, Elliptische Functionen und
  algebraische Zahlen, Ellipt. F., Zahlentheorie) are `pubtitle`. Dedekind's paper is an
  `articletitle`, which supplies the quotation marks the print has. The book titles the
  print sets in „ “ lose their quotation marks to `pubtitle`'s italics.
- Superscript ordinals: "II<sup>ter</sup> Nachtrag" (fn, PDF 90), "f<sup>te</sup>" (90),
  "s<sup>te</sup>" (93), "n<sup>ten</sup>" (93), "m<sup>ten</sup>" (103) are written
  `^{\text{ter}}` and so on in math.
- "(mod. m)" is written `\ (\text{mod.}\ m)`, which keeps the printed period.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 87, hypothesis 2: "(Ō, ĒO') = h". Everywhere after, the class number is h'.
- PDF 88, hypothesis 3: "unabhägig".
- PDF 89: Lim(Σ 1/t^s − 1/(s−1)) = −Γ(1)*). It is printed without a prime (one would expect
  Γ'(1)). Seen at 600 dpi.
- PDF 90 (13), 92 (16), 92 (II and the line before it): the last factor is printed Q_h,
  without the prime that Q_{h'} has in (12) and (15).
- PDF 92, I: "Der Exponent n − h'". The argument needs ν − h' (the exponent in (16)). The
  page clearly prints n.
- PDF 93: "dem Voraussetzungen 1) bis 4)".
- PDF 94: "Gesaammtheit".
- PDF 97: the three conditions on V are numbered "1)", "3)", "3)".
- PDF 97 (16): y^n, not y^{(n)}. (17): "0 ≦ ξ₁ ≦ 1 . . . ." with no comma, and ≦ 1 where (9)
  has < 1.
- PDF 98: "entprechen".
- PDF 99: "Discriminante Q² D" in the italic conclusion, against Q²Δ just above. In b), (2)
  prints "=" where (3) and (4) print "≡". § 3 (10) (PDF 101) also prints "=".
- PDF 100, § 3 (9): "h'' = h'μ' = h'_g μ''". Going by (7) and (8), one would expect h'μ''.
  The single prime was checked at 600 dpi.
- PDF 103: footnote mark *) printed twice. The second ("Idealclassen ist*)") belongs to
  note **) "Ellipt. F. § 106.", which is attached there, with a comment.
- PDF 103: "nach den Modul m"; "anf andere Weise" (a turned u, checked at 600 dpi).
- PDF 103: the label (4) is used a second time in § 4.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 88, hypothesis 3: the bar over "O" in "ganzes Ideal in Ō" is very faint. Read as Ō.
- PDF 94 ((O, O')/(E, E')) and PDF 101 (11) "(ĒO', ĒO''')": the commas print like points.
  Read as commas.
- PDF 90: a stray point to the right of the χ₁, …, χ_{h'} display. PDF 100: a stray vertical
  mark after "Die". Neither is transcribed.
- PDF 103, fn *): "§§ 88, 109, 110f." The first separator may be a point. Read as a comma.

## Judgments for the reviewer

- **ν vs v** (conventions: open). The relative degree of K' in hypothesis 4 (PDF 91) and in I
  (PDF 92), and the count of real and pair-representative fields in § 2 (PDF 95–98), are read
  as ν. Inside italic text they look like an italic v. "genau ν Factoren", "ν mal" and
  "p^ν" on PDF 91 use the same glyph in upright text. The shape alone does not settle it.
- "Theorem I" (PDF 101) is linked to statement I of § 1 (the degree of K' is h', an
  irreducibility statement), **probably**. It could instead mean a theorem of the first
  Abhandlung.
- The ≦ signs of § 2 (9), (12), (16), (17) (PDF 96–97) are printed with a double bar, and
  are written `\leq` under the clarity rule and conventions.md's ≤ rule.
- PDF 96, (8): "N_a(α)", with subscript a (absolute norm) as printed.
- Statement "1." of § 2 (PDF 96) is marked up as a theorem titled 1. It is the only such
  numbered statement in § 2.

## Renumbered divisions

None. § 1–§ 4 are sections 1–4.

## Conventions to add

- ≦ / ≧ printed with a double bar (Weber, PDF 96–97) mean ≤ / ≥: write `\leq`, `\geq`.
- "(mod. m)" with its period: `\ (\text{mod.}\ m)`.
- Fraktur ideals (𝔪, 𝔞, 𝔭, 𝔓, 𝔣, 𝔬): `\mathfrak{…}`.
- Indented italic hypotheses or statements headed by an arabic numeral ("1. Die Gruppe …")
  become a block of the fitting class (`assumption` for Voraussetzungen) with the numeral as
  `title`, as with Roman numerals.
- An article whose equation numbers restart in each section: hand tags, ids
  `ENTRY-eq-S-N`.

## Not done

No HTML/PDF build (left to the worker and reviewer). No figures in this entry.
