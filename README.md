Xiaomi POCO M6 Plus 5G (breeze) — Local Manifest

Unofficial local manifest for building Android custom ROMs for the Xiaomi POCO M6 Plus 5G (breeze), maintained by Elli.

Device Information

- Device: POCO M6 Plus 5G
- Codename: breeze
- Maintainer: Elli
- Build Type: Unofficial

Repository Sources

Component| Repository
Device Tree| "device_xiaomi_breeze" (https://github.com/Elli07dev/device_xiaomi_breeze)
Kernel Tree| "device_xiaomi_breeze-kernel" (https://github.com/Elli07dev/device_xiaomi_breeze-kernel)
Vendor Tree| "vendor_xiaomi_breeze" (https://github.com/Elli07dev/vendor_xiaomi_breeze)

Manifest Contents

The "breeze.xml" manifest includes:

- Device tree
- Kernel repository
- Vendor blobs
- Xiaomi hardware HALs

No Wanderer Development remote or signing-key repository is included.

Setup Instructions

1. Initialize ROM Source

repo init -u <ROM_MANIFEST_URL> -b <ROM_BRANCH> --git-lfs

2. Clone Local Manifest

git clone https://github.com/Elli07dev/breeze-local-manifests.git .repo/local_manifests

3. Sync Sources

repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

4. Start Build

source build/envsetup.sh
lunch <ROM_TARGET>_breeze-<BUILD_VARIANT>
m bacon -j$(nproc --all)

Maintainer

Elli

Telegram: "@Elli_07dev" (https://t.me/Elli_07dev)

---

This is an unofficial device-specific local manifest. Repository branches and ROM compatibility should be verified before building.
