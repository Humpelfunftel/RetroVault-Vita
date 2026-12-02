# Build the DS-inclusive RetroVault 1.04 preview

The source archive includes the complete modified DSVita 0.9.4 backend, all nine pinned submodule trees, Cargo.lock, dependency licenses and vendored Rust crates in `third_party/dsvita/`. The app/backend source is editable; no downloaded upstream emulator binary is used. Git metadata, build caches, SDK binaries, device plugins, ROMs and BIOS files are intentionally excluded.

## Toolchain prerequisites

Install the normal RetroVault C++/VitaSDK dependencies described in the root README first. This build used VitaSDK channel 2026.08, GCC 15.2.0, Rust `nightly-2025-09-28` with rust-src, cargo-vita 0.2.2, LLVM/Clang/LLD 21.1.8, libclang 18 for bindgen, CMake, Make, Python 3, pkg-config and the host OpenSSL development package. Toolchain installation requires network access. It does not require building a custom Rust compiler.

```bash
export VITASDK="$HOME/vitasdk"
export PATH="$HOME/.cargo/bin:$VITASDK/bin:$PATH"
rustup toolchain install nightly-2025-09-28 --component rust-src
cargo +nightly-2025-09-28 install cargo-vita --version 0.2.2 --locked

# On an Ubuntu system with the official LLVM 21 package repository configured:
sudo apt-get install clang-21 llvm-21 lld-21 clang-format-21 \
  libclang-18-dev libssl-dev pkg-config cmake make python3
# Ensure `clang-format` resolves to clang-format-21 in your PATH.

# Additional target SDK packages used by the DS build:
vdpm pacman -- --sync --needed --noconfirm \
  imgui libmathneon openssl-1.1.1 SceShaccCgExt taihen
```

Use the appropriate LLVM package instructions for your host OS; these commands do not add an LLVM repository for you. The native build uses the pinned VitaGL source, not the SDK's VitaGL binary as a replacement. SDK dependencies may also install headers/libraries for vitaGL and vitaShaRK. These are desktop build prerequisites, distinct from the shader-compiler/plugin setup on an actual Vita.

## Build the helper, then the combined VPK

From the extracted `RetroVaultVita` source directory:

```bash
export VITASDK="$HOME/vitasdk"
export PATH="$HOME/.cargo/bin:$VITASDK/bin:$PATH"
export LIBCLANG_PATH=/usr/lib/llvm-18/lib

DS_JOBS=4 DS_BUILD_TIMEOUT=1800 tools/build_dsvita_helper.sh

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DRV_DS_HELPER="$PWD/build-ds/player_nds.self"
cmake --build build --parallel 2
python3 tools/verify_release.py build/RetroVault.vpk
```

The DS script builds the official intermediate upstream VPK, then extracts **only its `eboot.bin`** as `build-ds/player_nds.self`. Do not install or distribute that intermediate VPK as another bubble. CMake includes the helper alongside RetroVault's own `eboot.bin`, `player_snes.self` and `player_gba.self`; the final package retains RetroVault's original shell artwork and `RETROVLT1` identity.

The script accepts `DS_SRC`, `DS_HELPER_OUT`, `BUILD_LOG_DIR`, `DS_JOBS` and `DS_BUILD_TIMEOUT` overrides. Jobs are bounded to 1–16 and the build has a finite timeout. Its default `DS_SRC` is the delivered `third_party/dsvita` tree. `DS_PROFILE` defaults to `release`. Explicit ARM bare-metal link targeting prevents a host Linux interpreter from leaking into the intermediate ELF. The VitaGL version fallback records its pinned revision when `.git` is absent.

Without `RV_DS_HELPER`, CMake builds the original five playable console types and keeps DS browsing-only. Do not use a provisional helper left over from an earlier build: finish the source build and verify its SCE header/checksum first.

## Source provenance and checks

`third_party/dsvita/PINNED-SUBMODULES.txt` records the exact upstream pins. `RETROVAULT_SOURCE.md` describes local changes and the packaged helper's hash. The Cargo directory-source configuration retains the locked Rust dependencies. Toolchain/SDK installation is not an offline operation, and this source package is not a portable preconfigured SDK image.

Published Cargo packages are retained with their original checksums, including upstream test fixtures and pregenerated foreign-platform support files. These are not locally built RetroVault/VitaSDK artifacts or device plugins. The pinned Rust standard-library support-crate versions are retained alongside the app dependencies. Installed target SDK package versions are recorded in `DS-SDK-PACKAGES-1.04.txt`.

The following tests run production helpers without emulating a commercial game:

```bash
cmake -S . -B build-host -DRV_HOST_TESTS=ON
cmake --build build-host --parallel 2
ctest --test-dir build-host --output-on-failure
python3 tools/test_ds_sram.py
python3 tools/test_ds_result.py --sanitizers on
python3 tools/test_legal_notice.py
rustc +nightly-2025-09-28 --edition=2021 --test \
  third_party/dsvita/src/retro_layout.rs -o build-host/ds-layout-test
build-host/ds-layout-test
rustc +nightly-2025-09-28 --edition=2021 --test \
  third_party/dsvita/src/retro_launch.rs -o build-host/ds-launch-test
build-host/ds-launch-test
```

The separate actual screen-matrix/inverse-mapping harness is reproducible with `cargo +nightly-2025-09-28 test --locked --manifest-path tools/ds-layout-harness/Cargo.toml`.

Host preview tests additionally need Cairo/FreeType development packages and Python Pillow. Native compilation, host test success and source dependency resolution are not proof of DS gameplay compatibility, speed, native crash recovery or correct installation of device prerequisites. Use the device checklist in `UPGRADE-1.04.md` before treating this preview as stable.

Read the GPL-3.0 backend license, the original core licenses, SDK dependency notices and root THIRD_PARTY_NOTICES.md before redistribution. Separate executables are an architectural choice, not a blanket licensing certification. The source archive accompanies this binary release; preserve corresponding source, attribution and build information in downstream releases.
