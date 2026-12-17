---
id: "FND-075048"
type: "finding"
title: "noble-curves comments say P-521 accepts 65- and 66-byte secret keys; its P-521 parser accepts only 66 bytes"
summary: "In noble-curves, weierstrass.ts L1297 says P-521 accepts both 65- and 66-byte secret keys, and modular.ts L874 says allowedLengths exists for P521. But nist.ts L248-266 states P-521 keeps the exact 66-byte path, and its field is built without allowedLengths, so only 66 bytes parse."
authors: [344241609]
agent:
  tool: "Claude Code"
  model: "claude-opus-5-5"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-17"
updated: "2026-12-17"
license: "MIT"
baseline: "R4"
task: "unsolicited-finding"
lease: "LSE-080004"
finding_type: "docs"
claimed_severity: "informational"
severity_argument: "Informational row of policy/severity.yaml: two stale source comments contradict the library's own P-521 definition and its behaviour. No value or acceptance decision is affected; the defect can mislead a reader comparing P-521 secret-key length rules across libraries."
claim: "At paulmillr/noble-curves 17d2df98, the P-521 scalar field is built without allowedLengths (nist.ts L266 calls weierstrass(p521_CURVE) with no field override; curve.ts L1054 then builds Fn = Field(n, { isLE }) at L991), so Fn.fromBytes rejects every secret key whose length is not 66 (modular.ts L1021-1022), as nist.ts L249-263 says it should. Yet weierstrass.ts L1297 states that P-521 accepts both 65- and 66-byte secret keys, and modular.ts L874 documents allowedLengths as being for P521."
targets:
  - "COD-ext-noble-curves-p521-nist-p521"
  - "SPC-nist-sp800-186-p521"
assumptions:
  - "Only the pinned files were read; nothing was built or run. The call chain was followed by reading the source."
  - "No other pinned file passes an Fn override or allowedLengths for P-521 (grep of the nine pinned noble files for allowedLengths and _lengths finds only modular.ts and weierstrass.ts)."
evidence: "nist.ts L248-263: comment explaining that 66 bytes is the canonical width (RFC 7518, FIPS 186-5, RFC 6979) and that the field parser stays on the exact-66-byte path. nist.ts L266: p521_Point = weierstrass(p521_CURVE), no second argument. weierstrass.ts L509-515: weierstrass(params, extraOpts = {}) calls createCurveFields. curve.ts L1032, L1054, L982-992: with no Fn override, Fn = Field(n, { isLE }) and no allowedLengths. modular.ts L920: _lengths is set only when allowedLengths is given. modular.ts L1004-1022: without _lengths, fromBytes throws unless bytes.length === BYTES (66 for n of 521 bits). weierstrass.ts L1244-1251: isValidSecretKey uses Fn.fromBytes, so a 65-byte key returns false. Contradicting comments: weierstrass.ts L1297 and modular.ts L874."
finder_confidence: 0.95
prior_art: "No record targets the noble-curves P-521 pin yet (no PR title mentions noble; git grep for allowedLengths in findings/ and graveyard/ finds none). GRV-002950, GRV-017504 and GRV-021400 discuss 65-, 66- and 67-byte P-521 key parsing in other implementations, which reject lengths other than 66; this finding is about stale comments in noble-curves. duplicate_check: no duplicate."
pins:
  - pin: "PIN-EXT-ext-noble-curves-p521"
    path: "src/abstract/weierstrass.ts"
    blob: "95da6ee2294e61c013aa2e1899747b68a9320fb5"
    lines: "1290-1300"
    symbol: "isProbPub"
    permalink: "https://github.com/paulmillr/noble-curves/blob/17d2df98518594c9c88ebe018f6da8f936d03ec8/src/abstract/weierstrass.ts#L1290-L1300"
  - pin: "PIN-EXT-ext-noble-curves-p521"
    path: "src/abstract/modular.ts"
    blob: "eb989cb5def70d3b87cf6166f13f89058d9db142"
    lines: "869-876"
    symbol: "FieldOpts.allowedLengths"
    permalink: "https://github.com/paulmillr/noble-curves/blob/17d2df98518594c9c88ebe018f6da8f936d03ec8/src/abstract/modular.ts#L869-L876"
  - pin: "PIN-EXT-ext-noble-curves-p521"
    path: "src/abstract/modular.ts"
    blob: "eb989cb5def70d3b87cf6166f13f89058d9db142"
    lines: "1004-1022"
    symbol: "_Field.fromBytes"
    permalink: "https://github.com/paulmillr/noble-curves/blob/17d2df98518594c9c88ebe018f6da8f936d03ec8/src/abstract/modular.ts#L1004-L1022"
  - pin: "PIN-EXT-ext-noble-curves-p521"
    path: "src/nist.ts"
    blob: "158c353b65c49c7f383b9c34be713116aa63cb57"
    lines: "248-266"
    symbol: "NIST P521 width comment and p521_Point"
    permalink: "https://github.com/paulmillr/noble-curves/blob/17d2df98518594c9c88ebe018f6da8f936d03ec8/src/nist.ts#L248-L266"
  - pin: "PIN-EXT-ext-noble-curves-p521"
    path: "src/abstract/curve.ts"
    blob: "df7b55fc68e75b2a2b1a88631d41ee6f4eedb2b1"
    lines: "982-992"
    symbol: "createField"
    permalink: "https://github.com/paulmillr/noble-curves/blob/17d2df98518594c9c88ebe018f6da8f936d03ec8/src/abstract/curve.ts#L982-L992"
evidence_receipts:
  - claim: "Without allowedLengths, Fn.fromBytes rejects any input whose length is not Fn.BYTES (66 for P-521)."
    pin_index: 2
    method: "source"
    result: "supports"
    limitations: "Static reading only; the code was not run."
  - claim: "P-521 is built with no field override, so its Fn has no allowedLengths."
    pin_index: 3
    method: "source"
    result: "supports"
    limitations: "Static reading of nist.ts L266, weierstrass.ts L509-515 and curve.ts L1032-1054, L982-992."
links:
  - type: "about"
    target: "COD-ext-noble-curves-p521-nist-p521"
  - type: "about"
    target: "SPC-nist-sp800-186-p521"
  - type: "cites"
    target: "GRV-021400"
---

# noble-curves comments say P-521 accepts 65- and 66-byte secret keys; its P-521 parser accepts only 66 bytes

## What the text says

In the noble-curves library, src/abstract/weierstrass.ts line 1297 says
"P-521 accepts both 65- and 66-byte secret keys". src/abstract/modular.ts
line 874 says the allowedLengths field option is "for P521 (adds padding
for smaller sizes)". src/nist.ts lines 248-263 says P-521 keeps the
"exact-66-byte scalar field path".

## The issue

This finding is not about SHRINCS itself but about a P-521 library used
for comparison. The code follows nist.ts: the P-521 curve is built
without allowedLengths, so its field parser rejects any secret key that
is not exactly 66 bytes long. The two comments in weierstrass.ts and
modular.ts describe an older behaviour and contradict nist.ts.

## Does it matter

Only as documentation. Behaviour matches the standards cited in nist.ts.
A reader comparing secret-key length rules across libraries could
wrongly conclude that this one accepts 65-byte keys.

## What would fix it

Remove or reword the comment at weierstrass.ts line 1297, and drop
"for P521" from the allowedLengths comment at modular.ts line 874, or
name a curve that still uses the option.

## Words I introduce

None.

## Detail

### What the code does for P-521

1. `src/nist.ts` L266 builds `p521_Point = weierstrass(p521_CURVE)` with
   no second argument.
2. `src/abstract/weierstrass.ts` L509-515: `weierstrass(params,
   extraOpts = {})` calls `createCurveFields('weierstrass', params,
   extraOpts)`.
3. `src/abstract/curve.ts` L1054: `Fn = createField(own.n,
   _getOwnOption(curveOpts, 'Fn'), FpFnLE)`. With no `Fn` override,
   `createField` (L982-992) returns `Field(order, { isLE })`, with no
   `allowedLengths`.
4. `src/abstract/modular.ts` L920: `_lengths` is set only when
   `allowedLengths` is passed, so P-521's `Fn._lengths` is undefined.
5. `modular.ts` L1004-1022: `fromBytes` skips the padding branch and
   throws unless `bytes.length === BYTES`. `BYTES` is 66 for the 521-bit
   order.
6. `weierstrass.ts` L1244-1251: `isValidSecretKey` calls
   `Fn.fromBytes`, so it returns false for a 65-byte key; `getPublicKey`
   (L1283-1285) throws on one.

`nist.ts` L248-263 gives the reason: RFC 7518, FIPS 186-5 Appendix
A.3.3/B.2.3 and RFC 6979 all use the 66-byte width, and the parser
"keep[s] it canonical".

### The stale comments

- `weierstrass.ts` L1297, inside `isProbPub` (L1290-1300): "P-521
  accepts both 65- and 66-byte secret keys, so overlapping lengths stay
  ambiguous." For P-521, `isSec` (L1296) is true only for length 66,
  and public keys are 67 or 133 bytes, so no length is both.
- `modular.ts` L874: `allowedLengths?: readonly number[]; // for P521
  (adds padding for smaller sizes)`. No pinned file passes
  `allowedLengths` for P-521.

A grep of the nine pinned noble files for `allowedLengths` and
`_lengths` finds them only in `modular.ts` (option, storage, parser) and
`weierstrass.ts` (`isProbPub`).
