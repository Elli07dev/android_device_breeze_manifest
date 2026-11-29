# Xiaomi Redmi 13 5G / POCO M6 Plus 5G (`breeze`) Local Manifest

Unofficial local manifest for custom ROM development on Xiaomi Redmi 13 5G / POCO M6 Plus 5G (`breeze`), maintained by **Elli**.

---

## 📂 Manifest Contents (`breeze.xml`)

| Path | Repository | Revision | Purpose |
| :--- | :--- | :--- | :--- |
| `device/xiaomi/breeze` | `device_xiaomi_breeze` | `lineage-23.2` | Core device tree |
| `device/xiaomi/breeze-kernel` | `device_xiaomi_breeze-kernel` | `lineage-23.2` | Kernel source/tree (check repository contents to confirm whether it builds from source or uses prebuilt images) |
| `vendor/xiaomi/breeze` | `vendor_xiaomi_breeze` | `lineage-23.2` | Proprietary vendor blobs |
| `hardware/xiaomi` | `LineageOS/android_hardware_xiaomi` | `lineage-24.0` | Hardware HALs |
| `vendor/keys` | `android_signing_keys` | `main` | Generic Android release signing keys & certificates (original Wanderer source) |

*Note: MIUI Camera (`vendor/xiaomi/breeze-camera`) is not included.*

---

## 🚀 Setup Instructions

### 1. Initialize Source Tree

Initialize your target ROM manifest:

```bash
repo init -u <manifest_url> -b <branch> --git-lfs
```

### 2. Clone Local Manifest

Clone this repository directly into `.repo/local_manifests`:

```bash
git clone https://github.com/Elli07dev/android_local_manifests.git .repo/local_manifests
```

### 3. Sync Source Tree

Synchronize the ROM repositories and local manifests:

```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### 4. Build

Initialize the build environment and start the build:

```bash
source build/envsetup.sh
lunch <target>_breeze-<build_variant>
m bacon -j$(nproc --all)
```
