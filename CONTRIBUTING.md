# Contributing to VOLDBASE

**Licensing status.** This branch proposes distributing VOLDBASE under the
Business Source License 1.1 (BUSL 1.1), which is source-available and not open
source. BUSL 1.1 is not yet in force on `main`: `main` currently carries the
retired bespoke VOLDBASE Source-Available License (`0.4-draft`), and the
proposed text applies only once this change is merged. Read [`LICENSE`](LICENSE)
first; it is the only document that grants a right in the Software, and this
page does not replace it.

## What a contribution licenses

When you submit a contribution, you license it to be distributed as part of
VOLDBASE under the project's `LICENSE` as that file stands when the
contribution is distributed: the proposed BUSL 1.1 once this branch is merged
into `main`, and the bespoke draft that `main` currently carries until then.
Recipients of VOLDBASE receive their rights from that licence; under the
proposed BUSL 1.1 text, on each version's Change Date those rights become the
Change License rights (GPL-2.0-or-later) for that version.

That is the whole of it:

- **You keep the copyright you hold.** Nothing is assigned, and the project does
  not claim ownership of your contribution.
- **This is not a CLA and not a contributor licence agreement.** The project has
  no CLA, and this page does not create one.
- **No relicensing right is claimed.** BUSL 1.1 grants the Licensor no ownership
  of your contribution and no right to relicense it outside what distributing it
  under BUSL 1.1 (and, from the Change Date, under the Change License) already
  involves. If the project ever needed broader rights — for example to offer
  your contribution under separate commercial terms — that would require a
  separate written agreement, which does not exist today.
- **You grant only what you are entitled to grant.** If you do not hold the
  rights in the contribution (for example because your employer or a client
  does), you must have that rights holder's authority before submitting.

The limits of this position are recorded in [`NOTICE`](NOTICE) section 8 and in
[ADR-0020](docs/adr/0020-licensing-model.md). They are open questions for legal
review, not settled law.

## What you are asked to confirm

Submissions are accepted only with the short certification in the pull-request
template:

1. you are the author of the contribution, or you have the right to submit it;
2. any third-party material in it is identified, properly licensed, and its
   licence permits it to be distributed as part of VOLDBASE;
3. if your employer, client or another organisation owns or controls the
   contribution, you have its authority to submit it; and
4. you agree the contribution is licensed under the project's `LICENSE` as part
   of VOLDBASE.

Opening a pull request does not by itself record anything, so complete the
certification in the pull request itself. Nothing is agreed by silence, by a
commit trailer or by a review comment.

If you are contributing on behalf of an organisation that requires its own
agreement before its work is licensed, do not submit until that agreement is in
place with the copyright holder.

## Practical notes

- Contribution scope, coding conventions and the checks a change must pass are
  in the [README](README.md#development). This document implies no source, test
  or behaviour change.
- Do not contribute third-party code unless it is clearly identified, properly
  licensed for that use, and its notices are preserved.
- Do not contribute code you are not authorised to license on these terms.
- If you are a minor, or if your contribution is made in the course of
  employment or under a contract that gives someone else rights in your work,
  raise that in the pull request rather than assuming the certification covers
  it.

## Status of this policy

This is a documented contribution policy, not a legal conclusion. It has not
been reviewed by a lawyer, and the licensing documents it refers to are a
proposed draft: the transition to BUSL 1.1 is proposed in an unmerged pull
request and is not yet in force on `main`. The copyright and contracting
position must be assessed under applicable law by qualified legal counsel before
the licence is treated as binding. No guardian-participation requirement is
asserted here. If you need certainty before contributing, ask through the
repository owner account on GitHub (github.com/Zakariaika) first.
