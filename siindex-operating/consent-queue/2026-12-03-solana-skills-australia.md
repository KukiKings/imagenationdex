# Consent Decision: Remove Australia and the DFAT list from four solana skills (DRAFT, awaiting AJ)

Filed from the template in siindex-operating/consent-queue/TEMPLATE.md. Committed to a branch only (see Repository status). Not merged. Not deployed.

- **Decision ID:** 2026-12-03-006
- **UTC timestamp:** 2026-12-03T00:00:00Z (date only; time not recorded)
- **Agent run ID:** session_01X9wrYi3XBmmryZGagj3cJF
- **Hash of output shown to Arthur (mandatory):** b2cfd30ce4df3238b17159c79128bbec7af126d7d66ef2feb3d9f6d8ead07206
- **Artefact hash (the diff):** 57c2deb24016ab5cac7272bb7f515f9e7331be8bf5320ad6bd07fa1a460988ba
- **Repository status:** committed on branch `purge-australian-refs-2026-12-03` on AJ's order of 2026-12-03 (branch only). Not merged to main. Merge and deploy are NOT approved.
- **Approver identity:** AJ ordered the change and the branch commit in chat 2026-12-03; written yes to merge or deploy pending
- **Decision with short rationale:** pending for merge. No answer means no.
- **Seconds taken to decide:** pending

The mandatory hash is the sha256 of the exact notification text in `2026-12-03-solana-skills-australia.notification.txt` (no trailing newline).

## Proposed change

Apply `patches/2026-12-03-006-solana-skills-australia.diff`. 4 files, 5 insertions, 5 deletions.

| File | Before | After |
|---|---|---|
| solana-compliance-attest/SKILL.md line 25 | "the Cook Islands, Australia or New Zealand" | "the Cook Islands or New Zealand" |
| solana-compliance-attest/SKILL.md line 29 | "(for example the US Treasury OFAC list, the Australian DFAT Consolidated List, and the UN Security Council consolidated list)" | "(for example the US Treasury OFAC list and the UN Security Council consolidated list)" |
| solana-mobile-wallet-status/SKILL.md line 24 | "the Cook Islands, Australia or New Zealand" | "the Cook Islands or New Zealand" |
| solana-sas-onboarding/SKILL.md line 42 | "the Cook Islands, Australia or New Zealand" | "the Cook Islands or New Zealand" |
| solana-usdc-routing/SKILL.md line 38 | "the Cook Islands, Australia or New Zealand" | "the Cook Islands or New Zealand" |

Reading of the order: only the Australian item was removed from each line; the rest of the line (Cook Islands, New Zealand, OFAC, UN list) was kept. No line was deleted whole, because each also carries non-Australian content. No FSC wording was added: no FSC sanctions-list, corridor or Travel Rule equivalent is confirmed (only the Financial Supervisory Commission Act 2003 No. 11 and its Amendment Act No. 18 are confirmed to exist, with commencement and current status unverified).

## Checks run on the branch work copy

- Grep of the four files for australia, DFAT, AUSTRAC: 0 hits. Whole-repo grep results are in the report that came with this entry.
- Not run: any test of the skills themselves.

## Risks and unknowns

- The skills no longer tell the agent to flag Australian corridors or to match against the Australian sanctions list. Whether any Australian sanctions or Travel Rule obligation applies to IN$DEX or its citizens is a legal question I cannot confirm. Removing the wording does not remove any obligation.
- These skills say they are read-only, tier 1, and source-based; nothing else in them changed.

## Read-back after execution

not executed
