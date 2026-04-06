# Performance: Setup Serialization and Cache Initialization

Date: 2026-04-06
Branch: `perf/parallel-cache-init`

## Problem

Two bottlenecks made large setup loading (max_log_n=39, ~524K G1+G2 points) take 7+ minutes on a single core:

1. **Compressed deserialization** (`setup.rs`): The `.urs` file stored points in compressed form (x-coordinate only). Every point load required a field square root to recover the y-coordinate.
2. **Single-threaded cache preparation** (`ark_cache.rs`): `init_cache` converted all G1/G2 points to prepared (pairing-ready) form using `.iter()`, pinning work to one core.

## Changes

### 1. Uncompressed serialization (`src/setup.rs`)

Switched `save_setup` and `load_setup` from compressed to uncompressed format:

| Function     | Before                       | After                         |
|-------------|------------------------------|-------------------------------|
| `save_setup` | `serialize_compressed`       | `serialize_uncompressed`      |
| `load_setup` | `deserialize_compressed`     | `deserialize_uncompressed`    |

**Trade-off**: File size roughly doubles (~97MB to ~200MB) but deserialization becomes near-instant since no square root computation is needed.

**Migration**: Existing cached `.urs` files (`~/.cache/dory/dory_*.urs`) must be deleted so they regenerate in uncompressed format. The old format is incompatible and will fail to deserialize.

### 2. Parallel cache initialization (`src/backends/arkworks/ark_cache.rs`)

Replaced `.iter()` with `.par_iter()` in the two point-preparation loops inside `init_cache`. Each point conversion is independent, so this is safe to parallelize.

The change is gated behind `#[cfg(feature = "parallel")]` with a fallback to `.iter()` when the feature is disabled. This matches the pattern used in `ark_pairing.rs`. The `cache` feature already implies `parallel` in `Cargo.toml`, so anyone using caching gets this automatically.
