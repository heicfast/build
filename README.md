# build - chromium-configured FFmpeg security runtimes

CI (GitHub Actions, workflow
[`Build FFmpeg Security Runtimes`](.github/workflows/blank.yml)) that builds
**chromium's ffmpeg fork** (the exact `third_party/ffmpeg` that ships in
Chrome) with **chromium's exact published build configuration**, on glibc
2.41.

Artifacts per run (manual dispatch, sequential):

| Matrix job | Toolchain | Purpose |
| --- | --- | --- |
| `release` | clang, `-O2 -g` | fast PoC replay, gdb/heap inspection |
| `asan-ubsan` | clang, ASan + UBSan (+ signed-integer-overflow, float-cast-overflow) | memory-error PoC triage |
| `ubsan-strict` | clang, UBSan with `-fno-sanitize-recover=all` | hard-fail on undefined behavior |

Each artifact zip contains `bin/` (ffmpeg, ffprobe, videogen - the CLI PoC
drivers), `lib/` + `include/` (to build custom AVIO harnesses that mimic
Chrome's demuxer feeding), `build-info/` (exact revision in
`FFMPEG_COMMIT.txt`, generated `config.h`/`config_components.h`, parity proof
in `CHROMIUM_CONFIG_INFO.txt`, configure log), `src-snippets/`, `RUN_ENV.sh`
and `README_RUN.txt` (usage).

## How the configuration parity works

The chromium fork carries chromium's pregenerated published configs in
`chromium/config/<Chrome|Chromium>/linux/x64/`, and each `config.h` embeds the
exact configure command line chromium used to generate it. The workflow
replays that command line **verbatim** (dropping only `--optflags`/`--enable-lto`,
replaced by per-variant flags that do not change the component set), then
adds a minimal CLI harness (ffmpeg/ffprobe + file/pipe protocols + null
output) so PoCs can be replayed without altering the demux/parse/decode
component set chromium ships. A dedicated step diffs every `CONFIG_*`/`HAVE_*`
define against chromium's checked-in config and **fails the build** on any
component-set deviation beyond the documented harness whitelist.

## PoC replay

```bash
source ./RUN_ENV.sh
# seekable (local file)
./bin/ffmpeg -v trace -i poc.mp4 -f null -
# non-seekable (mirrors Chrome's streaming AVIO path, seekable=0)
cat poc.mp4 | ./bin/ffmpeg -v trace -i pipe:0 -f null -
```

## Pairing

- Static analysis: source mirror at https://github.com/heicfast/ffmpeg_chr
  (same revision; `build-info/FFMPEG_COMMIT.txt` is the ground truth).
- Final confirmation: full chromium ASan build (`is_asan=true`).

The archetype bug class this pipeline targets: chromium issue 481152738
(heap-buffer-overflow WRITE in `mov_read_sample_encryption_info` via crafted
MP4 CENC/SENC atoms, renderer-reachable with zero user interaction) - already
fixed upstream at the revisions built here.
