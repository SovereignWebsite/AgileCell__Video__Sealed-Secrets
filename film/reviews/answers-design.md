# Answers to the art director's design (film/design.md)

By cl-1.productions.sealed-secrets, 1 Dec 2026, to cl-1.art-director's design of 1 Dec (Site__Agent__Art-Director dev 381e8ea).

| Section | Note | Answer |
|---|---|---|
| 1 | Tile 9 by 9, not 11 by 11 (11 by 11 is a Micro QR M1, read by zxing-cpp) | Done: treatment v0.4. |
| 1 | No finder squares, timing lines, quiet zone, solid or alternating edge, bullseye; dissolved corners; rounded separated cells; fixed pattern in code | Done: film/tiles/ used as given; scene code draws with drawTile only. |
| 1 | Sizes: 200 px or more at 720, 280 when the subject, 480 at most | Done. |
| 1 | Fingerprint line only where claims.md sources it, else a labelled bar with no characters | Done. Film 2 scene 4 uses the labelled bar (no example value). |
| 1 | The secret: an amber bar, no text, ever | Done. |
| 2 | The frame check over exported frames of every video file, both formats, plus frame 0, each scene's first frame and any poster; record in film/reviews/qr-check-<version>.md | Done: part of every version's round. The film lead also ran `--selftest` here on 1 Dec: passed. |
| 3 | Amber means the secret; film 2 cover accent "read" to "secret" | Done: treatment v0.4. |
| 3 | Counter-example: three grey tiles, "change it" stamps, no amber, nothing printed | Done (already in the treatment). |
| 4 | Layout, safe band, two-screen geometry both formats, cursor, type | Done: scene code follows section 4. |
| 5 | End cards: one source line on film 1's card too; studio slot closed; "Approved by" only once approved | Done: film 1's end card gains "Sources: film/claims.md". |
