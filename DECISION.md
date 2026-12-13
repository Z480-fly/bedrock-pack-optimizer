# Bedrock Pack Optimizer — Decision Blueprint

Date: 2026-12-13
Status: research and verification only. No implementation was built.
Supersedes `RESEARCH.md` where the two disagree.

## Verdict

**Build with changes — narrowly.** The file-level core is real: a Bedrock add-on shrank from 68,022 to 33,893 bytes (50.2%), every one of the 331,008 RGBA channels in its 12 PNGs stayed identical, and BDS 1.26.70.3 loaded the optimized behavior pack with 0 errors. But that 50.2% is a best case: the test add-on is 140 KB of PNG-heavy resource pack and 47 KB of behavior-pack content, with no audio or TGA. Mojang's own packs are only **12.24% PNG + JSON by raw bytes**; 61.55% is FSB audio, 9.80% is TGA, and 10.09% is `.lang` [OBSERVED, GitHub tree API, 2026-12-13]. A general "5–15% smaller" promise is not supported for audio- or TGA-heavy packs [INFERRED] (from V7 and the v1 scope). Build a verification-first, offline CLI for PNG- and JSON-heavy packs and for behavior-pack-heavy add-ons, with no audio, TGA, lossy, resize or unused-file removal in v1. Do not ship until a clean client passes import, texture, animation, sound and behavior checks. The most important discovery is that BDS and Creator Tools both missed a missing RP texture; BDS also missed a missing loot table and a missing trade table. The tool must check references itself and must not use those tools as its only gate.

**Checker-first update (2026-12-13):** The plan now puts a checker first. See §15. The general checker is not worth building: a free website, Bedrock Tools, already claims to resolve the main missing references, and Spyglass covers many checks in CI [INFERRED]. The site claim is not tested by us; see V23. A narrow offline, browser-local checker is worth building only if "no upload" is a hard rule. The optimizer is a later bonus. The best reuse of the research is a Spyglass contribution; see §16.

## 0. Inputs and assumptions

The template asks for inputs before research. No client and no product spec were supplied, so these are the readings used. If one is wrong, the verdict can change.

| Input | Reading used |
| --- | --- |
| Target | Decide whether a free, offline, lossless Bedrock `.mcpack`/`.mcaddon` optimizer is worth building, and what shape it must take. |
| Eventual artifact | A cross-platform CLI plus a GitHub Action. No website, no backend, no account. Not built in this pass. |
| Platform and versions | Bedrock Dedicated Server 1.26.70.3 on Linux; Bedrock client version not available; Node 22/24 LTS; oxipng 10.2.1; Minecraft Creator Tools current on 2026-12-13. |
| Hard constraints | Offline; no upload; no database; free; no lossy default; never change UUIDs or versions; no audio/TGA/lossy in v1; Windows, macOS and Linux. |
| Definition of done | A pack shrinks, or the original is returned. Every changed JSON value and every PNG pixel is unchanged. ZIP imports and `unzip -t` passes. A clean client imports the output and shows no visible or behavioral change. |
| Out of scope | Java Edition; audio transcode; TGA/RLE; texture resize; palette quantization; script minify; unused-file removal; `__brarchive`; Marketplace packaging; manifest version bumps. |
| Suspected risks | Savings too small on typical packs; client compatibility unknown; validators miss real failures; an existing Bedrock compressor; native-binary distribution; AGPL/GPL licensing; 100 MB performance. |

The test pack is Soul Keepers 1.0.7: 47 files, 30 JSON, 12 PNG, 2 JavaScript files, 2 `.mcfunction` files, 1 `.lang`, no audio, no TGA, no PBR, no UI, no flipbook, no subpacks, no `contents.json`, no `__brarchive`. It is not a representative sample of all Bedrock packs.

### Research method and stopping rule

- **Pass 1 — discovery.** Read the project research, Microsoft pack/manifest/validation pages, Bedrock Wiki, oxipng, PackSquash, Bedrock-Pack-Tool and the license pages. Measured Mojang's pack byte mix from the GitHub tree.
- **Pass 2 — primary.** Ran BDS 1.26.70.3 with the real add-on; parsed all 30 JSON files; compared all 331,008 PNG channels; counted 349,375 static assertions; ran the Creator Tools comparison.
- **Pass 3 — adversarial.** Ran 28 server cases: corruption, comments, BOM, CRLF, Unicode, 1 MB string, 200-level nesting, bad UUID, duplicate UUID, broken RP manifest, missing texture/loot/trade, missing dependency, wrong module version, path case, empty JSON, invalid function, script throw. Ran a script spawn probe for all five entities and one item.
- **Pass 4 — contradiction.** Resolved BOM, RP-manifest detection, missing references and the competitor claim against the evidence ladder. BDS accepted BOM; the docs say it cannot. BDS/Creator Tools missed missing references; the docs imply validation.
- **Pass 5 — audit.** Removed untagged claims, separated pack issues from optimizer regressions, and flagged every unverified item at the decision it supports.

**Stop condition:** every P0 feature has a verified approach or a documented blocker; no load-bearing claim rests on RECALLED or UNVERIFIED without that flag; contradictions are listed with the observation that would settle them; another pass would add detail, not change the decision. The client test and the 100 MB test remain open, so the verdict is conditional.

Budget was spent on compatibility, savings and validation. Deliberately thin: Marketplace rules, console, Realms, TGA/audio, 100 MB performance.

### Kill criteria

Stop or narrow the project if any of these is true:

1. Ten real packs give a median total ZIP saving below 5%.
2. A clean client shows a visible or behavioral change, or fails to import, after the file checks pass.
3. Any content loss escapes the file checks.
4. An existing tool supports Bedrock with verification before this ships.
5. A license blocks distribution of a required component.
6. A 100 MB pack cannot finish within acceptable memory and time.

## 1. Scope

### Goals

1. Shrink a Bedrock pack without changing a decoded pixel, a JSON value, a path, or a manifest identity.
2. Prove that fact before writing the output, not after the user imports it.
3. Keep the original on any doubt. "Smaller or unchanged" is the contract.
4. Work offline on Windows, macOS and Linux with one command.
5. Report exactly what changed, what was skipped, and why.

### Non-goals for v1

- No audio work. Audio is the largest byte group in Mojang's packs.
- No TGA. Alpha may carry glow, color or subsurface data.
- No lossy PNG. No `--alpha`, no palette quantization, no resize.
- No script minification. Scripts are behavior.
- No automatic unused-file removal. Static references are not proof.
- No `__brarchive` editing. It is an official baked archive.
- No UUID, version or `min_engine_version` changes.
- No claim of "visually identical" without a client test.

### Definition of done, corrected

The original `RESEARCH.md` definition is close, but it lets a server log stand in for a client. Change it:

- File level: strict parse + deep equality for every JSON value; decoded RGBA equality for every changed PNG; same file list; `unzip -t`; report.
- Reference level: every texture, loot table, trade table, animation, geometry, controller and script entry resolves.
- Client level: import the output on a clean Windows or Android profile; enable both packs; check the content log; see one texture, one animation, one sound (if present) and one behavior. This is required, not optional.

The client level was not possible in this environment. That is a documented blocker, not a pass.

## 2. The three claims that decide the project

### Claim A — A typical pack will shrink enough to matter

**Falsifier:** measure at least 10 real packs. If the median total ZIP saving is below 5%, the value proposition is weak.

What was found:

- The test add-on: 68,022 → 33,893 bytes, **50.2%** [OBSERVED, BDS 1.26.70.3, 2026-12-13]. It is 47 KB of behavior-pack content and 140 KB of resource-pack content, with no audio or TGA.
- Its RP is 140,843 bytes, of which 96,629 are PNG. PNG went 96,629 → 13,478 (**86.1%**). This is an unusually inefficient texture set.
- Mojang `bedrock-samples`: 21,863 pack files, 276,004,876 raw bytes. FSB 61.55%, `.lang` 10.09%, TGA 9.80%, PNG 6.58%, HDR 6.04%, JSON 5.65%. **PNG + JSON = 12.24%** [OBSERVED, GitHub tree API, 2026-12-13].
- If PNG and JSON each shrink by half, raw saving is about 6.1%. ZIP saving is lower because those bytes are already compressed or highly compressible. A 5–10% total is plausible for a texture/BP-heavy pack; a 50% total is an outlier.
- The 5–15% estimate in `RESEARCH.md` is still **[UNVERIFIED]**. It was not measured on 10 community packs.

**Result: PARTIAL.** The tool can produce large wins on bad PNGs and verbose JSON. It cannot promise a large win on every pack. Reposition around "find the waste" and "smaller or unchanged," not a universal percentage.

### Claim B — The output is safe in game because pixels and JSON are unchanged

**Falsifier:** a clean client shows a visual or behavioral difference, or fails to load, after the file-level checks pass.

What was found:

- All 12 PNGs decoded to the same width, height and every RGBA channel after oxipng. The 331,008 channel checks passed [OBSERVED, oxipng 10.2.1, Pillow 13.0.0].
- All 30 JSON files strict-parsed. 3,250 leaf/container equality checks passed after token-level minification. 13,120 more checks passed for comment, BOM, CRLF and pretty variants [OBSERVED, static harness].
- BDS 1.26.70.3 started with 0 errors and 0 warnings for minified JSON, a minified BP manifest, `//` comments, UTF-8 BOM, CRLF, Unicode, a 1 MB string and 200-level nesting [OBSERVED]. This proves the pack started; it does not prove every mutated field was read.
- BDS loaded the optimized BP with 0 errors and 0 warnings. The script spawned all five custom entities and the custom item on both clean and optimized packs [OBSERVED].
- But BDS never loads the RP for rendering. It did not detect a missing RP texture, a missing loot table, or a missing trade table [OBSERVED]. Creator Tools also did not detect the missing texture [OBSERVED].
- A client import, a rendered texture, an animation, a particle, a sound and a trade UI were not tested. `bedrock-protocol` needs `raknet-native` and CMake; this VM has no CMake and no sudo [OBSERVED, blocked].
- The docs say Minecraft cannot parse JSON with a BOM [DOCS, NOBOM101]. BDS accepted it [OBSERVED]. That is a **CONTRADICTION**; server tolerance is not client tolerance.

**Result: UNVERIFIED at the client level.** The file-level guarantee is strong. The "no visible change" guarantee is not proved. A client test is a hard gate.

### Claim C — BDS or Creator Tools is a sufficient validation gate

**Falsifier:** a broken pack passes both tools, or a good pack fails them.

What was found:

- Broken BP JSON (trailing comma): BDS logged `[ERROR] [AI] … parse error` and function-load warnings. Creator Tools flagged it. **Detected.**
- Changed BP header UUID: BDS ignored the configured pack and logged `Configured pack … was not found and was ignored`. **Detected as absence, not cause.**
- Duplicate module/header UUID: BDS logged 1 error and 1 warning; the pack did not appear. **Detected.**
- Invalid function command: BDS logged 2 warnings with the line number. **Detected.**
- Script throw: BDS logged 2 `[Scripting]` errors. **Detected.**
- Broken RP manifest (trailing comma, or missing final brace): BDS logged only `Configured pack (id: 843774bc-…, version: 1.0.7) was not found and was ignored`. It did not name the manifest or the parse error. **Partial.**
- Missing RP texture: 0 errors, 0 warnings. **Not detected.**
- Missing loot table: 0 errors at load; spawning and killing the ashen blaze still produced no error. **Not detected.**
- Missing trade table: 0 errors at load. **Not detected.**
- Creator Tools `validate main` on the broken RP manifest reported `CHKMANIF: testPass` and no parse error. **Contradicted the expectation that CHKMANIF would catch it.**
- Creator Tools `TEXTURE` is only a handle-count check; `TEXTURE101` counts references. It is not an existence check [DOCS, TEXTURE rules]. That explains the missing-texture pass.
- `mct validate main` also reported a pre-existing `UNKJSON` error at `behavior_packs/soul_keepers_bp/trades/soulkeepers/keeper_trades.json`, and JSONF warnings for `look_time`, `attack_interval`, `projectile.anchor`, `should_bounce` and `damage`. These are pack issues, not optimizer regressions.

**Result: CONTRADICTED.** The tools are useful, but they are not a gate. The optimizer must verify every JSON value, every PNG channel and every reference itself. A BDS smoke test is an extra check, not proof.

## 3. Feature inventory

| Feature | Priority | Feasibility | Why |
| --- | --- | --- | --- |
| Read `.mcpack`, `.mcaddon`, folder | P0 | CONFIRMED | The test add-on has both packs; Python `zipfile` and `unzip -t` handled them. |
| Detect BP/RP by module type | P0 | CONFIRMED | `data`/`script` and `resources` are documented; test manifests parse. |
| Lossless PNG recompress | P0 | CONFIRMED | oxipng 10.2.1 preserved 331,008 channels; 86.1% PNG saving on the test pack. |
| JSONC-aware token minify | P0 | CONFIRMED (file level) | 30 JSON files, 3,250 value checks; BDS loaded the result. Client still unverified. |
| Rebuild standard ZIP | P0 | CONFIRMED | `unzip -t` passed; manifest at root; same file list; deterministic bytes. |
| Self-verification and report | P0 | CONFIRMED | Static harness and server logs produced countable evidence. This is the differentiator. |
| "Smaller or original" | P0 | CONFIRMED | Add-on 68,022 → 33,893; original kept if no gain. |
| Offline CLI | P0 | CONFIRMED as design | No network needed for ZIP/JSON/PNG. Native oxipng binary is the only extra. |
| GitHub Action | P1 | POSSIBLE-UNVERIFIED | Wraps the CLI; not built or tested. |
| Safe junk removal | P1 | POSSIBLE-UNVERIFIED | Only the documented junk list; file-set changes complicate `contents.json`. |
| OGG OptiVorbis | P2 | POSSIBLE-UNVERIFIED | Library BSD-3/AGPL; CLI AGPL only; not in this add-on. |
| Lossy PNG/audio | P2 | SPECULATIVE | Visible/audible change; must be opt-in and excluded from "lossless." |
| Audio transcode, TGA RLE, resize, palette, script minify, unused-file removal | Out | — | Risk exceeds benefit for v1. |

## 4. Verified approaches for P0

### 4.1 PNG

Use oxipng as an external binary with fixed representation:

```
oxipng -o 4 --strip safe --nb --nc --np --ng --out <out> <in>
```

- `-o 4`: good compression; higher levels are slower for diminishing returns [DOCS, oxipng README].
- `--strip safe`: removes only metadata that cannot affect rendering [DOCS, oxipng README].
- `--nb --nc --np --ng`: keep bit depth, color type, palette and grayscale status. Bedrock's decoder limits for 16-bit, palette, grayscale and `tRNS` are not documented; keeping the representation avoids the question [DOCS, oxipng README; INFERRED from Bedrock's undocumented decoder limits].
- **Do not use `--alpha`.** It changes the color of fully transparent pixels and is technically lossy [DOCS, oxipng README]. Alpha can be data in Bedrock textures [DOCS, Minecraft Wiki Textures].
- Verify dimensions, mode, and every RGBA channel. Keep the original if anything differs.
- Skip: `pack_icon.png` resizing (recompress only), `textures/ui/`, flipbook frames, `*_mer.png`, `.texture_set.json` packs, and any PNG with an unknown chunk/profile. These were not tested.

Measured: 12 PNGs, 82,752 pixels, 96,629 → 13,478 bytes (86.1%), all pixels identical. This is a best case; do not use 86% as a typical number.

### 4.2 JSON

Use a token-level JSONC minifier, not `JSON.parse` + `JSON.stringify`.

1. Strip a UTF-8 BOM.
2. Remove `//` and `/* */` comments only outside strings.
3. Remove whitespace outside strings.
4. Keep the original token text for numbers, strings and escapes.
5. Parse the result strictly. Keep the original on failure.
6. Deep-compare every value, key order and array length with the parsed original.
7. Do not reorder keys, deduplicate keys, or reformat numbers.
8. Leave `manifest.json` byte-identical in v1. Minifying it passed on BDS, but the gain is tiny and tooling may expect a readable manifest [OBSERVED; DOCS manifest].

Why token-level: duplicate keys are a real risk. A parse-and-reserialize step keeps only the last value; Bedrock may read the first [UNVERIFIED]. The token-level path preserves the byte sequence, so the question does not arise for the output. The tool still needs a policy: skip a file if it contains duplicate keys, because the original semantics are unknown.

BDS observations: minified JSON, minified BP manifest, comments, BOM, CRLF, Unicode, 1 MB string and 200-level nesting all loaded with 0 errors and 0 warnings. That is server tolerance, not client proof.

### 4.3 ZIP

- Standard DEFLATE; no ZIP64, encryption or unusual methods [DOCS, PACKSIZE410].
- `manifest.json` at the root of each `.mcpack`; packs at the root of the `.mcaddon`; no `behavior_packs/` wrapper [DOCS, comprehensive pack contents; Bedrock Wiki file types].
- Same file names, same case, same folder paths. No renames.
- Deterministic timestamps and sorted entries. Same input gives the same bytes; this was verified by two builds with the same SHA-256 [OBSERVED].
- `unzip -t` and a ZIP CRC test on every output.
- Return the original if the output is not smaller.

Measured: BP `.mcpack` 16,105 → 14,173; RP `.mcpack` 57,381 → 24,279; `.mcaddon` 68,022 → 33,893.

### 4.4 Self-verification

This is the product. Every changed file must pass:

| Layer | Check | Failure action |
| --- | --- | --- |
| ZIP | CRC, `unzip -t`, root manifest, safe paths, no duplicate entries | Fail run; keep original. |
| JSON | Strict parse, no BOM, no duplicate keys, deep equal, key order, array lengths | Skip file; keep original. |
| PNG | Decode, dimensions, mode, every RGBA channel, CRC chunks | Skip file; keep original. |
| References | Texture, loot, trade, geometry, animation, controller, script entry, function target | Report; do not silently "fix." |
| Manifest | UUID format, unique UUIDs, version shape, dependency match | Report; never change. |
| Size | Output smaller | Return original if not. |

The tool must not treat BDS output or `mct validate` as the only proof. Both missed the missing texture, loot table and trade table.

## 5. Dependencies and versions

| Dependency | Version | License | Role | Risk |
| --- | --- | --- | --- | --- |
| Node.js | 22 or 24 LTS | MIT | Runtime | Native binary distribution is outside npm. |
| TypeScript | Current | Apache-2.0 | CLI/core | None material. |
| `yauzl` + `yazl`, or `fflate` | Current | MIT | ZIP read/write | Must enforce standard DEFLATE and safe paths. |
| oxipng | 10.2.1 tested | MIT | PNG | Must ship per-platform binary; pin the version. |
| `mct` (Minecraft Creator Tools) | Current, 2026-12-13 | MIT | Optional extra validation | Not a gate; misses RP failures. |
| OptiVorbis | Current | Library BSD-3 or AGPL-3.0; CLI AGPL-3.0 only | Optional OGG | AGPL compliance; keep out of v1 or use a separate process. |
| pngquant / libimagequant | Current | GPL-3.0 or commercial | Optional lossy PNG | Keep out of v1; do not bundle without a license. |
| BDS | 1.26.70.3 tested | Mojang EULA | Test server | Not a client; does not render RP. |
| Minecraft client | Unknown | Mojang EULA | Required for visual proof | Not available in this environment. |

Do not add `optivorbis` to the default install. If OGG is added later, call the unmodified CLI as a separate process and document the AGPL. Do not bundle pngquant in a permissive product without a commercial license.

Version pins that matter: oxipng 10.2.1; BDS 1.26.70.3 for the test record; manifest format 2 for this pack. Manifest format 3 is recommended by Bedrock Wiki and docs, but this pack uses 2; a tool that rewrites manifests must handle both. v1 does not rewrite manifests.

## 6. Interfaces and contracts

### CLI

```
bedrock-pack-optimizer <input> [-o <output>] [--dry-run] [--json]
```

- `<input>`: `.mcpack`, `.mcaddon`, or a folder.
- `-o`: output path; default is `<input>.optimized.<ext>`.
- `--dry-run`: verify and report; write nothing.
- `--json`: machine-readable report on stdout.
- No network calls.
- Exit codes: `0` success or no change; `1` verification failure; `2` bad input; `3` output not smaller (original kept); `4` unsupported risky pack (skipped by policy).

### Report contract

```json
{
  "input": {"path": "...", "bytes": 68022, "rawBytes": 187691},
  "output": {"path": "...", "bytes": 33893, "rawBytes": 89174},
  "saved": {"bytes": 34129, "percent": 50.2},
  "packs": [{"path": "...", "type": "data", "files": 21, "changed": 10, "skipped": 0, "failed": 0}],
  "verification": {"zip": "pass", "json": "pass", "png": "pass", "refs": "pass", "manifest": "pass"},
  "byExtension": {".png": {"before": 96629, "after": 13478}},
  "failures": []
}
```

"pass" is not a claim about the client. Add `"client": "not-tested"` until a real import is done.

### Never change

- `header.uuid`, module UUIDs, `header.version`, `min_engine_version`, `format_version`, dependencies, modules, subpacks, capabilities, settings, metadata.
- File names, folder names, case, extension, or pack layout.
- `contents.json` or its `key` entries.
- `__brarchive/`.
- Audio, TGA, HDR, fonts, `.lang`, `.mcfunction`, scripts.
- The pack `version`. Tell the user to raise it before distribution; do not do it silently.

### Skip policy

Skip the entire pack, or the risky file, when:

- `__brarchive/` exists.
- `contents.json` lists files, unless the file set stays byte-identical.
- `subpacks` exist.
- PBR, UI, flipbook, font or unknown JSON is present.
- A JSON file has duplicate keys or fails strict parse.
- A PNG is not 8-bit RGBA, has an unknown critical chunk, or is an APNG.
- The output would be larger.

Skipping is a success, not a failure. Report it.

## 7. Compatibility matrix

| Environment | Tested? | Result | Notes |
| --- | --- | --- | --- |
| BDS 1.26.70.3 Linux | Yes | PASS | BP loads; optimized BP 0 errors/warnings; scripts run; entities/items spawn. |
| BDS 1.26.70.3, RP rendering | No | NOT TESTED | BDS does not render the RP. |
| Minecraft client, Windows | No | NOT TESTED | Required; not available. |
| Minecraft client, Android | No | NOT TESTED | Required for mobile; not available. |
| Minecraft client, console | No | NOT TESTED | Unknown. |
| Manifest format 2 | Yes | PASS | Test pack. |
| Manifest format 3 | No | NOT TESTED | Docs recommend 3; this pack uses 2. |
| Standard DEFLATE ZIP | Yes | PASS | `unzip -t` and CRC. |
| ZIP64, encryption, unusual method | No | AVOID | PACKSIZE410 error risk. |
| TGA, OGG, FSB, HDR, JPG | No | NOT TESTED | Test pack has none. |
| PBR, UI, flipbook, subpacks, `contents.json`, `__brarchive` | No | AVOID in v1 | Not tested; high risk. |
| 100 MB+ pack | No | NOT TESTED | Performance unknown. |
| Mobile memory / Realms 250 MB | No | NOT TESTED | PACKSIZE401 warns under 100 MB for mobile. |

## 8. Failure modes

| Trigger | Symptom | Severity | Required handling |
| --- | --- | --- | --- |
| Broken BP JSON | `[ERROR] [AI] … parse error`; function warnings | High | Reject before output. |
| Broken RP manifest | BDS: "configured pack was not found and was ignored"; Creator Tools: `CHKMANIF` pass | High | Parse every RP manifest yourself; report the exact file. |
| Missing RP texture | 0 errors; blank/pink texture in client (untested) | High | Resolve every texture reference; verify the file exists. |
| Missing loot/trade table | 0 errors at load; kill/trade may fail silently | High | Resolve every table path; verify JSON. |
| BOM in JSON | Docs: cannot parse; BDS: accepted; client: unknown | Medium | Strip BOM; never add one. |
| Duplicate JSON keys | Parser-dependent; first/last unknown | Medium | Skip the file; token-level minifier preserves bytes. |
| Changed UUID | Pack silently absent; world update lost | Critical | Never change UUID. |
| Version not raised | Client ignores update | High | Warn; do not change. |
| Extra wrapper folder | Import fails | High | Enforce manifest at ZIP root. |
| ZIP64/encryption | Import/validation failure | High | Standard DEFLATE only. |
| `contents.json` stale | Marketplace/encrypted pack risk | High | Leave file set unchanged or skip. |
| `__brarchive` edited | Baked pack breaks | Critical | Skip packs with it. |
| TGA alpha data | Glow/color/subsurface changes | High | Do not touch TGA. |
| `--alpha` on PNG | Transparent pixel color changes | Medium | Do not use it. |
| 100 MB pack | Memory/time blowup | Medium | Stream; set limits; measure. |
| Zip-slip / bomb | Write outside output or exhaust memory | Critical | Reject absolute/`..` paths; cap sizes. |
| Crash mid-write | Partial output | High | Temp dir + atomic rename. |
| No client test | "Lossless" claim unproven | Critical | Block release until done. |

Observed examples are from the 28-case server matrix. `badjson` produced 1 error and 10 warnings. `baduuid` produced `Pack Stack - None` and 1 warning. `dupeuuid` produced 1 error and 1 warning. `casepath` produced 13 warnings. `emptyjson` produced 2 warnings. `badfunction` produced 2 warnings. `scriptthrow` produced 2 errors. `missingtex`, `missingloot`, `badtrade`, `missingdep`, `wrongver`, `hugejson` and `deepjson` produced 0 errors and 0 warnings.

## 9. Performance and resource envelope

Measured on this VM (BDS 1.26.70.3, Node not used for the harness; Python 3.12 + Pillow 13.0.0 + oxipng 10.2.1):

| Measure | Value |
| --- | ---: |
| Add-on input | 68,022 bytes |
| Add-on output | 33,893 bytes |
| Add-on saving | 50.2% |
| BP raw | 46,848 → 31,844 bytes |
| RP raw | 140,843 → 57,692 bytes |
| BP `.mcpack` | 16,105 → 14,173 bytes |
| RP `.mcpack` | 57,381 → 24,279 bytes |
| PNG bytes | 96,629 → 13,478 bytes (86.1%) |
| JSON bytes (all minified) | 74,924 → 35,839 bytes (52.2%) |
| Files | 47 |
| JSON files | 30 |
| PNGs | 12 |
| Pixels | 82,752 |
| RGBA channels | 331,008 |
| Static assertions | 349,375 (349,374 pass, 1 known pack issue) |

The static run is **not** 1,000,000 independent checks. It is 349,375 assertions; 331,008 are RGBA channel comparisons. The pack has only 82,752 pixels and 47 files. More "checks" would repeat the same pixels or files. I did not reach one million, and I do not claim it. The meaningful coverage is every JSON value, every PNG channel, every file, every reference, and 28 server configurations.

Unmeasured: time and memory on a 100 MB pack; oxipng throughput; ZIP write throughput; 10-pack savings distribution; mobile/console load time; client import time. No performance numbers are invented.

## 10. Implementation sequence

Someone else implements. Each step has one gate before the next.

1. **Freeze the scope.** Write the skip list and the never-change list. Gate: a pack with `__brarchive`, `contents.json`, subpacks, PBR, TGA or audio is rejected with a clear reason, not silently processed.
2. **Build the pack reader.** Read ZIP/folder, detect pack type, enforce root manifest, safe paths, CRC, standard compression. Gate: every input file list is preserved; a wrapper folder and a ZIP64 file are rejected.
3. **Build the JSONC tokenizer.** Handle strings, escapes, comments, BOM, duplicate keys. Gate: a fixture with `//` inside a URL, escaped quotes, duplicate keys and a BOM passes or is skipped safely; no reserialization.
4. **Integrate oxipng.** Fixed flags, pixel verification, skip rules. Gate: every changed PNG has identical dimensions and RGBA bytes; a 16-bit/palette/APNG fixture is skipped.
5. **Build the ZIP writer.** Deterministic, standard DEFLATE, same names, `unzip -t`. Gate: two runs have the same SHA-256; the output imports or is rejected before write.
6. **Build the report and "smaller or original."** Gate: input/output bytes, per-file status, reasons, and a verification section; no output larger than input.
7. **Build the test corpus.** Small texture pack, this BP+RP add-on, 100 MB+ pack, a pack with subpacks/`contents.json`, a pack with TGA/PBR, a pack with audio. Gate: file-level checks pass; no false "safe" on a known-broken fixture.
8. **Client test.** Windows and Android, clean profile, import, enable, content log, one texture, one animation, one sound, one behavior. Gate: no visual or behavioral difference. If this fails, stop.
9. **CLI and Action.** Offline, one command, deterministic output. Gate: install on a clean machine; no network calls.
10. **Only then** consider OGG OptiVorbis (AGPL boundary) and opt-in lossy. Gate: license review; audio A/B; never default.

## 11. Validation plan

| P0 feature | Proof that counts |
| --- | --- |
| Container read | `unzip -t` on input and output; same file list; manifest at root; wrapper/ZIP64 fixtures rejected. |
| Pack typing | BP has `data`/`script`; RP has `resources`; wrong type is rejected. |
| PNG | Decode both; same width/height/mode; every RGBA channel equal; output smaller; client shows the texture. |
| JSON | Strict parse; deep equal; key order; array lengths; no BOM; BDS loads; client behavior unchanged. |
| ZIP | CRC pass; `unzip -t`; deterministic SHA; client imports. |
| Report | Numbers match `stat`; changed/skipped/failed counts add up; reasons present. |
| Smaller or original | If output >= input, output is byte-identical to input. |
| Offline | Run with network disabled; no calls. |
| Client | Clean profile; import; enable; content log clean; one texture, animation, sound, behavior. |

The 10-pack corpus is the value gate. Measure total ZIP bytes, not only raw bytes. If the median total saving is below 5%, reposition to "texture/JSON waste finder" or do not build the broad product. If one pack loses content, stop.

## 12. Verification log

Maximum 25 entries. At least three are not CONFIRMED. Result is the §5 result; Tag is the §4 evidence tag.

| ID | Claim | Method | Evidence | Result | Tag | Confidence | What changes if wrong |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V1 | Test add-on loads on BDS 1.26.70.3 | Start server, read `Pack Stack` | `Pack Stack - [00] Soul Keepers …`; 0 errors/warnings | CONFIRMED | [OBSERVED] | High | The whole bench is invalid. |
| V2 | Minified JSON is accepted | Minify all 30 files; BDS load | 0 errors/warnings; pack present | CONFIRMED | [OBSERVED] | High for BDS | If client rejects, JSON minify must be optional. |
| V3 | Comments, CRLF, Unicode, 1 MB string, 200-level nesting load | One case each; BDS load | 0 errors/warnings each | CONFIRMED | [OBSERVED] | Medium | If client rejects, stricter skip rules. |
| V4 | BOM always fails | NOBOM doc vs BDS BOM case | Doc says cannot parse; BDS loaded with 0 errors | **CONTRADICTED** | [CONTRADICTED] | Medium | Strip BOM anyway; do not rely on server tolerance. |
| V5 | PNG optimization is lossless | oxipng 10.2.1; Pillow RGBA compare | 331,008 channels equal; 86.1% PNG saving | CONFIRMED | [OBSERVED] | High (file level) | If client differs, skip PNG or add visual test. |
| V6 | Test add-on shrinks 50.2% | Repack and measure | 68,022 → 33,893 | CONFIRMED | [OBSERVED] | High | None; this is a fact about one pack. |
| V7 | Typical byte mix limits savings | GitHub tree of Mojang packs | PNG+JSON 12.24%; FSB 61.55%; TGA 9.80% | CONFIRMED (raw mix) | [OBSERVED] | High | If 10-pack median <5%, reposition or stop. |
| V8 | Broken BP JSON is detected | Trailing comma; BDS | 1 error + 10 warnings; content log 1,907 bytes | CONFIRMED | [OBSERVED] | High | If not, add own parse gate. |
| V9 | Broken RP manifest is detected | Trailing comma / missing brace; BDS | Only "configured pack was not found"; no cause | **PARTIAL** | [OBSERVED] | High | Parse every RP manifest; report exact file. |
| V10 | Creator Tools catches broken RP manifest | `mct validate main` | `CHKMANIF: testPass`; no parse error | **CONTRADICTED** | [CONTRADICTED] | High | Do not use mct as a gate. |
| V11 | Missing RP texture is detected | Delete one texture; BDS and mct | BDS 0 errors/0 warnings; mct `TEXTURE` pass | **CONTRADICTED** | [CONTRADICTED] | High | Resolve every texture reference yourself. |
| V11b | Missing loot/trade table is detected by BDS | Delete each; load, spawn, kill | 0 errors/0 warnings; kill produced no loot error | **CONTRADICTED** | [CONTRADICTED] | High | Resolve every table path yourself. |
| V12 | All custom entities/items spawn | Script spawns 5 + item in BDS | `BENCH_SPAWN_OK` ×5; `BENCH_ITEM_OK`; clean and optimized | CONFIRMED | [OBSERVED] | High | If fail, BP compatibility is broken. |
| V13 | Client rendering/sound is preserved | Import on client | Not run; no client; protocol bot blocked by CMake | **UNVERIFIED** | [UNVERIFIED] | — | Cannot claim "no visible change"; block release. |
| V14 | Existing Bedrock compressor | Read Bedrock-Pack-Tool README | Pack Compressor: PNG re-encode, JSON minify, ZIP; Java+Bedrock | CONFIRMED | [SOURCE] | High | Differentiation must be CLI/verification, not "first." |
| V15 | PackSquash does not support Bedrock | Read issue #266 | Maintainer: no personal Bedrock interest; contributions welcome | CONFIRMED | [SOURCE] | Medium | Gap remains, but could close. |
| V16 | Official BDS optimizer minifies JSON/bakes | Read Microsoft page | `__brarchive`, minify JSON, min client 1.26.40 | CONFIRMED | [DOCS] | High | Position as distribution optimizer, not load-time. |
| V17 | Licensing constrains audio/lossy | Read pngquant and OptiVorbis | pngquant GPL/commercial; OptiVorbis CLI AGPL | CONFIRMED | [DOCS] | High | Keep audio/lossy out or comply. |
| V18 | `trades/` is non-standard | Docs list `trading/`; mct `UNKJSON` | Creator Tools flags `trades/soulkeepers/keeper_trades.json` | **PARTIAL** | [OBSERVED] | Medium | Report as pack issue; do not rename. |
| V19 | Duplicate-key semantics are known | No test | No source/test found; first/last unknown | **UNVERIFIED** | [UNVERIFIED] | — | Skip files with duplicate keys; keep token text. |
| V20 | 100 MB pack performance is acceptable | Not run | No measurement | **UNVERIFIED** | [UNVERIFIED] | — | Add streaming/limits; test before release. |
| V21 | Manifest UUID/version rules | Read Microsoft/Bedrock Wiki | UUID v4, unique; version higher replaces; dependencies match | CONFIRMED | [DOCS] | High | Keep never-change list. |
| V22 | TGA alpha carries data | Read Minecraft Wiki | TGA priority; alpha can be glow/color/subsurface | CONFIRMED | [DOCS] | Medium | Never convert/optimize TGA in v1. |
| V23 | Bedrock Tools integrity catches missing refs | Read tool page; no upload test | Page lists textures, geometry, animations, sounds, loot/trade tables, spawn rules, functions, cross-pack links | **UNVERIFIED** | [DOCS] | Medium | If false, the gap is larger; test before building. |
| V24 | Spyglass catches missing loot/trade files | Read `PACK/302` and `ADDON/211` | `PACK/302` link kinds exclude loot/trade; `ADDON/211` checks namespaced path only | **CONTRADICTED** | [DOCS] | High | The checker must add loot/trade file checks. |

The log has 11 non-confirmed entries: V4, V9, V10, V11, V11b, V13, V18, V19, V20, V23, V24. That is deliberate. The strongest failed assumptions are V11/V11b and V24: the official tools and Spyglass do not check every missing reference.

## 13. Open questions, ranked by risk

1. **Client compatibility.** Does the optimized pack import and render identically on Windows and Android? Blocks release. Cheapest test: one clean Windows profile, one Android device, one texture/animation/sound/behavior.
2. **Typical savings.** What is the median total ZIP saving on 10 real packs? Blocks the value case. Cheapest test: measure 10 packs, no client needed.
3. **Duplicate keys.** Does Bedrock read the first or last value? Blocks token-minifier edge policy. Cheapest test: two-key fixture with different values, read in-game.
4. **PNG decoder limits.** Does Bedrock accept 16-bit, palette, grayscale, `tRNS`, APNG, `iCCP`? Blocks format-changing optimizations. Cheapest test: one fixture per variant on a client.
5. **TGA RLE.** Does Bedrock read RLE-compressed TGA? Could be a large win; untested. Cheapest test: one TGA fixture.
6. **`.mcaddon` nesting/caching.** Do nested `.mcpack` and folder layouts both import? Does a same-version pack get ignored? Blocks update guidance. Cheapest test: clean client import twice.
7. **`contents.json` staleness.** Does a stale entry break a normal pack? Blocks junk removal. Cheapest test: one fixture.
8. **`__brarchive`.** Can an optimized pack with it be re-imported? Blocks support for 1.26.40+ packs. Cheapest test: official optimizer output on a client.
9. **Mobile/console/Realms.** Does the output work within 250 MB and memory limits? Blocks broad claims. Cheapest test: one Realms upload, one mobile import.
10. **Demand.** Will creators use a CLI/Action when a GUI compressor exists? Blocks product investment. Cheapest test: 10 creator interviews or a landing-page test.

## 14. Sources

All sources below were read in this session on 2026-12-13, directly or through the search index. Where a page could not be opened directly, the search excerpt is the evidence.

| ID | Source | What it supports |
| --- | --- | --- |
| S1 | [Microsoft Learn — Pack Optimization with BDS](https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/pack-optimization?view=minecraft-bedrock-stable), updated 2026-08-03 | Official JSON minify/bake; `__brarchive`; min client 1.26.40. |
| S2 | [Microsoft Learn — manifest.json reference](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/addonsreference/packmanifest?view=minecraft-bedrock-stable), 2025-08-04 | Manifest fields, UUIDs, versions, dependencies, modules. |
| S3 | [Microsoft Learn — Comprehensive Pack Contents](https://learn.microsoft.com/en-us/minecraft/creator/documents/comprehensivepackcontents?view=minecraft-bedrock-stable), 2025-08-19 | Valid folders; `trading/`; required manifest. |
| S4 | [Microsoft Learn — NOBOM101](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/mctoolsvalreference/nobom?view=minecraft-bedrock-stable), 2026-01-28 | "Minecraft cannot parse JSON files with BOMs." |
| S5 | [Microsoft Learn — CHKMANIF](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/mctoolsvalreference/chkmanif?view=minecraft-bedrock-stable), 2026-01-28 | Manifest rules; what a validator should catch. |
| S6 | [Microsoft Learn — TEXTURE](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/mctoolsvalreference/texture?view=minecraft-bedrock-stable), 2026-01-28 | Texture rules are handle count/reference count, not existence. |
| S7 | [Microsoft Learn — PACKSIZE](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/mctoolsvalreference/packsize?view=minecraft-bedrock-stable), 2026-01-28 | Size warnings; ZIP processing error; 100 MB mobile target. |
| S8 | [Bedrock Wiki — manifest.json](https://wiki.bedrock.dev/concepts/manifest) | UUID/version rules; format 2 vs 3; caching/update behavior. |
| S9 | [Bedrock Wiki — contents.json](https://wiki.bedrock.dev/concepts/contents) | Optional; encryption keys; auto-generation; not required. |
| S10 | [oxipng README](https://raw.githubusercontent.com/oxipng/oxipng/master/README.md) | Lossless; `--strip safe`; `--alpha` is technically lossy; MIT. |
| S11 | [PackSquash issue #266](https://github.com/ComunidadAylas/PackSquash/issues/266), 2023-10-17 | No Bedrock support; maintainer not planning it personally. |
| S12 | [Bedrock-Pack-Tool README](https://raw.githubusercontent.com/Swim-Services/Bedrock-Pack-Tool/main/README.md) | Existing GUI compressor: PNG re-encode, JSON minify, ZIP; Java+Bedrock. |
| S13 | [pngquant licensing](https://pngquant.org/licensing.html) | GPL/commercial; generated files unaffected. |
| S14 | [OptiVorbis README](https://raw.githubusercontent.com/OptiVorbis/OptiVorbis/master/README.md) | Lossless Vorbis; median 9.62%, average 11.35%; CLI AGPL, library BSD-3. |
| S15 | [Minecraft Wiki — Textures](https://minecraft.wiki/w/Textures) | Bedrock TGA/PNG/JPG/JPEG priority; TGA alpha data. |
| S16 | [Mojang/bedrock-samples tree API](https://api.github.com/repos/Mojang/bedrock-samples/git/trees/main?recursive=1), 2026-12-13 | 21,863 pack files, 276,004,876 bytes; FSB 61.55%, TGA 9.80%, PNG 6.58%, JSON 5.65%. |
| S17 | [Bedrock Tools — Addon integrity](https://bedrock-tools.dev/integrity) | Resolves textures, geometry, animations, sounds, loot/trade tables, spawn rules, functions, and cross-pack links. Uploads; phone tap UI. |
| S18 | [Spyglass README](https://github.com/SprightGamesMC/spyglass) | MIT CLI for Bedrock content; Node 22; CI use. |
| S19 | [Spyglass — PACK checks](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/docs/checks/pack.md) | `PACK/302` link kinds: texture, geometry, animation, sound, entity, item, particle; no loot/trade. |
| S20 | [Spyglass — ADDON checks](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/docs/checks/addon.md) | `ADDON/211` checks namespaced loot/trade paths, not file existence; dependency checks. |
| S21 | [MC Toolbox — Pack Doctor](http://mctoolbox.net/bedrock-pack-doctor) | Browser-local; manifest, UUID, dependencies, JSON, scripts, texture refs, icons; no loot/trade. |
| S22 | [Bridge — Features](https://bridge-core.app/guide/features) | Schema and syntax validation; identifier cache for autocomplete; no documented missing-file check. |
| S23 | [Blockception — Language Server](https://github.com/Blockception/minecraft-bedrock-language-server) | JSON schemas and diagnostics; no documented cross-file check. |
| S24 | [Regolith — sanity_check](https://raw.githubusercontent.com/MCDevKit/regolith-library/main/sanity_check/README.md) | BOM, folder/file misspellings, language names/translations, property types, duplicate recipes, sounds. |
| S25 | [Microsoft — Troubleshooting Add-On Bugs](https://learn.microsoft.com/en-us/minecraft/creator/documents/troubleshootingaddons?view=minecraft-bedrock-stable) | Common bugs: JSON, identifiers/UUID, textures, loot, scripts, recipes, animations, geometry. |
| S26 | [Microsoft — Creator Tools overview](https://learn.microsoft.com/en-us/minecraft/creator/documents/mctoolsoverview?view=minecraft-bedrock-stable) | Validation on website and CLI; website processes files locally in the browser. |
| S27 | [Minecraft Forum — import fails](https://www.minecraftforum.net/forums/minecraft/add-ons/2951193-addon-fails-to-import-but-no-errors-are-found)<br>[Manifest module error](https://www.minecraftforum.net/forums/minecraft/add-ons/3172253-manifest-file-not-working-provided-modules-1-type)<br>[Textures not showing](https://www.minecraftforum.net/forums/minecraft/add-ons/3038876-textures-not-showing) | Import fails with no useful error; invalid module type; item texture not showing. |
| S28 | [Reddit — texture/item threads](https://www.reddit.com/r/BedrockAddons/comments/1d7d8l2/debugging_new_addon/)<br>[Texture error](https://www.reddit.com/r/BedrockAddons/comments/l9z8zq/can_someone_help_me_the_texture_isnt_working/)<br>[Item JSON errors](https://www.reddit.com/r/BedrockAddons/comments/1ou4m69/itemjson_errors/) | Texture not showing; item icon error; schema warnings; recipe missing item. |
| S29 | [CurseForge — Empire Expansion](https://www.curseforge.com/minecraft-bedrock/addons/empire-expansion/comments)<br>[Biomes O' Discovery](https://www.curseforge.com/minecraft-bedrock/addons/bod/comments)<br>[Loot Bags 3D](https://www.curseforge.com/minecraft-bedrock/addons/loot-bags-3d/comments)<br>[Immersive Ambient Sounds](https://www.curseforge.com/minecraft-bedrock/addons/immersive-ambient-sounds/comments) | Repeated "missing dependencies" reports; missing texture. |
| S30 | [Reddit — loot/trade threads](https://www.reddit.com/r/BedrockAddons/comments/1cnymtg/adding_loot_tables_to_a_custom_entity_chest/)<br>[Trader blank screen](https://www.reddit.com/r/BedrockAddons/comments/1pguang/cant_trade_with_the_trader_from_furniture_addon/)<br>[Mob won't spawn](https://www.reddit.com/r/BedrockAddons/comments/1q2r5mb/anyone_got_any_ideas_why_this_mob_wont_spawn_with/) | Loot table wiring; trade UI blank; mob spawn and loot table. |
| S31 | [Spyglass — contributing](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/docs/contributing.md) | Check process, tests, docs, lint, changelog, commit style. |
| S32 | [Spyglass — link types](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/src/Types/CrossReferenceTypes.ts) | `LinkKind` has geometry, texture, animation, sound, entity, item, particle; no loot or trade. |
| S33 | [OptiVorbis README](https://github.com/OptiVorbis/OptiVorbis) | Lossless Vorbis rewrite; decoded audio samples stay the same. |
| S34 | [Microsoft — custom sounds](https://learn.microsoft.com/en-us/minecraft/creator/documents/addcustomsounds?view=minecraft-bedrock-stable) | `sounds/` folder and `sound_definitions.json`. |
| S35 | [Minecraft Help — upload a world to a Realm](https://help.minecraft.net/hc/articles/20686744908429) | 4 GB maximum world upload. |
| S36 | [Minecraft Wiki — Realms](https://minecraft.wiki/w/Realms) | Bedrock plan storage 5/10/25 GB; three worlds; experimental settings blocked. |
| S37 | [Microsoft — Scripting BDS](https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/scripting?view=minecraft-bedrock-stable) | Experimental script APIs cannot be used on Realms. |
| S38 | [Microsoft — @minecraft/server](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/minecraft-server?view=minecraft-bedrock-stable) | World, entity, block and item APIs; no pack file read API is documented. |
| S39 | [Upwork — Bedrock addon](https://www.upwork.com/services/product/development-it-a-professionally-made-minecraft-bedrock-add-on-for-your-worlds-and-servers-1816317924052502920)<br>[Kwork — Bedrock addon](https://kwork.com/games/53854946/design-custom-minecraft-bedrock-addon-behavior-pack-and-resource-pack)<br>[Fiverr — Bedrock addon](https://www.fiverr.com/systemtvrb/create-a-custom-minecraft-bedrock-addon-with-scripting)<br>[Wendermods](https://wendermods.team/)<br>[Timoxa Craft](https://timoxacraft.com/en) | Paid addon work; tiers from $20 to $700; custom fix and update services. |
| S40 | [Spyglass issue search — loot](https://api.github.com/search/issues?q=repo:SprightGamesMC/spyglass+loot), [trade](https://api.github.com/search/issues?q=repo:SprightGamesMC/spyglass+trade) | No existing loot or trade issue in this pass. |
| S41 | [Bedrock Wiki — Sounds](https://wiki.bedrock.dev/concepts/sounds) | Bedrock sound files include `.ogg`; `sound_definitions.json`. |
| S42 | [PackSquash](https://packsquash.aylas.org/) | OGG optimization with OptiVorbis; Java pack tool only. |
| S43 | [Spyglass — initial commit 75e8741](https://github.com/SprightGamesMC/spyglass/commit/75e8741) | `LinkKind` and `isVanilla` created; no loot or trade kind. |
| S44 | [Spyglass — CrossReferenceCollector](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/src/Loaders/CrossReferenceCollector.ts) | No loot or trade collector; entity collector defines only entity and animations. |
| S45 | [Spyglass — VanillaHashes.json](https://github.com/SprightGamesMC/spyglass/blob/main/src/Data/VanillaHashes.json), [VanillaLoader.ts](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/src/Loaders/VanillaLoader.ts) | 338 vanilla loot tables and 27 trading tables; `hasPath` can check them. |
| S46 | [Bedrock Wiki — Loot Tables](https://wiki.bedrock.dev/loot/loot-tables) | Loot tables are used by `/loot`, blocks, mobs and nested entries; they may be anywhere in a pack. |
| S47 | [Bedrock Wiki — Trade Tables](https://wiki.bedrock.dev/loot/trade-tables) | Trade tables are referenced by an entity component; they may be anywhere and are not registered. |
| S48 | [Spyglass — CHANGELOG](https://raw.githubusercontent.com/SprightGamesMC/spyglass/main/CHANGELOG.md) | No loot/trade entry; 0.6.0 says link docs list every link kind. |
| S49 | [GitHub API — Spyglass repo](https://api.github.com/repos/SprightGamesMC/spyglass) | MIT; 0 open issues; discussions off; last push 2026-12-10. |

Local evidence:

- `TEST-REPORT.md` in `Z480-fly/bedrock-toolkit` (earlier server run; commit `b1cc29fd`).
- `PROGRESS.md` in the same repository (checklist; commit `93d671bd`).
- `bench/out/static_report.json` (349,375 assertions; 331,008 channels).
- `/tmp/bedrock-bench/logs/*.log` (28 server cases; exact `Pack Stack`, error and warning counts).

## 15. Checker pivot: existing tools, common mistakes, and v1 scope

This section answers the new plan: checker first, optimizer second. It is research only. No checker was built.

### 15.1 Does an existing tool already catch these errors?

Mostly yes. A free website already resolves the exact reference errors in the plan. A free command-line tool covers most other checks. No single tool covers all four classes offline and on a phone.

| Tool | Form | Missing texture | Missing loot/trade | Broken manifest | Bad refs | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Bedrock Tools — Addon integrity | Website | Yes | Yes | Separate Pack Check | Yes | Uploads up to 100 MB; checked in memory and not stored; phone tap UI [S17]. |
| Spyglass | Node CLI, MIT | Yes | No; path only | Yes | Yes for texture, geometry, animation, sound, entity, item, particle | `PACK/302`; `ADDON/211` checks namespaced path, not file; CI via `npx` [S18][S19][S20]. |
| MC Toolbox — Pack Doctor | Browser-local | Partial | No | Yes | Partial | No upload; manifest, UUID, dependencies, JSON, scripts, texture refs, icons [S21]. |
| Minecraft Creator Tools | Official CLI and website | Partial | No | Partial | Partial | Website is local; the CLI missed our missing texture and broken RP manifest. The website was not tested [S26][V11]. |
| Bridge | Desktop editor | No documented | No | Schema and syntax | No documented | Schema and syntax validation; identifier cache for autocomplete [S22]. |
| Blockception | VS Code and language server | No documented | No | Schema | No documented | JSON schemas and diagnostics; no documented file-existence check [S23]. |
| Regolith — sanity_check | Build filter | No | No | Partial via `validate` | Folder, language, sound, recipe checks | BOM, misspellings, missing translations/sounds, duplicate recipe IDs; `validate` runs mct [S24]. |
| Bedrock-Pack-Tool | Desktop optimizer | No | No | No | No | Compression only; no validation report [S12]. |

The VS Code extensions found in this pass are schema, completion and diagnostic tools. None documents a missing-file check.

The direct answer: **yes, for the four named classes, the closest match is Bedrock Tools — Addon integrity.** Its page says it follows client entities, attachables, geometry, animations, render controllers, textures, sounds, loot tables, trade tables, spawn rules and functions, and cross-pack links. I did not upload our pack to confirm this. Treat the claim as `[DOCS]`, not `[OBSERVED]` (V23).

Spyglass is the closest CLI. It covers manifests, UUIDs, dependencies, paths and many refs. It does not check that a loot or trade table file exists. `ADDON/211` only checks that the path starts with a namespace. `PACK/302` lists texture, geometry, animation, sound, entity, item and particle links, not loot or trade [S19][S20].

Bridge, Blockception and Regolith are schema or build helpers, not missing-file checkers. Bedrock-Pack-Tool only compresses. None of them closes the reference gap.

### 15.2 Common mistakes creators report, top 10

No public count exists. The rank is by repeated reports in the sources read. Discord was not accessible. CurseForge comments, Reddit and Minecraft Forum are public. The rank is `[INFERRED]` from repeat count, not a statistical sample.

| Rank | Mistake | What creators report | Sources | File-only? |
| --- | --- | --- | --- | --- |
| 1 | Texture path or atlas entry is wrong | Purple squares, pink or black blocks, missing item icons. The file is often present but not found. | [S25][S27][S28][S29] | Yes: path, atlas entry, PNG decode. |
| 2 | Manifest is invalid, or its version or UUID is wrong | Pack does not show or import; "duplicate pack"; module type error; format version 0 or 2. | [S27][S8][S28] | Yes: parse, schema, UUID, version. |
| 3 | Dependency or BP-RP link is missing | "Missing dependencies"; resource pack not applied; entity has no client entity. | [S29][S28][S8] | Yes: UUID, version, cross-pack link. |
| 4 | JSON syntax, BOM, comments or encoding | Trailing comma, comment, curly quote, BOM; file is silently ignored. | [S25][S27][S28][S24] | Yes: parser and encoding. |
| 5 | Wrong folder, file name or case | `trades/` instead of `trading/`; file in the wrong folder; case mismatch. | [S24][S25][S19][V18] | Yes: path rules and known folders. |
| 6 | Loot or trade table is missing or mislinked | Block or entity drops nothing; trader screen is blank; table path is wrong. | [S25][S30] | Partial: path and JSON yes; drops and UI no. |
| 7 | Script does not load, or throws at runtime | Script module missing; entry path wrong; undefined property. | [S25] | Partial: entry, syntax and imports yes; runtime no. |
| 8 | Recipe does not work | Ingredients or output missing; wrong identifier; recipe not shown. | [S25][S28] | Partial: file, IDs and schema yes; crafting UI no. |
| 9 | Entity does not spawn, move, or falls through the world | Mob only appears by egg; stands still; falls into the void. | [S25][S30] | Partial: spawn rule and components yes; AI and physics no. |
| 10 | Animation, geometry or render controller is missing | Default cube; no animation; wrong render. | [S25] | Partial: refs and bone names yes; rendered result no. |

Five are fully file-only: ranks 1 to 5. Five have a file-only part and a runtime part: ranks 6 to 10. A checker can report a file finding for all ten. It cannot prove the last five work in the game.

### 15.3 What can version 1 detect from files alone?

Ranks 1 to 5: yes.

- Texture: resolve the path, the atlas entry and the PNG decode.
- Manifest: parse, schema, UUID and version.
- Dependency: match BP and RP UUIDs and versions.
- JSON: parse, encoding, BOM and comments.
- Paths: folder, file name, case and unknown JSON location.

Ranks 6 to 10: partial.

- Loot or trade table: the path and JSON can be checked. Drop results and the trade screen need the game.
- Script: the manifest entry, module, syntax and imports can be checked. Runtime exceptions cannot.
- Recipe: the file, identifiers and schema can be checked. The crafting screen cannot.
- Entity: the spawn rule, component presence and identifiers can be checked. AI and physics cannot.
- Animation or geometry: the file, controller and bone names can be checked. The rendered frame cannot.

This is why v1 must say "not checked" for runtime results. A clean file report is not a clean game test.

### 15.4 Can a phone user run this today?

Yes, but not all in one tool.

- **Bedrock Tools — Addon integrity:** works in a phone browser; uploads the pack; checks textures, loot/trade tables and cross-pack links; files are not stored [S17]. This is the closest to the plan.
- **MC Toolbox — Pack Doctor:** browser-local; checks manifest, UUID, dependencies, JSON, scripts and textures; no loot or trade check [S21].
- **Minecraft Creator Tools website:** browser-local; checks manifest and schema. The website was not tested against our missing-reference probes. The CLI missed them [S26][V11].
- **GitHub Action:** no ready-made Bedrock add-on validator action was found in this pass. Spyglass documents CI with `npx`; a phone can start that from GitHub's web editor, but it is not one click [S18].

No tool found in this pass is phone-accessible, offline, and checks loot/trade files. That is the only clear gap.

### 15.5 Verdict and version 1 scope

**Verdict: no general checker. Build only a narrow offline/no-upload checker if that is a hard rule.**

The general feature is already covered. Bedrock Tools resolves the main references on a phone browser. Spyglass covers manifests, dependencies, paths and most refs in CI. A new general checker would duplicate both.

The narrow gap is phone access, local processing, and loot/trade file links in one tool. If "no upload" is not a hard rule, stop. If it is, build a static browser tool, not another server or CLI.

Version 1 should catch:

1. Container and pack roots: `.mcaddon`, `.mcpack`, `.zip`, root `manifest.json`, wrapper folder, file list.
2. Manifest: parse, schema, format version, module type, UUID uniqueness, dependency UUID/version, `min_engine_version`.
3. JSON: strict parse, BOM, comments, encoding, duplicate keys skipped, path and case.
4. Texture: client entity, attachable, render controller, `item_texture.json` and `terrain_texture.json` refs; file exists; PNG decodes.
5. Loot and trade: `minecraft:loot` path, block and entity refs, trade table path; file exists and parses; `trading/` not `trades/`.
6. Cross-pack: BP dependency to RP, entity to client entity, item icon, block texture.
7. Sounds and functions: `sound_definitions.json` paths, function refs, optional `tick.json`.
8. Report: file and JSON pointer, severity, fix hint, no "pass" for runtime results, exit code, no upload.

Version 1 should not catch or change:

- Script runtime errors, rendering, animation playback, AI or physics.
- Loot drop rates or trade screen behavior.
- Optimization, auto-fix, unused-file removal or manifest changes.
- Audio, TGA, PBR, UI, Marketplace or console limits.

The optimizer is a separate bonus. Do not mix it into v1.

This verdict is `[INFERRED]` from the coverage in §15.1 to §15.4. The key falsifier: upload our test add-on with a deleted texture, loot table and trade table to Bedrock Tools. If it reports all three, the general checker is not needed. If it misses them, the narrow checker has a real job.

## 16. Final reuse routes, ranked

This is the last research pass. No code was built. The goal is to reuse the research, the test pack and the probes. Rank is by effort, iPhone use, money or recognition, and existing coverage.

| Rank | Route | Effort | iPhone | Money | Recognition | Best for |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Contribute loot/trade check to Spyglass | 3–10 days | No for code; yes to comment | None direct | High | Portfolio and a real fix |
| 2 | Publish a Spyglass GitHub Action and fixtures | 1–3 days | Yes | None direct | Medium | Low-effort reuse |
| 3 | Paid addon audit or fix service | 1–2 weeks to launch | Partial | Medium | Low to medium | Income |
| 4 | Lossless OGG filter for Bedrock | 1–3 weeks | No | Low to medium | Medium | Largest size gap |
| 5 | Realm preflight checks | 1–2 weeks | No for upload | Low | Low to medium | Niche |
| 6 | In-game self-test addon | 1–2 weeks | Yes | Low | Medium | iPhone runtime checks |
| 7 | Public guide and bug reports | 4–12 hours | Yes | None | Medium | Quick portfolio |

### 16.1 CONTRIBUTE: add loot and trade checks to Spyglass

**What it is:** Add a check to Spyglass that resolves loot and trade table paths and reports missing files. Today `PACK/302` covers texture, geometry, animation, sound, entity, item and particle links. `ADDON/211` only checks that the loot or trade path starts with a namespace. The link type list has no loot or trade kind [S31][S32].

**Effort:** 3–10 days. Add two link kinds, collect definitions from the loot and trade folders, read the loot and trade components, add one or two checks, then add tests, docs and a changelog line. Spyglass has a strict test and doc process [S31]. A newcomer should plan for the high end.

**iPhone:** No for coding. You can open the issue and review the pull request from GitHub on a phone.

**Money and recognition:** No direct money. A merged pull request is a public portfolio piece and can lead to consulting work. Acceptance is likely if the change is small and tested, but ask the maintainer first. No loot or trade issue exists today [S40]. The chance is `[INFERRED]`, not a promise.

**What already exists:** Spyglass checks the path namespace, not file existence. Bedrock Tools claims to check the files on a website [S17]. No open-source command-line check was found.

**Verdict:** the best route. It uses the exact gap we found and turns the probe work into a public contribution.

### 16.2 Publish a Spyglass GitHub Action and fixtures

**What it is:** A small action that runs Spyglass on a pack and keeps the JSON report. Add a few fixtures: missing texture, missing loot table, missing trade table, broken resource-pack manifest, BOM and duplicate UUID. Spyglass documents the CI command, but users must write the workflow [S18].

**Effort:** 1–3 days. The action is a thin wrapper. The fixtures are the useful part.

**iPhone:** Yes. You can add the workflow in GitHub's web editor and run it from a phone.

**Money and recognition:** No direct money. It is a useful public tool and a medium portfolio piece.

**What already exists:** Spyglass CI docs. No ready-made Bedrock addon validator action was found in this pass.

**Verdict:** the best low-effort companion to 16.1. Do it after the check is merged, or publish it with the current Spyglass checks first.

### 16.3 AUDIO GAP: lossless OGG optimization

**What it is:** Rewrite Ogg Vorbis files with OptiVorbis. It is lossless: decoded audio samples stay the same [S33]. Bedrock accepts OGG sounds [S34][S41]. Add it to a Bedrock pack tool or a Regolith filter as an opt-in step. Do not re-encode to Opus and do not change mono or stereo.

**Effort:** 1–3 weeks. You need integration, a license review and a client audio test for loops, distance and mono or stereo. The OptiVorbis command-line tool is AGPL; its library is BSD-3. PackSquash uses OptiVorbis for Java packs, but it has no Bedrock support [S11][S42].

**iPhone:** No. This is a desktop or command-line step.

**Money and recognition:** Low to medium. Audio is 61.55% of Mojang's pack bytes, but custom addon savings are unmeasured. OptiVorbis reports a median 9.62% and average 11.35% on its test set [S14]. Test a real addon before promising a number.

**What already exists:** OptiVorbis. PackSquash for Java. Bedrock-Pack-Tool does PNG, JSON and ZIP only [S12]. No Bedrock OGG optimizer was found.

**Verdict:** a good second contribution. It is not the first move because it needs a client test and a license decision.

### 16.4 SERVICE: paid addon audit or fix

**What it is:** A paid audit: run the file checks, find missing references, fix the pack and send a short report. You can use Bedrock Tools or Spyglass for the check and our probe list for the review. The niche is “silent errors,” not general addon development.

**Effort:** 1–2 weeks to set up intake, scope, pricing and a report template. Then ongoing support.

**iPhone:** Partial. You can talk to clients, receive files and send reports. Editing a ZIP and testing a pack on an iPhone is hard.

**Money and recognition:** Medium money, low to medium recognition. Upwork, Kwork and Fiverr listings run from $20 to $700 [S39]. The market is crowded. A written audit with exact file paths is a clear difference.

**What already exists:** Fiverr, Upwork, Kwork, Wendermods and Timoxa. Free help exists on Reddit and Discord. Demand is visible, but trust and reviews take time.

**Verdict:** a possible income route, not the best reuse. Do it only if you want to sell and support work.

### 16.5 REALM-SPECIFIC: a Realm preflight

**What it is:** A checklist or check set for Realm owners: world upload size, plan storage, experimental settings, experimental script APIs, pack versions and load order. Microsoft documents a 4 GB maximum world upload [S35]. The wiki lists 5, 10 and 25 GB storage by plan and says Realms cannot use experimental settings [S36]. Experimental script APIs cannot run on Realms [S37]. No published pack size limit was found.

**Effort:** 1–2 weeks. The lack of a published pack size limit limits the rules. You can check the 4 GB world file, experimental flags and script modules.

**iPhone:** No for the upload. No phone upload route was found in this pass. A web checklist can be read on a phone.

**Money and recognition:** Low money, low to medium recognition. Realms owners do report pack failures and load-order bugs, but the group is smaller than general addon makers.

**What already exists:** Spyglass has `WORLD` checks. Minecraft Creator Tools has `PACKSIZE`. No Realm-specific checker was found.

**Verdict:** narrow. Add it as a Spyglass check or a guide only if Realm users ask for it.

### 16.6 IN-GAME: a self-test addon

**What it is:** A Script API addon that checks runtime content: custom entities, items and blocks are registered, a test entity spawns, a recipe exists, and a short report appears in a form or chat. It cannot read pack files or other packs. The `@minecraft/server` module exposes world, entity, block and item APIs; no pack file read API is documented [S38]. Stable modules work on Realms; experimental APIs do not [S37].

**Effort:** 1–2 weeks for a small self-test. More for a polished tool with forms and reports.

**iPhone:** Yes, if the addon is installed. It needs no computer.

**Money and recognition:** Low money, medium recognition. It is a new angle, but it cannot find install-time errors because it only runs after the pack loads.

**What already exists:** No in-game pack checker was found. The content log and Creator Tools are outside the game. The Script API has no file access.

**Verdict:** a useful companion for runtime checks. It cannot replace a file checker and cannot catch missing textures, loot or trade files.

### 16.7 OTHER: public guide and bug reports

**What it is:** Publish a short guide with the silent failures we proved: BDS and Creator Tools missed a missing texture, loot and trade table; Creator Tools passed a broken resource-pack manifest; BOM was accepted by BDS. Add the six small fixtures and file the gaps in Microsoft feedback. This can be part of the Spyglass pull request.

**Effort:** 4–12 hours.

**iPhone:** Yes, through GitHub or a docs site.

**Money and recognition:** No direct money. Medium recognition for a clear, evidence-based guide.

**What already exists:** Many Bedrock guides, but no public regression corpus with these exact probes was found.

**Verdict:** do it with 16.1, not as a separate product.

### Recommendation

**Contribute the loot and trade file check to Spyglass.**

It is the best reuse of the work. The gap is small and proven. The code is open source under MIT. The project has a clear test and doc process. A merged pull request is a public portfolio piece and helps real creators. It is a better first move than a new checker, an audio tool, a Realm tool or a paid service.

**First 3 steps:**

1. Open a Spyglass issue with a minimal failing pack: one entity with a loot table that does not exist, and one trade table that does not exist. Propose a new check or an extension of `PACK/302`, and ask the maintainer to choose the ID and placement.
2. Fork the repo and add the two link kinds, the file definitions, the component references, the tests, the docs and the changelog line. Run `npm run lint` and `npm test`.
3. Open the pull request. After it merges, publish the GitHub Action and the fixture corpus. If the maintainer rejects the change, use the same fixtures for a standalone action and then revisit the audio route.

## 17. Why Spyglass does not check loot and trade files

Short answer: the check was never built. I found no sign that it was removed or rejected. The current linker tracks 11 ID kinds. Loot and trade are file paths. No issue, pull request or changelog asks for them. Discussions are off. The docs list every link kind and do not say loot or trade is out of scope. I am 95% sure it was never added. I am 70% sure the main reason is scope and false-positive caution, not a policy decision.

### 17.1 What the record shows

- **Issues and pull requests:** GitHub search returns 0 results for loot and 0 for trade. The repo has 0 open issues. Discussions are disabled, so there is no discussion history [S40][S49].
- **Changelog:** no entry mentions loot or trade. Version 0.6.0 says the `PACK/302` and `PACK/303` docs list every link kind they report [S48].
- **Git history:** `LinkKind` and the vanilla switch were created in the first commit on 2026-08-27. Later commits do not change them. A history search for loot or trade hits the first import and vanilla data updates, not a link check. There is no added-then-removed check [S43].
- **Code:** `ItemClassifier` recognizes `loot_table` and `trade_table` file kinds, but `CrossReferenceCollector` has no collector for either. The entity collector reads the entity identifier and animation aliases only. It does not read `minecraft:loot` or a trade component [S44].
- **Docs:** `PACK/302` lists 11 link kinds: geometry, texture, texture_prefix, animation, animation_alias, render_controller, sound, sound_event, entity, item and particle. `ADDON/211` checks that loot and trade paths are namespaced, but it does not check that the file exists [S19][S20].
- **Comments:** the project bans comments in `src/` and `tests/`. The docs are the spec. No doc says loot or trade is excluded.

### 17.2 Technical reasons a check needs care

| Risk | What can happen | How a check can handle it |
| --- | --- | --- |
| Vanilla table | A custom entity or block points to a vanilla loot or trade table. The file is not in the add-on. | Use `vanilla.hasPath` against the selected samples version. Spyglass already has 338 vanilla loot tables and 27 trading tables. Normalize the `.json` suffix [S45]. |
| Table outside the usual folder | Loot and trade tables may be placed anywhere in a behavior pack. A folder-only discovery step will miss them. | Resolve the exact path from the component. Accept a matching file anywhere in the pack. Do not rely only on `loot_tables/` or `trading/` [S46][S47]. |
| Dynamic reference | `/loot`, a script or a command can name a table at runtime. A missing file may never be used, or may be supplied later. | Check only explicit component fields. Do not scan arbitrary script or command strings. Report those as not checked [S46]. |
| Other pack | A dependency pack can supply the table. The input may not include that pack. | Check all packs in the input. If the path is absent, use a warning, not an error, or allow an ignore rule [S2]. |
| Nested loot table | A loot table entry with `type: loot_table` points to another table. | Follow the `name` path recursively [S46]. |
| Version | A vanilla path can be valid in one game version and gone in another. | Use the versioned vanilla data tag. Spyglass already does this for other link kinds [S45]. |

### 17.3 How Bedrock Tools handles vanilla files

Bedrock Tools says it resolves every reference against the archive and against vanilla in the chosen bedrock-samples version. It reports a problem only when the target is in neither place [S17]. That is the right model. It accepts vanilla paths and does not treat them as missing. Spyglass can use the same rule with its own vanilla data. Bedrock Tools uploads the pack; Spyglass is local and is the better base for a contribution.

### 17.4 Most likely reason and confidence

**Most likely reason:** the feature was never built, because the linker is built for IDs and loot/trade are file paths. A careless check would flag vanilla tables, tables outside the usual folder, tables from another pack, and dynamic references. The maintainer may have left it out to keep the validator precise. That is a reasonable design caution, but no public source states it.

**Confidence:** 95% that it was never added or removed. 70% that the main cause is unbuilt scope and false-positive caution, not a deliberate refusal. The remaining 30% is that the maintainer has a private policy or has not considered it.

**Would a contribution be welcome?** Likely yes, but ask first. The project is MIT, has 0 open issues, and has merged outside pull requests. The contributing guide explains how to add a check. There is no public “no” and no existing issue to take. A small, tested check with a clear vanilla rule should be welcome. A broad check that flags valid vanilla or external tables would not be.

**How it would need to handle vanilla tables:** add `loot_table` and `trade_table` link kinds. Index `loot_tables/` and `trading/` as table folders, but accept a matching file anywhere in the pack. Collect references from `minecraft:loot` and the trade-table components. Before reporting, accept a path that exists in the add-on or in `vanilla.hasPath` for the selected version. Normalize case and the `.json` suffix. Add tests for a missing custom table, a present custom table, a vanilla table, a table outside the usual folder, and a table supplied by another pack. If the table is outside the input and a dependency may supply it, warn instead of error.

## Appendix A — Probe record

This appendix is evidence, not a deliverable. The harness and case packs are throwaway probes; they are not the product and are not committed.

- Server zip: 101,997,733 bytes; SHA-256 `495b0440c31fe2eb721fe9a53c57144456dda202e70c464fac96dc501670560fb`; matches the toolkit README; `unzip -t` passed.
- Server: BDS 1.26.70.3, Linux. Clean run: `Server started.`; `Pack Stack - [00] Soul Keepers …`; 0 errors, 0 warnings.
- Add-on: 68,022 bytes; BP 16,105; RP 57,381; 47 files; 30 JSON; 12 PNG; 82,752 pixels; no audio/TGA/PBR/UI.
- Static: 349,375 assertions; 349,374 pass; 1 known pack issue (`trades/` folder). 3,250 JSON value checks; 13,120 variant checks; 331,008 RGBA channel checks; 103 ZIP checks; 240 PNG structure checks.
- Server matrix: clean, optimized, minified manifest, comments, BOM, CRLF, Unicode, 1 MB string, 200-level nesting → 0 errors/0 warnings. Broken BP JSON → 1 error/10 warnings. Bad UUID → pack absent/1 warning. Broken RP manifest → 1 warning ("configured pack was not found"). Missing texture/loot/trade → 0 errors/0 warnings. Script throw → 2 errors. Duplicate UUID → 1 error/1 warning. Path case change → 13 warnings. Empty JSON → 2 warnings. Invalid function → 2 warnings.
- Behavior: script spawned all five custom entities and the custom item on clean and optimized packs (`BENCH_SPAWN_OK` ×5, `BENCH_ITEM_OK`). A `tick.json` subfolder function produced no observable effect (no summons, no command error); the direct script probe was used instead. That probe is not proof that `tick.json` works.
- Client: not tested. `bedrock-protocol` install failed on `raknet-native` because CMake is absent; no sudo.

## Appendix B — What would change the verdict

- **Do not build** if a 10-pack median total saving is below 5%, or if a client test shows any visible/behavioral change that the file checks miss, or if Bedrock-Pack-Tool adds a verified CLI/Action before this ships.
- **Build with changes** (the current verdict) if the median is 5–15% on texture/BP-heavy packs, the client test passes, and the product is positioned as a verification-first CLI.
- **Expand scope** only after a client test and a 100 MB performance test: OGG OptiVorbis (license boundary), TGA RLE (if accepted), and opt-in lossy.
