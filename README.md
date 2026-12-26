# Bouncer receipt examples

Real receipts, issued by the checker in
[bouncer-checker](https://github.com/OpenBounceBase/bouncer-checker) — the
same format [openbounce.xyz](https://openbounce.xyz) issues at the door.
Verify them yourself; that is the whole point of a receipt.

| File | Verdict |
| --- | --- |
| `fee_split.rt` + `fee-split.receipt.json` | PASS — 10,000 inputs, seed 42, no counterexample |
| `midpoint_bug.rt` + `midpoint-bug.receipt.json` | FAIL — counterexample `lo = 1, hi = 4294967295` |

## Verify

```sh
git clone https://github.com/OpenBounceBase/bouncer-checker.git
git clone https://github.com/OpenBounceBase/bouncer-examples.git

cd examples
../bouncer-checker/bin/bouncer.js verify fee_split.rt fee-split.receipt.json
# receipt reproduces

../bouncer-checker/bin/bouncer.js verify midpoint_bug.rt midpoint-bug.receipt.json
# receipt reproduces — the failure reproduces too
```

A FAIL receipt reproducing is not a bug in the receipt. It is the door
working: the counterexample is recorded, anyone can re-run it, and the
launch stays locked until the code holds.

## Receipt format

```json
{
  "spec": "openrattle.receipt/v0",
  "body": {
    "checker": "openrattle-checker@0.1.0",
    "functions": [
      { "cases": 10000, "mode": "sampled", "name": "split_fee", "verdict": "pass" }
    ],
    "level": 0,
    "params": { "cases": 10000, "exhaustiveLimit": 65536, "fuel": 200000, "seed": 42 },
    "sourceHash": "0x...",
    "verdict": "pass"
  },
  "receiptHash": "0x...",
  "createdAt": "..."
}
```

- `sourceHash` binds the receipt to the exact source bytes.
- `params.seed` + `params.cases` make the run reproducible anywhere.
- `receiptHash` is the hash of the canonical body — the value the
  [receipt registry](https://github.com/OpenBounceBase/receipt-registry)
  will anchor on Base for L2 receipts (deployment pending).
- Checker and format adapted from
  [@openrattlebase](https://github.com/openrattle-base) under Apache-2.0.

A PASS is evidence, not a proof and not an audit. Bouncer is an
independent project, not affiliated with Anthropic or OpenRattle.
