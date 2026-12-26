# TacBoundaryReceipt 1.0.1

[配布ZIPをダウンロード](./TacBoundaryReceipt-v1.0.1.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Review changes to fixed-string GNU tac record reversal before separator ownership, overlapping separators, EOF, or file order silently changes bytes. Select the minimum permitted edit preserving declared observations and confirm it against actual GNU tac. The output is a reproducible receipt and replay, not a new reverse utility.

日本語（配布ZIP内: `README.ja.md`） · Evidence and validation（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Run offline

Trusted existing GNU tac **9.7**, LC_ALL=C, locale command reporting ANSI_X3.4-1968, Python 3.10+ intended (3.12.16 verified). Other versions and locales held. No install, network, account, paid API or shell. Inputs are supplied byte snapshots, copied only into fresh fixed-name temporary operands and stdin.

    python3 -B tac_boundary.py plan examples/01-unterminated-after.json --out receipt.json --export replay
    python3 -B tac_boundary.py check examples/01-unterminated-after.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir actual-bins > actual.json
    cmp actual.json replay/trace.json
    cmp actual-bins/Main.bin replay/Main.bin

Use fresh paths. First example's data A LF B (no final LF) reverses to B A LF under default separator ownership but LF B A if before=true. A one-step policy repair restores the old output. See examples/index.json and walkthrough/.

## Boundaries verified against GNU tac 9.7

- Default literal separator LF belongs to preceding record; before=true attaches separator to the following record. No synthesized final separator or space. Empty input emits no bytes.
- Literal byte separators can be 1–8 bytes. For overlap, reverse scan takes rightmost non-overlapping occurrence first: ababaX with aba selects offset 2, not offset 0. Default output Xababa; before gives abaXab.
- Consecutive separators yield separator-bearing records; no zero-byte phantom record at beginning/end is included in modeled spans.
- NUL is hex 00, passed as empty GNU --separator argument, not an embedded NUL argv byte. Other separators containing NUL are rejected.
- Reversing each file separately in operand order differs from reversing merged data; repeated file reopens it, stdin at most once. No headers or joining delimiter.
- Reversal need not be involutive: a LF b → ba LF → ba LF; absence of a final delimiter changes second-pass boundaries. Do not assume reversing twice restores original. Size is unchanged for each operand but does not establish byte/record preservation.
- UTF-8 bytes may be invalid or become invalid when a separator splits a code point; no decoding for reversal.

## Contract

Exactly version, steps, fixtures, views:

    {
      "version":1,
      "steps":[{"old":{"separator":"0a","before":false,"sources":["A"],"locale":"C"},
        "choices":[{"separator":"0a","before":true,"sources":["A"],"locale":"C"},
                   {"separator":"0a","before":false,"sources":["A"],"locale":"C"}]}],
      "fixtures":{"Main":{"streams":{"A":"410a42","B":"","C":"","S":"","O":""},"probes":["0a","00","41"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

Version integer 1; 1–48 steps; each exact old/choices; 1–5 distinct permitted choices, index 0 initial candidate. Old is not automatically permitted. 1–6 fixtures, each exact streams/probes. Streams exactly A/B/C/S/O, each even lowercase hex at most128 bytes; initial sum ≤512. A/B/C and stdin S reset each step, O initially fixture O then previous verified output. Probes 0–16 distinct nonempty lowercase hex literals, 1–8 bytes each. IDs ASCII letter then up to31 ASCII letters/digits/underscores/hyphens. UTF-8 JSON max6,000,000 bytes; duplicate/unknown keys and nonfinite constants rejected.

Policy fields:

| field | values |
|---|---|
| separator | lowercase hex, 1–8 bytes; 00 means NUL; other embedded NUL disallowed |
| before | strict Boolean, true = GNU --before |
| sources | ordered 1–6 A/B/C/S/O operands; repeated named allowed, S once max |
| locale | exactly C |

No arbitrary executable, file paths, regex option, escaping layer, additional flags or shell. GNU tac executes with synthetic relative names A/B/C/O inside new temp directory, S as stdin. All streams treated as raw bytes.

## Observations

Stage0 original O, stage n result after step n. Actual stdout, exact rc0 and empty stderr must match model before it is usable. Status initial/ok/limit/unsupported_runtime/native_mismatch/blocked; output_hex, size, valid_utf8, count of LF and NUL bytes, nonoverlapping probe counts, parts, record_count, separator_count, diagnostic, mismatch. Native failure/discrepancy holds, not reconstructed output. Each model part identifies source and operand index, input_size, ascending separator_offsets (selected nonoverlapping starts), record_spans (original half-open byte offsets), output_spans (same spans in reversed order), body_hex. Aggregate record_count and separator_count sum over operands, initial null. Parts are modeled attribution with actual aggregate byte verification and separately tested single-part witnesses. They do not claim native internal instrumentation.

1–60 views unique id, ≥1 hard; exactly id,fixture,stage,metric,target (+probe for count). target old retains old, candidate retains initial candidate, soft affects secondary rank. Metrics state, status, output_hex, size, valid_utf8, lf_count, nul_count, counts, count, parts, record_count, separator_count, diagnostic. Exact equality including order. output_hex protects bytes; parts guards attribution/boundaries; count/size alone does not. Native model/supplied snapshot must fit 2,048 emitted bytes (not truncated on overflow).

## Search and receipts

Replay old/current first. Any evaluated runtime/native mismatch yields hold_native. Reference size limit hold_reference_limit, other oversized vectors excluded. Increase edited-site count; finish entire first feasible depth; tie-break by number of declared observations changed from initial candidate, then lexicographic whole choice-index vector. --cap 1–10,000 vectors, initial candidate counts; old does not. Incomplete same-depth proof hold_cap; exhausted hold_infeasible. No success selection for holds. Per-native-call timeout four seconds; no total time guarantee.

Exit0 match/repair, 3 hold, 2 invalid/I/O/receipt overflow/check mismatch. Receipt has canonical SHA256 of contract, runtime, references, hard targets and selected trace when successful. check recomputes entire receipt at recorded cap; valid holds verify too. Digest is not a signature. Export success creates replay.py (standalone, Python + pinned tac), recipe.json, trace.json, observations.json, raw per-fixture .bin. Standalone reproduces actual output and refuses unsafe bins. Fresh destinations only. Receipts include all input/body bytes; avoid sensitive data.

## Tests and scope

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Finite bounded contracts, synthetic data, GNU9.7/C only. No regex, repeated stdin, live streams, large-file buffer stress, Unicode normalization, arbitrary filenames, native source modification, market novelty, performance or universal guarantee. Independent oracle and exact measurements in VALIDATION.md.

Copyright: TacBoundaryReceipt contributors. The shared MIT-licensed planner/replay scaffold retains its original TailWindowReceipt notice in LICENSE.
