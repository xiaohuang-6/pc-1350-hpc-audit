# PC-1350: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-1350` — *Particle packing and flow dimensionality in squirmer phase separation*  
**Field:** `fluid_dynamics`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-1350`).

---

## 1. Problem Scope and Honest Boundary

> Whether hydrodynamic interactions suppress motility-induced phase separation (MIPS) of purely repulsive spherical microswimmers may depend on two distinct dimensionalities. One is the particle packing: swimmers confined to a plane, or free to move in three dimensions. The other is the flow that couples the swimmers. It can be strictly two-dimensional, a thin film whose flow crosses over to three-dimensional at large distances, an unbounded three-dimensional fluid, or a slit bounded by no-slip walls. Early squirmer simulations with a few hundred particles gave a puzzling picture. Bulk three-dimensional suspensions and two-dimensional disks or cylinders showed no phase separation, but planar monolayers of spheres in a three-dimensional fluid aggregated, at an area fraction near 0.1 that seems too low for MIPS. Large-scale Stokesian-dynamics simulations of planar monolayers in stress-free films of varying thickness, and of bulk suspensions, later reported no MIPS with full hydrodynamics. They attributed aggregation near no-slip walls to attractive flows induced by wall collisions. Mesoscale-fluid simulations in no-slip slits disagree with one another on whether genuine coexistence occ

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `4` completed simulation/sweep shard(s) (`512` total records; solver source `data/solve.cpp.gz`; zero non-finite entries; `0` reported failures where tracked; `512/512` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `7` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

**What remains open (not claimed here):**
And which ingredient decides the outcome: rotational coupling, translational advection by collision-induced flows, or wall-mediated flows?

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.cpp.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-1350`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `replicas` | 128 |
| `results_1.json.gz` | `replicas` | 128 |
| `results_2.json.gz` | `replicas` | 128 |
| `results_3.json.gz` | `replicas` | 128 |

- Total records verified: **`512`**
- Compressed `data/` footprint: **`1224.7 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"pc": 1350, "shard": 0, "target": 128}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `N` | 512 | 80 | 160 | 120 | 40 |
| `aspect` | 512 | 1 | 1 | 1 | 0 |
| `d` | 512 | 2 | 3 | 2.5 | 0.5 |
| `phi` | 512 | 0.2 | 0.47 | 0.335 | 0.100623 |
| `screen` | 512 | 1 | 1.0000e+09 | 5.0000e+08 | 5.0000e+08 |
| `seed` | 512 | 1.3500e+12 | 1.3500e+12 | 1.3500e+12 | 1.1182e+06 |
| `stresslet` | 512 | -0.5 | 1 | 0.25 | 0.559017 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `4` shards.
3. Exact recomputation of all `7` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *[1210.5464] Hydrodynamic suppression of phase separation in active suspensions*, Physical Review E, (2014) — https://arxiv.org/abs/1210.5464 [posed]
- *Hydrodynamic interactions destroy motility-induced phase separation in active suspensions*, Physical Review Letters (2026), (2025) — https://arxiv.org/abs/2509.25616 [progress]
- *Untitled Document*, Soft Matter, (2016) — https://arxiv.org/abs/1609.02478 [progress]
- *Collective behavior of squirmers in thin films*, Soft Matter, (2024) — https://arxiv.org/abs/2401.09913 [progress]
