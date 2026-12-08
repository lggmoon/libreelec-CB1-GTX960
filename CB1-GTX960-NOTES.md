# LibreELEC × CB1 — GM206 (GTX 960) test fork

Fork of [CroqueMr/libreelec-CB1](https://github.com/CroqueMr/libreelec-CB1), branched at upstream `main`
`32f0568` (Kodi `22.0rc2-Piers`). Purpose: admit **GM206 / Maxwell 2nd gen** (GeForce GTX 950 / 960)
to the R580 stack so the CB1 Dolby Vision transport can be evaluated on 2015-era NVIDIA hardware.

## What changed

One functional change.

**`packages/graphics/nvidia/files/pci-r580-maxwell`** (new) — reviewed GM206 PCI IDs.

**`packages/graphics/nvidia/package.mk`** — `post_makeinstall_target` appends those IDs to the
generated `pci-branches` table. The table is otherwise produced by `generate-pci-map.py` from the
two pinned NVIDIA `supported-gpus.json` files, which no longer list Maxwell at all — that is why
`10DE:1401` was classified as an unsupported PCI ID and no module overlay was loaded.

Appended entries never override a device the generated table already classifies, so R620 and the
Pascal set are unchanged.

### Why GM206 and not GM204

| Part | NVDEC | HEVC Main10 decode | Admitted |
| --- | --- | --- | --- |
| GM206 (GTX 950 / 960) | 2nd gen | yes, 4:2:0 | yes |
| GM204 (GTX 960 Ti / 970 / 980) | 1st gen | no (8-bit only) | no |

Every DV (P5/P7/P8) and HDR10 source is 10-bit HEVC, so a GM204 would fall back to the CPU for all
relevant content. It is intentionally left out.

### Not changed, on purpose

- `nv_cb1_reset()` keeps the connector ceiling at 12 bpc. The DRM `max bpc` property is an upper
  bound, not a forced value, so the driver still selects what the mode and sink support. Flagged as a
  suspected Maxwell problem during design review, then rejected as speculative — verify from a log
  before patching it.
- No rendering, FEL, or pixel-pipeline code touched.

## What upstream CI does

`.github/workflows/cb1-source-checks.yml` runs on `ubuntu-latest` for every push and pull request.
It is a **source and unit-test gate, not an image build**:

- installs a long list of dev packages, then runs `.github/scripts/prepare-test-sources.sh`, which
  fetches and verifies the matched Kodi, FFmpeg, libplacebo and CB1 engine sources into `$RUNNER_TEMP`
- runs `tests/cb1` under `python3 -m unittest`, including the NVIDIA boot-selection test
  (`test_nvidia_selection.py`) and the driver-policy test
- compiles and runs the CB1 math, curve, tone-mapping and studio harnesses against `llvmpipe`
- checks the staging manifest with `scripts/cb1-stage.py --check`
- runs `git diff --check` for whitespace

Consequences for this fork:

- The workflow validates that the tree still compiles and that its tests pass. It does **not** produce
  an `.img.gz`, and a standard hosted runner (~14 GB disk) cannot: a LibreELEC `make image` needs
  roughly 40 GB and builds its own toolchain.
- `test_nvidia_selection.py` reads the generated table, not the appended file, so this change is not
  exercised by CI. Verify it on the target instead (below).

## Build

Host: Linux x86-64, non-root, ~40 GB free, 8+ cores recommended. A full `make image` builds the
toolchain, kernel, Kodi, FFmpeg, libplacebo and both NVIDIA payloads — expect hours on a fresh host.

```sh
git clone https://github.com/lggmoon/libreelec-CB1-GTX960.git
cd libreelec-CB1-GTX960

# Public secure-update inputs (required for an official-configuration build)
cp config/cb1-release/R2.0.0/cb1-update-root.pub     config/
cp config/cb1-release/R2.0.0/cb1-update-build.json   config/

python3 scripts/cb1-stage.py --check

PROJECT=Generic ARCH=x86_64 OFFICIAL=no \
CUSTOM_VERSION=CB1-GTX960 \
  make image
```

Outputs: `target/LibreELEC-*.img.gz` (fresh install) and `.tar` (manual update).

The separately licensed CB1 NScale bundle is not in the public source tree, so a source build has
Kodi Default and the open-source upscalers only. Everything Dolby Vision related is unaffected.

## Verify on the target

```sh
# 1. the boot table now classifies the card
grep '^1401 ' /usr/lib/nvidia-drivers/pci-branches

# 2. the early-boot selector picked R580 and loaded the overlay
grep -i nvidia /storage/.cache/log/nvidia-boot/early.log

# 3. R580 modules actually loaded
lsmod | grep -E 'nvidia(_drm|_modeset)?\s'
dmesg | grep -iE 'nvrm|nvidia-drm'

# 4. the CB1 connector properties exist on the HDMI connector
modetest -c | grep -E 'NV_HDMI_VSIF_METADATA|max bpc|dithering mode'
```

If step 1 shows `1401 r580` but step 3 is empty, the gap is in NVKMS/RM for GM20x rather than in
driver selection. That is the one unknown this fork cannot resolve without hardware.

## Full FEL and other caveats

- CB1 upstream classifies the whole NVIDIA path as experimental / not recommended.
- GTX 960 has 1024 CUDA cores. Expect Dolby Vision **Reference** to be the practical circuit;
  **Master Reference** (exact source-domain arithmetic plus dedicated FEL filters) is unmeasured.
- Upstream states the Pascal HDMI packet path is software-qualified only, with physical output
  unverified. This fork inherits that and extends it to an equally unverified family.
