> [Recovery operations](Project-memory) · Developer

# Decomp progress log

Rolling snapshot of the three recovery tiers from
`Aftonstjarna/RiffRacerDecomp` (`decomp`) ledgers. Rows are appended by an
unattended job; the tiers are distinct and are never summed. Bytes denote
the whole-file fraction, then the `.text` fraction.

| Snapshot (UTC) | decomp HEAD | certified funcs | certified bytes | asm spans | asm bytes | behavior units |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2026-12-01T18:41Z | `1464a04` (+45) | 105 | 5,374 (0.06223% / 0.09913%) | 812 | 179,851 (2.08272% / 3.31712%) | 392 |
| 2026-12-02T00:41Z | `1464a04` (+45) | 105 | 5,374 (0.06223% / 0.09913%) | 812 | 179,851 (2.08272% / 3.31712%) | 392 |
| 2026-12-02T06:41Z | `a4e91f3` (+50) | 106 | 5,417 (0.06273% / 0.09993%) | 816 | 180,250 (2.08734% / 3.32448%) | 392 |
| 2026-12-02T12:41Z | `1845d9a` (+54) | 106 | 5,417 (0.06273% / 0.09993%) | 824 | 181,445 (2.10118% / 3.34653%) | 392 |
| 2026-12-02T18:41Z | `bb6025e` (+62) | 108 | 5,522 (0.06395% / 0.10186%) | 832 | 182,395 (2.11218% / 3.36405%) | 392 |
| 2026-12-03T00:41Z | `fc29c70` (+7) | 111 | 5,817 (0.06736% / 0.10730%) | 844 | 183,768 (2.12808% / 3.38938%) | 392 |
| 2026-12-03T06:41Z | `b414ef6` (+10) | 111 | 5,817 (0.06736% / 0.10730%) | 846 | 184,089 (2.13180% / 3.39530%) | 402 |
| 2026-12-03T12:41Z | `80ebfed` (+18) | 111 | 5,817 (0.06736% / 0.10730%) | 846 | 184,089 (2.13180% / 3.39530%) | 410 |
