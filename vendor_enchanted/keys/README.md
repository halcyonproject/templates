<!--
SPDX-FileCopyrightText: The LineageOS Project
SPDX-License-Identifier: Apache-2.0
-->

# Halcyon Build Signing Key Template

A template for generating and managing the private keys used to sign Halcyon, an AOSP-based custom Android ROM.

## Prerequisites

- A synced Halcyon source tree, referred to below as `$TOP`
- The contents of this template

## Setup

1. Copy the template into the vendor tree:

   ```bash
   mkdir -p "$TOP/vendor/enchanted/keys"
   cp -r /path/to/template/. "$TOP/vendor/enchanted/keys"
   ```

2. Generate the signing keys:

   ```bash
   cd "$TOP/vendor/enchanted/keys"
   ./keys.sh
   ```

3. Build as usual.

## Verification

The `check_keys.py` script verifies that every APK, APEX, and CAPEX file in the build output is signed with a key from this directory.

```bash
cd "$TOP/vendor/enchanted/keys"
./check_keys.py "$TOP/out/target/product/<device>"
```

Some targets are **expected** to be signed with a different vendor key, such as `com.android.apex.cts.shim.v1_prebuilt`. The following message is therefore expected:

```text
<TOP>/out/target/product/<device>/obj/ETC/com.android.apex.cts.shim.v1_prebuilt_intermediates/com.android.apex.cts.shim.apex is signed with an unknown key!
```

Investigate any other file reported by the script before releasing the build.

## Security

- **Never commit private keys to a public repository.**
- Keep an encrypted, offline backup of all keys.
- Restrict access to authorized release maintainers.
- Use the same keys for every release. Changing them breaks standard upgrades from earlier builds.

## Attribution

This template is derived from the build signing key template by [The LineageOS Project](https://github.com/LineageOS), licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). It has been modified for use with Halcyon.