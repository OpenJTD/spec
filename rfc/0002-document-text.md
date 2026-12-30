# RFC 0002: DocumentText Content Extents and Text Interpretation

## Scope and evidence

This RFC records body extents, text encoding, inline content, and associated properties. Stored data and relationships belong to interpretation. HTML/SVG/PDF projection, substitute fonts, wrapping approximations, and table reconstruction belong to implementations.

The recorded profiles include early local documents, controlled Ichitaro 2026 cases, and later ruled-flow observations. Their authoring generations and evidence scopes differ.

Offsets below are bytes from the owning logical stream unless stated otherwise. [RFC 0007](0007-records-and-ruled-flow.md) describes record framing and trailing style events.

This RFC carries forward the cited research. The reported observations were not independently reproduced during this consolidation. The text, inline, and paragraph cases have source-record links below. Their input-level reproduction materials and authoring-version coverage are not fully linked here.

## Named content extent

| Offset | Observed form |
| --- | --- |
| 0–7 | ASCII `SsmgV.01` |
| 20–27 | ASCII `TextV.01` |
| 28–31 | BE-u32 content length N |
| 32 onward | N UTF-16 code units of body content |
| `32 + 2 * N` onward | Trailing style region in the observed profile |

The complete 32-bit value counts UTF-16 code units, not characters. Visible text can begin at byte 32 without `0x001f`; the absence of that marker does not make the prologue non-text.

Trailing styles lie outside the body extent. An extent beyond the available bytes indicates incomplete input. The named-stream layout does not identify the ownership or continuity of arbitrary physical-file fragments.

## Indexed content extents in older streams

A separate local observation covers 22 indexed `/DocumentText` streams
with 69 body parts. These are aggregate results from restricted inputs.
The authoring versions of these 22 files remain open.

**Observed structure.** After `SsmgV.01`, three BE-u32 fields at bytes
8, 12 and 16 give the directory entry count, block size 256 and block
count B. The terminal directory starts at byte `20 + 256 * B`. Each entry
contains BE-u32 values `[id, 0, byte_length, k, k]` followed by k zero-based
BE-u32 block indexes. In these examples k equals `ceil(byte_length / 256)`.
Each allocation is contiguous and the allocations cover every block once.
Four zero bytes follow the last directory entry.

ID zero addresses the final allocation, beginning with `QLSTV.01`.
A BE-u32 count C is followed by C BE-u32 pairs
`(UTF-16 unit count, part ID)` and one final BE-u32. C equals the
directory entry count minus one. The final word is 0 in 21 streams and
1 in one stream. Its meaning is unknown.

**Index length.** The eight-byte signature, count, pairs and final word
occupy `16 + 8 * C` bytes before padding. At C = 30 the index fills one
256-byte block. At C = 31 it needs 264 bytes. The count of body parts
and the count of storage blocks occupied by the index are distinct.

**Separate report.** In the [Ichitaro 2026 sample table in rjtd PR #30](https://github.com/OpenJTD/rjtd/pull/30),
the three-part files have a final word of 2. Of the three 31-part files,
two have 30 and one has 1. These inputs were unavailable for this check.
The range of allowed values and any dependence on C remain open.

**Cross-check.** For IDs 1 through C, read twice the indexed unit count
in bytes by following the listed blocks in order. Check that this fits the entry's
byte length. Compare the combined units with the line ranges in
[RFC 0005](0005-layout-marks-and-pages.md). Keep the original stream
offset for each interval. The bytes between the text end and the entry
end can contain local styles. Allocation padding follows the entry end.
A record may cross a part boundary, so a logical interval can occupy
several disjoint source ranges.

**Noncontiguous allocation.** In the [Tokushima Prefecture JTD](https://www.pref.tokushima.lg.jp/file/attachment/145924.jtd)
identified in [corpus issue #3](https://github.com/OpenJTD/corpus/issues/3),
the 94,464-byte stream has two indexed parts of 22,037 and 22,028 units.
Read the terminal directory as above. ID 1 lists blocks 0 through 183
followed by 361, ID 2 lists 184 through 360, and ID 0 lists 362.
Only the final 60 bytes of the 47,164-byte first entry occupy block 361.
Its 44,074 text bytes fit within the first 47,104 contiguous bytes.
This establishes fragmentation within one allocation. Whether text
itself spans such a gap remains open. Use the publisher's original under
its own terms (link only), SHA-256
`229152b2192653ee07554685e46fd202b17f29420f06e98be1aa2e380136a51d`.

**Ichitaro 2026 comparison.** In the [37 native inputs checked in RFC 0005](0005-layout-marks-and-pages.md#complete-0x0915-arrays-in-the-2026-trials),
22 use named text and 15 use the index. The final index word is 1
in all 14 two-part inputs and 2 in the sole three-part input.
`lb1-n32767` uses named text and `lb1-n32768` uses the index.
This pair alone cannot establish a general switching threshold.

See the [indexed text observations](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/docs/research/legacy-backlog.md#L773) and the
[bounded directory reader](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/crates/rjtd-core/src/document_text/segments.rs#L22-L130).

## Encoding and source ranges

Observed body and inline strings use UTF-16BE. A surrogate pair represents one supplementary character and two code units. Character counts, code-unit counts, and byte lengths are distinct.

Source ranges are relative to their owning streams. Surrogate pairs and inline regions are bounded by the declared body extent.

## Inline regions

Observed caches start with `0x001d` and end with `0x001e`. Their surrounding records and selectors determine the context.

```text
001c 0001 0007 0000 0000 0003 001d <base text>      001e
001c 0001 0007 0000 0001 0082 001d <reading>        001e
001c 0001 0007 0000 0000 0001 001d <display value>  001e
001c 0001 0007 0000 0001 0000 001d <instruction>    001e
```

The controlled grouped-ruby profile links selector 3 base text to `0x0082` annotations. Selectors alone do not define every inline role; surrounding records, lengths, terminators, and strings provide the context.

Base text, phonetic annotations, cached field values, and instructions have distinct roles, including when plain-text output omits them. Parser search limits are resource policy, not format maximum lengths.

### Grouped ruby in the rb15 samples

**Observed on 2026-12-27.** The three native Ichitaro 2026 files in the
[public catalog](https://github.com/OpenJTD/corpus/blob/c41319798a884447b97fee4554d2af06e7a20b70/samples/native/rb15.catalog.json)
share an 81-character body. `rb15-fit-plain` has no ruby. The other
two recipes annotate the same two characters at plain-text offsets
`[37, 39)` with the default settings. The [manifest](https://github.com/OpenJTD/corpus/blob/c41319798a884447b97fee4554d2af06e7a20b70/manifest.json#L59-L277)
records the input and PDF hashes, authoring conditions and rights.
The embedded font subsets retain their providers' terms. This check
used the published files without regenerating them.

In both annotated files, logical `/DocumentText` bytes `[106, 130)`
contain these twelve BE-u16 words.

```text
001c 0000 000c 0000 0005 0000 0205 0200 000c 0000 0000 001f
```

The base opener (slot 0, selector `0x0003`) starts at byte 130 and the
reading opener (slot 1, selector `0x0082`) at byte 158. Each value is
followed by `001e 0005 0000 0001 001f`. The value ranges exclude the
delimiters. The group includes the context through the final `001f`.
All ranges in this example are zero-based and exclude the end.

| Input | Base bytes | Reading bytes | Reading units | Group in body units |
| --- | --- | --- | ---: | --- |
| `rb15-half` | `[144, 148)` | `[172, 182)` | 5 | `[37, 80)` |
| `rb15-over` | `[144, 148)` | `[172, 186)` | 7 | `[37, 82)` |

For these named streams, convert byte offset b to a UTF-16 body offset
with `(b - 32) / 2`. The groups occupy 43 and 45 units respectively.
Replacing each group with its two-unit base yields the control text.
[RFC 0005](0005-layout-marks-and-pages.md#saved-lines-in-the-rb15-samples)
compares the resulting lines with the reference PDFs. The meanings
of individual context words remain open.

### Reported ruby alignment contrasts

The [sample catalogs in rjtd PR #26](https://github.com/OpenJTD/rjtd/pull/26)
describe 25 other Ichitaro 2026 documents. Seven sets vary alignment
above the base. Two sets also vary alignment below it. The following
counts and selector pairs come from that [research record](https://github.com/OpenJTD/rjtd/blob/573722067c7941e0fce52c0480450bc3a5516bed/rjtd/docs/research/0003-document-text.md#L45-L82).
The rb15 check did not inspect or regenerate these 25 files.

| Reading position | Alignment | Files | Base selector | Reading selector |
| --- | --- | ---: | --- | --- |
| Above | Left | 7 | `0x0001` | `0x0080` |
| Above | Center | 7 | `0x0009` | `0x0088` |
| Above | Right | 7 | `0x0011` | `0x0090` |
| Below | Center | 2 | `0x0009` | `0x0888` |
| Below | Right | 2 | `0x0011` | `0x0890` |

This set excludes distributed ruby and left alignment below the base.
The associations apply to the complete pairs in their ruby context.
In the field example above, `0x0001` marks the cached display value
and `0x0000` accompanies the instruction.

## Controls in context

| Value | Observation and scope |
| --- | --- |
| `0x001f` | Text start/resumption and record footer; validate surrounding structure |
| `0x001c` | Record and inline opener contexts, not universally a cell boundary |
| `0x001d`, `0x001e` | Inline start/end in the observed forms |
| `0x000e` | One-word separator in ruled flow; counts alone do not determine logical rows or ownership |
| `0x000a` | Occurs inside cell/paragraph flow; alone does not define cell or paragraph boundaries |
| `0x000c` | Explicit-boundary handling exists in implementations; a standalone break remains unconfirmed in the inspected ruled contexts |

[RFC 0007](0007-records-and-ruled-flow.md) describes complete record framing. COM text export's box-drawing and page-break characters are comparison evidence, not sufficient proof of JTD control meanings.

## Prologue and header differences

Early parser descriptions use the first `0x001f` as a starting point. Later records include markerless content and mixed prologues; a marker-first parser does not cover all these forms.

A recorded form lacks `TextV.01` after `SsmgV.01` and has title text at word index 10 before the first structural marker. This differs from the named-stream byte-32 layout. Its authoritative content boundary remains unresolved.

| Topic | rjtd record/code | Tika record/code | Unresolved difference |
| --- | --- | --- | --- |
| Named length | Complete BE-u32 at byte 28 | General limit helper reads u32; some raw/prologue paths use the low u16 and a zero-high-word condition | Implementation restrictions are not format limits |
| Header word 9 | No universal selector inferred | Value 1 gates a raw path; source 0013 also reports 13→14 as a segment-count candidate | No common selector or count meaning established |
| Leading text | Read from the declared named extent | Separate raw, mixed P1, and unnamed-prologue paths | Preserve each form and condition |
| Supplementary characters | Decode pairs and retain source-unit ranges | Some scanners reject surrogate units as invalid scalars | Do not assume equal preservation coverage |

The table describes the cited code revisions. Independent results for long bodies and supplementary characters are not included.

## Different control interpretations

The inherited COM sections in rjtd's detailed source 0003 and Tika source 0003 name `0x001c` as a cell delimiter, `0x000e` as a row delimiter, and `0x000c` as a page break. Other sections in those records leave the meanings unresolved. These are inherited claims from the same research, not independent corroborations.

Later source 0013 distinguishes record classes and treats `0x000e` as flow-row advance. Its inspected `0x000c` values are explained as lengths or enumeration-table fields; a standalone page break remains unconfirmed there.

The lack of a confirmed standalone break in these ruled contexts does not establish the meaning of explicit-boundary handling elsewhere. Bare value scans, framed fields, and actual body controls provide different evidence. Synthetic boundary tests alone do not establish native page-break grammar.

Flow-row advance and a projected table row are different concepts. Multiple flow rows can be merged into one output row. The controlled case with a preceding paragraph in the first ruled interval limits separator-only table ownership.

## Character properties

These associations apply to the controlled combinations and text ranges, not every occurrence of the property ID.

| Property | Observed association |
| --- | --- |
| 2 | BE-u16 size in 0.01 mm; 370 ≈ 10.5 pt, 494 ≈ 14 pt; zero restores the observed default |
| 3 | `/Font` entry ID; `0xffff` restores the observed default; zero is valid |
| 15 | Text-range `0x00BBGGRR` color; `0xffffffff` is automatic/default |
| `20 = 0x84000000` | Bold selection |
| `20 = 0x90000000` | Italic selection |
| `20 = 0x80000010`, `13 = 1` | Single underline |
| `20 = 0x80000c00` / `0x80000400`, `4 = 5 = 50` | Upper/lower quarter menu profiles with half-size dimensions |

In the supported sequential `/DocumentViewStyles` `0x1006` profile, payload bytes 3–4 hold default size and 5–6 default font ID. These offsets are not established for other payload forms.

Property 15 also occurs on non-text table-state ranges. Unknown combinations, duplicate font IDs, and unsupported widths remain unresolved. Font selection does not establish glyph metrics or placement.

### Text properties versus wall styles

Controlled ruled-line junctions also have directional preset, transparency, and color properties. Property 2 denotes text size on the controlled text ranges but a downward-stroke preset at those junctions.

The Lite 2 trailing `FE 02 02` and `FE 03 02` families are associated with wall direction/weight. [RFC 0007](0007-records-and-ruled-flow.md) keeps the junction and Lite 2 profiles separate. Their grammar, cursor, and target correspondence remain untested; matching bytes do not establish matching semantics.

## Saved fields, notes, and TOC

### Fields

| Feature | Class-zero length/tag | Observed argument |
| --- | --- | --- |
| Printing date | 28 words / `0x0033` | `DATE` |
| Page number | 15 words / `0x0035` | `PAGENUMBER` |
| External link | 12 words / `0x0048` | HTTP(S) target |

These field observations depend on complete contiguous argument/value wrappers. Cached display text and expressions are distinct. General evaluation and renumbering remain outside the observed scope.

### Notes and ruby

The single-link profile associates `/Footnote`, `/FootnoteLink`, note text/markers, and a body marker. Property-1 references 1/2 and matching TextLayoutStyle slots corroborate marker typography for that case. General inheritance, note linking, and placement remain unresolved.

Grouped ruby links base text and annotations. Ruby units, exact placement, and output font sizes need separate evidence.

### Table of contents

Saved TOC regions have paired class-`0x0020` setting records. The 17-word title and 18-word leader contexts have different following empty-cache variants: 5 after a title and 3 after a leader. Raw leader values 1/100 correspond to solid/dotted selection; another variant lacks the leader record.

Saved titles/page labels do not define heading levels, navigation targets, generation, or regeneration.

## Direction, spacing, and paragraphs

The controlled sequential view `0x1002` direction profiles differ as follows:

- Horizontal: 32-byte payload, byte 10 = `0x40`.
- Vertical: 33-byte payload, bytes 10–11 = `0x50, 0x01`.

These byte values identify direction only within the matching complete profiles. Changing caret/edit state is not a direction discriminator.

The observed `0x1006` tail `0x0266` with its known `0x100b` form corresponds to the UI's 60% character spacing. A general conversion formula is unknown.

### Two-digit tatechuyoko (縦中横)

The controlled no-fit, two-digit case has a 12-word class-zero record with tag `0x0047`, followed contiguously by these complete inline caches:

| Cache | Observed content |
| --- | --- |
| Index 0, selector `0x0001` | Empty |
| Index 1, selector `0x0101` | Two digits |

This form includes the full context record, both wrappers, and their terminators. The ordinary `123` comparison retains vertical orientation; digit content alone does not identify this form. That comparison does not rule out other three-digit tatechuyoko forms.

Other lengths, nonnumeric caches, fit modes, ruby, and incomplete records are outside this observation. The saved-data candidate does not determine horizontal placement. Geometry, font choice, and spacing remain unresolved.

### Selected-page spacing

The controlled portrait/landscape/portrait case associates the middle page's
60% spacing selection with a 26-byte PageLayoutStyle `0x4006` subrecord and
the `0x400a` form `c300000d000050400100`. The `0x4006` record has prefix
`0000c10000`, the default font size at bytes 5–6, `8000003f000266` at bytes
7–13, 100/100 scales at bytes 14–17, and suffix `8000800002800000`.

This association requires the known style apply/reset, stock dimensions,
margins, and horizontal-writing profile. It does not define a general spacing
formula or style inheritance.

### Paragraph pitch, indentation, and spacing

One 16-word paragraph-header profile associates pitch 1000 with 10 mm. This is distinct from the repeated-pitch table/body forms.

Controlled first-line and continuing-line indent cases use a 17-word
class-`0x0010` record. It has subtype `0x0026` at w4, unit selector 1,
and separate continuing-line and first-line values. Value
1000 corresponds to the selected 10 mm indent in those cases. Right-side
fields are zero; other units and right-side values remain unresolved.

The before-0%/after-100% case uses a 25-word record with `0x0022`, `0x0023`,
and `0x0026` payload sections. The observed modes are zero and the
before/after values are 0/1000. These cases do not establish a general
percentage conversion or paragraph inheritance rule. The source records
the complete forms and their adjacent paragraph ranges.

Leading cell spaces and visible labels can have different property ranges. A label's font size therefore does not necessarily apply to those spaces.

## Japanese line-breaking settings

The Ichitaro dialog 文書スタイル → 体裁 → 和文体裁 has two lists of
characters and several options for Japanese line breaking.
`/DocumentViewStyles` stores the two lists, and the four options
described below, in three sections.

| Section | Content |
| --- | --- |
| `0x1007` | Options, including 禁則処理 (line-breaking rules on or off) |
| `0x1008` | 行頭禁則文字, characters not allowed at the start of a line |
| `0x1009` | 行末禁則文字, characters not allowed at the end of a line |

**Scope.** A document with several sheets also has streams named
`/ObjectSheets/DocSheet/DOCS_nnnn/DocumentViewStyles`. They have the
same layout and their own values. In a local set of 158 files that were
not made for testing, 11 files have such streams. In four of these, an
option or a list differs from the root stream. Which stream applies to
which text was not tested. The other counts for these 158 files refer to
the root stream. Settings of page styles and frames were not examined.

**Inputs.** All inputs named below were saved by Ichitaro 2026. The ten
`kl1-*` files are in the [corpus PR #4 snapshot](https://github.com/OpenJTD/corpus/tree/1bed09ebe11a33148eeb65f2ec5f24b268c67921/samples/native/line-end).
Another 25 files were made for this work. 22 of them (`ks1-*` and
`ks2-*`) were made with a macro and reported in
[rjtd issue #41](https://github.com/OpenJTD/rjtd/issues/41#issuecomment-8216642567).
Three (`ks3m-base` and `ks3mr-*`) were made by hand in the dialog and
reported in [a later comment](https://github.com/OpenJTD/rjtd/issues/41#issuecomment-8225166427).
The 25 files are planned for OpenJTD/corpus, but are not public yet as
of 2026-12-31. The SHA-256 values of those named here are at the end of
this section.

**Section framing.** In all of these files, the stream starts with a
10-byte prologue. A run of sections follows without padding. Each
section has a BE-u16 code, a BE-u16 payload length and the payload. The
three sections above are next to each other, in that order. Other data
follows the run. How the run ends is not determined here, so a reader
of these settings should stop after `0x1009`.

### Stored differences

Each of the three payloads is an array of entries in groups of eight.
A group starts with one mask byte. One value follows for each set bit,
lowest bit first. Bit b of group g belongs to entry `8 * g + b`, counted
from 0. Values are BE-u16 in `0x1008` and `0x1009`, and one byte in
`0x1007`. An unset bit has no stored value.

In the two lists, each entry is a UTF-16 code unit. An omitted entry is
the same as in a list built into Ichitaro. The entry `0x0000` ends the
list. This end mark is stored even when it is at its built-in position.
A list of N characters has `floor((N + 1) / 8) + 1` mask bytes. In the
files examined, nothing is stored after the end mark. If a list is longer
than the built-in one, every additional character is stored.

The built-in lists are not in the file, so a reader has to supply them.
Ichitaro 2026 reports the following lists through a macro for new
documents whose lists were not changed, such as `kl1-inner`:

```text
0x1008 (29 characters): 、。，．？！）〕］｝〉》」』】､｡,.?!)]}｣ﾞﾟ〟〵
  3001 3002 ff0c ff0e ff1f ff01 ff09 3015 ff3d ff5d
  3009 300b 300d 300f 3011 ff64 ff61 002c 002e 003f
  0021 0029 005d 007d ff63 ff9e ff9f 301f 3035

0x1009 (16 characters): （〔［｛〈《「『【([{｢〝〳〴
  ff08 3014 ff3b ff5b 3008 300a 300c 300e 3010 0028
  005b 007b ff62 301d 3033 3034
```

The following payloads show the encoding.

| Input | Change from the built-in list | Section | Payload (hex) | Stored entries |
| --- | --- | --- | --- | --- |
| `kl1-inner` | None | `0x1008` | `00 00 00 20 0000` | 29 is the end mark |
| `kl1-inner` | None | `0x1009` | `00 00 01 0000` | 16 is the end mark |
| `ks1-start-swap-one` | `！` replaced with `ー` | `0x1008` | `20 30fc 00 00 20 0000` | 5 is `ー`, 29 is the end mark |
| `ks1-start-drop-last` | `〵` removed | `0x1008` | `00 00 00 10 0000` | 28 is the end mark |
| `ks1-end-add` | `＜` added at the end | `0x1009` | `00 00 03 ff1c 0000` | 16 is `＜`, 17 is the end mark |

Removing a character moves every later one. In `ks2-no-period`, `。` is
removed from `0x1008`. Only entry 0 is omitted, and the other 27
characters and the end mark are stored.

**Restored lists.** `ks3mr-changed` was made from `ks3m-base` by
removing `。` from 行頭禁則文字 and adding `い` to 行末禁則文字. Both
lists were then changed back and saved as `ks3mr-restored`. Its
`0x1008` and `0x1009` payloads are identical to those of `ks3m-base`.

**Further checks.** The decoded lists are the same as the lists that
Ichitaro reports in all 1,524 files compared: 1,494 generated files and
30 of the 158 local files. All list payloads of the 158 files also
re-encode exactly. In 150 of them, the lists have 27 and 13 characters.
127 of these store only the end marks, so their lists are the first 27
and 13 characters of the built-in lists. The other 23 have the same
characters sorted by character code. In a
[separate report in rjtd issue #41](https://github.com/OpenJTD/rjtd/issues/41#issuecomment-8223201818),
KimEJ derived the same byte layout independently and re-encoded all 372
list payloads of 186 files exactly.

**Effect on line breaks.** The files in each row have the same text and
40 characters per line. Their settings differ only in one character of
one list. The reference PDFs have these first lines:

| Text | File with built-in lists | Characters | File with a changed list | Characters |
| --- | --- | ---: | --- | ---: |
| 40 × `あ` + `。い` | `kl1-period` | 39 | `ks2-no-period`: `。` removed from `0x1008` | 40 |
| 40 × `あ` + `い` | `kl1-plain` | 40 | `ks2-add-i`: `い` added to `0x1008` | 39 |
| 39 × `あ` + `「い」` | `kl1-open` | 39 | `ks2-no-open`: `「` removed from `0x1009` | 40 |

Changing a list therefore changes where lines break. These cases do not
define the line-breaking algorithm.

### Options in `0x1007`

In all files examined, this payload has five groups. The payload of
`kl1-inner` is divided as follows:

```text
84 07 00 | 00 | 80 07 | 05 01 01 | 00
```

Four options can be read from three fields. Groups and bits are counted
from 0.

| Field | Stored value | Reading | Example |
| --- | --- | --- | --- |
| Group 2, bit 7 | `07` | 追い込み (push in) on | `kl1-inner` |
| | None | 追い込み off | `kl1-inner-no-push-in` |
| Group 3, bit 0 | `00` | 禁則処理 off | `kl1-inner-no-kinsoku` |
| | `01` | 禁則処理 on, ぶら下げ (hanging) off | `kl1-inner` |
| | None | 禁則処理 on, ぶら下げ on | `kl1-inner-hanging` |
| Group 3, bits 1, 4, 5 and 6 | None | 括弧類の重なり処理 (overlapping brackets) on | `kl1-inner` |
| | `03`, `02`, `02` and `02` | 括弧類の重なり処理 off | `ks1-push-bracket-off` |

When 禁則処理 is off, Ichitaro reports the other three options as off
too. The fields of 追い込み and 括弧類の重なり処理 then have their "off"
form. In `ks1-push-bracket-off`, 追い込み is off as well.

**Cross-check.** This reading agrees with the options that Ichitaro
reports in the same 1,524 files. Most of them have the default settings,
but each option has its other value in 10 to 31 files. The 30 local
files were chosen to cover every `0x1007` payload that occurs in the 158.

In 31 of the 158 files, both 追い込み and ぶら下げ are on. The dialog
does not offer this combination, but Ichitaro reports both as on in the
ten of these files that were checked. Which one its layout uses is
unknown.

### Status and unresolved fields

The payload bytes are direct observations. The meaning of an omitted
list entry and the four options in `0x1007` are interpretations. No
other maintainer has yet reproduced them with changed settings. A file
whose decoded lists or options differ from those that Ichitaro reports
would contradict them.

The exact list payloads of the six `ks2-*` files and of `ks3mr-changed`
were predicted before the files were made. The formula for the number of
mask bytes had been corrected before that, because 3 of the 32 lists in
the 16 `ks1-*` files did not fit the first version.

The following points remain open:

- **Built-in lists:** whether other versions of Ichitaro have the same
  lists, and what happens when the defaults of Ichitaro itself are changed.
- **Group 0, bit 2 of `0x1007`:** it is `07` in `kl1-inner`. With
  括弧類の重なり処理 off, it is `03` in some files, such as
  `kl1-inner-no-kinsoku`, and `07` in others.
- **Group 2, bit 1 of `0x1007`:** it seems to hold two options for
  Western text.
- **Layout choices:** no stored value was found for how far punctuation
  is compressed or for which method is tried first.
- **Justification:** turning ジャスティフィケーション off in
  `ks1-justify-off` changes section `0x100b`, not `0x1007`. The fields of
  `0x100b` are not decoded.

SHA-256 of the files that are not public yet:

```text
214489b52b924a95d32bc95fe65193ff768b6486ef78a96dba19aadd2d927c08  ks1-end-add
603661bc478b15a6f6e44ed2c487dc1ef2123b3ca5f785193ab03f9af07006e6  ks1-justify-off
d38604dc3cc6523db350b5770d18ee301a84ac5ee7209fcfe7dbf630056483f3  ks1-push-bracket-off
6a9de8b018da23017553c2c037505c13956a0e3cb6ed4a97454bca6c1aebf89a  ks1-start-drop-last
2d24b2fc50311b5e35d48e8f8823c6edad106a5720ba27628208c332b3760c04  ks1-start-swap-one
9bdc7407b1da8b8ecd4a350b49e7491066192144a211e7d216122817b1252373  ks2-add-i
4f41453840fcb02cccbf4a4ac9f6c8914df22545688d3c69eeec8f6949400808  ks2-no-open
f273b10a5a13f28e1fb06712943846b4257f8756375314dc7ed82c6150458442  ks2-no-period
62d4e51d059668915fbabf9f2f83e74fa410887dd83ce57cf3312eefe4c2aaa0  ks3m-base
944b105708ad3c9f19c042fd938fed097675431f5f33b8b58a4da3c31ba675bc  ks3mr-changed
c6beb5c2ef494811e09f11666b05f1b6d716001f983cf63946c4edfd797da82d  ks3mr-restored
```

## Auxiliary text and positions

`/LayoutBoxText` also contains bounded TextV.01 content. Printable values in control data do not establish visible text. Recovery alone does not determine object placement or ownership.

[RFC 0004](0004-position-tables-and-bookmarks.md) records MarkTag names and unresolved position tables.

## Source text and derived text

Some output contracts include numbering-prefix restoration, serializer whitespace, and table-text reordering. The recorded audits include cases with preserved character multisets but changed reading order.

Source strings, cached values, restored numbers, and output spaces have different origins. Character-multiset equality, order preservation, and complete source-range preservation establish different properties. Plain text or SAX output from one implementation does not by itself define the expected source interpretation.

## Open questions

Open areas include general paragraph/cell ownership, property inheritance, Japanese tracking and line distribution, numeric units, other tatechuyoko forms and fit modes, field evaluation, multi-note linking/placement, ruby units, TOC regeneration, bookmark positions, and older profiles.

## Sources

Source RFC numbers retain their original project numbering.

- [OpenJTD/rjtd detailed research 0003 (L530)](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/rjtd/docs/research/0003-document-text.md#L530)
- [OpenJTD/rjtd detailed research 0003 (L635)](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/rjtd/docs/research/0003-document-text.md#L635)
- [OpenJTD/rjtd detailed research 0009 (L637)](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/rjtd/docs/research/0009-document-text-paragraph-record.md#L637)

- [OpenJTD/rjtd source RFC 0003](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/openjtd-spec/rfc/0003-document-text.md)
- [KHiyowa/Tika-JTD source RFC 0003](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/docs/spec/rfc/0003-document-text.md)
- [KHiyowa/Tika-JTD source RFC 0013 (L53)](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/docs/spec/rfc/0013-structured-sax-flow-contract.md#L53)
- [KHiyowa/Tika-JTD source RFC 0013 (L308)](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/docs/spec/rfc/0013-structured-sax-flow-contract.md#L308)
- [KHiyowa/Tika-JTD DocumentTextParser.kt (L495)](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/tika-parser-jtd/src/main/kotlin/com/hiyowa/tika/jtd/DocumentTextParser.kt#L495)
- [KHiyowa/Tika-JTD RuleFlow.kt (L205)](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/tika-parser-jtd/src/main/kotlin/com/hiyowa/tika/jtd/RuleFlow.kt#L205)
- [OpenJTD/rjtd document_text.rs (L552)](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/rjtd/crates/rjtd-core/src/document_text.rs#L552)
