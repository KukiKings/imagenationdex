# Consent Decision: Remove the last Australian regulator wording from nine shipped files, and two safeguards with it (DRAFT, awaiting AJ)

Filed from the template in siindex-operating/consent-queue/TEMPLATE.md. Committed to a branch only (see Repository status). Not merged. Not executed.

- **Decision ID:** 2026-12-03-004
- **UTC timestamp:** 2026-12-03T00:00:00Z (date only; time not recorded)
- **Agent run ID:** session_01X9wrYi3XBmmryZGagj3cJF
- **Hash of output shown to Arthur (mandatory):** 455667567d327a15919006877674408607e82f81511152cb84840e851bd7d6fc
- **Artefact hash (the diff):** 63abfc6bafe1b861cadc929389c86c03af31296b76d0ed49736c0950427f636a
- **Repository status:** committed on branch `purge-australian-refs-2026-12-03` on AJ's order of 2026-12-03 (branch only). Not merged to main. Not deployed. Merge and deploy are NOT approved.
- **Approver identity:** AJ ordered the branch commit in chat 2026-12-03; written yes to apply, merge or deploy still pending
- **Decision with short rationale:** pending. No answer means no.
- **Seconds taken to decide:** pending

The mandatory hash is the sha256 of the exact notification text in `2026-12-03-purge-australian-references-shipped-code.notification.txt` (no trailing newline). The hash AJ quoted in the order (63abfc6b...636a) is the sha256 of the diff file, not of the notification. Both are recorded. The diff hash does not satisfy the consent rule on its own.

## Proposed change

Apply `patches/2026-12-03-004-remaining-shipped-code.diff` to KukiKings/imagenationdex at 84b928fcd0ffbfe1eeb2dc81d2ff408a6762de82, after entry 003's diff. 9 files, 8 insertions, 14 deletions.

| File | Change |
|---|---|
| data-breach-claim.html | removed "and the Australian Privacy Act 1988" |
| data-revocation.html | removed "\| AU Privacy Act 1988" and the sentence "Under the Australian Privacy Act, within 30 days" |
| siindex-agent-civilization.html | removed 'austrac','asic' from the compliance keyword list (line 998) |
| js/siindex-speak-locked.js | removed spoken line S5 (see below) |
| siindex-m2m/agents/fact_verifier.mjs | removed `/AUSTRAC\s+(approved\|complete)/i` from BANNED_LIVE_CLAIMS (see below) |
| siindex-m2m/queue/job-deep-research-template-001.json | removed "austrac_path" from the `forbidden` array |
| SIINDEX-Skills/pqsi-compliance/SKILL.md | removed AUSTRAC from triggers, the Australia/AUSTRAC jurisdiction row, and "Flag for AUSTRAC TTR filing." |
| SIINDEX-Skills/pqsi-compliance.skill | zip rebuilt with the same three edits |
| SIINDEX-Skills/siindex-token-launch/SKILL.md | line 138 now "- [ ] Jurisdiction review completed (Cook Islands: INDEX LIMITED registration in progress)" |

## Guard removal: NO REPLACEMENT IN PLACE

Two safeguards that existed in the code are removed by this entry. Nothing replaces either.

1. **fact_verifier.mjs banned-claim guard.** The pattern `/AUSTRAC\s+(approved|complete)/i` blocked agent output claiming AUSTRAC approval or completion. After the change no check blocks that phrase. It is removed because the entity no longer uses AUSTRAC; the cost is that an agent that writes "AUSTRAC approved" would not be caught by this verifier. The Cook Islands equivalent (a pattern for FSC approval or registration claims) is NOT added, because adding one is a separate change that needs its own consent entry. Without it, the verifier has no pattern for a false "registered with the FSC" claim either. I did not check whether another file blocks that claim.
2. **siindex-speak-locked.js line S5.** Trigger `/travel rule|austrac|australia.*(rule|compliance)/`, approved line: "Australia's Travel Rule has applied to value transfers ... since 31 March 2026". After the change that spoken line is gone and a Travel Rule question is no longer answered by a locked line. What Sin-Dex says to such a question instead is NOT tested. The locked-line set has one fewer entry; any test or doc that counts S1 to Sn was not checked.

## Checks run on the work copy (2026-12-03)

- Nine files, regulator grep (austrac, \basic\b, oaic, accc, afca, afsl, australian ...): 0 hits in each.
- JS and MJS files parse (node --check). JSON template parses.
- `.skill` zip: rebuilt, the old packaged copy was an older build ("$10,000 cash / $2,000 int'l" row); 0 AUSTRAC matches after.
- pqsi-compliance still contains A$ amounts. These are currency, not regulator wording, and are not touched.
- Not run: any browser test of the two pages, any run of fact_verifier on sample text, any test of the speak-locked trigger list.

## What this entry does not cover

Records, docs, facts.json, second-brain, BUILD_LOG.md and similar dated files still contain the terms. 41 files, 248 lines (pattern: austrac | \basic\b | australian financial, case-insensitive; all .md, .txt or facts.json). status.json is covered separately by entry 005. Not changed without AJ's order.

## How it would be applied (only after AJ's written yes)

1. Apply the diff on a preview branch. Needs AJ's approval to commit.
2. Re-run the repo grep and the node checks on the branch.
3. Merge and deploy only on AJ's separate approval.

Rollback authority: AJ. Rollback is a revert of the commit.

## Risks and unknowns

- Two safeguards removed with no replacement (above).
- data-revocation.html loses a stated 30-day response commitment. Whether the page should state any response time under Cook Islands law is not decided and not confirmed.
- Removing Australian wording does not remove any obligation that may apply to Australian citizens. Whether one applies is a legal question I cannot confirm.

## Read-back after execution

not executed
