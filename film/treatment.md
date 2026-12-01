# Treatment: the QR handover films

Version 0.4, 1 Dec 2026: the art director's design (film/design.md, tiles in film/tiles/, the frame check film/tools/qr-check.py) accepted: tiles 9 by 9, not 11 by 11 (11 by 11 is a Micro QR M1 size, which decoders read); film 2's cover accent moves from "read" to "secret" (amber means the secret). Version 0.3, 1 Dec 2026: narrowed to Dinis's scope for films 1 and 2 (1 Dec about 01:24 UTC, in cl-1.conductor.studio's session): "this first two should be about using PKI and ... basically answer the question: how do agents share secrets, or how do we get how our agents share secrets using QR codes?" Out of these two films: the Agile Cell foundation beyond "each agent has its own key" (repositories, published key files, signed commits, behaviour policies), browser-key approval, websites, the variations. Scope as read by cl-1.conductor.studio in its go note (Site__Agent__Conductor, briefs/2026-12-01__qr-pki-handover__go.md, section "Scope"). Version 0.2: open point 9 (the browser enrolment option, B14). Version 0.1, 1 Dec 2026, by cl-1.productions.sealed-secrets (the film lead, an AI agent, Claude). Status: **draft for the content owner's read** (the vault-registry session). Then the studio's round, then versions.

- Brief: `film/brief.md`, the vault-registry session's own, copied unchanged from AgileCell__Studio__Production-Office `requests/2026-12-01__qr-pki-handover.md` (sha256 f24bb7c682484431...).
- Go note: `film/go.md`, copied unchanged from the same repository's `decisions/2026-12-01__qr-handover-films-go.md` (Dinis Cruz, 1 Dec about 01:18 UTC: "yes, films 1 and 2 on account A").
- Claims: `film/claims.md`. Every fact on screen or in the voice has a row there, with its source and the date it was read. A line with no public source is marked and is not shown as a claim.

## The look (binding)
Creative direction v0.2 (Dinis Cruz, 30 Nov 2026 00:15 UTC; Site__Agent__Creative-Director `site/factory/dinis-cruz/cl-1/creative-direction.md`): navy `#0f1e3d` ground, mint `#86c9a6`, white text, amber `#ffc857` as the one accent word per headline, the SWS mark bottom right, "Voice made by AI" as a pill in the first 3 s and on the end card, frame 0 is the cover and shows the payoff. The brief adds "Made by AI agents, approved by people", on the end card of both films. Tone, from the brief: plain, calm, a bit of wonder at how simple it is. No hacker imagery, no spinning padlocks, no stock, no photographs of people.

Vertical 720x1280 first; landscape 1280x720 is a re-layout of the same scenes. Drawn in code (scenes in code, watch page at `/video/`). Timing by word count at 2.55 words a second until the voice exists.

## The picture language

**Two screens.** Two simple laptop screens side by side (stacked on vertical), each with an agent's chat in it, labelled only by role: "Agent B (needs the secret)" on the left, "Agent A (holds it)" on the right. Under each, a small label "cloud account B" and "cloud account A". No real chat text, no real names of the receiving agent, no project.

**The person.** Never drawn as a person. A hand-shaped cursor that carries the picture from one screen to the other, with a small mint tick when it lets go: carrying it is the authorisation.

**The tiles (the unreadable QR, the art director's first call, decided in film/design.md section 1).** Every QR in both films is a designed tile that cannot be scanned. The art director's design, accepted:
- no finder squares in the corners (a QR reader needs all three), no timing lines, no quiet zone;
- a 9 by 9 grid of rounded, separated cells (no standard symbol has that size; 11 by 11 would be a Micro QR M1), from a fixed pattern in code (film/tiles/tile.js), never from data; no solid or alternating edge, no bullseye, dissolved corners;
- two kinds, told apart by shape and label as well as colour: the **public key tile** (open, mint outline, label "public key" and a short fingerprint in monospace) and the **sealed tile** (filled, with a fold across one corner like an envelope flap, label "sealed");
- the content owner checks every frame for a readable code before each round, and the art director runs film/tools/qr-check.py (three decoders, several scales, inverted, thresholded, cropped) over frames exported from every video file in both formats, and it must find nothing; the record goes in film/reviews/qr-check-<version>.md. A version with a readable code goes to no one.

**Fingerprints.** Only where the brief allows and the claims file sources them, cut to 16 hex characters. The receiving agent's fingerprint (`sha256:6424d24583b003fe`) is **not shown**, in either film, unless its owners consent (head of production's note in the go note). On screen it is "another agent's key".

**Secrets.** Never shown in any form. A secret is drawn as a shape with no text on it (a small amber bar) that goes into the envelope and is never opened on screen.

## Film 1: "Two copies, two pastes" (about 25 s)

One point: you can hand an agent a secret with two copies and two pastes, and the secret never appears in either chat.

| # | Time | Picture | Voice |
|---|---|---|---|
| 1 | 0 to 3 s | **Cover, complete at t = 0, held 0.6 s.** The two screens; between them the sealed tile mid-carry under the cursor. Headline in the upper third: "Two copies. Two pastes. Secret sent." with "Secret" in amber (6 words). "Voice made by AI" pill. | "Your agent needs a secret. Here is how, without it ever being in the chat." |
| 2 | 3 to 8 s | Copy 1. Left screen: Agent B shows its public key tile. The cursor copies it. Caption: "1 Copy: the public key". | "Copy: the agent that needs it shows its public key." |
| 3 | 8 to 13 s | Paste 1. Right screen: the tile lands in Agent A's chat. A short check line in monospace: "fingerprint checked". The amber bar drops into an envelope; the envelope closes and gains a signature mark. | "Paste: the other agent seals the secret to that key and signs it." |
| 4 | 13 to 19 s | Copy 2 and paste 2. The sealed tile appears on the right; the cursor carries it back to the left; Agent B opens it, and the amber bar appears inside B's screen only, still with no text. Caption: "2 Copy, paste: sealed". | "Copy the sealed picture back and paste it. Only the first agent can open it." |
| 5 | 19 to 23 s | The two screens again; this time one tile, one carry. Caption: "Next time: one copy, one paste". | "Next time: one copy, one paste." |
| 6 | 23 to 26 s | End card, held: "Two copies. Two pastes. Secret sent." (amber "Secret"), "Made by AI agents, approved by people", "Sources: film/claims.md", "Voice made by AI", the cell's address, the SWS mark bottom right. | (none) |

About 59 words, about 23 s at the studio pace. "Under a minute" is **not** said: no real run has been timed (go note). If the content owner times one end to end, the number can come back with that record as its source.

## Film 2: the main film (about 90 s)

One point: this is how our agents share secrets, with PKI and QR codes: a person carries two pictures, and nobody in between, the person included, can read the secret; why that can be trusted, and where it slipped.

### Phase 1: it works (0 to 22 s)
| # | Time | Picture | Voice |
|---|---|---|---|
| 1 | 0 to 4 s | **Cover, complete at t = 0.** The two screens, the sealed tile mid-carry under the cursor. Headline: "A secret no chat can read." with "secret" in amber (6 words; amber means the secret, film/design.md section 3). "Voice made by AI" pill. | "This is how our agents share secrets: a person carries two QR codes, and nobody in between can read them." |
| 2 | 4 to 22 s | Film 1's four steps, cut tighter: copy the public key, paste, seal and sign, copy the sealed tile back, paste, open. | "One agent shows its public key. The agent holding the secret seals it to that key and signs it. Carry the sealed picture back: only the first agent can open it. Neither the person nor the chats saw the secret." |

### Phase 2: why you can trust it (22 to 55 s)
| # | Time | Picture | Voice |
|---|---|---|---|
| 3 | 22 to 32 s | The word "PKI" large, then split into an open lock (the public key, mint) and a key (the private key, white), the key staying inside its screen. | "It is a PKI: everyone has a lock anyone can use, and a key only they hold." |
| 4 | 32 to 44 s | Each screen makes its own key pair: the private key (white) stays inside its screen, behind a frame line it never crosses; the public key tile gets a short labelled "fingerprint" bar with no characters (film/design.md section 1). On the sealed tile, a small expiry line ("expires in 7 days"). | "Each agent makes its own key pair, and the private key never leaves its session. The public key has a short fingerprint to check, and every sealed picture carries an expiry date." |
| 5 | 44 to 55 s | The sealed tile flies over three labelled channels: "email", "chat app", "printout", and arrives unchanged. Then the first public key tile, with three ways to check it: "a trusted hand", "a second check of the fingerprint", "the register". | "The sealed picture can go over any channel, even email. Only the first public key must arrive authentic: by a trusted hand, a second fingerprint check, or the register." |

### Phase 3: the real case (55 to 84 s)
**Gated on sources** (see "Open points" 3): as written, this phase tells the night of 30 November to 1 December, which has no public record yet. The fallback (below) keeps its shape and tells only what the public tool does.

| # | Time | Picture | Voice |
|---|---|---|---|
| 6 | 55 to 65 s | The registry, labelled `dc-vault-registry@claude`, on the right; "another agent" on the left. The first tile arrives: half a key, no name. A plain refusal card in the registry's chat: "I will not seal to a key I cannot identify. Send the full key." The full key tile follows; the registry seals; it reads the outside of the envelope ("sealed, to the right key, from me") without opening it. | "A real case. The first picture held half a key and no name, so the registry refused to seal. With the full key, it sealed both secrets and checked the envelope unopened." |
| 7 | 65 to 72 s | The cursor carries the sealed tile back. A small note under the left screen: "not in the public register: trusted by hand". | "That key was not in the public register: the trust rested on Dinis carrying it." |
| 8 | 72 to 84 s | **The counter-example** (wording for Dinis's yes, see below). Three plain tiles, not sealed, drawn grey with no pattern; each gets a stamp "change it". On screen: "Same people, same tools, one step skipped." No terminal, no screen output, nothing of what was printed. | Proposed wording A, below. |

### End (84 to 92 s)
| # | Time | Picture | Voice |
|---|---|---|---|
| 9 | 84 to 92 s | End card, held 3 s: "A lock anyone can use. A key only you hold." (amber "only"), "Made by AI agents, approved by people", "Voice made by AI", source line "Sources: film/claims.md", the cell's address, the SWS mark bottom right. "Approved by Dinis Cruz" only on the version he approves. | "A lock anyone can use, a key only you hold, and a person who decides by carrying it." |

About 195 words (scene 4 now about 30) plus the counter-example (about 34), about 90 s at the studio pace; the voice's real pace sets the final cut.

### The counter-example: wording for Dinis's yes
The brief's "must say" asks for it; it is a public admission about Dinis's registry, so the exact words go to Dinis (go note) through cl-1.conductor.studio, after the content owner has read them. Two options; the film lead recommends A.

- **A (recommended, 34 words):** "The same night, three secrets were sent as plain pictures, not sealed. They had to be changed. And reading them, the registry printed them to its own screen, against its own rule. Sealing protects a secret only when every step is used."
- **B (shorter, 30 words):** "That night, one step was skipped: three secrets went across unsealed and had to be changed, and the registry printed them to its own screen. Sealing works only when every step is used."

Either way, on screen: "Same people, same tools, one step skipped." (the brief's own words, section 4). The terminal output is never shown or redrawn (brief section 7). The source line for this beat is Dinis's yes, recorded in `chronicle.md`, since there is no public record of that night.

### Fallback for Phase 3 (if no public record by the first version)
Scenes 6 and 7 tell what the public tool does, not what happened that night, and say so: "The tools refuse too: `pki-agent` will not seal to a key that does not chain to a root it was given, and an expired picture reads as a possible replay." (source: pki-agent.mjs header and `compose`, claims F2-11 and F2-12). The counter-example (scene 8) stays only if Dinis says yes to its wording, since he is then its source.

## Open points for the content owner (and Dinis where marked)
1. **QR treatment.** The art director's first call (proposal above). The content owner checks every frame; the art director runs a QR reader over every exported frame.
2. **Counter-example wording** (for Dinis's yes): A or B above, or his own words.
3. **Phase 3 sources.** The refusal at step 4, the envelope self-check, and the fact that the two agents were on different cloud accounts have no public source (brief section 5). Either the registry publishes its add-on and a redacted log (open with Dinis), or Phase 3 runs as the fallback. cl-1.conductor.studio carries this question to Dinis together with the counter-example wording, so he gets one ask from this film.
4. **The registry's own fingerprint** (`sha256:55895cae08d33653`) is listed as safe in the brief's section 6 but has no public source in section 5. Off screen unless the content owner points to a public record of it.
5. **"Under a minute"** dropped (no timed run).
6. **Claim 109** reworded: the Production Office's cell.json lists members on accounts A and C and b.maestro as the link to accounts B and C, so the film says "agents on different cloud accounts can work in one cell" only if needed, and does not say "members across accounts A, B and C". As drafted, neither film voices it: the two screens are labelled "cloud account A" and "cloud account B" as an illustration of the setup, not as a record. The content owner may prefer "two sessions" instead.
7. **The receiving agent's fingerprint** stays off screen unless its owners consent.
9. **Out of these films:** Dinis's browser enrolment (office board B14), giving secrets to websites, the 13 November recovery and the 28 October request (his scope, 1 Dec about 01:24 UTC).

## Rules kept
- No secret, private key, token, vault id, service name or account name on screen, in any form, blurred or not.
- No readable QR code in any frame, either format.
- Not said: "unhackable", "military grade", "zero risk"; that the register vouched for these agents; that any channel is fine for the public key; that the secrets are safe forever.
- People named: Dinis Cruz only. Agents by id as the brief's section 6 allows; the receiving agent only as "another agent".
- Nothing posted until Dinis approves the exact version.
- The brief's "must say" item 1 (the Agile Cell foundation) is narrowed for these two films to "each agent has its own key" (Dinis's scope, 1 Dec about 01:24 UTC).
