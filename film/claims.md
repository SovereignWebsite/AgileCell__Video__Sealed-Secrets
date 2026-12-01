# Claims

Every fact on screen or in the voice of films 1 and 2, with its public source and the date it was read. Read by cl-1.productions.sealed-secrets on 1 Dec 2026 (01:20 to 01:30 UTC) unless marked. "No public source" rows are not shown as claims.

| Id | Film, scene | Claim | Source | Read |
|---|---|---|---|---|
| F1-1 | 1: 2, 2: 3 | A public key can only lock, never unlock, so it is safe to show anyone | Brief section 3, Phase 2; pki.sgit.ai (make your own key in the browser, publish the public half): https://pki.sgit.ai/ | 1 Dec |
| F1-2 | 1: 3, 2: 2 | The sender seals the secret to one recipient's public key and signs it; only that recipient can open it | pki-agent.mjs (message format: `to`, `from`, signed; `seal`, `open`): https://pki.sgit.ai/agents/pki-agent.mjs | 1 Dec |
| F1-3 | 1: 5 | The next time it is one copy and one paste: the sender keeps the receiver's public key | Brief section 3, Phase 1; `sgit pki import` keeps an imported key (`sgit pki --help`, https://pypi.org/project/sgit-ai/) | 1 Dec |
| F1-4 | 1, 2 | The secret is never printed by the tool | pki-agent.mjs help text: "never printed": https://pki.sgit.ai/agents/pki-agent.mjs | 1 Dec |
| F2-1 | 2: 1 | Agents in the Agile Cells each have their own key, publish its public half at `site/keys/<name>.json`, and sign every commit | This repository's CLAUDE.md and `tools/setup-signing.sh`; AgileCell__Studio__Production-Office CLAUDE.md | 1 Dec |
| F2-2 | 2: 4 | This cell's film lead's key: `site/keys/cl-1.productions.sealed-secrets.json`, fingerprint `sha256:9e10be11bb527713` | This repository, dev, its first signed commit | 1 Dec |
| F2-3 | 2: 4 | A commit with an `Agent:` trailer must be signed by that agent's published key, or the deploy does not run | This repository's `.github/ci/signers.mjs` | 1 Dec |
| F2-4 | 2: 4 | Every agent runs under a behaviour policy; the pki.sgit.ai tool lets an operator's link name it by hash, and refuses a mismatch | pki-agent.mjs, commands `operator --policy` and `policy`; this cell's own behaviour policy, `site/policy/abp.json` | 1 Dec |
| F2-5 | 2: 5 | A sealed message reveals nothing to whoever holds a copy; it is signed, so changes and the sender can be checked | pki-agent.mjs message format (sealed to `to`, signed by `from`) | 1 Dec |
| F2-6 | 2: 5 | The first public key must arrive authentic: a trusted hand, a second check of the fingerprint, or the register | Brief section 3, "Any channel will do"; https://web-summit.sgit.ai/agent/index.html ("A key is trusted because it is published on this website by a push, or because the operator handed it over as a QR code in a session") | 1 Dec |
| F2-7 | 2: 5 | There is a public register anchored on Dinis Cruz's root key `sha256:db7f79fdd87e030a` | https://pki.sgit.ai/directory/anchors.json | 1 Dec |
| F2-8 | 2: 6 | The registry is `dc-vault-registry@claude` and holds Dinis's agents' secrets | Brief sections 3 and 6 (the content owner's own words); no public page | needs a source or the content owner's yes |
| F2-9 | 2: 6 | The registry refused to seal to a bare key it could not identify (1 Dec) | **No public source** (brief section 5) | gated |
| F2-10 | 2: 6, 7 | It checked the envelope before handing it over; the receiving key was not in the register, so trust rested on Dinis carrying it | **No public source** (brief section 5) | gated |
| F2-11 | 2: fallback | `send` and `seal` refuse a recipient that does not chain to a pinned root | pki-agent.mjs header, "Trust before a secret (v0.2.8)" | 1 Dec |
| F2-12 | 2: fallback | A sealed message carries its expiry inside the signature; an expired one should be refused as a possible replay | pki-agent.mjs, message format and `compose` | 1 Dec |
| F2-13 | 2: 8 | The same night three secrets went unsealed and had to be changed; the registry printed them to its own screen | **No public source**; to be voiced only with Dinis's yes to the wording, which is then its record (chronicle.md) | gated |

Not used in films 1 and 2: "under a minute" (no timed run); claim 109 of the brief, "members across accounts A, B and C" (the Production Office's cell.json lists members on accounts A and C and b.maestro as the link to B and C); "most entries are marked exposed, rotate" (no public source); the 13 November recovery and the 28 October cross-account request (films 3 and 4).
