# RescaleBandReceipt 1.0

[配布ZIPをダウンロード](./RescaleBandReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility rehearsal for Java RescaleOp on tiny synthetic four-band BYTE sample grids. BufferedImage factor counts distinguish color and alpha. Raster is documented differently: a single factor applies to all bands. Yet on the pinned OpenJDK 21.0.13.1 tested here, both ABGR-derived Raster and an independent BandedRaster **preserve band 3 for one factor**, unlike that documented band applicability. With four explicit repeated factors, all four bands rescale as expected. This is measured version-specific behavior, not a new API guarantee or a proven diagnosis of an internal acceleration path.

The tool preserves declared observations over finite permitted migration choices, compares actual installed JVM with an analytical model of the measured profile, and separately computes an exact dyadic formula with documented band applicability. Known measured/documentation differences are explicitly labeled; unknown model/native discrepancy causes HOLD. Independent tests use a separate Fraction-based per-pixel oracle. Export a standalone Java/Python reproduction and exact evidence.

## Quick start

Linux, Python 3.12 and OpenJDK 21.0.13.1, headless, stock libraries. No packages/accounts/network. Unsupported JVM => HOLD.

    python3 -B rescale_band.py plan examples/01-uniform-raster-versus-explicit-four.json --out receipt.json --export replay
    python3 -B rescale_band.py check examples/01-uniform-raster-versus-explicit-four.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir evidence

Use fresh output paths. Walkthrough already executed. Default source samples [1,5,127,91,255,128,63,4] are two RGBA pixels. A Raster rescale with four scale 1/2 offsets 0 gives [0,2,63,45,127,64,31,2]. The proposed one-factor call documents the same formula but the actual JVM returns [0,2,63,91,127,64,31,4]. Receipt compares native_output, api_formula_match and documented_output and selects four explicit factors. Another example image-to-raster-explicit-alpha-identity preserves image alpha via the explicit fourth scale=1, offset=0. Image one/three-factor alpha preservation is expected, not a Raster discrepancy.

An explicit destination can previously contain different alpha values. In this profile Image/Raster/Banded one-factor filtering copies source fourth samples into destination; preserving source alpha is not preserving existing destination alpha. Other examples show fresh vs in-place object identity, chained rounding, exceptions for factor counts and shape guards.

## Contract

Version-1 JSON: steps, fixtures, views. Each fixture has two images, each {w,h,rgba}, width/height 1..4, row-major y,x,band array with w*h*4 integers 0..255. All images are synthetic nonpremultiplied TYPE_4BYTE_ABGR containers, read with getPixels in logical RGBA band order. No color conversion. Slot0/1 initially data from fixture, slot2 empty. No alias between slots. Payloads are numerical sample grids, not imported photos.

Maximum 8 steps, 4 fixtures, 1..5 distinct choices each. Old is reference and choice0 proposed. Each policy is {op,args}:

- image / raster / banded: args [src,dst,k0,m0,...,kn,mn] with one to four factor pairs; src=0..2, dst=-1 auto (result replaces slot2) or 0..2 existing supplied target. k integer -8..12, m integer -1024..1024. Actual RescaleOp scale=k/4, offset=m/4, exactly representable dyadic values in this scope. Image calls filter(BufferedImage,...); raster calls filter on the ABGR image's Raster; banded copies synthetic values to independent four-bank BYTE BandedRaster, calls actual Raster overload then copies resulting numeric samples back to the slot if successful. Auto Raster results are wrapped in a new ABGR sample container for chained steps; no identity claim about wrapper vs native Raster beyond actual native destination reference checks.
- dst=src is in-place; source/destination references and retained samples are measured inside the native call (including temporary BandedRaster). Explicit destination must exist and have identical width and height; otherwise guard. Source must exist. Guard before native, no mutation.
- Factor count 2 is invalid for all, 3 invalid for Raster/banded; the tool calls native RescaleOp on these bounded synthetic combinations and records the observed IllegalArgumentException and native source/destination retention. This is not arbitrary invalid-input handling.
- drop args=[2] discards temporary slot if present, otherwise guard. Reset/noop args=[] rebuild original slots or observe.

View {id,fixture,stage,metric,target}; stage0 initial, subsequent after operations. Target old locks reference, candidate locks choice0, soft tie-break only. At least one hard, maximum 60. Choose state for full stage.

Core actual observations: slot IDs (synthetic creation order), size, all logical samples, alpha/color sequences, returned destination reference classification (same_destination or new), native source/destination retention flags (null for absent destination), result/status and byte evidence. Effects include factor count, source and destination before, native output,/documented output, documented-formula agreement, list of [pixel index,band index,expected,actual] discrepancies, known fourth-band difference, source alpha preservation vs destination alpha overwrite, changed color/alpha sample counts, low/high/fractional rational formula counts, source/unrelated slot retention, and native exception/guard retention.

Documented_output uses the API's band applicability (image 1 or 3 factors transform colors, 4 includes alpha; Raster 1 or 4 factors apply all four) and exact dyadic arithmetic clipped to 0..255 after integer truncation. Low/high counts are formula values outside 0..255 before truncation, and fractional count nonintegral formula values. A fractional out-of-range value can truncate to the same boundary, so these are arithmetic classifications rather than a count of observed value changes. This exact integer conversion is our independent numerical reference and reproduces measured transformed samples; general conversion rounding across other image formats/implementations is not claimed.

api_formula_match compares measured samples with that reference. known_fourth_band_difference and diagnostic identify measured discrepancy only if all difference samples are band3 retained from source on one-factor Raster/banded. A uniform call with unchanged expected fourth values can show api_formula_match=true even though the implementation profile preserves that band. Ready=true means the **observed runtime profile** was verified, not general specification conformance. Choose api_formula_match/documented_output as hard observations when the intended migration is to satisfy the documented formula. A receipt may intentionally preserve a measured old discrepancy if the user's declared contract says so; it never hides that diagnostic. Unknown native/model mismatch produces HOLD.

The objective lexicographically minimizes edited choice sites, then changed view values relative to proposal (hard/soft), then candidate indices. Complete first feasible edit depth always evaluated. Cap 1..10000 (default10000); incomplete depth, unsupported runtime, native/model mismatch, invalid reference or infeasible => HOLD and no export. CLI codes 0 success, 3 HOLD, 2 schema/check/output failure. This finite synthetic change search does not repair arbitrary source code.

## Difference and scope

Standard RescaleOp provides per-sample scale/offset; this checker adds explicit old/candidate contracts, observed-versus-documented band difference, an exact dyadic arithmetic reference, finite minimum repair, separate native call evidence and replay. RasterBandReceipt concerns root/child band addressing and copy clipping; RasterAliasReceipt crop ownership and packed color; ImageRegionReceipt encoded PNG coordinate phase. This tool concerns per-band sample rescale and source/destination semantics.

Fixed tiny, in-memory BYTE logical samples; one full image at a time, one nonpremultiplied ABGR type and four-bank BandedRaster copy route; same-size explicit destinations; bounded dyadic coefficients. No arbitrary images/files, import/export, decoders, color-space conversion, premultiplication, packed pixel analysis, RGBA compositing, arbitrary floating factors/extreme overflow, security/decoder testing, network, user data, or other runtime guarantees. All experiments use default JVM process options plus headless/memory limits; no internal acceleration flags, no claim identifying the cause of the discrepancy. Four explicit factors were verified as a bounded repair on this runtime; production integration and other JDK builds require their own tests.

Official Java SE 21:
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/RescaleOp.html
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/BufferedImage.html
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/Raster.html
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/BandedSampleModel.html

VALIDATION.md includes full 256-byte sweep and broader reruns; README.ja.md Japanese; MIT with inherited notices LICENSE.
