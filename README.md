# GroupLeaseReceipt

[配布ZIPをダウンロード](./GroupLeaseReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Audit delayed reads of Python groupby runs, and choose the smallest permitted retention repair.**

MIT | Free offline Python 3.10+ command-line tool | Standard library only

日本語（配布ZIP内: `README.ja.md`） · Technical method and validation（配布ZIP内: `VALIDATION.md`）

## The problem

A batch worker groups consecutive order lines by a batch code. It reads a header, advances the outer iterator to prepare the next batch, and hands the previous group to a delayed exporter. That previous group may now return no rows. Even the final run is invalidated if the outer iterator is advanced to EOF.

Python's itertools.groupby intentionally shares its input iterator among groups. Its groups are consecutive runs, not all rows with equal keys. Making every run into a list fixes that lifetime issue, but can keep more data than necessary. GroupLeaseReceipt compares the explicit old and current reading schedules, records original row positions, and searches only the retention changes you authorized. It can preserve a bounded unread prefix at handoff instead of eagerly materializing an entire run.

## Try it

Extract this ZIP, open a terminal in its GroupLeaseReceipt folder, and run:

    python group_lease.py plan examples/late-after-next/contract.json --output reviewed.json > report.json
    python group_lease.py check examples/late-after-next/contract.json reviewed.json
    python consume_groupby.py examples/late-after-next/contract.json reviewed.json --output native.json

The included five-row example reads row 0 from A and advances to B. Its live baseline loses rows 1 and 2; the old eager reference returns them. The minimum allowed repair changes just run 0 to carry:all. The actual Python consumer reads origins 1 and 2 at the delayed event, using five declared cache units at peak, rather than the old eager snapshot of all three A rows. Run 1 remains live.

The separately included shared-peak example has identical baseline and reference reads but the current peak is 10 and the budget is 7. An approved one-policy change meets the budget without changing the locked results. Open examples/shared-peak/receipt.json and read-trace.tsv to inspect the actual values and original identities.

There are 36 synthetic example contracts. Each has a receipt; 29 have a checked proposal, native result and comparison TSV. Seven hold cases intentionally emit no proposal.

## Contract

A small complete input:

    {
      "rows": [
        {"key":"A","value":"header","units":1},
        {"key":"A","value":"line","units":2},
        {"key":"B","value":"header","units":1}
      ],
      "groups": [
        {"old":"eager:all","current":"live","allow":["live","carry:1","eager:all"]},
        {"old":"eager:all","current":"live","allow":["live","eager:all"]}
      ],
      "ops":[["advance"],["take",0,1,"origin"],["advance"],["take",0,"all","origin"],["take",1,"all","origin"]],
      "budget":2
    }

Keys and values are strings. Each row's positive integer units is its declared retention cost; it is not measured RAM or actual bytes. Positions are zero-based in the original rows array. Each consecutive run has one group policy object, in original order. A later equal key is a separate run.

One policy per run is selected from its allow list, which must include current. old defines the explicit historical reference and need not be allowed now.

| Policy | Behavior |
|---|---|
| live | Read the underlying group iterator directly. Its unread rows are lost when outer advance occurs. |
| eager:N or eager:all | At acquisition, retain the first N or all rows. Reads drain the buffer before taking any still-live tail. At outer advance, only retained unread rows survive. |
| carry:N or carry:all | Read live until the next outer advance. Immediately before it, retain up to N or all still-unread rows. After advance, only the retained rows survive. |
 
N is a positive integer up to 2048, and all is bounded by the validated input size. No policy repeats or reorders source records.

Operations:

- ["advance"]: acquire the next consecutive run; after all runs, one final advance to EOF is optional. Every run must be acquired. Advancing discards the prior live tail after any authorized carry.
- ["take",run,count,lock]: consume up to count rows from an acquired unreleased run; "all" drains what remains available and zero reads no rows.
- ["release",run]: clear the retained buffer and forbid future reads of that handle. It is not a request to delete input rows.

Locks apply to each take relative to the old policy: origin requires the same ordered original row positions, value the same ordered values, count the same number, and free allows a changed result. All reads, even free ones, are visible in the receipt. The planner does not decide which results are important.

## Output and decisions

The receipt contains reference, baseline and selected read events, buffer captures, weighted post-event cache occupancy, peak, total captured units, eligible/failed policies per run, source run ranges as origin lists and the contract SHA-256. A proposal separately binds the chosen settings, score and selected result digest to that canonical JSON contract. check recomputes the exact answer before accepting a proposal. The actual consumer does the same, executes real itertools.groupby, and verifies every observed result and cache event against the proposal. Output is JSON, and the examples also include compact TSV traces.

Objective, lexicographic: minimize changed run policies, then global peak retained units, then total captured units, then the policy-name tuple in run order. The budget is a hard bound on retained units across all runs at every scheduled event. Capturing before the same advance that eagerly opens the next run counts both retained buffers. A zero-change match is optimal directly. The sweep otherwise uses an exact bounded frontier, not a greedy choice.

Exit codes: 0 match/repair/verified; 2 hold or hold_cap (only plan, no proposal); 1 invalid contract/proposal/I/O/native mismatch. A hold_cap is a resource limit, not an impossibility proof. --output creates a new file exclusively; choose new paths. Shell redirection can overwrite, so never redirect onto an input.

## Scope and limits

This is a finite, synchronous, reviewed schedule over plain strings and positive weighted records. It never sorts input, merges separated equal keys, edits a source row, probes a live service, installs a dependency, or rewrites arbitrary Python programs. Bounds: 2,048 rows; 128 consecutive runs; 1,024 events; 12 allowed profiles per run; JSON files up to 5 MB; search limits documented in VALIDATION.md. The explicit source is held in memory for inspection; the calculated budget covers only logical retained cache records, not Python object overhead, original rows, iterator lookahead, transient output lists, caller-held results, or process RSS. No claim is made about wall time, memory savings in a deployed stream, asynchronous reads, arbitrary key functions, mutable objects, errors from external generators, or product demand. A real production migration still requires a reviewed trace and measurements in its own environment.

## Reproduce the included tests

Run from the extracted folder with an already installed Python interpreter. Fixture generation writes into an empty examples directory; move the original examples aside first if rebuilding. No network access is needed.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

Results from Python 3.12.16 and 3.13.5 are reproducible with the included verification reports. See VALIDATION.md.
