> [Research notes](Research) · Audio, fonts and rendering
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Does reducing mastered audio volume fix Riff Racer BPM detection?

Investigated November 13, 2026. Original-file inspection plus a controlled test
of modern upstream Essentia; no installed game, original file, cache or server
data was changed. This adds no matching-source or reconstructed-byte credit.

## Conclusion

The anecdotal workaround is possible, but its stated explanation is not
established. High digital sample levels and heavy dynamic compression/clipping
are different things. Reducing gain preserves the waveform's relative dynamics
and existing distortion. It cannot restore drum transients lost to mastering.
The inspected upstream beat-tracking path normalizes its onset-strength input,
so simple attenuation mostly cancels out. Tests below found no meaningful tempo
repair from attenuation, including on a deliberately hard-clipped example.

Riff Racer has amplitude-sensitive preprocessing: its original volume analysis
uses a fixed RMS threshold and trims the raw signal's end before invoking the
rhythm extractor. Gain changes can therefore change the analyzed material even
if the beat tracker is largely gain-invariant. This is a concrete mechanism to
test, not proof that it caused the quoted player's result. Re-exporting can also
change sample rate, channel selection, lossy encoding, metadata or cache identity.

## Original provenance and checked IL

Reference: configured DepotDownloader originals, depot 351991, build 1687655,
manifest 8951408038967536554. Game.exe is 8,635,392 bytes, SHA256
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.

The local recovery project was consulted, especially FLAC-ANALYSIS-RATE.md.
Existing IL survey/decompiler output helped interpret methods. For this note,
PE sections were independently read from the unmodified depot EXE; every listed
full method body was rehashed and compared with the preserved original inventory.
The targeted instruction constants/calls below were checked directly in those
original bytes. Survey offsets include the 12-byte fat method header.

| Original method | Metadata token | RVA | Full preserved body bytes |
| --- | --- | --- | ---: |
| gaAudioAnalysis.analyse | 0x06000EC9 | 0x2C7C74 | 960 |
| gaAudioAnalysis.analyse_volume | 0x06000EB2 | 0x2C566C | 2888 |
| gaAudioAnalysis.analyse_rhythm_2013 | 0x06000EAF | 0x2C5124 | 1352 |
| gaAudioAnalysis.adjustBpm | 0x06000EC6 | 0x2C1450 | 488 |
| gaAudioAnalysis.normaliseBeatVols | 0x06000EBE | 0x2BE440 | 320 |

Complete body SHA256 values, in the table's order:

```text
42f5dfa719f2202fa83cc0f7e248028d4205547aed6473292b198a26fc4177a0
06824618e9af3b2fe58718dd24921935e1ebcfc779c569407444b98ab026fc42
13de58e38cdfd00def9bb7f6c9548c05dbe1939678e761e6b7fb1397235413fc
c2fd77bcf026aeef29eea8133c1227dee27f7c16b83379d8f7099cc3571e3396
33e0db38c9dda274064676fa5949208fdb0555013fcb92715bb4c53b6f5a622f
```

Verified original behavior:

- `analyse` copies the input samples into a vector, calls volume analysis at
  body +0xCC, rhythm analysis at +0x125, then adjustBpm at +0x17C. This is not
  evidence of a standalone peak-normalization pass on the incoming PCM.
- `analyse_volume` body +0x3D1 loads 10.0, then -5.0 and calls Pow. At +0x3EE
  it calls Sqrt. The resulting RMS threshold is approximately 0.00316228,
  equivalent to -50 dB relative to sample amplitude 1. Frame RMS determines
  first/last above-threshold activity; end time is stored at object +168.
  The later vector erase (call at body +0x58F) removes raw samples after that
  end, before the rhythm call. Lowering gain can move the threshold crossings.
- `analyse_rhythm_2013` requests `degara`, minTempo 80 and maxTempo 208. The
  min/max integer instructions are directly verified at body +0x46/+0x61.
- `adjustBpm` recomputes tempo from the first/last beat when possible, compares
  to 100 at body +0x86, and doubles a lower value (+0x9A..+0x9F), inserting
  intermediate beats. Therefore raw tracker BPM and saved game BPM can differ.
- `normaliseBeatVols` subtracts the minimum beat transient volume and divides
  by its range when positive, then clamps to [0,1]. It operates on beat-volume
  records; it does not prove PCM is normalized before rhythm extraction.

These are inspected semantics, not new buildable reconstruction of these methods.
The exact native Essentia implementation/version embedded in this EXE has not
been established as identical to the modern source or tested package below.

## Upstream algorithm and audio-editing evidence

The public [BeatTrackerDegara implementation](https://github.com/MTG/essentia/blob/master/src/algorithms/rhythm/beattrackerdegara.cpp)
uses complex spectral differences, then
[TempoTapDegara](https://github.com/MTG/essentia/blob/master/src/algorithms/rhythm/tempotapdegara.cpp)
normalizes onset strengths by their maximum. In ideal linear arithmetic, a
positive constant gain scales the former and cancels in the latter. Floating
point, thresholds and ambiguous decisions mean exact invariance is not promised.
This upstream evidence is not itself a verification of the game's native code.

[Audacity Amplify](https://manual.audacityteam.org/man/amplify.html) applies gain,
whereas its [Compressor](https://manual.audacityteam.org/man/compressor.html)
changes dynamic range. [Clip Fix](https://manual.audacityteam.org/man/clip_fix.html)
attempts interpolation of lost clipped samples; mere attenuation is not that
repair. A heavily compressed mix can obscure rhythmic cues, but reducing its
overall level does not undo that mix/mastering treatment.

## Controlled upstream tests

An isolated development-container venv used PyPI Essentia
`2.1b6.dev1438` and NumPy `2.5.4`. The binding reports `2.1-beta6-dev`.
Each run created a fresh RhythmExtractor2013 with method degara, minTempo 80,
maxTempo 208. Input was mono float32 at 44,100 Hz. File inputs were decoded
once for each experiment; all variants reused the same decoded segment with
only scalar gain. No re-encoding, metadata edits or rate changes were involved.

Inputs: a deterministic 36-second synthetic 120 BPM kick/hat/tone signal; its
hard-clipped counterpart (`clip(6*x,-0.98,0.98)`); and 36-second segments starting
at 10 seconds from two bundled MP3s. These are not the user's problematic metal
file and do not test every genre or mastering style.

| Input | Unattenuated BPM | Beat count | Largest tick change with exact-dB attenuation |
| --- | ---: | ---: | ---: |
| Synthetic 120 BPM | 119.997597 | 71 | 0 |
| Same input, hard-clipped | 119.990150 | 71 | 0 |
| Bundled 17sjwbbsrv | 130.027420 | 77 | 0 |
| Bundled 2dtfp983bd | 125.589973 | 60 | 0.011610 seconds |

Five gain variants (1, 1/2, 1/4, 1/8, 1/32), 20 total runs, produced identical
beat-timestamp arrays within each input. Six levels (0, -3, -6, -12, -18, -30 dB),
24 total runs, retained beat counts. Three inputs retained exact timestamps;
the fourth had a maximum 11.61 ms shift and maximum BPM difference
0.0000152588. These small changes demonstrate why strict gain invariance should
not be claimed for arbitrary floating-point scaling. None was a tempo repair.
Attenuation also preserved each input's peak/RMS ratio; clipping reduced that
ratio from 18.8369 dB to 6.7078 dB and subsequent attenuation did not restore it.

Bundled MP3 input SHA256 values:

```text
17sjwbbsrv.mp3 ae7cfff28494bcc950d33a1364d03da32a0793e51c6d0c1a2f72fb8188759ff0
2dtfp983bd.mp3 869533e58bcb419fa17d19a6be3dbd401823b8205b6ea5d30a31717265a0f390
```

Local ignored evidence: `build/loudness-claim/`, containing original-il-checks,
results, probe scripts, install log and SHA256SUMS. No audio is distributed.
Results hashes: power-of-two `1e21e2644de29b13f19450fd85b695c3b86ac77aacf008ac0ac63b1b39000de0`;
exact-dB `0f72f917ae87204849332011d4b905126810d53ced52ed137a1c1666b41d5963`.
Probe script hashes: power-of-two
`b19a83bce0d0e0afc6d13a420fcff88ad9bc3221d941d17ab67b06e558d1133a`;
exact-dB `eaf900d29dca0c0c2a723d6d4698f12e771a763ecf1003be74b73bd60b8e8e43`.

## What would settle a reported song failure

Test a genuinely failing file through the original game pipeline using the same
decoded mono channel and 44.1-kHz lossless format at 0, -6 and -12 dB, retaining
the source and generating genuinely fresh analyses. Hold filenames/metadata,
cache policy, converter, bit depth, sample count and sample rate under explicit
control. Compare raw tracker BPM/ticks, pre-rhythm trim points, final adjusted
BPM, beat volumes, saved stars and track timing independently. Capture input PCM
peak/RMS and clipping runs; reducing a playback volume slider is not a file edit.

The previously verified high-rate FLAC analysis-rate bug is a particular
confound: an editor export to 44.1 kHz can fix that bug while being mistaken for
a loudness fix. Cache identity changes and re-encoding are other hypotheses,
not demonstrated causes in this anecdote. Repeated lossy re-exports should not
be prescribed as a reliable algorithmic fix. No automatic gain patch is
justified by the current evidence alone.
