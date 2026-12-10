<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->

# Contributing to ARSIA Protocol

Thank you for considering a contribution to the ARSIA Protocol.

This repository contains the normative specification, documentation, machine-readable interoperability artifacts, test vectors, profiles, scripts, tooling, and CI workflows that support the ARSIA Protocol.

Contributions of every size are welcome, from typo fixes and clarification notes to new test vectors, schemas, profiles, validation improvements, and tooling updates.

This guide explains what you can contribute, how the review process works, and how to submit changes.

## 1. Licensing Overview

The terms that apply to a file follow its path. [`LICENSE.md`](LICENSE.md) is the license map. This section summarizes it; the map and the license instruments control.

### 1.1 Specification and Documentation

Licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0), with the additional permissions stated in [`LICENSE-SPEC.md`](licenses/LICENSE-SPEC.md).

Paths:

- `spec/`
- `docs/`, including `docs/rtm/`
- `README.md`, `AUTHORS.md`, `CHANGELOG.md`, `CLA.md`, `CONTRIBUTING.md`, `SECURITY.md`, `VERSIONING.md`
- `schemas/README.md`, `profiles/README.md`, `test-vectors/README.md`, `scripts/README.md`

[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) contains material from two sources. The incorporated Contributor Covenant 2.1 text remains under CC BY 4.0. Arsia Labs offers its own copyrightable additions under CC BY-NC-ND 4.0.

### 1.2 Schemas, Profiles and Test Vectors

The JSON files in `schemas/`, `profiles/` and `test-vectors/` are offered under two public licenses in parallel: the PolyForm Noncommercial License 1.0.0 and the PolyForm Free Trial License 1.0.0. An extraction and re-utilization clause applies to the test-vector corpus only.

See [`LICENSE-ARTIFACTS.md`](licenses/LICENSE-ARTIFACTS.md).

### 1.3 Scripts and CI Workflows

`scripts/`, except `scripts/README.md`, and `.github/` are licensed under the Business Source License 1.1.

Each version converts to the Mozilla Public License Version 2.0 (MPL-2.0), without the Exhibit B "Incompatible With Secondary Licenses" notice, on the Change Date or on the fourth anniversary of the first publicly available distribution of that version under the Business Source License, whichever comes first.

See [`LICENSE-CODE.md`](licenses/LICENSE-CODE.md).

## 2. Contributor License Agreement

All contributions are accepted under the [ARSIA Protocol Individual Contributor License Agreement](CLA.md) (the "CLA"). Version 2.0 applies to contributions made from the transition revision of this repository onward, identified in the licensing history of [`LICENSE.md`](LICENSE.md). Contributions made under version 1.0 remain governed by that version.

The CLA grants Arsia Labs (Arsia Tecnologia Unipessoal Lda) copyright and patent licenses to Your Contributions, with the right to sublicense. When Arsia Labs offers Your Contributions, the rights it grants to recipients are those set out in the terms [`LICENSE.md`](LICENSE.md) states for the path concerned, or in a separate agreement with Arsia Labs.

**You retain ownership of Your Contributions.** The CLA is a license grant, not a copyright assignment.

### 2.1 Accepting the CLA

You accept the CLA by an affirmative statement of your own that identifies the exact official text you accept and the contributions it covers. Put it in the pull request description, in these or equivalent words:

> I accept the ARSIA Protocol Individual Contributor License Agreement, version 2.0, at [permanent link to the official text], for my contributions in this pull request.

Use a permanent link to `CLA.md` at a specific revision of the official repository. If a pull request contains contributions by more than one person, each person makes the statement for their own contributions, in a comment of their own on the pull request.

A new contribution requires acceptance of the version of the CLA applicable to it. A rebase does not establish acceptance of version 2.0.

Arsia Labs may incorporate directly material in which it already holds the rights necessary to use and relicense it. Such material is not a Contribution under the CLA, and a person who publishes it on behalf of Arsia Labs makes no acceptance statement for it.

### 2.2 Sign-off Trailer

Every commit must also carry a `Signed-off-by` trailer. The trailer is a technical requirement on each commit. The separate statement above is what records acceptance of the CLA.

The `git` command adds the trailer automatically with the `-s` flag:

```bash
git commit -s -m "docs: clarify broker relay example"
```

The resulting trailer looks like:

```
Signed-off-by: Your Name <your.email@example.com>
```

Pull requests that contain contributions without the acceptance statement, or without a `Signed-off-by` trailer on every commit, cannot be merged.

If you forgot to sign off earlier commits, you can fix them with:

```bash
git commit --amend -s
```

for the most recent commit, or:

```bash
git rebase --signoff main
```

for a range of commits.

The name and email in the `Signed-off-by` trailer must correspond to your real identity. Pseudonymous contributions cannot be accepted.

## 3. What You Can Contribute

The following kinds of contributions are welcome and usually do not require prior discussion:

- **Specification text corrections** — typos, grammar, broken cross-references, inconsistent terminology, or unclear language.
- **Editorial improvements** — clearer phrasing, better examples, improved diagrams, or improved section organization.
- **Schema improvements** — tightening constraints, adding missing description fields, fixing regex patterns, or aligning schemas with normative text.
- **Profile improvements** — clarifications or corrections to compliance profiles.
- **New test vectors** — additional valid or invalid vectors that exercise underrepresented protocol behavior.
- **New conformance fixtures** — additional machine-readable examples that help implementers validate compatibility.
- **Validation tooling improvements** — improvements to scripts and CI workflows that validate schemas, profiles, or test vectors.
- **Errata reports** — inconsistencies between specification text, schemas, profiles, and test vectors.

## 4. What Requires Discussion First

Please open a GitHub Issue before submitting a pull request for:

- new protocol features;
- new fields in envelopes, messages, profiles, or compliance structures;
- changes to normative requirements using MUST, MUST NOT, SHOULD, SHOULD NOT, or MAY;
- changes to wire format or compatibility behavior;
- new primitives;
- new specification sections;
- new compliance profiles;
- changes to published conformance tests;
- large restructurings of `spec/`, `schemas/`, `profiles/`, or `test-vectors/`;
- changes to licensing files, CLA terms, patent language, or trademark language;
- changes that may affect backward compatibility.

Opening an issue first avoids wasted work and gives maintainers a chance to flag compatibility, governance, or licensing concerns early.

## 5. How to Contribute

1. **Fork** the repository at `https://github.com/arsialabs/arsia-protocol`.
2. **Create a branch** from `main`.
   Use a short, descriptive branch name, for example:
   - `fix-state-section-ref`
   - `add-stv-vector-purge`
   - `improve-vector-validation`
3. **Make your changes.**
   Keep each pull request focused on one logical unit of work.
4. **Check licensing scope.**
   The terms of a file follow its path, as [`LICENSE.md`](LICENSE.md) states. Put each change in the right path and do not add per-file license tags.
   - A fork and a pull request that modify the specification or documentation are covered by the contribution permission in [`LICENSE-SPEC.md`](licenses/LICENSE-SPEC.md): you may share your modifications to the extent reasonably necessary to propose and review a contribution to this repository. Keep the attribution and license notices and identify your changes.
   - Before you contribute data that comes from a third party, confirm that you are authorized to grant the rights offered for the artifacts, including any database rights, and say so in the pull request.
5. **Validate your changes locally.** See [Validation](#6-validation).
6. **Commit** using conventional commit messages and the `-s` sign-off flag.
7. **Open a pull request** against `main`.
   In the pull request description, include:
   - motivation for the change;
   - related issue, if any;
   - summary of changed files;
   - validation steps you ran;
   - any compatibility concerns;
   - your CLA acceptance statement, when applicable (see [Contributor License Agreement](#2-contributor-license-agreement)).

## 6. Validation

Before opening a pull request, please run the relevant checks below. These are the same types of checks that reviewers and CI may run.

### 6.1 Test Vector Validation

Run the test vector validator:

```bash
python3 scripts/validate_vectors.py
```

Expected output: pass, skip, and fail counts with 0 failures.

This validates test vectors against the corresponding JSON Schemas.

### 6.2 JSON Parsing

Every file under the following directories must parse as JSON with no errors:

- `schemas/`
- `profiles/`
- `test-vectors/`

You can use tools such as `jq`, Python's `json` module, or your editor's JSON parser.

### 6.3 Signature Verification

For any valid vector you add or modify that includes a `crypto` object, recompute the RFC 8785 canonical form and verify the signature.

Example:

```python
import json
import base64
import rfc8785
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey

vector = json.load(open("test-vectors/arsia-test-vectors.json"))["vectors"][0]

if "crypto" in vector:
    message = {k: v for k, v in vector["message"].items() if k != "security"}
    canonical = rfc8785.dumps(message)
    assert canonical.hex() == vector["crypto"]["canonical_bytes_hex"]

    pub = Ed25519PublicKey.from_public_bytes(
        bytes.fromhex(vector["crypto"]["public_key_hex"])
    )

    sig_b64 = vector["crypto"]["signature_base64url"]
    sig = base64.urlsafe_b64decode(sig_b64 + "=" * (-len(sig_b64) % 4))

    pub.verify(sig, canonical)
```

Placeholder signatures are never accepted. All valid vectors with a `crypto` object must have real keypairs and verifiable signatures.

### 6.4 Specification Cross-References

If you move sections, rename sections, renumber anything, or add references to other sections, check that every § reference still points to the correct place.

### 6.5 CI Workflow Validation

The repository includes CI workflow validation, including:

- `.github/workflows/validate-vectors.yml`

This workflow is a software component and is licensed under Business Source License 1.1.

Changes to this workflow should be reviewed carefully because they affect project validation and release confidence.

## 7. Specification Conventions

A few conventions are enforced across the repository:

- **RFC 2119 / BCP 14 keywords** appear in ALL CAPS only when used normatively:
  - `MUST`
  - `MUST NOT`
  - `SHOULD`
  - `SHOULD NOT`
  - `MAY`
  - `REQUIRED`
  - `RECOMMENDED`
  - `OPTIONAL`

- **Specification filenames** use the form:
  `ARSIA-{Primitive}.md`
  Example:
  - `ARSIA-Core.md`
  - `ARSIA-State.md`

- **Schema filenames** use the form:
  `arsia-{name}.schema.json`

- **Test vector IDs** use the following prefixes:
  - `CTV-` — Core
  - `ITV-` — Identity
  - `RTV-` — Routing
  - `ACTV-` — Actions
  - `STV-` — State
  - `ATV-` — Assets
  - `INV-` — Invalid vector, any spec

- **Commit messages** follow Conventional Commits:
  - `feat:`
  - `fix:`
  - `docs:`
  - `test:`
  - `chore:`
  - `ci:`
  - `refactor:`

  Keep the subject line under 72 characters.

## 8. Copyright Notices

Files do not carry per-file license tags. The terms of a file follow its path, as [`LICENSE.md`](LICENSE.md) states.

Arsia Labs' own documents, scripts and workflows carry a copyright notice.

For specification and documentation Markdown files, the first line is:

```html
<!-- Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda) -->
```

For scripts and workflow files where `#` comments are valid, the first line, or the second line after a shebang, is:

```python
# Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda)
```

For JSON schemas, profiles and test vectors, the top-level `$comment` starts with the copyright notice and points to the license map:

```json
"$comment": "Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda). License terms: see LICENSE.md."
```

License files, official third-party license texts and repository metadata have no such header.

## 9. Review Process

Every pull request is reviewed by a maintainer.

- Small editorial changes may be merged quickly.
- Changes touching normative text usually require more review.
- Specification changes require review of affected schemas, profiles, and test vectors.
- Changes to schemas or test vectors must remain consistent with the normative specification.
- Changes to scripts, tools, or CI workflows must preserve validation behavior.
- Sign-off is verified on every commit.
- Licensing-sensitive changes may require additional review by Arsia Labs.

Maintainers may request changes, suggest alternatives, split a pull request, or decline a contribution.

If a contribution is declined, maintainers will try to explain the reason so you can decide whether to rework and resubmit.

## 10. Security Issues

Please do not report security vulnerabilities through public GitHub issues,
pull requests, or discussions.

If you believe you have found a security vulnerability in ARSIA Protocol,
please report it privately by email:

security@arsialabs.ai

See [SECURITY.md](SECURITY.md) for details.

## 11. Code of Conduct

All contributors, maintainers, and participants in ARSIA Protocol community
spaces are expected to follow the [ARSIA Protocol Code of Conduct](CODE_OF_CONDUCT.md).

The Code of Conduct applies to issues, pull requests, discussions, reviews,
community channels, and public representation of the project.

Instances of abusive, harassing, or otherwise unacceptable behavior may be
reported to:

conduct@arsialabs.ai

If that address is not available, reports may be sent through the contact
channels listed at:

https://arsialabs.ai

## 12. License

By contributing to ARSIA Protocol, you agree that your Contributions are licensed to Arsia Labs under the [ARSIA Protocol Individual Contributor License Agreement](CLA.md) that you accept for them, and that Arsia Labs offers them under the terms [`LICENSE.md`](LICENSE.md) states for their path.

---

_ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs (Arsia Tecnologia Unipessoal Lda)](https://arsialabs.ai)_
