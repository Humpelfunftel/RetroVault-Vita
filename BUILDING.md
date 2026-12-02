# Building RetroVaultBeta 1.10

This small GitHub repository initially contains the project page and guides, not the full application checkout. Open Releases and download the explicitly attached **RetroVaultBeta-1.10-source.zip** for the complete corresponding source matching the VPK. GitHub's automatic source ZIP/tarball of this documentation repository is not a substitute.

Extract the archive and enter its `RetroVaultVita` directory. Follow that source tree's root README and `docs/DS-BUILD-1.04.md`. They describe VitaSDK, dependencies, the bundled core builds, the modified DSVita helper, retained Rust/Cargo sources, and the pinned TLS inputs. Device plugins and toolchain binaries are not supplied.

The general native sequence, after following the documented prerequisite setup, is:

```sh
export VITASDK="$HOME/vitasdk"
export PATH="$HOME/.cargo/bin:$VITASDK/bin:$PATH"
# Complete the additional DS toolchain/environment steps in the DS guide first.
bash tools/build_dsvita_helper.sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DRV_DS_HELPER="$PWD/build-ds/player_nds.self"
cmake --build build --parallel 4
python3 tools/verify_release.py build/RetroVault.vpk --require-ds
python3 tools/verify_online_release.py build/RetroVault.vpk
```

Host regression checks are documented in the source README:

```sh
cmake -S . -B build-host -DRV_HOST_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build-host --parallel 4
ctest --test-dir build-host --output-on-failure --parallel 3
```

Keep all upstream sources, local modifications, build/install scripts, source-specific metadata attribution, and applicable license notices with redistributed builds. Do not describe the entire VPK as MIT-only or commercially unrestricted. This page is an entry point, not a replacement for the complete source's build and licensing instructions.
