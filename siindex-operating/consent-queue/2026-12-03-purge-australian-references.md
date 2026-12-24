# Consent Decision: Purge Australian regulator references from 27 pages and scripts (DRAFT, awaiting AJ)

Filed from the template in siindex-operating/consent-queue/TEMPLATE.md. Committed to a branch only (see Repository status). Not merged. Not executed.

- **Decision ID:** 2026-12-03-003
- **UTC timestamp:** 2026-12-03T00:00:00Z (date only; time not recorded)
- **Agent run ID:** session_01X9wrYi3XBmmryZGagj3cJF
- **Hash of output shown to Arthur:** 63ff94e1a8c4eb39fd1015d1c69eb005afa67865dee8c7564e204d918e98450c
- **Repository status:** committed on branch `purge-australian-refs-2026-12-03` on AJ's order of 2026-12-03 (branch only). Not merged to main. Not deployed. Merge and deploy are NOT approved.
- **Approver identity:** AJ ordered the branch commit in chat 2026-12-03; written yes to apply, merge or deploy still pending
- **Decision with short rationale:** pending. No answer means no.
- **Seconds taken to decide:** pending

The hash is the sha256 of the exact notification text in `2026-12-03-purge-australian-references.notification.txt` (no trailing newline), the text shown to AJ in chat.

## Proposed change

Apply `patches/2026-12-03-003-purge-australian-regulator-refs.diff` (sha256 998b0cb2a092a7c3590999032ea5a3f76b48d87c9f9ac3170507a37e96fe2906) to repo KukiKings/imagenationdex at 84b928fcd0ffbfe1eeb2dc81d2ff408a6762de82. 27 files, 123 lines added, 243 removed. The order named 29 files. Two of them (siindex-avatar.html, siindex-sovereign-ip.html) never contained regulator wording; the earlier count matched the word ORACLE.

Rules used: AUSTRAC, ASIC, OAIC, ACCC, AFCA, ATO, AFSL, eSafety and Australian-law wording is removed or replaced. The only replacement wording is "INDEX LIMITED registration with the Cook Islands FSC is in progress" (or shorter forms of it). No statement that INDEX LIMITED is incorporated or registered was added. No FSC obligation, statute or deadline was written in, because none is verified. Where no FSC equivalent is confirmed the text, row or item was removed.

## Before and after (examples)

| File | Before | After |
|---|---|---|
| index.html (7 lines) | "ASIC/AUSTRAC/OAIC compliance tracker" | "Cook Islands FSC compliance tracker (registration in progress)" |
| home-v3.html | "operated under Australian law. AML/CTF obligations apply" and "subject to the Cook Islands FSC" | "subject to applicable Cook Islands law. INDEX LIMITED registration with the Cook Islands FSC is in progress" |
| consumer-rights.html | AFCA contact details and "not registered with ASIC, FCA ..." | "not yet registered with an external complaints scheme", FSC registration in progress |
| siindex-legal-defense.html | AUSTRAC, ASIC, OAIC response templates, three Australian readiness packs, Australian key dates and landscape | one FSC template, one FSC pack of generic readiness items, one in-progress date, FSC and ICIP landscape rows |
| siindex-trust-compliance.html | AUSTRAC, ASIC, OAIC, eSafety rows and escalation list | one "Cook Islands FSC: Registration in progress" row; escalation names no Australian body |
| js/founder-pipeline.js | investor and ramp outreach saying "AUSTRAC VASP enrolment submitted, under assessment" | "INDEX LIMITED registration in the Cook Islands is in progress" |
| founder-command-center.html, siindex-team-portal.html, siindex-civilization-admin-console.html | AUSTRAC account number 263945366 lines and AUSTRAC status rows | removed or changed to "Cook Islands FSC" |

Full file list with line counts: `patches/2026-12-03-003-files-changed.txt`.

## Checks run on the work copy (2026-12-03)

- Every inline script block and .js file in the 27 files parses (node --check), 0 failures. Div open and close balance unchanged in every edited page.
- Grep of the 27 files plus the two false positives for the requested terms and the extended list (AUSTRAC, ASIC, AFSL, AFCA, OAIC, APRA, ACCC, "Australian financial/regulatory/law/...", Corporations Act, Privacy Act, eSafety, "no Australian ..."): 0 hits.
- Full repo grep, requested terms (austrac, asic, australian financial): 48 files and 257 lines still match. NOT zero. [Amended 2026-12-03: see the amendment at the foot for the current count.] See `patches/2026-12-03-003-grep-results.txt`. These are outside the 29 files and are not touched.
- Pages were not opened in a browser. Visual rendering is not verified.

## What still contains the terms (not in this change)

- Five more shipped files: data-breach-claim.html, data-revocation.html, siindex-agent-civilization.html, js/siindex-speak-locked.js, siindex-m2m/agents/fact_verifier.mjs. [Amended 2026-12-03: these five and four more are now covered by entry 004, see the amendment at the foot.]
- Records and docs: whitepaper-v1.md, memory.md, facts.json (holds the AUSTRAC account number and a receipt number), second-brain/ (including companies/austrac.md and decisions), docs/, compliance-readiness/, austrac-vasp-enrollment.md, siindex-operating/ (including JURISDICTION.md, the locked doctrine file, which names AUSTRAC to say it is out of scope), SIINDEX-Skills/ SKILL.md files, BUILD_LOG.md.
- Rewriting dated records and decisions would change the history they record. Not done without AJ's order.
- Two Australian wordings that are not regulator names were left: home-v3.html says "ImageNation DEX Pty Ltd (ACN pending), Australia", and js/founder-pipeline.js says "Built by an Australian Cook Islands citizen". Not changed.

## How it would be applied (only after AJ's written yes)

1. Apply the diff on a preview branch. Needs AJ's approval to commit.
2. Open the changed pages on the Vercel preview: index, home-v3, consumer-rights, siindex-legal-defense (all tabs), siindex-trust-compliance (Compliance and Escalation tabs), siindex-team-portal, siindex-voice-command-os.
3. Run the repo-wide grep again on the branch.
4. Merge and deploy only on AJ's separate approval.

Rollback authority: AJ. Rollback is a revert of the commit.

## Risks and unknowns

- Removed disclosures: the pages said your personal AUSTRAC enrolment would be disclosed in the FSC pack. That promise is gone from the site. Whether the disclosure still has to be made is not decided here and is recorded in no other file I changed.
- Removing "Australian law" and AML/CTF wording from the site does not remove any obligation that may apply to Australian citizens or to you personally. Whether any applies is a legal question. I cannot confirm.
- Consumer-rights no longer gives Australian citizens an AFCA contact. They now see no external scheme named.
- Legal defense page: pack ids were renumbered (0 to 5). Anyone who ticked pack statuses in their browser will see them shifted. Browser-local only.
- The legal defense page is now thin: one FSC pack, one template, no regulatory calendar beyond "in progress". The FSC pack items are INDEX LIMITED's own readiness items, labelled as not confirmed FSC requirements. The FSC Act citation remains unverified and is not used.
- Child Safety pack lost four items that came from Australian eSafety rules.
- The Cook Islands registration wording rests on BUILD_LOG.md and siindex-operating/JURISDICTION.md. I did not check the registry.

## Amendment 2026-12-03 (body only; the notification text and its hash are unchanged)

The notification text still says "48 other files, mostly records and docs, still contain AUSTRAC or ASIC wording". That sentence is part of what AJ was shown and is not altered, so the hash 63ff94e1a8c4eb39fd1015d1c69eb005afa67865dee8c7564e204d918e98450c stays valid. Corrected position, with the same grep pattern (austrac | \basic\b | australian financial, case-insensitive) on the work copy:

- At filing: 48 files, 257 lines.
- Nine of those shipped files are now covered by entry 004 (patches/2026-12-03-004-remaining-shipped-code.diff, diff sha256 63abfc6bafe1b861cadc929389c86c03af31296b76d0ed49736c0950427f636a). Six of the nine matched this pattern (pqsi-compliance SKILL.md, siindex-token-launch SKILL.md, siindex-speak-locked.js, siindex-agent-civilization.html, fact_verifier.mjs, job-deep-research-template-001.json via "austrac_path"); data-breach-claim.html, data-revocation.html and the .skill zip hold Australian wording the pattern does not catch or cannot read.
- status.json is covered by entry 005.
- Remaining after 003, 004 and 005 if all are approved: 41 files, 248 lines, all .md, .txt or facts.json (records and docs). Verified by grep on the work copy 2026-12-03.
- None of the 41 is changed. Entry 004 and 005 are not approved or applied; until they are, the 48 stands for the repository as it is.

Two safeguards were removed with no replacement guard in place. Entry 003 itself removes neither. Entry 004 does:

1. The AUSTRAC banned-claim pattern `/AUSTRAC\s+(approved|complete)/i` in siindex-m2m/agents/fact_verifier.mjs.
2. The Australian Travel Rule spoken line S5 in js/siindex-speak-locked.js.

Nothing replaces either. Details and the open risk are in entry 004. The earlier statement in this entry that the five shipped files "still contain the terms (not in this change)" was true at filing and is now superseded by entry 004.

## Read-back after execution

not executed
