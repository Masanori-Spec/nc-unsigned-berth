# NcUnsignedBerth

[配布ZIPをダウンロード](./NcUnsignedBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: README.ja.md） · Primary sources（配布ZIP内: docs/SOURCES.md） · MIT

**Make classic netCDF's explicit unsigned short convention readable by signed-only consumers, without replacing or rounding any measurement.**

Actual native comparison（配布ZIP内: examples/native-unsigned-comparison.png）

Classic netCDF can store unsigned 16-bit data as NC_SHORT with `_Unsigned="true"`. Consumers aware of the convention read 32768 through 65535 correctly; a consumer reading the signed storage literally can instead see negative numbers. NcUnsignedBerth materializes the intended 0–65535 codes as positive NC_INT, also widening the explicit typed fill, missing, and validity attributes. It retains scale/offset bits, dimensions, selected coordinate order and the unselected data bytes.

## Quick start

Python 3.10+, standard library only. Runtime is offline.

```sh
python3 nc_unsigned_berth.py audit examples/cross-sign-source.nc --variable measure
python3 nc_unsigned_berth.py apply examples/cross-sign-source.nc --variable measure \
  --expect-sha256 <source_sha256-from-audit> --output separate.nc
```

Use the exact source SHA-256 from audit. The audit and apply results include source/candidate SHA-256, counts over 32767, unsigned code digest, packed-domain classification counts, fill/range/missing codes, coefficient hexadecimal representations, and old/new offsets and digests of every other variable's padded payload. Existing files (including the original) cannot be overwritten. READY writes a separate candidate; NOOP writes an exact copy of an already materialized bounded NC_INT variable; a rejected plan reports HOLD (exit 2) without creating the requested output. This is not a signature or an atomic-commit guarantee under disk-write failure.

## What is exact

For each original signed short bit pattern `b`, the intended code is the same 16 bits interpreted as an unsigned integer `u ∈ [0,65535]`. The output stores u as a positive 32-bit integer. The explicitly typed short fill code, inclusive valid-range endpoints and optional missing codes undergo the identical interpretation and widening, in the same attribute order. The modifier `_Unsigned` is removed. The original scale and offset (if present) stay byte-identical.

Define valid(u) as membership in the inclusive unsigned range and inequality to the explicit fill and missing codes. Whenever valid, the exact physical value is

```text
float_attribute_as_exact_rational(scale_factor) * u
+ float_attribute_as_exact_rational(add_offset)
```

(with identity scale/offset when absent). Because both code and coefficient bits are unchanged, the rational physical value and packed-domain invalidity reasons are preserved. This is not a claim that every application performs exact rational arithmetic. Sentinel and out-of-range codes are not replaced with an invented number; non-target floating NaN bit patterns remain in their original payloads. All 65,536 possible raw short patterns are covered in an exhaustive synthetic case.

Only the selected variable is widened, its explicit packed-domain attributes change type/value representation, and the unsigned convention marker is removed. The CDF header's affected variable length and necessary begin offsets change. Dimension/global-attribute bytes, order of variables and attributes (apart from the removed marker), all other variable descriptors except their begin fields, other padded data bytes, and zero gap lengths are retained exactly. A short variable's 0–2 alignment padding bytes may disappear when widened; the report counts them. It is a file-layout rebuild, not overall file-byte equality, and file size can change. No other variable is unpacked or interpreted.

## Accepted subset

- Fixed-size CDF-1 or CDF-2, no unlimited/record data. ASCII identifiers up to 64 bytes, up to 64 dimensions/variables/attributes per list, variable rank at most six; one selected non-coordinate variable of rank 1–4. One million elements per variable, 16 MiB maximum for each source/candidate.
- Explicit NC_SHORT with exact text `_Unsigned="true"`, explicit scalar NC_SHORT `_FillValue` and two NC_SHORT `valid_range` endpoints interpreted as unsigned. Optional distinct NC_SHORT missing codes (1–16), all outside the explicit unsigned range. Fill must also be outside the range and distinct from missing codes. No guessing implicit defaults.
- Both or neither scalar NC_DOUBLE `scale_factor` / `add_offset`; finite, nonzero scale with bounded magnitude |scale| 1e-100–1e100, finite offset |offset| ≤1e100. Double coefficients retain actual stored bits. If no pair, use identity. Float attribute pairs, wide/signed mixed convention attributes, valid_min/max instead of valid_range, actual_range, flags and unknown selected metadata HOLD. Optional ASCII units, long_name, standard_name, comment are copied.
- Already materialized NC_INT without unsigned marker, with matching NC_INT typed attributes and all codes in 0–65535, can return NOOP.
- No general CDF-5/netCDF4/HDF5, unlimited dimensions/records, CF-wide semantics, cross-file linkage, coordinate conversion, unit conversion, inference from negative numbers, signatures, external references, or covert payload interpretation. Invalid headers, nonzero gaps, overlap, malformed or ambiguous selected metadata HOLD. Unselected standard classic types and metadata are retained as bytes, not semantically validated beyond bounded format checks. Use only the intended variable and retain the original.

## Verified results

Independent fixture writer: SciPy. Independent raw-layout scanner uses its own stream handling; NumPy validates the widened wire bytes; Python rational arithmetic independently checks valid physical values. The whole candidate is also reparsed and checked in the standard-library production CLI.

- 712 independent cases: 700 seeded variants, 11 fixed scenarios, and an exhaustive 65,536-code grid. 674 READY / 38 byte-exact NOOP; 86,597 codes including 72,648 valid and 13,949 invalid; 31,328 exact retained unselected padded-payload bytes and 804 exact gap bytes. 454 discarded original target padding bytes recorded. 131 intentional HOLD inputs (35 named structural/semantic checks + 96 truncations), 19 CLI checks.
- **SciPy 1.17.0 / NumPy 2.3.5:** 12 scenarios × source/candidate/independent reference, 36 files including all codes. Source raw unsigned discrepancies 32,809 → candidate 0; valid-value discrepancies 32,789 → 0. Candidate valid values and complete native masked-read observations equal the independent widened reference. **19 invalid values are unmasked in both source and candidate** because the tested SciPy masking path does not fully apply missing_value and valid_range alongside fill. That separate limitation is not repaired; do not treat every exposed SciPy number as valid. Five candidate valid float results differ from nearest rounding of the exact rational due to native multiplication/addition rounding.
- **netCDF-C 4.9.3**: 196,800 typed raw code reads and stored attribute assertions succeeded. NC_SHORT is physically signed, NC_INT physically positive after materialization. It does not perform CF enhancement in this route.
- **GDAL 3.10.3**: 12/12 scenarios PASS; 196,800 raw-code and 196,800 raw-mask observations agree with the independent model, for all source/candidate/reference variants. 196,710 valid physical observations compare within two ULPs of independently rounded rational values, with bit-identical native values across each triplet. 15 native rounding differences (5 per variant); `GetUnscaled().GetMask()` has 126 discrepancies (42 per variant) from the packed-domain truth, whereas `GetMask()` on the raw array has zero. Preserve the raw-domain validity decision. GDAL already interpreted the source unsigned codes correctly: the measured improvement is for the tested SciPy path, not a GDAL fix.
- Native PASS is scoped to exact code/typed attribute checks, valid physical values, candidate/reference comparison, and GDAL **raw** mask. It is not a guarantee of full SciPy mask equivalence to the CF model or of uniform behavior across libraries.
- Related implementation and source documentation（配布ZIP内: docs/SOURCES.md）. PackedMeasureReceipt addresses different signed two-file repacking, while this tool materializes an explicit unsigned convention in one file. No global novelty or demand claim.

The examples contain only original synthetic arrays: source, proposed candidate, separately written widened reference, reports, and native evidence. The all-code case is included as three actual files.

## Reproduce

The production CLI needs no dependencies. Testing uses the already installed versions listed above, GDAL-enabled Python, netCDF-C shared library and Pillow 13. On the recorded environment:

```sh
sh tests/verify_release.sh replay
# Set GDAL_PYTHON to the Python interpreter with osgeo installed, if different.
```

Recreates the examples in a fresh directory, reruns independent and native tests and compares every example byte. Dependency-version changes can change library serialization or rendering. No third-party executables or source code are bundled.
