# ARSIA Protocol Licensing

Copyright 2025-2026 Arsia Labs (Arsia Tecnologia Unipessoal Lda)

This file is the license map of this repository. The terms that apply to a
file are determined by its path.

Arsia Labs' own documents, scripts and workflows carry a copyright notice in
their first lines, and the JSON artifacts carry it in their top-level
`$comment`. No file carries a per-file license tag. License files, official
third-party license texts and repository metadata have no such header; this
map identifies them.

## 1. Specification and Documentation

Licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives
4.0 International License (CC BY-NC-ND 4.0), with the additional permissions
stated in [licenses/LICENSE-SPEC.md](licenses/LICENSE-SPEC.md).

Paths:

- `spec/` — the six specification documents, each in full: prose, tables,
  diagrams, JSON and HTTP examples, ABNF, TypeScript and pseudo-code
- `docs/`, including `docs/rtm/`
- `README.md`, `AUTHORS.md`, `CHANGELOG.md`, `CLA.md`, `CONTRIBUTING.md`,
  `SECURITY.md`, `VERSIONING.md`
- `schemas/README.md`, `profiles/README.md`, `test-vectors/README.md`,
  `scripts/README.md` — documentation; the terms of their directory do not
  apply to these four files

## 2. Schemas, Profiles and Test Vectors

Offered under two public licenses in parallel. You may use these files under
either one, on its terms:

- PolyForm Noncommercial License 1.0.0
- PolyForm Free Trial License 1.0.0

Paths:

- `schemas/*.json`
- `profiles/*.json`
- `test-vectors/arsia-test-vectors.json` — the test-vector corpus
- `test-vectors/keypairs.json` — the test keypairs

The extraction and re-utilization clause of
[licenses/LICENSE-ARTIFACTS.md](licenses/LICENSE-ARTIFACTS.md) applies to the
test-vector corpus only.

## 3. Scripts and Continuous Integration

Licensed under the Business Source License 1.1.

Paths:

- `scripts/`, except `scripts/README.md`
- `.github/`

The Business Source License 1.1 permits production use of these scripts and
workflows, provided that such use does not include offering them, modified or
unmodified, to third parties as part of a hosted, embedded, managed, packaged,
or substantially similar product or service that competes with Arsia Labs'
paid products or services.

Each version converts to the Mozilla Public License Version 2.0 (MPL-2.0),
without the Exhibit B "Incompatible With Secondary Licenses" notice, on the
Change Date or on the fourth anniversary of the first publicly available
distribution of that version under the Business Source License, whichever
comes first.

The packages listed in `scripts/requirements.txt` keep their own terms.
ARSIA Protocol SDKs and other software are published in their own
repositories and are licensed by the license files of those repositories.

See [licenses/LICENSE-CODE.md](licenses/LICENSE-CODE.md).

## 4. Third-Party Material

Third-party terms accompany the materials identified here.

- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) contains material from two sources. Text incorporated from [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/) remains under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Arsia Labs offers its own copyrightable additions under CC BY-NC-ND 4.0, subject to the documentation terms in [LICENSE-SPEC.md](licenses/LICENSE-SPEC.md). The file's Attribution section identifies the adaptations.

- The official PolyForm license texts in `licenses/polyform-noncommercial/`
  and `licenses/polyform-free-trial/` are reproduced unmodified under their
  own terms. The Business Source License text inside
  `licenses/LICENSE-CODE.md` keeps the notices of its author.
- Legislation, standards and other third-party material quoted in the
  documents remain subject to their own terms.

## 5. License Files

| File | Function |
|---|---|
| `LICENSE.md` | this map |
| `licenses/LICENSE-SPEC.md` | instrument for section 1 |
| `licenses/LICENSE-ARTIFACTS.md` | instrument for section 2 |
| `licenses/LICENSE-CODE.md` | instrument for section 3 |
| `licenses/polyform-noncommercial/1.0.0.txt`, `licenses/polyform-free-trial/1.0.0.txt` | official license texts |
| `licenses/LICENSING-FAQ.md` | plain-language explanation; it grants no rights in the protocol materials |

If this map or the FAQ differs from an instrument, the instrument controls.
The official license texts control over any summary of them.

You may copy and redistribute Arsia Labs’ own wording in the license map, notices and FAQ listed above verbatim, including for commercial purposes, to accompany the materials it governs or to communicate their terms. Retain the attribution and notices supplied with that text. This permission concerns the licensing text only. Third-party texts retain their own terms.

## 6. Repository Metadata

`.gitignore` and `results/.gitkeep` are housekeeping files with no
specification, artifact or software content. They are outside the license
offers described in this map.

## 7. Uses Beyond These Licenses

If a use requires rights in Arsia Labs materials beyond those already granted
to you, obtain prior written authorization from Arsia Labs.

Contact: licensing@arsialabs.ai

## 8. Licensing History

**Transition revision.** These terms apply from the transition revision of this repository, revision `34e69d852008aff35d7485e9ceef514497976bf5`, committed on `2026-12-10T20:29:24Z`. Its single parent, revision `17dcf33fc4f31bd067024ca2f8f07bc3925e65aa`, is the last revision of the `main` branch before the transition.

**Earlier revisions.** For material published before the transition, the
license offered for the particular file and revision continues on its own
terms. Before the transition, the `main` branch was published up to revision
`17dcf33fc4f31bd067024ca2f8f07bc3925e65aa` (Draft-01.1), and Draft-02 was
published on the `draft-02` branch up to revision
`9d75cebb528f773d75148429e55df2d8d52d2689`. In summary, at both of those
revisions:

- the specification documents and the other documentation were offered under
  CC BY-SA 4.0;
- the JSON schemas, profiles and test vectors were offered under the Apache
  License 2.0, and the README files of `schemas/`, `profiles/` and
  `test-vectors/` bore Apache License 2.0 notices;
- the scripts and CI workflows were offered under the Business Source
  License 1.1, and `scripts/README.md` bore a Business Source License 1.1
  notice;
- third-party material kept its own terms, including the Contributor Covenant
  text incorporated in `CODE_OF_CONDUCT.md`. At those revisions the local file bore a CC BY-SA 4.0 header. Earlier grants for Arsia Labs’ own material continue on their original terms.

Those offers are not withdrawn (for CC BY-SA 4.0, see its Section 6(c); for
the Apache License 2.0, see its own grant). Each applies to the revision and
the material you actually use, including where that material reappears
unchanged in a later revision.

New material and new contributions are offered under the terms this map
states for their path. They do not lose those terms because they appear
alongside earlier material.

## 9. No Trademark License

These licenses do not grant any right to use the names, trademarks, service
marks, logos, or branding of Arsia Labs, Arsia Tecnologia Unipessoal Lda, or
ARSIA Protocol, except where expressly required for attribution or license
compliance.

---

_ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs (Arsia Tecnologia Unipessoal Lda)](https://arsialabs.ai)_
