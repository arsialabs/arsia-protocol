<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
# Scripts

Utility scripts for the ARSIA Protocol specification repository.

## Files

| Script | Purpose |
|--------|---------|
| `validate_vectors.py` | Schema validation runner — validates all test vectors against their corresponding JSON Schemas (`--check-meta`, `--check-errors`, `--check-crypto`) |

## Usage

### validate_vectors.py

Validates every test vector in `test-vectors/arsia-test-vectors.json` against the schemas in `schemas/`.

```bash
python3 scripts/validate_vectors.py
```

Expected output: pass/skip/fail counts, with 0 failures. The CI workflow (`.github/workflows/validate-vectors.yml`) runs this on every push.

What the command checks, by kind of vector (1060 in all):

| Vectors | Count | Checked |
|---|---:|---|
| Schema-valid | 519 | Accepted by the schema |
| Expected-invalid | 303 | Rejected by the schema; with `--check-errors`, through the expected error path |
| Runtime-only (`skip_schema: true`) | 215 | Structurally valid against the schema. The runtime expectation is not evaluated: it is for an implementation to exercise |
| Raw (`raw_hex`) | 23 | Accepted or rejected by the parsing steps of Core §5.2, as `expected_parse` states |

- **Runtime-only vectors** (`skip_schema: true`): the skip exempts only the runtime
  expectation. Each such vector is still validated structurally against its schema
  and reported as failing when it is structurally invalid.
- **Version handling** (Core §4.1.1): a message is validated under the procedure its
  own `v` selects — the exact schema for `"2.0"` (or an absent or malformed `v`), the
  major-2 compatibility schema for a newer 2.x minor, and rejection with
  `not_implemented` for another major. The summary prints the count per procedure.
- **`--check-crypto`**: each `crypto` block declares `expect_signature`. `valid`
  signatures must verify, `invalid` ones (signature negatives) must fail, and
  `absent` marks a message deliberately without `security`, for which only the
  canonical bytes are checked. The output reports verified signatures, asserted
  negatives and canonical-only blocks separately.

### Dependencies

- Python ≥ 3.12
- `jsonschema` (for Draft 2020-12 validation)
- `referencing` (for schema `$ref` registry resolution)
- `rfc8785` (for JSON canonicalization)
- `cryptography` (for Ed25519/ES256/RS256 signature verification)

Install: `pip install -r scripts/requirements.txt`
