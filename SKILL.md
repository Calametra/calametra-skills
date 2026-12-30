---
name: calametra
description: Instrument software with Calametra SDKs, package deterministic Simulation Packages (.csim), run fault-injection Campaigns on the Calametra Fleet API, and verify bug fixes.
---

# Calametra Deterministic Simulation Skill

Use this skill when setting up Calametra, adding SDK assertions, packaging a Universe, running a Campaign on the Fleet API, or replaying and verifying a fix.

## 1. Install the CLI & Authenticate

```bash
curl -fsSL https://calametra.com/install.sh | bash
calametra login
```

Windows users run these commands inside WSL2.

## 2. Add the Guest SDK

Pick the native package for each component in your System:

- **Rust (`#![no_std]`, x86-64 / MCU / WASM):** `cargo add calametra-sdk` (or `cargo add calametra-wasm` for WASM Peripheral Models)
- **Go (zero-cgo `linux/amd64`):** `go get github.com/calametra/calametra-sdk-go@latest`
- **Python (Linux x86-64):** `pip install calametra-sdk`
- **C / C++ & WASM C:** download `https://calametra.com/downloads/sdk/latest/calametra-sdk-c.tar.gz` or `CMake FetchContent` (`calametra::guest`)

## 3. Instrument the 7 System Runtime Operations

Assert where the effect commits, not where the request arrives:

- `setup_complete(flags)` — marks post-init snapshot barrier.
- `assert_always(name, cond, detail)` — invariant; halts on first failure.
- `assert_sometimes(name, cond, detail)` — coverage goal across Branches.
- `assert_reachable(name, detail)` — execution milestone probe.
- `rand_u64()` — deterministic RNG from the Universe choice log.
- `metric(name, value)` — deterministic counter summary.
- `finish(status)` — deterministic guest exit (`0` = clean milestone).

## 4. Pack, Run on Fleet, and Verify Fixes

```bash
# Inspect extracted assertion catalog offline
calametra pack universe.json --inspect-catalog

# Build deterministic Simulation Package (.csim) + companion .sdk_manifest.json
calametra pack universe.json --out build/system.csim

# Submit to the Fleet API and wait for the Run Result
calametra run universe.json --fleet --wait

# Re-run a failing seed against a patched build
calametra verify-fix --from-campaign <campaign-id> --out build/verify.json
```

## 5. Rules

- Always submit verification runs with `--fleet`.
- Never read host wall clocks or OS entropy inside deterministic guest logic; use `rand_u64()`.
- Fetch full reference docs from `https://docs.calametra.com/llms.txt` when writing `universe.json` or fault schedules.
