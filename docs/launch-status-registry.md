# Launch-status registry

Single source of truth for launch-status copy. Written 2026-12-09, before any further page edits. Every shipped page takes its wording from this file. One canonical phrasing per fact.

| Fact ID | Canonical long form | Approved short form | Forbidden variants | Where the long form must appear (max 1 per page) | Where the short form may appear | Status |
|---|---|---|---|---|---|---|
| L1 Token existence | "The INDX token is minted on Solana. Mint address: 9p9VMkgTEVdAeohk1zEuepvwBYUkzjnovMwwazyxsSEZ. Supply: 100,000,000. Mint authority: revoked. Distribution and trading are not live." | "Token minted — not distributed" | "does not exist", "planned, not deployed", "not yet minted", "not yet burned". Deprecated, not forbidden: "burned mint authority" (see L2) | Body prose, once per page at most, on pages that state token status | Nav badges, table cells, labels | Active |
| L2 Mint authority | "Mint authority: revoked." | None defined | "not yet burned", "still active", "will be burned" | Body prose, once per page at most. It is already inside the L1 long form, so a page that carries L1 does not repeat it | None defined | Active |
| L3 Launch date | "No launch date has been set. Public launch requires a Cook Islands Financial Supervisory Commission licence, which is not yet held." | "Launch date TBA" | Every specific date spelling (including "24 February 2027", "Feb 24, 2027", "2027-02-24", "February 24, 2027"), "TBA" used alone without "Launch date", any countdown target, any computed flag or timer, TGE_DATE, IS_POST_TGE computed from a date; the stale phrases "on completion of Cook Islands registration", "when registered", "after registration" | Body prose, once per page at most | Nav badges, table cells, labels | Active |
| L4 Cook Islands registration | "INDEX LIMITED (registration C11141) was incorporated in the Cook Islands on 14 December 2026." | "INDEX LIMITED — incorporated 14 Dec 2026" | "registered" used without the number, "licensed", "approved", "certificate pending", "registration in progress", "no certificate", "sole director" | Body prose, once per page at most, on pages that mention registration | Labels, badges and table cells | Active |
| L5 AUSTRAC | None. This is a personal matter, not a company matter. No page may reference AUSTRAC in connection with INDEX LIMITED. | None | Every AUSTRAC mention on any shipped page | Nowhere | Nowhere | Active |
| L6 Genesis price | "USD $0.24 is a genesis reference only, not a live market price." | None defined | "$0.24 stated as a current, live, or market price", "price: $0.24", "INDX is worth $0.24", "current INDX price". The word "price" alone is not forbidden ("genesis price", "the price you can pay" are legitimate). The L6 long form is not a violation of itself | Body prose, once per page at most, on pages that mention the genesis figure | None defined | Active |
| L7 Feature activation | "Feature activation is controlled by a manual boolean, never by a date computation." | None defined | Any `new Date()` comparison against a launch date; any computed flag that changes value on a future date | Code and documentation only; not user-facing copy | None defined | Active |
| L8 RPC endpoint | "The wallet must query mainnet for the INDX mint. The mint is 9p9VMkgTEVdAeohk1zEuepvwBYUkzjnovMwwazyxsSEZ on mainnet." | None defined | `RPC_ENDPOINT` resolving to devnet, testnet, or any network other than mainnet-beta when `IS_POST_TGE` becomes true | Code and documentation only; not user-facing copy | None defined | Open: `js/indx-wallet.js` `RPC_ENDPOINT` resolves to devnet while `IS_POST_TGE` is false |
| L9 PQSI naming | "PQSI is the name of the operating system — Physical Quantum Synthetic Intelligence. 'Quantum' in the name describes the design architecture. No quantum computer is involved and no quantum security claim is made." | "PQSI — Synthetic Intelligence operating system" | "quantum-secure", "quantum-resistant", "quantum-ready", "will be ready for quantum", any sentence where "quantum" appears outside the compound name without the explicit disclaimer | Body prose, once per page at most, wherever "quantum" needs explaining | Labels, badges and table cells | Active |
| L10 Director structure | "INDEX LIMITED has two directors: the founder and a Cook Islands resident director. The resident director is not named on this website." | None defined | Any public page naming the resident director; any claim of "sole director" | Body prose, once per page at most, on pages that mention directors | None defined | Active |

## Rules

- L3: the short form may appear in nav badges, table cells and labels. The long form appears once per page at most, in body prose. Never both on the same page without a stated difference.
- L1: wherever the L1 long form appears, the mint address must be the full 44-character string, never abbreviated. An abbreviated address cannot be verified.
- L3: there is no date to count down to. A timer is removed, not relabelled. A flag is manual, not computed.
- L7: a date that activates code is a countdown in disguise.
- L8: if the wallet queries a network where the mint does not exist, it returns zero silently. Check the endpoint before the flag is set. Fix before any activation, not in Batch 3.
- L3: registration is complete. The licence is not held. The launch gate is the FSC licence, and the licence has not been applied for. The canonical states a requirement, not an application.
- A countdown timer is removed, never relabelled. Any countdown target is an L3 violation, even if the visible label was changed.
- A page that cannot be made to say one thing is reported as FAIL, not edited into a different inconsistency.
- L4: the company is incorporated. It is not licensed. Those are different facts.
- L9: SIINDEX is SI or PQSI, never AI.
- L10: the Registry is the public source. The website states the structure, not the names.

## Notes

- L2: The RPC read (mintAuthority null, freezeAuthority null) is the only evidence of authority status. Do not cite Solscan's Creator label as evidence of either state.
- L1/L2 evidence: Solana mainnet `getAccountInfo` (jsonParsed) on 9p9VMkgTEVdAeohk1zEuepvwBYUkzjnovMwwazyxsSEZ, read 2026-12-09 08:45 UTC: mintAuthority null, freezeAuthority null, decimals 6, raw supply 100000000000000 (100,000,000 tokens).
- L1: supply is 100,000,000. No 1,000,000,000 figure may be introduced anywhere.
