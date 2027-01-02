# RFC 0005: Layout Marks and Page Instructions

## Scope and evidence

This RFC records LineMark, PageMark, PaperMark, page styles, and Header structures. Stored units, anchors, and display instructions belong to interpretation. Pixel conversion, font baselines, and output placement belong to implementations.

The recorded profiles include early mark-stream inventories, controlled Ichitaro 2026 page/header cases, and six writing-direction contrasts. Their evidence scopes remain distinct.

This RFC carries forward the cited research. The reported observations were not independently reproduced during this consolidation. The page, Header, and writing-direction cases have source-record links below. Their input files and authoring versions are not fully indexed here.

## PageMark

One family has a 12-byte header and 84-byte entries. Three BE-u32 header values fit `(N, 16, N-1)`. N, stored entry count, and visible page count are distinct.

| Initial input | Header N | Stored 84-byte entries |
| --- | ---: | ---: |
| `46.jtd` | 96 | 97 |
| `a5.jtd` | 74 | 75 |
| `b6.jtd` | 98 | 98 |

For a stream consisting of the 12-byte header and fixed 84-byte entries, the length is `12 + stored_entry_count * 84`. The header value N does not necessarily equal the stored entry count. Variable-length families and trailing data are also reported. Some values correlate with source-line ranges; mixed payloads and sentinel candidates prevent treating every entry as an active body page. Whether line origins include margins or headers remains unresolved.

## PaperMark

One observed header fits `(N, 12, N-1)` as BE-u32 values, followed by index/flag pairs. N agrees with PageMark in some inspected inputs. This alone does not establish paper/page counts. The complete flag semantics remain unresolved.

### Page marks, paper groups and the saved count

A read-only check on 2026-12-27 used 96 local inputs with a readable
numeric page property. Five other files with conflicting allocation chains were
excluded. These aggregate observations cover restricted inputs of mixed
provenance. The source bytes were checked separately from rjtd with
Python 3.12.10. File identifiers are withheld. Authoring versions and
independent public reproduction remain open.

**Observed headers.** In 92 inputs with both mark streams, let P be the
first BE-u32 of `/PaperMark` and k the BE-u16 at byte 16 of that stream.
The first three BE-u32 values of each stream followed these relationships.

| k | Inputs | PageMark header | PaperMark header | PaperMark groups checked |
| ---: | ---: | --- | --- | ---: |
| 1 | 85 | `(P, 16, P - 1)` | `(P, 12, P - 1)` | 551 |
| 2 | 7 | `(2P, 16, 2P - 2)` | `(P, 12, P - 1)` | 22 |

For each i from 0 through P − 1, the eight bytes at `12 + 8 * i` in
`/PaperMark` start with BE-u32 `i * k` and BE-u16 k. The last BE-u16
is a separate field. Bytes beyond those P groups occurred in 21
inputs. The header relation gives no general size for a PageMark entry
and does not identify every stored group as an active sheet.

**Saved value.** In the single-section `/\x05SummaryInformation` stream,
follow the little-endian property directory to property 14. Its LE-u32
type field was 3 and its value was a positive 32-bit integer L. Four of the
96 inputs lacked both mark streams. Among the other 92, L exceeded
the first PageMark header word in 17 cases.

**Interpretation under test.** L may cache a logical page count, with k
logical pages per sheet. In 22 inputs with paired reference PDFs, the
sheet count equalled `ceil(L / k)`. Five had k = 2 and L = 2.
No paired PDF in this set tested an odd L with k = 2. A controlled
odd-page case and a fresh save after changing the panel setting would
test this interpretation. A stale cache cannot locate a break.

See the [saved count observations](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/docs/research/legacy-backlog.md#L780) and
[property reader](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/crates/rjtd-core/src/summary_information.rs#L16-L66).

### Different direction interpretations

Six authored/confirmed inputs have this BE-u16 form:

```text
header: [0, N, 0, 0x000c, 0, N-1]
group:  [0, idx, 1, orient]
```

The header corresponds to the u32 form above. A group can also be read as u32 index and `0x00010000 | orient` flags. Equivalent word grouping does not establish flag semantics.

| Contrast group | Reported values |
| --- | --- |
| Three horizontal inputs, including narrow wrapping that looks vertical | idx 0 has `0x10`; other orient values are zero |
| Three vertical inputs, including crossing rules and text | idx 0–2 have `0x10`; others are zero |

The reported discriminator is: an idx ≥ 1 group with `orient=0x10` indicates vertical writing. The role of idx 0 remains unknown. This result is limited to those six cases.

An earlier archival investigation records a bit-0 vertical candidate in `0x00010011`. Controlled DocumentViewStyles contrasts provide separate direction evidence. Neither is equivalent to the bit-4/index predicate above.

No global direction bit, OR predicate, or precedence rule is established across these profiles. Visual appearance alone does not determine writing direction.

## LineMark

Starting words include `0x0914`, `0x090b`, `0x0912`, and `0x0915`. Internal tag candidates include `0x1000`, `0x1001`, and `0x1002`.

Controlled complete profiles associate body source-unit intervals with physical lines or vertical columns. A starting word alone does not determine direction or document kind. Coincident numbers do not establish cross-stream addresses.

### Line arrays with different coverage

**Local observations.** The following checks used the local set
described above. Counts below refer to records in the logical stream.
For indexed text, reconstruct the body intervals described in
[RFC 0002](0002-document-text.md) before comparing lengths.

* Ten `0x0902` arrays have a 14-byte header with three BE-u32 fields at
  offsets 2, 6 and 10. The last equals the first minus one. The first
  counts four-byte records starting at byte 14. Seven streams have
  additional bytes after that array.
* In three vertical `0x0914` inputs the array begins at byte 18 and the
  BE-u32 count is at byte 6. Each pair contains a BE-i16 delta
  and BE-u16 flags. Excluding a final `(1, 3)` and a negative delta with
  flags 2, the positive deltas cover the indexed UTF-16 units exactly.
  The 3,784 columns form 262 active ranges. The three pairs of
  header and stored entry counts in the PageMark inventory correspond
  to 94, 72 and 96 ranges in table order. In 38 columns flag
  mask `0x0080` coincided with a final `0x000c` unit.
* Sixteen horizontal `0x0909` reports share the 18-byte header layout.
  A negative delta and one further pair follow 2,147 positive records
  across 41 ranges. In every report the positive lengths cover only
  a prefix of the indexed text. Property 14 sums to 208 across the
  reports. If those counts are current, 167 pages lack saved ranges.
  The counts alone cannot locate the missing breaks.

For the last two profiles, check the inclusive BE-u32 row indexes at
+8 and +12 in consecutive 84-byte PageMark entries. The ranges start
at zero and cover consecutive positive body records. Flag bit 0 is set
exactly on the first record of each range.
The next entry starts at the number of covered rows. Compare the sum
of the positive body deltas with the body length to test coverage.
These checks leave reset, flag and control meanings open in other profiles.

See the [column comparison](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/docs/research/legacy-backlog.md#L774), [report comparison](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/docs/research/legacy-backlog.md#L781)
and [short header reader](https://github.com/OpenJTD/rjtd/blob/ee4ba0c2015f6efbf44ab24d0c72471f74b82268/rjtd/crates/rjtd-core/src/layout_mark/line_mark.rs#L29-L42).

### Saved lines in the rb15 samples

**Observed on 2026-12-27.** These three public Ichitaro 2026 documents
use the named body extent in [RFC 0002](0002-document-text.md#grouped-ruby-in-the-rb15-samples).
The [corpus manifest](https://github.com/OpenJTD/corpus/blob/c41319798a884447b97fee4554d2af06e7a20b70/manifest.json#L59-L277)
identifies the exact JTD and reference PDF pairs, hashes and rights.
The indexed streams above form a separate set.

Each 34-byte `/LineMark` begins with BE-u16 `0x0915` and four BE-u32
values `(1, 4, 4, 3)` at bytes 2, 6, 10 and 14. Starting at byte 18,
read four pairs of a BE-i16 delta and BE-u16 flags. The table gives
the first three pairs in order. The fourth is `(-83, 2)` in every file.
T is the BE-u32 UTF-16 unit count at byte 28 of `/DocumentText`.

| Input | T | Positive deltas | Sum | Flags (hex) | PDF body characters per line |
| --- | ---: | --- | ---: | --- | --- |
| `rb15-fit-plain` | 81 | 40, 40, 2 | 82 | `0003 0000 0000` | 40, 40, 1 |
| `rb15-half` | 122 | 80, 40, 3 | 123 | `1003 0000 0000` | 39, 40, 2 |
| `rb15-over` | 124 | 37, 81, 7 | 125 | `0003 1000 0000` | 37, 38, 6 |

**Line comparison.** Accumulate the positive deltas from zero and
intersect each half-open interval with `[0, T)`. The sums reach `T + 1`
in all three files. The extra unit remains unexplained. Stop at the
declared body end before the trailing styles. Within each interval,
replace a complete ruby group with its base. In `rb15-half` the group
ends at unit 80, the end of line one. In `rb15-over` it starts at unit
37, the start of line two. The resulting text matches each PDF line.
Among the nine positive records, only the two lines containing ruby
have flag mask `0x1000` set. Testing other annotation types and
placements could distinguish a ruby flag from a more general marker.

**Page comparison.** The plain file has P = 2 and both annotated files
have P = 3 in the PaperMark header above. All have k = 1, property 14
equal to 1 and a one-page PDF. Each `/PageMark` stores three 84-byte
entries after its 12-byte header. In the first entry, the BE-u32 pair
at relative offsets +8 and +12 is `(0, 39)`. An inclusive final row
index of 39 would exceed the three positive rows. The units of this
pair remain open.

**How to check.** Verify the six file hashes against the manifest.
The comparison used Python 3.12.10 to follow the CFB FAT and MiniFAT
chains for the root streams. In each reference PDF, use PyMuPDF 1.28.0
to select non-space characters with origins at `70 < y < 140` points.
Group by baseline rounded to 0.1 pt and read each group left to right.
For these samples, sizes above 8 pt give the body lines in the table.
At or below 8 pt, the control has no characters and the other two PDFs
match the five- and seven-character readings. These observations leave
the native line-breaking algorithm unresolved.

### Complete 0x0915 arrays in the 2026 trials

**Inputs and method.** Use the 37 native JTD files in the
[corpus PR #4 snapshot](https://github.com/OpenJTD/corpus/tree/0ee3d2c19ecaf23b29957e86d59e44c09da65d39/samples/native)
under the terms recorded in the corpus catalogs. Check the file and
`/DocumentText` SHA-256 values against the matching
[expected JSON](https://github.com/OpenJTD/corpus/tree/0ee3d2c19ecaf23b29957e86d59e44c09da65d39/expected).
Let T count stored UTF-16 units across all body parts, including inline
records, as in [RFC 0002](0002-document-text.md). Take V from
`body.utf16_units`, which counts visible text including LF and ruby
bases, excluding ruby framing and readings.

**Observed in all 37 files.** Read BE-u32 A and C at `/LineMark` offsets
6 and 14. A equals C + 1 and the stream length is `18 + 4 * A` bytes.
Read the pairs as in the rb15 examples. The first C deltas are positive
and sum to T + 1. In the 11 `le1-*` inputs the last of these pairs is
`(1, 0)`. Its interval lies entirely outside `[0, T)`, so it provides
no body text for an additional line. The meaning of the extra unit
remains open.

The final pair has flags 2 and its delta bits equal `(-V - 2) mod 65536`.
In 16 files this delta is positive even as a signed 16-bit value.
For example, `lb1b-ruby` has T = 40,129 and V = 40,000. The first C
deltas sum to 40,130 and the final delta is 25,534. Sign alone cannot
identify this pair. The [separately reported arrays ending in flags 3](https://github.com/OpenJTD/rjtd/pull/44#issuecomment-8214644673)
were unavailable for this comparison.

**Saved cursor hypothesis.** The [revised report in rjtd issue #45](https://github.com/OpenJTD/rjtd/issues/45#issuecomment-8222186178)
suggests that the BE-u32 values at offsets 4, 12 and 16 within the
28-byte `/DocumentEditStyles` section `0x2000` payload represent the
zero-based cursor page p, column and row. Read N as the BE-u32 at
`/PageMark` offset `12 + 84 * (p + 1) + 8`, the next entry's starting
row. The BE-u32 at `/LineMark` offset 10 equals `min(A, N)` in all 37.

| Inputs | p | N | A | Value at 10 |
| --- | ---: | ---: | ---: | ---: |
| `lb2-pair-a`, `lb2-pair-b` | 15 | 640 | 1251 | 640 |
| `lb2-mark-a`, `lb2-mark-b` | 31 | 1280 | 1251 | 1251 |

Only the two `lb2-pair` files distinguish this prediction from A alone.
Their arrays continue beyond row 640. To test the interpretation,
save the same document with the cursor on different interior pages
while keeping text and layout fixed.

## Page-style changes and dimensions

In the three-page contrast, paired class-`0x0020` records apply style ID 1 and reset ID 0. The landscape middle page has PageMark flags `0x00050100`; neighbors have `0x00010000`. Style boundaries, stock dimensions, and margins corroborate the relationship. Arbitrary IDs and general inheritance remain open.

Sequential DocumentViewStyles `0x1001` profiles have:

| Payload bytes | Observed dimensions |
| ---: | --- |
| 258 | Repeated LE-u32 dimensions at 126/130 and 154/158 |
| 267 | Added nine-byte orientation prefix, BE-u32 dimensions at 1/5 |

The dimension associations depend on the complete profiles and their margin settings. Mixed endianness in one profile does not make every field little-endian.

## Explicit margins and view defaults

Explicit PageLayoutStyle `0x4444` / `0x4002` records differ from view defaults. One 39-byte payload starts `fe 80 00`, followed at byte 3 by four BE-u16 values: top, bottom, left, right in 1/100 mm.

View `0x1002` has the same order at byte 2 in a 32-byte `00 d8` form, or byte 3 in a 33-byte `00 d9 01` form. Controlled view-only changes leave explicit settings and displayed positions unchanged, consistent with explicit-setting precedence in that profile. General style inheritance and the PaperMark direction discriminator remain unresolved.

## Page boundaries and ruled continuation

Recorded page-continuation behavior describes page-local strokes redrawn on the next page. Tika JTD+ adopted page-separated output tables as an output rule. The authoritative source boundary trigger and its implementation remain unresolved. This output rule does not establish native page-boundary grammar.

Multi-page source ranges and style changes do not determine whether aligned strokes form one logical table. Physical stroke extent, flow continuation, and output splitting are distinct.

Header word-9 changes, coordinate restart, and PageMark do not establish a combined page-break rule. The `0x000c` interpretations remain distinct in [RFC 0002](0002-document-text.md).

## Header slots

The observed plain-text Header profile has:

| Stream offset | Form |
| --- | --- |
| 0–7 | ASCII `SsmgV.01` |
| 8–11 | BE-u32 slot count |
| 12–15 | BE-u32 `0x100` |

Slot i starts at `16 + 512 * i`, with these relative positions:

| Slot offset | Observation |
| --- | --- |
| +4 | `TextV.01` |
| +12 | BE-u32 UTF-16-unit count |
| +16 | Text, followed by zero and a repeated length |
| +260 | Empty TCntV.01 part |

The trailing table has zero prefix/suffix and one 24-byte six-BE-u32 entry per slot:

```text
[slotID, 0, 17 + 2 * units, 1, 1, 2 * i]
```

Controlled slot IDs 0/1/2/5/6 associate with page number and primary/secondary headers/footers. Odd/even and cover behavior applies only to known settings profiles.

Slot presence and printing enable are distinct. In the observed 2,026-byte settings section, a BE-u32 at payload byte 8 changes 0→2 with page-number printing. This trailer has code/u32-length `0x1001`/`0x1002` sections, not the sequential styles' u16-length grammar.

## Differences between source records

| Topic | rjtd | Tika JTD+ | Treatment |
| --- | --- | --- | --- |
| Initial marks | Initial inventory retained | Imported source 0007 | One source |
| Direction | Archival bit-0 candidate and later view contrasts | Six PaperMark contrasts in 0013 | Keep input-specific predicates |
| Stock/margins/Header | Later authored contrasts | Those additions are absent from imported 0007 | Attribute additions to rjtd |
| Page-separated tables | Source ranges and boundaries | Adopted output rule; source trigger and implementation remain unresolved | Separate source meaning and output policy |

Different word-width notation can describe the same bytes without resolving their interpretation. Authoring conditions and versions differ between the recorded cases.

## Open questions

Screens/PDFs corroborate source meaning in the controlled cases. Fitted output corrections do not define source units.

Open areas include other mark families, counters/sentinels, coordinate origins, flags, inheritance, multiline/styled headers, arbitrary numbering, sections, and version coverage.

## Sources

Source RFC numbers retain their original project numbering.

- [OpenJTD/rjtd detailed research 0007](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/rjtd/docs/research/0007-layout-mark-streams.md)

- [OpenJTD/rjtd source RFC 0007](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/openjtd-spec/rfc/0007-layout-mark-streams.md)
- [KHiyowa/Tika-JTD source RFC 0007](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/docs/spec/rfc/0007-layout-mark-streams.md)
- [KHiyowa/Tika-JTD source RFC 0013 (L94)](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/docs/spec/rfc/0013-structured-sax-flow-contract.md#L94)
- [KHiyowa/Tika-JTD source RFC 0013 (L188)](https://github.com/KHiyowa/Tika-JTD/blob/045ef005f7e45202650d5601b46ef6f4915d8190/docs/spec/rfc/0013-structured-sax-flow-contract.md#L188)
- [OpenJTD/rjtd source RFC 0008 (L285)](https://github.com/OpenJTD/rjtd/blob/3a3ddee66b21f4e3e088a13dbdfd196fdf511ad1/rjtd/docs/research/0008-object-stream-candidates.md#L285)
