# 0020 — Licensing model: Business Source License 1.1 with a limited production-use grant

- Status: Proposed (draft licensing documents; legal review required before this is treated as final or binding)
- Date: 2026-11-19, revised 2026-11-30 to adopt BUSL 1.1
- Proposes to supersede on acceptance: [0001](0001-product-scope.md), decision 5 (licensing only). Until this ADR is accepted, ADR-0001 remains Accepted with all five decisions, and decision 5 (V0.1 is MIT) remains the decision in force.
- Not yet in force: this decision is proposed by an unmerged Draft pull request and does not describe the licence currently distributed from `main`, which still carries the bespoke `0.4-draft`.

## Context

ADR-0001 decided that "V0.1 is local-first and open source (MIT)", and the
repository was distributed under the MIT License from its first commit. MIT
grants everyone the right to use, copy, modify, merge, publish, distribute,
sublicense and sell the software for any purpose, including commercial use,
royalty-free and irrevocably.

This decision was first recorded with a bespoke "VOLDBASE Source-Available
License" draft (`0.4-draft`) replacing the MIT text. That draft was never
accepted, never legally reviewed, and carried a broad contributor relicensing
clause that no contributor record supports. A bespoke licence of that size is
hard to read, hard to apply and exposes the project to drafting risk that the
owner cannot have reviewed. The policy it tried to express is a standard one:
source-available today, open source after a fixed period.

The Business Source License 1.1 is the standard, widely used instrument for
exactly that policy. It is parameterised rather than rewritten, which means the
operative text is already drafted, reviewed by many licensors and matched by
SPDX. The licensor fills in only the Licensor, the Licensed Work, an Additional
Use Grant, a Change Date and a Change License, and covenants not to modify the
text in any other way.

The repository has had no legal review, and this ADR draws no conclusion about
enforceability. An earlier draft of this ADR described the Licensor as a minor;
that statement was incorrect and is withdrawn, and no guardian-participation
requirement is asserted. The copyright holder line is restated as the person's
name, the owner having confirmed that the GitHub handle "Zakariaika" and
Taqiyeddin Maatlia are the same person, so no separate author and no transfer of
copyright is involved. A final licence cannot honestly be claimed yet, and the
documents must not pretend otherwise.

## Decision

1. **Replace the bespoke draft entirely with the standard Business Source
   License 1.1.** `LICENSE` now contains the canonical BUSL 1.1 text, verified
   against the SPDX canonical text (`BUSL-1.1`), including the Covenants of
   Licensor. The standard text is reproduced unmodified; the only insertion is
   the Parameters block, which the licence itself provides for. No bespoke
   clause, definition, termination regime, liability formula or contribution
   term is carried over, and none of the old section numbering survives.

2. **Fill only the permitted parameters.** Licensor: Taqiyeddin Maatlia.
   Licensed Work: VOLDBASE, the software distributed in this repository,
   licensed per version. Change License: GNU General Public License, version 2.0
   or any later version ("GPL-2.0-or-later"), which satisfies Covenant 1. Change
   Date: the fourth anniversary of the date on which the specific version is
   first publicly distributed under this License, with the standard rule that
   the Change Date or the fourth anniversary applies, whichever comes first. The
   Change Date may vary by version, as BUSL 1.1 provides.

3. **Grant limited production use through the Additional Use Grant.** BUSL 1.1
   grants non-production use only; the Additional Use Grant in `LICENSE` adds
   two production uses: (a) an organization's own internal business and
   operational use, operated by its employees and contractors on its behalf and
   solely for those internal purposes; and (b) professional consulting, where an
   organization operates the Licensed Work itself to analyze its clients'
   software projects as part of professional consulting, software engineering,
   code review or similar services and provides the services or analysis results
   to those clients. The consulting permission does not give a client any
   independent right to operate or control the Licensed Work.

4. **Bound the grant without adding restrictions to the licence.** The
   Additional Use Grant states that it does not extend to, and grants no
   production-use right for, offering the Licensed Work itself as an externally
   accessible hosted, managed or software-as-a-service product; reselling it as a
   standalone commercial product; embedding it in a competing product or
   third-party service that grants independent access to its functionality; or
   giving third parties independent operational control of a deployment. Those
   sentences describe the outer edge of the added permission. They are not
   drafted as prohibitions and they do not touch copying, modification,
   derivative works, redistribution or non-production use, which BUSL 1.1 grants
   independently. Covenant 2 requires the Additional Use Grant not to impose any
   additional restriction on the right granted in the licence, and the wording is
   analysed as satisfying that requirement: nothing that BUSL 1.1 grants is
   narrowed, and the only thing bounded is the new production permission itself.

5. **Claim no rights in client material.** The Additional Use Grant states
   expressly that it grants no ownership of, and no other rights in, any client's
   source code, data or other intellectual property. Analysis output is not a
   claim over the analyzed project.

6. **Do not add project-specific terms to the licence text.** Covenant 4 forbids
   modifying BUSL 1.1 in any other way, so no local amendment, exception,
   termination regime or liability cap is inserted. Statements that are not
   licence terms — the history record, the contributor position, the product
   limitations and the trademark policy — live in `NOTICE`, `CONTRIBUTING.md` and
   `TRADEMARKS.md`, which grant no permission in the Software and cannot override
   `LICENSE`.

7. **Update every licensing document consistently.** `NOTICE` explains the BUSL
   parameters, the Additional Use Grant, the historical record and the open
   questions; `README.md` describes the current licence and the history;
   `docs/adr/README.md` indexes this ADR under its current title;
   `CONTRIBUTING.md`, `.github/pull_request_template.md` and `TRADEMARKS.md` are
   corrected so no document still describes the retired draft. Stale references
   to the bespoke licence's sections, its `0.4-draft` version and its
   prior-written-permission rule for all commercial use are removed.

8. **Keep machine-readable metadata conservative.** `package.json` and the
   lockfile root entry keep `"license": "SEE LICENSE IN LICENSE"`, the npm
   convention for a licence whose terms are not a single SPDX identifier. BUSL
   1.1 with a filled-in Additional Use Grant is a parameterised licence, so
   claiming the bare `BUSL-1.1` identifier as if it were a complete grant would
   overstate what the metadata expresses, and inventing a private identifier is
   worse. The metadata is not a grant; the licence text governs.

9. **Reset the contribution position rather than carry over the old one.** The
   bespoke draft's contributor relicensing clause is removed. BUSL 1.1 contains
   no contributor licence grant, no assignment and no relicensing right in the
   Licensor's favour, and this ADR does not claim otherwise. `CONTRIBUTING.md`
   states the position that actually applies: a contribution is licensed under
   the project's licence as part of VOLDBASE, copyright stays with its holder,
   no CLA is invented, and any broader right — relicensing under GPL-2.0-or-later
   beyond what distributing under BUSL 1.1 already implies, or separate
   commercial licensing — would need a separate written agreement that does not
   exist and is recorded as an open question. The provenance recorded in
   `NOTICE` section 5 is part of that position: one commit on `main` is authored
   by an automated coding agent's GitHub account (`codebuff-team`) and eighteen
   carry an agent as co-author, so this ADR does not describe every commit as
   authored by the owner's account. Git metadata is not treated here as proof of
   legal authorship or of ownership. Whether copyright subsists in AI-assisted
   output, and who holds it, is left open; this ADR asserts neither that the
   agent holds no copyright nor that the owner automatically owns that output.

10. **Preserve the historical boundaries without claiming retroactivity.** The
    MIT side is verified: `5aee287` through `1768aad`, inclusive, with an
    identical `LICENSE` blob (`fc6a6b4`) and no tags or releases. The bespoke
    draft begins at `2b31d97589d5af7b4c7e7925b725e7bd53c1c2e9`, the first commit
    on `main` whose tree contains its `LICENSE`, `NOTICE`, `CONTRIBUTING.md` and
    `TRADEMARKS.md` — the fact recorded by the still-open PR #25, carried forward
    here. The BUSL 1.1 side begins only at the first commit on `main` whose tree
    contains the new `LICENSE` and `NOTICE`; that commit does not exist yet and
    its identifier is neither guessed nor assumed. BUSL 1.1 is not applied
    retroactively to MIT-era commits or to bespoke-draft copies, no historical
    notice is removed, and the legal effect of the retired draft on copies it
    covered stays open for counsel.

11. **Keep the trademark policy separate from the licence.** `TRADEMARKS.md`
    no longer cites bespoke licence sections, does not restate licence terms and
    does not condition distribution on a licence permission it does not grant.
    It records that BUSL 1.1 grants no right in the Licensor's trademarks or
    logos, and that the policy grants no right in the Software.

12. **Replace the obsolete consent machinery with a procedure the policy
    actually supports.** The pull-request template no longer asks a contributor
    to accept `LICENSE` section 8 or to grant relicensing rights. It asks for a
    short certification that the contributor may submit the work, has identified
    third-party material, has any necessary organisational authority, and agrees
    the contribution is licensed under the project's `LICENSE` — the procedure
    described in `CONTRIBUTING.md`. It is not a CLA, it assigns nothing, and it
    is not presented as legally sufficient.

13. **Do not declare the licence final.** This ADR stays **Proposed**. The
    copyright and contracting position must be assessed under applicable law by
    qualified legal counsel before the licence is treated as binding or
    published as final; no guardian-participation requirement is asserted here.
    Until then, the documents say exactly what has not been reviewed, and they
    distinguish the proposed BUSL 1.1 text from the licence currently in force
    on `main` (the bespoke `0.4-draft`) and from the MIT terms of earlier
    copies. No
    document describes BUSL 1.1 as effective for `main` before this change is
    merged, and ADR-0001 decision 5 is not marked superseded while this ADR is
    Proposed.

14. **Leave PR #25 open and record the overlap.** PR #25 proposes to record the
    bespoke boundary commit in the same four files this decision rewrites. It is
    not merged, closed, rewritten or otherwise modified. Its verified fact is
    carried into this ADR and `NOTICE` so that nothing it established is lost,
    and the merge-order and conflict risk is recorded for human review.

## Consequences

- **Once accepted and merged, the project is source-available, not open
  source.** BUSL 1.1 says so itself, and the README, NOTICE and ADR index must
  not claim otherwise — including before this decision takes effect, when the
  documents must describe BUSL 1.1 as proposed. The
  licence becomes GPL-2.0-or-later for each version on that version's Change
  Date.
- **Internal commercial use is now permitted.** The bespoke draft required
  written permission even for purely internal business use; the Additional Use
  Grant permits it, together with client-facing consulting where the consultant
  operates VOLDBASE. That is a deliberate widening of permission, not a
  narrowing.
- **Hosted and resale use still require a commercial licence.** Offering
  VOLDBASE as a service, reselling it, embedding it in a competing product that
  exposes its functionality, or handing third parties operational control falls
  outside the grant, and BUSL 1.1 requires a commercial licence for it. No
  commercial licence process, price or agreement exists yet.
- **The licence text is no longer bespoke.** The operative terms are standard
  and externally maintained, which reduces drafting risk and makes the licence
  recognisable. The cost is that project-specific policy can only appear as
  parameters and notices, not as added clauses, because Covenant 4 forbids
  modifying the text.
- **The bespoke draft is retired but not erased.** The documents stop presenting
  its clauses as operative, while the history record keeps the boundary and
  refuses to characterise what effect it had.
- **Contribution friction falls, and relicensing flexibility goes with it.**
  Contributors no longer sign a broad relicensing statement, and the project no
  longer holds rights that would let it sell separate commercial licences over
  their work. If that flexibility is needed later, it requires a separate
  agreement and legal review (recorded as open questions).
- **Earlier MIT grants are not revoked for copies already obtained.** Neither
  the licence nor the notices are retroactive, and no historical notice is
  rewritten.
- **Metadata stays conservative.** `SEE LICENSE IN LICENSE` remains, and the
  repository's GitHub licence detection may report a generic category for a
  parameterised licence.
- **No code impact.** No source file, test, build step, CLI behavior, storage
  format or execution capability is touched by this decision.
- **The draft is not a control.** Nothing here prevents copying, and an
  unreviewed licence gives weaker protection than a reviewed one. Legal review,
  including enforceability, governing law and the contractual requirements of
  the grant, is the next step, not an optional one.

## Alternatives considered

- **Keep the bespoke `0.4-draft` licence.** Rejected: it is long, unreviewed,
  uses invented definitions and termination rules, requires written permission
  even for internal business use, and carries a contributor relicensing clause
  the record cannot support. Replacing it with a standard text removes the
  drafting risk the owner cannot assess alone.
- **Keep MIT and rely on a policy document.** Rejected: an explicit MIT grant
  overrides an informal policy, and the contradiction is exactly what this
  change exists to remove.
- **Write a modified or trimmed BUSL 1.1.** Rejected: Covenant 4 forbids
  modifying the licence in any way other than filling the parameters and the
  Additional Use Grant, and a modified text could not honestly be called BUSL
  1.1.
- **Grant broader production use in the Additional Use Grant, including hosted
  services.** Rejected by the owner: allowing VOLDBASE itself to be offered as a
  managed or hosted product would defeat the purpose of a time-limited
  source-available licence, and the grant is deliberately limited to internal
  use and consulting.
- **Draft the exclusions as prohibitions ("you may not offer a hosted
  service").** Rejected: Covenant 2 requires the Additional Use Grant not to
  impose additional restrictions on rights granted by the licence. A prohibition
  framed as a licence restriction invites exactly that objection; describing the
  grant's scope does not.
- **Adopt PolyForm Noncommercial or a proprietary all-rights-reserved
  licence.** Rejected: PolyForm has no Change Date and no automatic open-source
  transition, and an all-rights-reserved licence would forbid the internal,
  educational and non-production use the owner intends to allow.
- **Carry the bespoke contributor relicensing clause into the BUSL documents.**
  Rejected: BUSL 1.1 grants no such right, no contributor agreement exists, and
  asserting a relicensing right the record does not support would be a false
  claim.
- **Invent a CLA to recover relicensing flexibility.** Rejected: it would not be
  legally reviewed, and a drafted CLA presented as operative is exactly the
  overreach this ADR removes.
- **Mark this ADR Accepted and publish the licence as final.** Rejected as
  dishonest: there has been no legal review, and no conclusion about
  enforceability or contractual formalities has been reached.
- **Rewrite or delete ADR-0001, or rewrite `LICENSE` history so earlier periods
  disappear.** Rejected: accepted ADRs are immutable and prior grants cannot be
  withdrawn by editing the current file; the record of what was distributed
  under which terms is the point of `NOTICE` section 3.
- **Guess the BUSL boundary commit or reuse PR #25's branch.** Rejected: the
  boundary is a fact about `main` after merge, not a prediction, and PR #25 must
  stay untouched for human review.
