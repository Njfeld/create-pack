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

- Create 6.0.10 and 37 light Create add-ons, FallingTree (break one log with an axe and the whole tree falls; sneak to break a single log), including Steam 'n' Rails (1.21.1 port), Create: LazyTick (less lag), Create: Ballast, Escalated, Vibrant Vaults, Oxidized and Trimmed
- Create Aeronautics 1.3.3 (airships, planes, cars; bundles Simulated and Offroad), Sable 2.0.6 (physics), Create: Walking Steel 2.0.0 (mechanical walking legs), Aero Ship Buoyancy 1.4.0 (ships float on water), Sable: Floaters 1.0.1 (float blocks for ships), Create Deep Seas 3.4.8 beta (submarines and boat parts) and Create: Aeroworks 1.5.0 (extra aircraft parts)
- Xaero's Minimap
- Performance: Sodium 0.8.13 (pinned; Sable needs 0.8.12 or newer, and 0.8.14 or newer refuses Sable's bundled Veil), Sodium Extra 0.9.5 (pinned), ModernFix, FerriteCore, EntityCulling, ImmediatelyFast, Dynamic FPS
- JEI recipe viewer
- WorldEdit 7.3.8 (select two corners and clear or fill an area; water-clearing and building commands)

All mods are downloaded from Modrinth and belong to their authors.
