# Trace a product lot across stores

A Knolo V5 Knowledge Image with fictional dispatch, receiving and transfer
records for a retail network. It helps a store operator answer a concrete
question: which stores actually received lot AX17, and which units were still
in transit or unaccounted for at the end of December 5, 2026?

| Location | Units in store | Records behind the count |
| --- | ---: | --- |
| Centro | 30 | Accepted 36 on RC801 and sent 6 to Sur on TR019 |
| Norte | 19 | Accepted 22 on RC802 and sent 3 on TR020 |
| Sur | 6 | Accepted 6 on TR019; TR020 was still in transit |
| In transit | 3 | TR020 left Norte and had no destination acceptance |
| Unresolved | 2 | SH502 lists 24 dispatched; RC802 accepted 22 (EX019) |

The two depot dispatches total 60 units. The 55 units held in stores, 3 in
transit, and 2 unresolved reconcile to 60. There were no sales or other
adjustments in this example. Receipt RC810 covers lot BX18 of the same lamp
model and is excluded.

## Reproduce

Download and extract the [reviewed source bundle](https://github.com/IsaacAngel-strattonFlow/knolo-lot-traceability/blob/main/Knolo-Lot-Traceability-v2.tar.gz).
Run these commands from the extracted directory with Node.js 20 or newer and npm.
The lockfile pins Knolo Box 0.1.2, CLI 6.2.11, MCP 0.2.4 and the MCP client SDK.

```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test
```

The smoke test rebuilds the image in a temporary directory, mounts it on the
read-only Knolo MCP server and searches for `AX17`. It checks retrieval of
the dispatch, receiving and transfer evidence and tests that querying `BX18`
stays separate. It retrieves the journals at the pinned state root and
recomputes the balances from dispatch, receipt and transfer rows. The
reconciliation tests cover partial receipts, exact lot IDs, duplicate records,
destination mismatches and impossible quantities. This is an end-of-day
snapshot and the transfer rows already describe acceptance at that cutoff.

The smoke test exports a redacted receipt, runs `knolo receipt verify`
and `knolo receipt cite`, and checks that verification refuses an image with
one changed byte. It also verifies the committed receipt and checks that the
rebuild has the same image bytes. To generate a new set of receipts for
inspection, run `npm run demo`. It writes them under `verification/`.

A reviewer can replay the recorded evidence directly.

```sh
npx --no-install knolo receipt verify search.receipt.json --pack skills.v5
npx --no-install knolo receipt cite search.receipt.json --pack skills.v5
```

## Published pin and evidence

| Field | Value |
| --- | --- |
| Image SHA-256 | `e121a09ffe9571f2f91388f30e4315307fce28eef217bc6bb0f56a2fbe518b23` |
| State root | `sha256-67e26050d66493ca5e9899f9b64047dba970ba57770a1bfd7685c62830d8413c` |

- [Verification output](search.verify.json) records `ok: true`
  and `integrity: record-and-replay`.
- [Citation output](search.cite.json) binds the bundle to the
  same image and state root.
- The [original submission bundle](https://github.com/IsaacAngel-strattonFlow/knolo-lot-traceability/blob/3f9244555b61cacd6f268cb789f5cee2c5571fcb/Knolo-Lot-Traceability.tar.gz) preserves the
  submitted source records and smoke test.

A receipt verifies retrieval and integrity against the pinned image. The
inventory totals above are computed from the synthetic records retrieved from
the image.

## License and authorship

Apache-2.0. OpenAI Codex authored and tested the demo for the GitHub entrant.
All source records are synthetic. The export used only the skills scope and
contained no findings or private material.
