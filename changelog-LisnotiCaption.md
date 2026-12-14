# Changelog for Lisnoti Caption

> [!NOTE]
> The glyphs in this changelog are shown in the *local display font*, which
> means that *they may not look like the actual Lisnoti Caption version*.

Lisnoti Caption takes its version number from the version of Lisnoti it is made from.


## [2.012] - 2026-12-14

### Added

- Lisnoti Caption is now also available as web fonts (`.woff2`), in the same two forms as Lisnoti: `LisnotiCaption-woff2`, which serves the font by subset through `lisnoti-caption.css`, and `LisnotiCaption-woff2-monolithic`, which has one file per style and `lisnoti-caption-monolithic.css`. The family name in CSS is 'Lisnoti Caption'.

### Changed

- Derived from [Lisnoti 2.012](changelog-Lisnoti.md#2012---2026-12-14), which means it has
    - thicker stretched integral signs, and the wider spacing of the text-size multiple integrals in stylistic set `ss02`,
    - '≝', '≞', '≟', '⩻' and '⩼' (U+225D, U+225E, U+225F, U+2A7B and U+2A7C) built from Lisnoti's own glyphs,
    - thirty relations and arrows moved onto the height of their group,
    - corrected advances for '⤐' (U+2910), '⬿' (U+2B3F), the reversed primes '‵', '‶' and '‷' (U+2035 to U+2037) and, in the italics, '⸼' (U+2E3C), and
    - '჻', '⃀' and 'Ↄ' (U+10FB, U+20C0 and U+2183) in Italic and Bold Italic.

### Fixed

- Doubled points and empty contours left by the thickening have been removed from the outlines. There is no visible effect.


## [2.011] - 2026-12-10

### Changed

- Derived from [Lisnoti 2.011](changelog-Lisnoti.md#2011---2026-12-10), which means it has
    - upright integral signs as stylistic set `ss02` ('Straight integrals'),
    - the letter-like maths letters, e.g. 'ℋ' (U+210B) and 'ℝ' (U+211D), taken from Noto Sans Math,
    - '·' (Middle Dot, U+00B7) reverted to the smaller Noto Sans version,
    - the bold maths letters standing on the baseline,
    - a solid bold fraktur '𝔄' (U+1D504), and
    - even spacing on '𝚲' (U+1D6B2), '𝝠' (U+1D760) and '🞫' (U+1F7AB).


## [2.010] - 2026-12-07

### Changed

- Derived from [Lisnoti 2.010](changelog-Lisnoti.md#2010---2026-12-07), which means it has
    - stretched glyphs built from parts, e.g. '|' and '→', coming out at the size requested, and
    - '⦃' (Left White Curly Bracket, U+2983) no longer filling in its notch or kinking at its curled ends when stretched tight.


## [2.009] - 2026-12-06

### Changed

- Derived from [Lisnoti 2.009](changelog-Lisnoti.md#2009---2026-12-06), which means it has
    - `SubscriptBaselineDropMin` set to 165, and
    - the `MATH` table, OpenType `math` script declaration and Math Script-style Alternates (`ssty`) restored to Italic and Bold Italic.


## [2.008] - 2026-12-04

### Changed

- Derived from [Lisnoti 2.008](changelog-Lisnoti.md#2008---2026-12-04), which means it has
    - the redrawn 'α' (U+03B1),
    - the new script glyph weights,
    - the resized dot in the script zeros, and
    - the rebuilt Italic 'n' and 'η'.


## [2.007] - 2026-12-02

### Added

- Lisnoti Caption, a version of Lisnoti for text set small, such as footnotes, captions and tables at about 8 point. It comes in regular, italic, bold and bold italic.
- It is made from [Lisnoti 2.007](changelog-Lisnoti.md#2007---2026-12-02) by making the same changes to every glyph:
    - Glyphs are 6.6% wider, and the space between them is 6.6% wider too.
    - Strokes are heavier: vertical strokes by about 11.5% and horizontal strokes by about 9%.
    - Heights and the baseline are unchanged, apart from the extra weight of the strokes.
- Where the heavier strokes would join parts of a glyph that are separate in Lisnoti, the parts are moved apart first. This mostly affects maths relations in Bold and Bold Italic, e.g. '⪯' (U+2AAF) and '≊' (U+224A).
- Lisnoti Caption has the same characters and OpenType features as Lisnoti, including the OpenType `MATH` table in Regular and Bold.

### Unchanged from Lisnoti

- Devanagari, because its letters join one another along the headline (and to avoid breaking something I can't read).
- The chess pieces '♔' to '♟' (U+2654 to U+265F), because heavier strokes fill in their details.
- The Math Script-style Alternates (`ssty`), because they are already drawn for small sizes.
- The shade glyphs '░' '▒' '▓' (U+2591 to U+2593) are the same overall size as the full block '█' (U+2588), but the dots themselves are drawn at a similar size, i.e. not made heavier, and the proportions black are the same as in Lisnoti.
