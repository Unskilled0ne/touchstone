> **Moved.** This guard is now `touchstone` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# touchstone

**Downloaded artifacts verified against a pinned SHA-256 — supply-chain tampering proven blocked both ways in CI.**

Fetching a dependency, binary, model file or config over the network and using it
without checking its hash trusts the network, the mirror and the CDN. A
compromised mirror or a man-in-the-middle swaps the bytes and you run/load
**theirs**. `touchstone` pins the expected SHA-256 and refuses anything that
doesn't match (compared in constant time), and proves both directions on every
push.

```
PIN = sha256(genuine release)
load_unsafe(tampered, PIN)   ─► returns the tampered bytes       → SUPPLY-CHAIN (the risk)
load_safe(  tampered, PIN)   ─► IntegrityError                    → BLOCKED
load_safe(  1-bit-flipped)   ─► IntegrityError (avalanche)        → BLOCKED
load_safe(  genuine, PIN)    ─► the genuine bytes                 → OK
```

## How it works

[`touchstone.py`](touchstone.py):

- **`load_safe(data, expected_sha256)`** — computes `sha256(data)` and compares it
  with the pinned digest using `hmac.compare_digest` (constant time, and
  case-insensitive on the hex pin); mismatch raises `IntegrityError`, so tampered
  bytes never reach the caller.
- **`load_unsafe`** — returns the bytes unchecked, included only to demonstrate
  the tampering.

## Run it

Requires Docker.

```bash
bash tests/run_pin.sh
```

Expected tail:

```
 touchstone artifact pinning: 6 passed, 0 failed
```

## Layout

```
touchstone.py            load_safe (pinned SHA-256 check) + digest + load_unsafe (the demo)
tests/test_touchstone.py the two-way proof (tampered artifact used unchecked, then rejected; genuine loads)
tests/run_pin.sh         runs it in a pinned Python image
.github/workflows/       CI: the pinning proof + shellcheck
```

## Limits (what this does and does not prove)

- **A hash pins integrity, not authenticity.** If an attacker controls both the
  artifact *and* the place you read the expected hash from, they update both. Pin
  the digest in a source-controlled lockfile/manifest you trust, or verify a
  *signature* (e.g. Sigstore, minisign, GPG) when you need to prove *who* produced
  it — this is the browser-side sibling of the `imprint` SRI repo.
- **Hash the bytes you actually use.** Verify the exact downloaded blob before
  decompressing/parsing it, and fail closed — don't fall back to using it on
  mismatch.
- **Pick a strong hash.** SHA-256 here; avoid MD5/SHA-1 for integrity against an
  active attacker (collision attacks). Transport TLS complements, but does not
  replace, end-to-end artifact pinning.
- **`load_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
