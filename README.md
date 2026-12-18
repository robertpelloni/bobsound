# bobsound

**bobsound — the audio category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/miniaudio | mackron/miniaudio | 877ea4a7c2601c7b0f2a44e83dfac42e6470fea6 |
| libs/portaudio | PortAudio/portaudio | 628552cae0e9fefc3d035cc86ad93fa7574928cf |
| libs/libsndfile | libsndfile/libsndfile | 9d22c2a71d06a2d23c6c2e1bf55a4b806368f25a |
| libs/sox | https://git.code.sf.net/p/sox/code | f3094754a7c2a7e55c35621d20fa9945736e72df |
| libs/opus | xiph/opus | 4e56a2e244036a11f341c2b72739f4840ee91f88 |
| libs/omniaudio | robertpelloni/omniaudio | 809314d74ff4454e8c2d7045a3c99951b3396c8e |

SoX has no GitHub home; pinned at its canonical SourceForge git. omniaudio is the in-house line (Dec 16 split).
