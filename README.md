# knurl

Rock-solid primitives for content-addressable hashing, chain fingerprinting, and config diffing.

Extracted from the SpiritEngine project.

## Modules

- **canon** - Canonical JSON serialization (RFC 8785 + mandatory Unicode NFC
  normalization). Deterministic, byte-identical across implementations and Python
  versions. Floats are rejected by default (pass `accept_floats=True` for
  non-hash use); integers keep their exact digits; NaN/Infinity, unassigned code
  points, and duplicate-after-NFC keys raise `CanonError`.
- **hash** - Content-addressable hashing
- **chain** - Merkle-like chain fingerprinting
- **diverge** - Divergence detection for fingerprint chains
- **diff** - JSON Patch (RFC 6902) diffs
- **yield_** - Yield data serialization

## Installation

```bash
pip install knurl

# With diff support (requires jsonpatch)
pip install knurl[diff]
```

## Usage

```python
from knurl import canon, hash, chain, diverge

# Canonical serialization
canonical_bytes = canon.serialize({"b": 1, "a": 2})  # b'{"a":2,"b":1}'

# Validate a string without producing JSON
canon.validate_string("cafe\u0301")                 # None (decomposed text is accepted)

# Content-addressable hashing
content_hash = hash.compute("hello world")        # 'sha256:...' (strings)
blob_hash = hash.compute_bytes(b"\x00\x01\x02")   # 'sha256:...' (raw bytes)
file_hash = hash.compute_file("video.mp4")        # 'sha256:...' (streamed, multi-GB safe)
tree_hash = hash.compute_tree("mirror/")          # 'sha256:...' (reproducible directory digest)

# Same walk, but keep the per-file content hashes (for content-addressed dedup)
manifest = hash.compute_tree_manifest("mirror/")  # TreeManifest(digest, entries, paths)
manifest.digest                                   # == compute_tree("mirror/")
manifest.entries["index.html"]                    # {'type': 'file', 'hash': 'sha256:...'} (NFC key)
manifest.paths["index.html"]                      # real on-disk relative path, to re-read the bytes

# Chain fingerprinting
fingerprints = chain.fingerprint([config1, config2, config3])

# Divergence detection
result = diverge.find(old_fingerprints, new_fingerprints)
```

`canon.validate_string(value)` (also available as `knurl.validate_string`)
returns `None` when `canon.serialize` accepts the string. It applies the same
Unicode and interpreter digit-limit checks, raising `CanonError` on failure
and `TypeError` for non-string input.

## Requirements

- Python 3.10+
- No dependencies (stdlib only)
- Optional: `jsonpatch` for diff module
