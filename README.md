# dns-probe

`dns-probe` is a small, **strictly read-only** RFC 1035 UDP DNS latency and response validator, written in [Rattle](https://github.com/anthropics/rattle) with a **formally verified** core.

For each configured DNS server it sends a standard UDP A-record query, measures the round-trip latency, and checks the reply. It never modifies resolver configuration, zones, or caches; it only sends queries and reads the answers.

## What it checks

Each probe is reduced to six boolean invariants, which the verified core combines into an exact 6-bit result code (0-63):

| Check | Fails when | Result bit |
| --- | --- | --- |
| Replied | No valid UDP DNS response (at least a 12-byte header) arrived before the timeout | bit 0 (1) |
| Transaction ID | The response TXID does not match the query TXID | bit 1 (2) |
| Response flag | The QR bit is not set (the packet is not a response) | bit 2 (4) |
| RCODE | The response code is not `NOERROR` | bit 3 (8) |
| Answer present | `ANCOUNT` is 0 (no answer records) | bit 4 (16) |
| Latency | The round-trip time exceeds `--max-latency-ms` | bit 5 (32) |

Each probe prints one line with the server, queried name, TXID, RCODE, answer count, latency, and `OK` or `FAIL` status (with the failing reasons). After all probes, the result codes are OR-ed together into a final verdict:

- `Verdict: HEALTHY (code=0)`
- `Verdict: UNHEALTHY (code=N [reasons])`

Exit codes:

- `0`: every probe passed all six checks.
- `1`: one or more probes failed.
- `2`: usage or configuration error.

## Formal verification

The decision logic lives in `core/` (`dns_probe_core`), a plain-Rattle library marked `#![total]` (guaranteed panic-free and terminating) with AnTT `requires`/`ensures` contracts that the Rattle compiler checks at build time with zero axioms:

| Function | What is proved |
| --- | --- |
| `is_valid_header_len` | `result == true` **if and only if** `len >= 12` (the RFC 1035 header size). |
| `extract_txid` | Panic-free big-endian 16-bit transaction ID from bytes 0-1 (`requires` at least 12 bytes). |
| `extract_is_response` | Panic-free QR flag check on byte 2 (`requires` at least 12 bytes). |
| `extract_rcode` | Panic-free 4-bit RCODE from byte 3, with `result <= 15`. |
| `extract_ancount` | Panic-free big-endian 16-bit ANCOUNT from bytes 6-7. |
| `latency_within` | `result == true` **if and only if** `elapsed_ms <= max_ms`. |
| `evaluate_probe` | Maps the 6 boolean checks to the exact 6-bit bitmask spec `specs.probe_verdict`; `result <= 63`; and `result == 0` **if and only if** all 6 checks pass. |
| `is_healthy` | Result equals `specs.is_healthy` and is true iff `evaluate_probe(...) == 0`. |

Specifications are in `core/specs/Lib.antt`, with the proof modules in `core/proofs/Lib.antt` and `proofs/Lib.antt`. The CLI (`src/main.rt`, Rattle's Rust dialect) only builds the query, handles UDP sockets, timing, and formatting, and calls these verified functions.

## Layout

```
dns-probe/
├── MODULE.bazel          # depends on a local Rattle checkout via local_path_override
├── BUILD.bazel           # rattle_binary "dns_probe" (o3 = True)
├── .bazelrc, .bazelversion
├── core/                 # dns_probe_core: plain Rattle + AnTT specs and proofs
│   ├── src/lib.rt
│   ├── specs/Lib.antt
│   └── proofs/Lib.antt
├── src/main.rt           # CLI (Rust dialect)
└── proofs/Lib.antt       # binary-level proof module
```

Expected layout when building (the default `local_path_override` points at `../rattle/rattle`):

```
parent/
├── rattle/              # git clone https://github.com/anthropics/rattle parent/rattle
│   └── rattle/          # the Rattle Bazel module (bootstrap it per its README)
└── dns-probe/           # this repository
```

If your Rattle checkout lives elsewhere, edit `path` in `local_path_override` in `MODULE.bazel` (and the `try-import` in `.bazelrc`) to point at it. Follow the Rattle repository's own instructions for bootstrapping the compiler and installing Bazel (pinned here to Bazel 9.3.1).

## Building

From this directory, with `bazel` on your `PATH`:

```bash
bazel build //:dns_probe
```

The build only succeeds if every contract and proof is discharged, so a successful build is the verification. The resulting binary is at `bazel-bin/dns_probe` (copy it anywhere, e.g. `/usr/local/bin/dns-probe`). Alternatively, run the build inside a container that has the Rattle toolchain and Bazel installed, mounting the parent directory.

## Usage

```bash
# Probe the default resolver at 127.0.0.1:53 for cloudflare.com
dns-probe

# Probe one specific resolver
dns-probe --server 127.0.0.1:53

# Compare several resolvers, repeating --server for each
dns-probe --server 127.0.0.1:53 --server 192.0.2.53:53

# Query a different name, with a stricter latency budget and 5 probes per server
dns-probe --server 127.0.0.1:53 --domain example.com --max-latency-ms 100 --count 5

dns-probe --help
```

### Options

| Flag | Default | Meaning |
| --- | --- | --- |
| `--server IP:PORT` | `127.0.0.1:53` | DNS server to probe; repeat the flag to probe several servers |
| `--domain NAME` | `cloudflare.com` | Domain name to query for an A record |
| `--timeout-ms N` | `2000` | UDP read/write timeout in milliseconds (must be >= 1) |
| `--max-latency-ms N` | `250` | Maximum round-trip latency considered healthy, in milliseconds |
| `--count N` | `1` | Number of probes sent to each server (must be >= 1) |
| `-h`, `--help` | | Show help |

## License

MIT. See [LICENSE](LICENSE).
