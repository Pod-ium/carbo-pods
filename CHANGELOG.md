# Changelog

Pods of carbo-pods (productivity). Until the split of the PicoPods tree their
history was kept in Pod-ium/PicoPods; the libraries' changes are in the
CHANGELOG of hydrogenium-pods.

## Unreleased

### Repository
- Moved here from Pod-ium/PicoPods, with the pods' scripted host tests. Built
  on the libraries of hydrogenium-pods (`picopods_import.cmake`).
- CI (G-host, G-fw, G-web) on pushes and pull requests; release workflow on
  tags `v*` and published releases.
- "Pod test build" workflow (`.github/workflows/pod-test.yml`,
  `tools/package_test.sh`): run by hand from the Actions tab on any branch to
  build the pods for a board and attach them to the `test` pre-release as
  `<pod>-test.uf2` (e.g. `podwriter-test.uf2`, `podfiles-test.uf2`), for
  flashing and testing on hardware. New `picopods_ref` input picks the
  hydrogenium-pods branch/tag/SHA to build the libraries from; empty keeps
  the default (same-named branch when it exists, else the `PICOPODS_REF`
  repository variable / `main`).

### Pods
- **Pod Tunes 1.0.0** (new, `pods/podtunes`, `podtunes.uf2`): an 8-bit music
  creator (chiptune tracker) modelled on the "Pixel Plains" web app — 4
  channels (LEAD, ARP, BASS, DRM), 8 patterns of 32 steps, a song order,
  square/triangle waves, keyboard note entry (Z..M, Q..U), mute/solo and
  per-channel volumes, tempo, JSON song export/import in the web app's format
  and WAV rendering to the SD card, on the terminal's PWM audio. The song
  autosaves to `/.podtunes/song.json`; the demo theme *PIXEL PLAINS ZONE*
  loads when there is none. Keys: Space play, Enter play from cursor, Tab
  track, `[` `]` patterns, Ctrl+E/I/W JSON and WAV, Esc menu; see
  `pods/podtunes/README.md`. Tested by `podtunes_script` and `podtunes_import`.
- Pod Files: the "Search failed" dialog shows the "refused: cmd …" line only
  when a command was actually refused, and always the last radio event.
- Pod Writer: **accent keys** for typing accented vowels (Italian and
  others). F10 (or Esc → Accent keys) turns them on and off; the choice is
  remembered. While on, `'` and `` ` `` are dead keys, as on the US
  International layout: `` ` `` then a vowel types à è ì ò ù (À È Ì Ò Ù),
  `'` then a vowel types á é í ó ú (Á É Í Ó Ú), and either key followed by
  Space types the plain character. The status bar shows `ACC`, and the
  pending key next to it.
- Pod Writer, Pod Files: `main()` ends with `return 0` (needed now that the
  host window renames it).

## PicoPods 1.0.0 (2026-10-24)

- **Pod Writer 3.0.0** (was PicoCalc Writer 3.0.0): `pods/podwriter`,
  `podwriter.uf2`, Wi-Fi host name `PodWriter`, ePub generator
  "Pod Writer". Data stays in `/.fwedit/`.
- **Pod Files 1.3.0** (was PicoCalc Files 1.2.11): `pods/podfiles`,
  `podfiles.uf2`. Work folder `/.podfiles/`; an existing
  `/.picocalc_files/` is renamed on first start.
