# Changelog for Lisnoti Code

<img src="images/lisnoti-code-card.svg" alt="Lisnoti Code font card" align="right" width="210">

> [!NOTE]
> The glyphs in this changelog are shown in the *local display font*, which
> means that *they may not look like the actual Lisnoti Code version*.

## [Unreleased]

- [*Next release*] To help spot constructs with special meanings in code, consider
    - adding small spaces to '.' when surrounded by letters, e.g. in `parent.child`, and
    - adding small spaces and maybe condensing '::' when surrounded by letters, e.g. in `parent::child` .

- [*Next release*] Add the dot to the bold maths zeros '𝟎' and '𝟬' (U+1D7CE and U+1D7EC), to match the zero in Lisnoti Code Bold.
    - This will be inherited from Lisnoti.
    - For avoidance of doubt, the Lisnoti 'Plain zero' stylistic set being considered would not be carried over to Lisnoti Code -- it would keep its dotted zero and its `ss03` would be unchanged.

## [0.907] - 2026-12-14

### Changed

- Inherited from the [Lisnoti 2.012 update](changelog-Lisnoti.md#2012---2026-12-14):
    - '≝', '≞', '≟', '⩻' and '⩼' (U+225D, U+225E, U+225F, U+2A7B and U+2A7C) are now built from Lisnoti's own '=', '<', '>', '?' and letters.
    - Thirty relations and arrows, e.g. '⫤' (U+2AE4), '⥱' (U+2971) and '⇱' (U+21F1), have been moved onto the height of their mirror image or group.
    - '⤐' (U+2910) and '⬿' (U+2B3F) have corrected advances.
    - The reversed primes '‵', '‶' and '‷' (U+2035 to U+2037) have the same advances as the primes.
    - In Italic and Bold Italic, '⸼' (U+2E3C) now has a width.
    - Italic and Bold Italic now have '჻', '⃀' and 'Ↄ' (U+10FB, U+20C0 and U+2183).
    - In Bold and Bold Italic, '🟔' (U+1F7D4) no longer carries an empty contour.
- For avoidance of doubt, the fixes to the stretched integral signs and to stylistic set `ss02` in Lisnoti 2.012 do not apply: Lisnoti Code has no `MATH` table and its `ss02` is 'Short hyphen'.


## [0.906] - 2026-12-10

### Changed

- Inherited from the [Lisnoti 2.011 update](changelog-Lisnoti.md#2011---2026-12-10):
    - The letter-like maths letters, e.g. 'ℋ' (U+210B) and 'ℝ' (U+211D), are now the Noto Sans Math glyphs in all four faces, and take the bold weight in Bold and Bold Italic.
    - '·' (Middle Dot, U+00B7) has been reverted to the smaller Noto Sans version.
    - In Bold and Bold Italic, the maths letters now stand on the baseline and match the x-height and cap height of the bold text letters.
    - In Bold and Bold Italic, fraktur '𝔄' (U+1D504) is no longer hollow.
    - '𝚲' (U+1D6B2), '𝝠' (U+1D760) and '🞫' (U+1F7AB) are evenly spaced.
- For avoidance of doubt, Lisnoti 2.011's 'Straight integrals' stylistic set is not carried over: it is aimed at maths typesetting, not writing code. `ss02` remains 'Short hyphen', and the integral signs themselves, e.g. '∫' (U+222B), remain in the font in their slanted form.


## [0.905] - 2026-12-04

### Changed

- Inherited from the [Lisnoti 2.008 update](changelog-Lisnoti.md#2008---2026-12-04):
    - 'α' (Greek Small Letter Alpha, U+03B1) has been redrawn to be more consistent with other Lisnoti small Greek letters, with the accented forms and the maths alphas derived.
    - Unicode superscripts and subscripts (and the `sups` and `subs` glyphs) are derived from the full-sized glyph of the same face, and now have heavier stems: 82% of the text stem in Regular and Italic and 72% in Bold and Bold Italic (vs 65% before).
    - The dot in the script versions of the dotted zero has been adjusted so that it no longer nearly fills the zero in Bold.
    - Italic 'n' (U+006E) and 'η' (U+03B7) were rebuilt from the 'm' and the 'h' so that their stems match.

## [0.904] - 2026-12-02

### Changed

- Inherited from the [Lisnoti 2.007 update](changelog-Lisnoti.md#2007---2026-12-02):
    - Round dots on '∔' (U+2214), '÷' (U+00F7), '≔' (U+2254), '≕' (U+2255) and '⩴' (U+2A74).
    - Maths italic '𝑎' (U+1D44E) and maths bold italic '𝒂' (U+1D482) based on the single-storey glyphs in Lisnoti Italic and Bold Italic. The sans-serif equivalents '𝘢' (U+1D622) and '𝙖' (U+1D656) share the same glyphs.
    - Maths italic 'ℎ' (Planck Constant, U+210E) in Regular and Bold based on the 'h' in Lisnoti Italic, like the other maths italic letters.
    - 'ﬆ' (U+FB06) and 'ﬅ' (U+FB05) redrawn to look the same as the constituent letters.
    - In Italic and Bold Italic, corrected superscript minus '⁻' (U+207B) and subscript minus '₋' (U+208B).
    - In Bold, Italic and Bold Italic, corrected horizontal strokes in the '⹕' '⹖' '⹗' '⹘' (U+2E55 to U+2E58) glyphs.
- The block elements '▀' '▄' '█' '▌' '▐' '░' '▒' '▓' (U+2580 to U+2593) now fill the same cell as the box drawing characters, with wide forms used in a run, as for box drawing.
- The shades '░' '▒' '▓' (U+2591 to U+2593) have been redrawn with staggered round dots so that they are 25%, 50% and 75% black, as in Lisnoti 2.007.

### Removed

- The OpenType superscript and subscript features (`sups`, `subs` and `sinf`) are no longer carried over from Lisnoti. The superscript and subscript characters themselves, e.g. '²' (U+00B2) and 'ₙ' (U+2099), remain in the font.
- For avoidance of doubt, none of Lisnoti 2.007's larger set of Math Script-style Alternates (`ssty`) is carried over (as was the case for 0.903).

## [0.903] - 2026-11-02

### Added

- Lisnoti Code NL, the same font with no ligatures, for applications that cannot turn them off. Every character is drawn on its own and has the same width as in Lisnoti Code. The spaces, the hyphen and the box drawing still adapt to their neighbours (`calt`), and the stylistic sets `ss01` and `ss02` remain. It is available as desktop fonts only, in [LisnotiCodeNL-ttf.zip](https://github.com/Lisnoti/Lisnoti/releases/latest/download/LisnotiCodeNL-ttf.zip).

### Changed

- Inherited from the [Lisnoti 2.005 update](changelog-Lisnoti.md#2005---2026-10-31):
    - Redrawn Greek small letter alpha '*α*' (U+03B1), and the mathematical alphas that use it.
    - Less space to the right of 'l' (U+006C), with kerning where diagonals or low strokes meet its foot, as in 'lx' or 'lA'.
    - Redrawn double-struck '𝕝' (U+1D55D) and '𝕀' (U+1D540).
    - Italic '*ﬀ*', '*ﬃ*' and '*ﬄ*' the same as the separate letters.
    - Redrawn '⃁' (U+20C1), '⫍' '⫎', '⥹' '⥺' '⥻' '⭄', '⨋', and the radicals '∛' '∜' '؆' '؇'.
- Brackets have one or two units less room outside them. That room is measured from the letters, and 'l' is now narrower.

### Removed

- Nothing of Lisnoti 2.005's script-style alternates (`ssty`) is carried over. They only serve equations, which need Lisnoti's `MATH` table.
- Inherited from the [Lisnoti 2.006 update](changelog-Lisnoti.md#2006---2026-11-02): no standard ligatures for 'ff', 'fi', 'fl', 'ffi' and 'ffl'. The standard ligatures (`liga`) are now only Lisnoti Code's own operator ligatures.

## [0.902] - 2026-09-29

### Changed

- Inherited from the [Lisnoti 2.004 update](changelog-Lisnoti.md#2004---2026-09-29):
    - Taller brackets and symmetric bracket pairs.
    - Narrower `|`.
    - No longer declares support for East Asian characters, which fixes Word's line spacing but also means that Word shows Lisnoti Code's full-width, half-width and East Asian characters `｛ ｝￩￪￫￬〒〰円圓` in another font.
- More space round the thin punctuation `. , ; : ! ·`, the brackets `( ) [ ] { }` and the slashes `/ \`, 40&#xA0;units each side, so that a `;` or `:` is easy to spot and `a[i]` or `a/b` does not crowd.
- More room outside brackets for readability.
- Shorter `^` to be more consistent with most coding fonts.

## [0.901] - 2026-09-25

The first release of Lisnoti Code as a font family of its own. It is built from Lisnoti&#xA0;2.003 and replaces 'Lisnoti Code WS'. (Version 0.900 was a trial used only on [naxp.org](https://naxp.org) and was not released here.)

### Added

- Spaces that tell words from indentation, as a contextual alternate (`calt`). A space between two words keeps Lisnoti's own width, and a space in a run of spaces, or next to a box-drawing character, is 500&#xA0;units wide (an en space). With `calt` off, every space is 380&#xA0;units, between the two.
- Box-drawing characters as wide as the spaces beside them, so the output of `tree` and similar tools lines up.
- A hyphen drawn as a minus, because in code it usually is one. Between two letters, digits or underscores, as in `max-width` or `n-1`, it is shorter (`calt`).
- Standard ligatures (`liga`) for `==` `===` `!=` `!==`, `<=` `>=`, `->` `<-` `=>`, and Julia's pipes `|>` `<|` and their multi-bar forms. A ligature is used only when the whole run of operator characters matches it, so `<==` and `-->` stay as they are.
- Stylistic sets for choosing features one group at a time: `ss02` the short hyphen, `ss03` the equality ligatures, `ss04` the relation ligatures and `ss05` the arrow and pipe ligatures. `ss01` remains Lisnoti's chancery script capitals.
- Web fonts in the same two forms as Lisnoti: split into subsets with `lisnoti-code.css`, and one file per style with `lisnoti-code-monolithic.css`. The stylesheets switch `calt` off in WebKit (Safari, and every browser on an iPhone or iPad), which lays out the narrow and wide spaces at one width and draws them at another.

### Changed

- Everything else comes from Lisnoti&#xA0;2.003 rather than Lisnoti&#xA0;1.002: the character set, the drawings and the kerning. See the [Lisnoti changelog](changelog-Lisnoti.md).

### Removed

- The OpenType `MATH` table, and the glyphs only that table used. Use Lisnoti for equations.

### Deprecated

- 'Lisnoti Code WS' is superseded by Lisnoti Code. It stays in `font-LisnotiCodeWS (deprecated)/` for now.

## [Lisnoti Code WS] - 2024 to 2025

'Lisnoti Code WS' was an experimental variant of Lisnoti&#xA0;1.002 whose space was 40% wider, so that indentation stood out. It had no version number of its own.

- Added in July 2024.
- Withdrawn in May 2025.
- Restored in July 2025, with the updated arrows of Lisnoti&#xA0;1.002's last re-release.
