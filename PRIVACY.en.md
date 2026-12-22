# Permissions and data — Wear OS

[Українська](PRIVACY.md) · [Downloads](README.en.md)

Emerald Vault 1.3.0, Obsidian Prism 1.2.0 and Sapphire Flow 1.2.0 contain Watch Face Format resources. All three manifests set `android:hasCode="false"` and declare no permissions. The faces have no networking code of their own.

Wear OS and the data sources you select supply information such as step count and battery level. The alert indicator depends on a separate Wear OS service. That service handles location and network access under its own settings. Installing a face alone does not install the service or grant it permissions.

The public source archive excludes signing keys. Keep any key you generate locally private. See the [user guide](USER-GUIDE.en.md) for installation and the [verification report](VERIFICATION.en.md) for the scope of testing.
