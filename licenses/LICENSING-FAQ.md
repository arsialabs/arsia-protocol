# ARSIA Protocol Licensing FAQ

This FAQ is a plain-language explanation of the repository licenses. It
grants no rights in the protocol materials. If it differs from the license instruments, the instruments
control.

Contact for licensing questions: licensing@arsialabs.ai

### 1. What licenses does ARSIA Protocol use?

The terms of a file follow its path. The [repository license map](../LICENSE.md) identifies the applicable terms.

- Specification and documentation: CC BY-NC-ND 4.0, with the additional
  permissions in [the specification license](LICENSE-SPEC.md).
- JSON schemas, profiles and test vectors: PolyForm Noncommercial License
  1.0.0 and PolyForm Free Trial License 1.0.0, offered in parallel. See
  [the artifact license](LICENSE-ARTIFACTS.md) and the official [Noncommercial text](polyform-noncommercial/1.0.0.txt) and [Free Trial text](polyform-free-trial/1.0.0.txt).
- Scripts and CI workflows: Business Source License 1.1. See
  [the code license](LICENSE-CODE.md).
- [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) incorporates Contributor Covenant 2.1 text under CC BY 4.0. Arsia Labs’ own copyrightable additions are under CC BY-NC-ND 4.0.

### 2. Can I use the repository's scripts and CI workflows in production?

Yes. They are licensed under the Business Source License 1.1, which permits
production use provided that your use does not include offering them,
modified or unmodified, to third parties as part of a hosted, embedded,
managed, packaged, or substantially similar product or service that competes
with Arsia Labs' paid products or services.

This answer concerns the scripts and workflows only. It does not cover the
specification, the schemas, the profiles or the test vectors.

### 3. Can my company use the scripts and workflows internally?

Yes. Internal use of the scripts and workflows within your organization,
including in production systems, is not a Competitive Offering.

For purposes of the Business Source License grant, "your organization"
includes your company, institution, or legal entity, together with entities
that control, are controlled by, or are under common control with that entity.

Circulating the specification inside a company is question 17. Using the
schemas, profiles and test vectors is question 10.

### 4. Can contractors or consultants use the scripts and workflows for us?

Yes. Contractors, subcontractors, consultants, and service providers may use
the scripts and workflows on your behalf, solely for your organization's
internal use and subject to the Business Source License.

### 5. Can a consulting company use the scripts and workflows for a client project?

Generally, yes, if it uses them to deliver a custom project for a specific
client and the use is for that client's internal business purposes.

It may not use them to operate, sell, or provide a hosted, managed, packaged,
white-label, or substantially similar product or service that competes with
Arsia Labs' paid products or services without prior written authorization.
The specification and the JSON artifacts used in such a project keep their
own licenses.

### 6. What is a Competitive Offering?

A term of the Business Source License grant for the scripts and workflows. It
means a product, service, SDK, API, platform, hosted service, managed
service, packaged distribution, or substantially similar offering, made
available to third parties, that substantially overlaps with the capabilities
of Arsia Labs' paid products or services.

Examples, when built on the scripts or workflows of this repository:

- a hosted or managed service sold to third parties that substantially overlaps with the capabilities of Arsia Labs’ paid products or services;
- a commercial SDK or API wrapper that substantially overlaps with Arsia
  Labs' paid SDK or API offerings;
- a rebranded, white-label or packaged distribution sold as a competing
  product.

### 7. What uses of the scripts and workflows are generally allowed?

Subject to the Business Source License:

- internal use in production;
- development, testing and evaluation;
- research;
- interoperability and conformance testing;
- non-production use;
- use in an application or pipeline that is not a Competitive Offering.

Permission to use the schemas, profiles and test vectors is a separate
matter: see question 10.

### 8. What uses need prior written authorization?

It depends on the material.

- Scripts and CI workflows: providing a Competitive Offering built on them.
- Specification and documentation: sharing them for commercial purposes,
  sharing adapted versions, or reproducing or incorporating their protected
  content commercially, beyond the public license and the additional
  permissions.
- Schemas, profiles and test vectors: a use outside both PolyForm licenses.

If a use requires rights in Arsia Labs materials beyond those already granted
to you, obtain prior written authorization from Arsia Labs.

### 9. Can I build and test my own implementation of the ARSIA Protocol?

It depends on the material you use.

- Specification: for noncommercial purposes, individuals, educators and researchers may use and reproduce it to study and teach the protocol, conduct research, and develop and test prototypes, including interoperability tests
  (additional permission 1). An organization may circulate unmodified copies
  internally, solely for evaluation, non-production prototyping and
  interoperability testing (additional permission 3; question 17).
- Schemas, profiles and test vectors: question 10.

The specification license and its additional permissions grant no patent or
trademark license. For the patent grants applicable to the JSON artifacts,
see question 16. For a use of protected Arsia Labs material beyond rights you
already hold, see question 8.

### 10. Can I use the schemas, profiles, and test vectors?

Under either of two public licenses.

- PolyForm Noncommercial License 1.0.0: any noncommercial purpose, and use by
  the organizations it lists regardless of the source of their funding. It
  has its own license to distribute copies; anyone who gets a copy from you
  must also get the license text or its URL and the Required Notice line.
- PolyForm Free Trial License 1.0.0: use to evaluate whether the artifacts
  suit a particular application, for less than 32 consecutive calendar days,
  on behalf of you or your company. It does not permit distributing copies.

The license texts control. For a use outside both licenses, see question 8.

### 11. Can I modify the specification documents?

This answer describes the public license and the contribution permission. A
separate written authorization and the exceptions of applicable law are not
affected.

- For your own noncommercial use, you may produce an adaptation, such as a
  translation or an annotated copy, without sharing it.
- You may share the original documents, unmodified, in whole or in part, for
  noncommercial purposes, with attribution.
- You may not publish an adaptation, except to the extent reasonably
  necessary to propose and review a contribution to the official repository
  (additional permission 2).

### 12. Can I modify the scripts and CI workflows?

Yes, subject to the Business Source License 1.1. Before a version converts,
you may copy, modify, create derivative works of, redistribute, and make
non-production use of them. Production use is permitted only under the
Additional Use Grant or with prior written authorization.

If you copy a script or workflow out of the repository, keep
[the code license](LICENSE-CODE.md) with it: the Business Source License must be
displayed on each copy.

### 13. When do the scripts and workflows convert to MPL-2.0?

Each version converts to the Mozilla Public License Version 2.0, without the
Exhibit B "Incompatible With Secondary Licenses" notice, on the Change Date
or on the fourth anniversary of the first publicly available distribution of
that version under the Business Source License, whichever comes first. A
later change to the licensing documents does not restart the term of a
version already distributed.

### 14. Does the Business Source License make the scripts open source today?

No. The Business Source License 1.1 is not an open source license. The
scripts and workflows later become available under MPL-2.0, as question 13
describes. The other materials are licensed as stated in questions 1, 10
and 11.

### 15. Does this grant trademark rights?

No. None of these licenses grants rights to use the names, trademarks,
service marks, logos, or branding of Arsia Labs, Arsia Tecnologia Unipessoal
Lda, or ARSIA Protocol, except where required for attribution, notices, or
license compliance. No license implies endorsement by Arsia Labs.

### 16. Does this grant patent rights?

The specification license (CC BY-NC-ND 4.0) and its additional permissions
grant no patent rights. For the JSON artifacts, each PolyForm license
contains its own patent license, with the scope its text states.

### 17. Can my company circulate the specification internally?

Yes: unmodified copies, among its personnel and contractors acting on its
behalf, solely for evaluation, non-production prototyping and
interoperability testing (additional permission 3). This does not extend to
customer delivery, commercial distribution of the specification or
incorporation of its protected content into a production offering.

### 18. Can I copy the examples embedded in the specification?

The examples are part of the specification documents. CC BY-NC-ND 4.0 and
the additional permissions that apply to your case govern them. No separate
license is granted for the examples.

### 19. What changed, and from which revision?

**Transition revision.** These terms apply from the transition revision of this repository, revision `34e69d852008aff35d7485e9ceef514497976bf5`, committed on `2026-12-10T20:29:24Z`. Its single parent, revision `17dcf33fc4f31bd067024ca2f8f07bc3925e65aa`, is the last revision of the `main` branch before the transition.

From that revision on, the terms are the ones in question 1.

### 20. Does the change affect material published before?

No. For material published before the transition, the license offered for
the particular file and revision continues on its own terms, including for
content that is unchanged since.

---

_ARSIA Protocol ([arsiaprotocol.org](https://arsiaprotocol.org)) | by [Arsia Labs (Arsia Tecnologia Unipessoal Lda)](https://arsialabs.ai)_
