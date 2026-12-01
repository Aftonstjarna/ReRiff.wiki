> [Home](Home) · Research

# Audio analysis and M4A: confirmed findings and open questions

This page describes research, not restored playback or a replacement analyser.
Stable 1.4.0 does not support M4A playback, correct half-time tempo estimates,
or add a sixth difficulty star.

## M4A removal

Comparison of a supplied older executable with the current unmodified Windows
reference found an M4A decoder class and dispatch branch in the old executable
that are absent from the current one. Both retain picker text mentioning M4A;
showing an extension in the picker therefore does not establish decoding support.
The old path parses an MP4 container and supplies decoded PCM to analysis.
Restoring a picker filter alone cannot restore this missing path.

The cause of removal is unknown. In the [Steam discussion](https://steamcommunity.com/app/351990/discussions/0/133259956006487151/),
FOAM acknowledged the problem on March 22, 2017 and said it was working on an
update. The licensing explanation in later comments is player speculation,
not a verified developer explanation.

A replacement must preserve sample counts, timing, memory ownership and worker
cleanup. Matching old generated courses requires comparing decoded audio and
analysis outputs, not merely getting sound to play.

## Tempo and sections

Live development traces for Master of Puppets and ROUTE 666 already returned
roughly 105 and 102 BPM at the rhythm analyser's output. Those observations do
not establish a later game-side divide-by-two operation. Tempo correction work
is paused; there is no shipped high-BPM or difficulty override.

FOAM's [2016 interview](https://mcvuk.com/development-news/the-develop-post-mortem-riff-racer/)
describes detecting musical sections and shaping courses around changes and
“moments”, with genre-dependent driving behavior. This points research toward
section boundaries, feature processing and course-generation rules. It does
not prove FOAM modified Essentia's algorithm implementations or that the game
assigns semantic labels such as verse and chorus.

Upstream [Essentia SBic](https://essentia.upf.edu/reference/std_SBic.html) segments
feature sequences. It is a comparison candidate, not a confirmed Riff Racer
component. Establishing modifications requires identifying the embedded
historical version and distinguishing upstream code, parameter choices, custom
processing and downstream course generation.

## Leaderboard compatibility

Stable links cached song IDs using identical source-file hashes. Remasters and
original masters are not automatically equivalent. Matching titles or BPM is
insufficient evidence of identical courses. Course-fingerprint aliasing remains
an unreleased experiment and must not be presented as available in stable.
