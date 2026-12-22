# Changelog for Lisnoti

<img src="images/lisnoti-card.svg" alt="Lisnoti font card" align="right" width="210">

> [!NOTE]
> The glyphs in this changelog are shown in the *local display font*, which
> means that *they may not look like the actual Lisnoti version*.

## [Unreleased]

- [*Next release*] Lengthen the prime glyphs in maths contexts.
    - In 2.005 the script-size prime was placed higher than in Noto Sans Math, because Noto's looked too low in $f'(x)$.
    - [lucamonaco035-wq](https://github.com/Lisnoti/Lisnoti/issues/19) pointed out that this results in prime looking slightly detached from smaller letters, e.g. in $a'$.
    - The proposed fix is to leave the upper part of the prime where it is and extend it downwards, so the new height is 313 vs old 258 and the new foot is 51 wide vs old 58 (which in effect extends the taper).
    - This (a) looks better to the author's eye, and (b) is more consistent with other maths fonts surveyed, most of which have a prime between 300 and 345 units tall.
    - This affects '′', '″', '‴' and '⁗' (U+2032, U+2033, U+2034 and U+2057) and the reversed primes '‵', '‶' and '‷' (U+2035, U+2036 and U+2037) when they are set as a superscript, e.g. $f'(x)$, at both script sizes and in all four faces.
    - Review whether the text primes should be amended to match.
    - FAOD, the placement of other superscripts is unaffected.

- [*Next release*] Make top right arm of 'α' (U+03B1) slightly narrower, i.e. reduce the widening, in Bold and Bold Italic.

- [*Next release*] The logical or sign in '⩅' (U+2A45) is malformed -- make it consistent with the logical and in '⩄' (U+2A44)

- [*Next release*] Add the dot to the bold maths zeros '𝟎' and '𝟬' (U+1D7CE and U+1D7EC), including their script sizes, to match the zero in Lisnoti Bold.
    - At present `\mathbf{0}` has a dot in LaTeX but `\symbf{0}` does not.
    - This applies to Lisnoti, Lisnoti Caption and Lisnoti Code.
    - If created for Lisnoti and Lisnoti Caption, stylistic set `ss03` ('Plain zero') should cover these too.

- [*Next release*] *Consider* adding stylistic set `ss03` ('Plain zero'), which replaces the dotted zero with a plain one.
    - Dotted zero remains the default.
    - It will cover '0' (U+0030), '⁰' (U+2070), '₀' (U+2080), '↉' (U+2189), '𝟢' (U+1D7E2), the zeros in fractions and the script-size zeros in equations, in all four faces.
    - This applies to Lisnoti and Lisnoti Caption, but not to Lisnoti Code.

- [*Next release*] *Consider* making 'fï' ('ï' with diaeresis is U+00EF) a kerning pair. Check for collisions with other accented forms of 'i' and similar letters.

- [*Next release*] *Consider* adding proportional digits `pnum` (but retain the default as tabular `tnum`).

- [*Retained as a future option*] Font substitutions or kerning to improve readability with colliding or close glyphs:
    - *Consider* substituting an 'f' or 't' with a curtailed right cross when it is followed by another glyph with a cross, i.e. in 'ff', 'ft', 'tf' and 'tt', because the crosses end up very close to each other, particularly for 'ff' and 'ft'. The substitute would have the same width.
    - *Consider* substituting an 'f' with a curtailed hook when it is followed by another glyph with a left vertical, e.g. 'bhijkl'. The substitute would have the same width.
    - *Consider* substituting an 'f' with a curtailed hook when it is followed by an 'i' with a diaeresis, i.e. 'fï' ('ï' is U+00EF). Check for collisions with other accented forms of 'i' and similar letters. (Note that this may also be addressed by a kerning change, as noted elsewhere.)

- [*Long term -- not an immediate priority*] *Consider* creating a variable weight version of Lisnoti. (There is a variable weight version of Noto Sans, but not of Noto Sans Math.)


## [2.012] - 2026-12-14

### Added

- Italic and Bold Italic now have '჻' (Georgian Paragraph Separator, U+10FB), '⃀' (Som Sign, U+20C0) and 'Ↄ' (Roman Numeral Reversed One Hundred, U+2183), which means that all four faces cover the same 5,769 characters. Noto Sans has no italic versions, so they are the Regular and Bold glyphs slanted.

### Changed

- '≝', '≞', '≟', '⩻' and '⩼' (U+225D, U+225E, U+225F, U+2A7B and U+2A7C) are now built from Lisnoti's own '=', '<', '>', '?' and letters. Previously they were the Noto Sans Math glyphs, which meant that
    - the equals sign in '≝', '≞' and '≟' did not match Lisnoti's '=',
    - the angle in '⩻' and '⩼' did not match Lisnoti's '<' and '>', and
    - in Bold and Bold Italic the small letters and question mark were thickened until their parts ran together.

### Fixed

- The stretched integral signs, i.e. the forms assembled from parts when an integral is made taller than its display size, were too thin. Affects '∫', '∬', '∭' and '⨌' (U+222B, U+222C, U+222D and U+2A0C).
    - The parts were Noto Sans Math's: their stems had the weight of the text size rather than the display size, their hooks were narrow, and the stems of the multiple integrals were closer together than in the display size.
    - There is now one set of upright parts, cut from the upright display integral of stylistic set `ss02`, and it is used both for the default slanted integrals (whose stretched forms are upright) and for `ss02`.
    - It shows only when a document asks for a stretched integral, e.g. `stretch` or `lr` in Typst.
    - '⌠', '⎮' and '⌡' (U+2320, U+23AE and U+2321) are unchanged, since they are characters in their own right.

- In stylistic set `ss02`, the stems of the text-size multiple integrals '∬', '∭', '⨌', '∯' and '∰' (U+222C, U+222D, U+2A0C, U+222F and U+2230) were closer together than in the default slanted integrals: 259 units apart against 339. The display sizes were given the slanted spacing in 2.011; the text sizes were missed.

- The maths web fonts (`Lisnoti-*-math.woff2`) did not carry the display sizes, italic corrections or stretched forms of the upright integrals of stylistic set `ss02`, so a web page that turned on `ss02` got text-size integrals in displayed equations. The one-file-per-style web fonts were not affected.

- Thirty relations and arrows inherited from Noto Sans Math sat at a different height from their mirror image or from the rest of their group. In each case the odd one out has been moved onto its group.
    - '⫤', '⫥', '⟚', '⟛', '⫪' and '⫫' (U+2AE4, U+2AE5, U+27DA, U+27DB, U+2AEA and U+2AEB) are now centred on the maths axis like the other turnstiles.
    - '⥱' (U+2971) had its arrow 88 units below the maths axis, and '⇱' (U+21F1) stood 44 units higher than '⇲' (U+21F2).
    - The others moved by between 2 and 31 units: '↾', '≲', '≻', '≼', '≿', '⊳', '⊴', '⋝', '⋦', '⋨', '⋩', '⋬', '⩺', '⪅', '⪉', '⪕', '⪗', '⪨', '⪰', '⪲', '⪸' and '⪺'.

- '⤐' (U+2910) was wider than its own advance, so it ran into its neighbours. It now has the same advance and side bearings as '⤖' (U+2916).

- '⬿' (U+2B3F) now has the same advance as its mirror image '⤳' (U+2933), i.e. 1091 units rather than 1200.

- The reversed primes '‵', '‶' and '‷' (U+2035, U+2036 and U+2037) now have the same advances and stroke spacing as the primes '′', '″' and '‴' (U+2032, U+2033 and U+2034) in all four faces. Previously they were up to 119 units wider (in Bold).

- In Italic and Bold Italic, '⸼' (Stenographic Full Stop, U+2E3C) had no width, so it overprinted the character before it.

- In Bold and Bold Italic, '🟔' (Heavy Twelve Pointed Pinwheel Star, U+1F7D4) carried an empty contour left behind by the thickening.

- Internal tidying with no visible effect in most software:
    - the 24 combining marks for symbols from Noto Sans Math, e.g. the vector arrow (U+20D7), are now recorded as marks,
    - 45 glyphs per face whose outlines ran in the wrong direction have been turned, and doubled points removed,
    - the point at which a maths accent attaches to the combining acute, hook above and comma below (U+0301, U+0309 and U+0326) is now consistent across the four faces, and
    - the fonts now declare that they cover the Unicode ranges for arrows, mathematical operators, technical symbols and mathematical alphanumerics.


## [2.011] - 2026-12-10

### Added

- Upright integral signs have been added as stylistic set `ss02` ('Straight integrals') as an alternative to the default slanted integrals on the basis that both styles are common.
    - Although Noto Sans Math 3.000 contains an upright integral stylistic set, the display versions are unusually narrow both in terms of stroke and overall glyph, and so they have been redrawn for Lisnoti to be consistent with the slanted variant.
    - The set covers '∫' to '∳' (U+222B to U+2233) and '⨋' to '⨜' (U+2A0B to U+2A1C) in all four faces, with their display sizes, script sizes and mirrored forms.
    - '⨋' (Summation with Integral, U+2A0B) has an upright display size, which Noto Sans Math doesn't draw.

### Changed

- The 33 letter-like maths letters in the Letterlike Symbols block, e.g. 'ℂ' (U+2102), 'ℋ' (U+210B), 'ℜ' (U+211C), 'ℝ' (U+211D) and 'ⅆ' (U+2146), are now the Noto Sans Math glyphs in all four faces. Previously they were the Noto Sans glyphs, which meant that
    - script 'ℋ' (U+210B) and fraktur 'ℜ' (U+211C) were drawn differently from their neighbours in the script and fraktur alphabets, e.g. '𝒢' (U+1D4A2) and '𝔔' (U+1D514),
    - they had the same weight in Bold and Bold Italic as in Regular, and
    - Italic and Bold Italic drew some of them, e.g. 'ℊ' (U+210A) and 'ℛ' (U+211B), differently from Regular and Bold.

- '·' (Middle Dot, U+00B7) has been reverted from Lisnoti's 125% enlarged version (dating from 1.x) to the Noto Sans glyph in all four faces.

### Fixed

- In Bold and Bold Italic, the maths letters made by thickening the Noto Sans Math glyphs (most of U+1D400 to U+1D7FF) sat 14 units below the baseline and stood 14 units too tall. They now stand on the baseline and match the x-height and cap height of the bold text letters.

- In Bold and Bold Italic, fraktur '𝔄' (U+1D504) was hollow -- it is now solid.

- A few glyphs inherited from Noto Sans Math that should be symmetric had more space on one side than the other. Fixing this to be symmetric means that '𝚲' (U+1D6B2) and '𝝠' (U+1D760) go from 655 units wide to 635, and '🞫' (U+1F7AB) from 600 to 700.


## [2.010] - 2026-12-07

### Fixed

- Stretched glyphs built from parts, e.g. '|', '‖', '⌈', '⌉', '⌊', '⌋', '⦀', '←', '→' and the combining overlines and underlines, now come out at the size requested. In the `MATH` table, the repeating part of each of these had a connector length of 0 at one end, inherited from Noto Sans Math 3.000, so two copies of it couldn't overlap. [lucamonaco035-wq](https://github.com/Lisnoti/Lisnoti/issues/16) reports that Typst warns about this, and that a stretched arrow could come out up to 1.2em short. Both ends of each repeating part now have the same connector length.

- When stretched tight, '⦃' (Left White Curly Bracket, U+2983) could previously fill in the notch at the middle of the bracket and push a corner out of each curled end. This was inherited from Noto Sans Math 3.000. It now uses the connector lengths of '⦄' (Right White Curly Bracket, U+2984), which are correct in Noto Sans Math.


## [2.009] - 2026-12-06

### Changed

- The OpenType parameter `SubscriptBaselineDropMin` has been set to 165 vs −30 in Lisnoti 2.004 to 2.008 and 140 in Noto Sans Math.
    - The −30 introduced in 2.004 was intended to fix uneven subscript positioning in web browser MathML rendering. For instance, the subscript '0' in 'μ₀' was being placed lower than the one in 'ε₀'. I didn't appreciate that this change would also affect subscript placement on the likes of an integral sign until pointed out by [apoorvpotnis](https://github.com/Lisnoti/Lisnoti/issues/14).
    - 2.009 restores Noto Sans Math-like subscript placement by setting the value of `SubscriptBaselineDropMin` to 165. This is Noto Sans Math's 140 scaled up to allow for Lisnoti's larger script size.
    - This change does mean that the uneven subscript placement in web browser MathML returns, but the larger script size introduced in 2.007 resulted in subscripts sitting lower, which mitigates the effect by nearly half.
    - For avoidance of doubt, subscripts on single letters are unchanged in LuaLaTeX, XeLaTeX and Word.

### Fixed

- The `MATH` table, OpenType `math` script declaration and Math Script-style Alternates (`ssty`) have been restored to Italic and Bold Italic. I dropped them in 2.007 because I didn't think anything used them, but [lucamonaco035-wq](https://github.com/Lisnoti/Lisnoti/issues/15) reports that Typst requires them to set an equation inside italic text. These changes make Italic and Bold Italic about 25% larger than in 2.008.


## [2.008] - 2026-12-04

### Changed

- 'α' (Greek Small Letter Alpha, U+03B1) has been redrawn to be more consistent with other Lisnoti small Greek letters. This is a stylistic tweak -- the glyph continues to be a cursive/traditional Greek alpha (as opposed to the small Latin single-storey 'a' style used by Noto Sans). In the previous version, the Italic and Bold Italic glyphs were slanted versions of the upright ones but now they're composed individually, which means they are about 10% narrower.

- Script glyph weights now follow a single rule in all four faces: a script glyph set at `size` of the text gets a stem of `1 - k (1 - size)` of the text stem, with k = 44% for Regular and Italic and k = 70% for Bold and Bold Italic.
    - The Unicode superscripts and subscripts (and the `sups` and `subs` glyphs) are all derived from the full-sized glyph of the same face, at 60% size. (60% scaling is unchanged.) Their stems go from 65% of the text stem to 82% (Regular, Italic) and 72% (Bold, Bold Italic).
    - This includes the signs, brackets and ordinals, e.g. '⁺', '⁽', 'ª', which were previously scaled and positioned separately.
    - Subscripts are the superscript glyphs moved down (as has always been the case for Lisnoti).
    - The Math Script-style Alternates (`ssty`) in Regular and Bold follow the same rule: 87% and 81% of the text stem in Regular, 79% and 70% in Bold.
    - Fractions, e.g. '½', and the `numr` and `dnom` figures are built from the superscript figures and take the new weight.

- The dot in the script versions of the dotted zero is now adjusted so that the space inside the zero is shared between the white and the dot in the same proportions as the full-sized zero. (Previously the dot nearly filled the Bold script zero.)

### Fixed

- Italic 'n' (Latin Small Letter N, U+006E) and 'η' (Greek Small Letter Eta, U+03B7) had stems of 95 units where 'h', 'm' etc. have 88. They are now built from the left of the 'm' and the right of the 'h'. They feed directly into the maths italic '𝑛' (U+1D45B) and '𝜂' (U+1D702).


## [2.007] - 2026-12-02

### Added

- The codepoints for the Math Script-style Alternates feature (`ssty`) in Regular and Bold are now determined using the following common rule:
    - codepoints with script versions in Noto Sans Math,
    - plain TeX symbols, e.g. '÷', '×', '≤', '→',
    - twelve big operators (e.g. '∏', '⋃'), and
    - the Mathematical Alphanumeric Symbols block *except* fraktur and script.

    This means that Regular and Bold now each have script versions of *the same* 1,119 codepoints (vs 575 and 559 in 2.006). I think this feature is used primarily by TeX for sub and super scripts (and second-level scripts).

- The superscript feature (`sups`) now covers every ASCII letter and figure, and '( ) + = −'. In 2.006 the only letter was 'n', so software using the feature (e.g. the LaTeX package `realscripts`) left the other letters at full size in superscripts such as '4th' or a footnote mark 'a'. There are no Unicode codepoints for superscript capital versions of 'S', 'X', 'Y' and 'Z' and so they have been drawn for `sups` using the same rules as for codepoints with superscript versions.

### Changed

- Mathematical sub/super scripts are now 70% of the text size, and second-level scripts 57% (vs 60% and 50% in 2.006), in line with most other maths fonts. As a follow-on change, subscripts sit lower so that a subscript stays at the same depth when a superscript is added.

- The spacing of the Math Script-style Alternates (`ssty`) now follows one rule to ensure consistency: each glyph's width is its text width scaled up, plus the same small amount for every glyph. Digits in sub/super scripts are therefore all the same width.

- Maths italic '𝑎' (U+1D44E) and maths bold italic '𝒂' (U+1D482) are now based on the single-storey glyphs in Lisnoti Italic and Bold Italic. From 2.000 to 2.006, they inherited a slanted double-storey glyph from Noto Sans Math. If the issue for Noto Sans Math was that a single-storey '*a*' looked too similar to Greek small letter alpha '*α*' (U+03B1) then that does not apply to Lisnoti because '*α*' was redrawn in 2.005. The sans-serif equivalents '𝘢' (U+1D622) and '𝙖' (U+1D656) share the same glyphs.

- Maths italic 'ℎ' (Planck Constant, U+210E) in Regular and Bold is now based on the 'h' in Lisnoti Italic, like the other maths italic letters.

- The legacy Unicode ligature glyphs 'ﬆ' (Latin Small Ligature ST, U+FB06) and 'ﬅ' (Latin Small Ligature Long S T, U+FB05) are now drawn the same as the separate letters, which is consistent with Lisnoti's treatment of the other legacy Latin ligature glyphs 'ﬀ' 'ﬁ' 'ﬂ' 'ﬃ' 'ﬄ'. In 2.006 and earlier Lisnoti inherited Noto Sans's joined-up versions.

- The block elements '▀' '▄' '█' '▌' '▐' '░' '▒' '▓' (U+2580 to U+2593) have been moved down so that they line up with the box drawing characters, e.g. '─' (U+2500) and '│' (U+2502).

### Fixed

- The dots on '∔' (Dot Plus, U+2214), '÷' (Division Sign, U+00F7), '≔' (Colon Equals, U+2254), '≕' (Equals Colon, U+2255) and '⩴' (Double Colon Equal, U+2A74) have been changed from ovals (derived from the text full stop) to round, like the dot in the other dotted maths operators, e.g. '∸' (Dot Minus, U+2238).

- In Italic and Bold Italic the superscript minus '⁻' (U+207B) and subscript minus '₋' (U+208B) are now consistent with Lisnoti's treatment of minus signs elsewhere. From 2.000 to 2.006 they were incorrectly drawn too low and shorter than the corresponding plus signs.

- The horizontal strokes in the '⹕' '⹖' '⹗' '⹘' (U+2E55 to U+2E58) glyphs are now positioned correctly. In Italic and Bold Italic, they sat beside the bracket instead of crossing it, and the closing brackets leaned backwards. In Bold, they were off the centre of the bracket's stem.

- An improved algorithm has been used to derive the Math Script-style Alternates (`ssty`):
    - The previous algorithm fitted each glyph back to its own height after adding weight, so a tall glyph kept the extra weight and a glyph that is all bar lost it. An example was that the script minus '−' ended up lighter than the script plus '+'. The new algorithm makes the same adjustment to every glyph, so strokes of the same weight in text are the same weight in scripts.
    - The previous algorithm gave a glyph no script version at all if the extra weight would cause parts of the adjusted glyph to collide, e.g. '≤' and '≥' in Bold. The new algorithm moves separate parts of a glyph apart before adding weight.

- The shades '░' '▒' '▓' (Light Shade, Medium Shade and Dark Shade, U+2591 to U+2593) have been redrawn so that they are 25%, 50% and 75% black in all four styles. Previously the medium shade was as dark as the dark shade, and in Bold and Bold Italic all three were much too dark.

### Removed

- The `MATH` table has been dropped from Italic and Bold Italic because I don't think it's ever used -- Word determines a maths font from its Regular style and `\boldmath` in LaTeX uses the Bold style. Those two styles no longer declare the OpenType `math` script.

- Math Script-style Alternates (`ssty`) have been dropped completely from Italic and Bold Italic because I don't think anything uses them. For instance, `unicode-math` uses the maths font, which is the Regular style, or the Bold style under `\boldmath`.

- Fraktur, bold fraktur, script and bold script letters no longer have script versions, so in sub/super scripts they are a plain reduction of the text glyphs. They are already heavy and adding weight made the plain and bold versions hard to tell apart. 'ℓ' (U+2113) and '℘' (U+2118) keep theirs.

- The subscript features (`subs` and `sinf`) no longer include the letters 'h k l m n p s t'. They now cover only the figures and '( ) + = −'. Unicode subscript codepoints such as 'ₙ' (U+2099) remain in the font.

- Together the removals from Italic and Bold Italic make those files about 18% smaller than in 2.006. Regular and Bold are 3.0% and 3.6% larger respectively.


## [2.006] - 2026-11-02

### Removed

- The standard ligatures (`liga`) for 'ff', 'fi', 'fl', 'ffi' and 'ffl' have been removed. Version 2.005 automatically included them as the same as the individual glyphs, which means they are pointless. The legacy ligature characters 'ﬀ' 'ﬁ' 'ﬂ' 'ﬃ' 'ﬄ' (U+FB00 to U+FB04) are still in the font.


## [2.005] - 2026-10-31

### Changed

- Greek small letter alpha '*α*' (U+03B1) has been completely redrawn to make it look like a traditional single stroke drawn alpha and ensure it is distinct compared with italic Latin small letter A '*a*' and Latin small letter alpha 'ɑ' (U+0251).

- Space to the right of lowercase 'l' (U+006C) has been reduced so that it sits closer to typical glyphs. Kerning has been added for characters whose diagonals or low strokes meet the foot of 'l', such as 'x z A X Z /'.

- Math alphabets now use the normal text glyphs 'l' and 'α':
    - 'l':
        - '&#x1D425;' (U+1D425) bold
        - '&#x1D459;' (U+1D459) italic
        - '&#x1D48D;' (U+1D48D) bold italic
        - '&#x1D5F9;' (U+1D5F9) sans serif bold
        - '&#x1D62D;' (U+1D62D) sans serif italic
        - '&#x1D661;' (U+1D661) sans serif bold italic
    - 'α':
        - '&#x1D6C2;' (U+1D6C2) bold
        - '&#x1D6FC;' (U+1D6FC) italic
        - '&#x1D736;' (U+1D736) bold italic
        - '&#x1D770;' (U+1D770) sans serif bold
        - (There is no mathematical sans serif italic in Unicode)
        - '&#x1D7AA;' (U+1D7AA) sans serif bold italic

- Double-struck versions of 'l' and 'I' have both been redrawn to be distinguishable:
    - Double-struck small *ell* '𝕝' (U+1D55D) -- added a tail using the base of '𝕛' as an exemplar
    - Double-struck capital *eye* '𝕀' (U+1D540) -- added small serifs

- The italic '*ﬀ*', '*ﬃ*' and '*ﬄ*' ligatures inherited from Noto Sans have been removed / redrawn to be the same as the individual glyphs without change, which is now consistent with other styles and other similar candidates for traditional ligatures. Updated legacy ligature characters involving 'l' to be the same as the drawn version.

- Saudi Riyal Sign '⃁' (U+20C1) has been redrawn to be more consistent with other currency signs, with sharp corners, straight edges and consistent spacing between parallel lines (which matters in particular for the bold weight).

- '⫍' (U+2ACD) and '⫎' (U+2ACE) have been redrawn to have a height consistent with '⊏' and '⊐' etc.

- The '⊂' (U+2282) family glyph pattern has been used to redraw the following (which had been omitted from the general redraw in previous versions):
    - '⥹' (U+2979)
    - '⥺' (U+297A)
    - '⥻' (U+297B)
    - '⭄' (U+2B44)

- '⨋' (U+2A0B) has been shortened to have the same height as integral signs.

- The following specific radicals have been redrawn to be consistent with the Lisnoti square root '√' (U+221A):
    - '∛' (U+221B)
    - '∜' (U+221C)
    - '؆' (U+0606)
    - '؇' (U+0607)

### Added

- Math Script-style Alternates (`ssty`) have been added for optically correct sub/super scripts and prime. (LaTeX `unicode-math` uses this OpenType feature automatically.) Sub/super scripts are now a little heavier and wider than a plain reduction of the text glyphs, so they are easier to read, and the prime in e.g. '*f*′' is now the same size as the text prime and sits just above the top of the '*f*'. (Requested in [issue #6](https://github.com/Lisnoti/Lisnoti/issues/6).)

### Fixed

- In bold maths (`\boldmath`), the accent over '𝑖', '𝑙' and '𝐼' sat left of the stem. It now sits the same as in Regular.

- Accents over a plain 'l' or 'ι' in equations were centred on the letter's whole width, so the foot or tail pushed them off the stem. They now sit over the stem.

- Accents on the f-ligatures now follow the letters.


## [2.004] - 2026-09-29

### Changed

- The brackets '( ) [ ] { }' are now taken from Noto Sans Math, which increases their height to just above the ascenders of 'b d f h k l' (instead of stopping at the height of the capitals). The drawings are Noto Sans Math's and now match other brackets in the font, e.g. '⟨ ⌈ ⌊ ⟦'. This also updates '⸨ ⸩ ⹕ ⹖ ⹗ ⹘' because these are built from '( ) [ ]'.
- The vertical line '|' now uses Noto Sans Math's narrower width.
- Lisnoti 2.001 to 2.003 declared East Asian support so that Microsoft Word would show the few full-width, half-width and East Asian characters in Lisnoti ('｛｝￩￪￫￬〒〰円圓'). But this caused line spacing and other issues in Word, and so has been reverted, which means Word will display those characters in another font. Most applications, including VS Code, Visual Studio and browsers, are unaffected and will still show these characters in Lisnoti.

### Fixed

- In Microsoft Word, line spacing is now correct and a separate '@Lisnoti' font is no longer listed in font menus. (See above change note in relation to East Asian support.)
- Equations rendered on web pages now show subscripts at one consistent height. Previously letters with descenders had lower subscripts, e.g. the '0' in 'μ₀' sat below the one in 'ε₀'. In LuaLaTeX, subscripts on single letters are unchanged, and a subscript on a tall bracketed expression such as '(a/b)₀' now sits a little higher, beside the bracket rather than below it.
- Every closing bracket is now the mirror image of its opening bracket, including the larger sizes used in equations. Previously '⁅ ⁆', '⸨ ⸩', '⹕ ⹖' and '⹗ ⹘', the large sizes of '{ }', and in bold '⸦ ⸧' and the pieces of very large round brackets, differed slightly between left and right.


## [2.003] - 2026-09-25

### Fixed

- Equations on web pages using `lisnoti.css` (the version of the web font split into subsets) now get large operators and stretchy brackets. Previously '⋃ ⋂ ∐ ⋀ ⋁ ⨀ ⨁ ⨂ ⨄ ⨆ ⅀ ∬ ∭ ∮' stayed at text size in display equations, and '⟨ ⟩ ⌈ ⌉ ⌊ ⌋ ⟦ ⟧ ⟪ ⟫' did not stretch around a fraction. The fix adds these characters, the horizontal brackets '⎴ ⎵ ⏜ ⏝ ⏞ ⏟' and seven stretchy accents to the Latin subset, which is where browsers get the stretching information. The monolithic version (`lisnoti-monolithic.css`) was never affected.
- Removed stray points left along straight edges when the bold faces were made. Although they were not visible to the naked eye, they confused software that looks for corners. The bold '>' and 68 other bold relations such as '≥ ≫ ⪈' were among those affected. The regular and italic faces had a few as well.

### Changed

- The stylesheet for the monolithic web fonts has been renamed `lisnoti-monolithic.css` (previously `lisnoti-full.css`) to match its folder, `Lisnoti-woff2-monolithic`. [lisnoti.com](https://lisnoti.com/) serves it under both names, so existing links keep working.


## [2.002] - 2026-09-25

### Changed

- The subset sign '⊂' and its relatives (41 glyphs, including '⊃ ⊆ ⊇ ⊄ ⊊ ⋐ ⟃ ⪽ ⪿ ⫅ ⫋ ⫏ ⫓') have been redrawn as straight arms joined by a semicircle. Previously the arms started to curve well before the end, because the shape was a squashed version of a rounder one.
    - '⟈ ⟉' were larger than '⊂' and now match it.
    - In bold, the two cups of '⋐ ⋑' keep the same space between them as in regular.
    - The dot in '⪽ ⪾' and the ring in '⟃ ⟄' are no longer squashed.
- In bold and bold italic, the 23 miscellaneous symbols '⌂ ☸ ♀ ♂ ♩ ♪ ♫ ♬ ♭ ♮ ♯ ⚢ ⚣ ⚤ ⚥ ⚦ ⚧ ⚨ ⚩ ⚭ ⚮ ⚯ ⚲' now come from Noto Sans Symbols Bold instead of being thickened artificially from the regular. They match the weight of bold text better and keep their parts distinct. (The Noto '⚢' glyph was faulty and had to be repaired.)

### Fixed

Windows listed the bold italic style as 'Bold Bold Italic' (for example in Notepad). It is now 'Bold Italic'.


## [2.001] - 2026-09-24

### Fixed

Corrected the vertical alignment of '∞ ⧜ ⫙ ⟒' and the colon component of the '≔ ≕ ⩴' glyphs to match the maths axis (same as '=').

The proportional to symbol, '∝', was redrawn (based on the Noto Sans Math symbol), partly to help distinguish it from the Greek alpha 'α'.

Although Lisnoti contained the full-width, half-width and East Asian characters '｛ ｝￩￪￫￬〒〰円圓', they were not displayed by Microsoft Word because it categorises them as East Asian and will only use fonts that declare they support this in the OS/2 field `ulCodePageRange`. The relevant bits have been turned on[^codepage] for Lisnoti&#xA0;2.001 and Word now displays them in Lisnoti. (Reversed in [2.004](#2004---2026-09-29), because the declaration also made Word space lines too widely.)

[^codepage]: Technically the bits declare Korean support, which Lisnoti does not have. Word and other programs will still fall back to another font for any character Lisnoti lacks, so the only effect is that Word will now use Lisnoti for the characters it does have. (JuliaMono does the same.)

> [!TIP]
> If Word does not offer 'Lisnoti' as an equation font after upgrading from v1, close all Office programs and run this in a command prompt:
>
> ```
> reg delete "HKCU\Software\Microsoft\Office\16.0\Common\MathFonts" /v Lisnoti /f
> ```


## [2.000] - 2026-09-21

Lisnoti&#xA0;2.000 is a complete rebuild of the font:

### Changed

- The base is [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans)&#xA0;v2.015 (previously v2.013).

- The maths donor is [Noto Sans Math](https://fonts.google.com/noto/specimen/Noto+Sans+Math)&#xA0;v3.000, Khaled Hosny's 2024 redesign:
    - This shifted the maths vertical alignment axis and redrew and added many glyphs.
    - Notwithstanding Noto's redesign, Lisnoti has itself redrawn the *n*-ary operators, radical sign, tick and cross family and a few other glyphs for consistency and aesthetics.
    - Lisnoti now incorporates an OpenType `MATH` table, built using the same pattern as Noto Sans Math but with Lisnoti glyph measurements. This means that **Lisnoti can now be used to typeset equations**.
- The web font files are now subset by script to optimise web page access. For instance, a Latin-only page downloads about 27&#xA0;KB per weight for Lisnoti&#xA0;2.000, against 350&#xA0;KB for the whole font previously, i.e. a reduction in download size of over 90%. (The previous monolithic approach is still available if required.)

### Added

- Three currency symbols were added, the last of which completes Lisnoti's coverage of the Unicode currency block, U+20A0 to U+20C1:
    - '৳' (U+09F3) Bangladeshi taka / Bengali rupee sign (from Noto Sans Bengali).
    - '฿' (U+0E3F) Thai baht sign (from Noto Sans Thai).
    - '⃁' (U+20C1) Saudi riyal sign (drawn from the Saudi Central Bank's published artwork).

### Removed

- WOFF ('WOFF&#xA0;1') files are no longer included on the basis that every browser now in use supports WOFF2.


## [1.001 to 1.002] - 2023 to 2025

The original Lisnoti, built by hand in [FontForge](https://fontforge.org/) from
[Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans) and four of its siblings.
v1.001 was first released in this repository in September 2023 and v1.002 was first released in January 2024 and then re-released four more times up to July 2025 under the same version number[^version-bumping].

[^version-bumping]: Using the same version for different releases of Lisnoti v1 was an oversight. In future, new releases will have higher version numbers.

These initial releases included the following core features of Lisnoti:

- **Clear visual distinction between easily confused characters.**
    - A tail was added to lower case 'l' to distinguish it from upper case 'I'.
    - A dot was added to the interior of zero '0' to distinguish it from upper case 'O'.
    - Lower case alpha 'α' was replaced with Noto Sans JP's, because Noto Sans's is too close to a roman '*a*' in italic.

    These changes were propagated e.g. to the 'ﬂ' and 'ﬄ' ligatures and accented forms.

- **Real minus sign.** Noto Sans's italics have no minus sign '−' (U+2212) of their own (they use the hyphen!). Lisnoti provides true minus signs for all styles.

- **Consistent sub and superscripts.** Noto Sans's sub and superscripts are out of alignment with each other,
  so the roman ones were rebuilt from the full-size letters. Later Lisnoti versions added subscripts 'w', 'y' and 'z' due in Unicode&#xA0;18.0.

- **Maths symbol consistency.** The *n*-ary '⋀ ⋁ ⋂ ⋃' were redrawn based on '∏' to be visually distinct from their binary partners. '∩' and '∪' were made shorter for aesthetic reasons (and to match logical operators). Noto Sans Math's arrows were scaled up by 25%, because they were too small next to the other operators. '∝' and '∞' were enlarged and reshaped by hand.

- **Kerning for code.** 'r'/'n' were separated so as not to be read as 'm'. The aggressive Noto Sans 'r'/'.' pair kerning was halved so that a full stop in `other.value` stays visible. Brackets of the same orientation were spaced apart. Combinations of `'` and `"` were separated so that `''` does not read as `"`.

- **Incorporate additional symbols.** In order to reduce risk of random font substitution, Lisnoti incorporated a selection of shapes, arrows, chess, ticks and box drawings from
  [Noto Sans Symbols](https://fonts.google.com/noto/specimen/Noto+Sans+Symbols),
  [Noto Sans Symbols 2](https://fonts.google.com/noto/specimen/Noto+Sans+Symbols+2) and
  [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP). Where no bold existed, it was created using emboldening.

