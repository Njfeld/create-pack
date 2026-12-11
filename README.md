# Create 1.21.1

A light Create modpack for Minecraft Java 1.21.1 on NeoForge 21.1.268, tuned for modest laptops.

This repository holds only packwiz metadata: download links and hashes from Modrinth. It contains no mod files.

## Use with Prism Launcher

1. Make a Minecraft 1.21.1 instance with NeoForge 21.1.268.
2. Put packwiz-installer-bootstrap.jar in the instance's minecraft folder.
3. Set the instance pre-launch command to:

   `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Njfeld/create-pack/main/pack.toml`

Every launch then checks this repository and brings the mods up to date.

## Contents

- Create 6.0.10 and 31 light Create add-ons, including Steam 'n' Rails (1.21.1 port)
- Xaero's Minimap
- Performance: Sodium 0.6.13 (pinned), Sodium Extra, ModernFix, FerriteCore, EntityCulling, ImmediatelyFast, Dynamic FPS
- JEI recipe viewer

All mods are downloaded from Modrinth and belong to their authors.
