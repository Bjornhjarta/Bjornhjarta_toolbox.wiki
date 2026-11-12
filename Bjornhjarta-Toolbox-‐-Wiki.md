<html>
<body>
<!--StartFragment--><h1><span>Welcome to Bjornhjarta – Enshrouded ToolBox</span></h1><blockquote><p><strong><span>Forged for builders. Built for explorers. Created for the Enshrouded community.</span></strong></p></blockquote><p><strong><span>Bjornhjarta – Enshrouded ToolBox</span></strong><span> is a community-driven Windows desktop companion for </span><em><span>Enshrouded</span></em><span>. Its goal is to bring building design, mod management, exploration tools, dedicated-server administration, and community resources together in one application.</span></p><p><strong><span>Project status:</span></strong><span> Active development</span><br><strong><span>Latest development preview:</span></strong><span> v0.12.0</span><br><strong><span>Target platform:</span></strong><span> Windows 10/11</span></p><blockquote><p><strong><span>Important:</span></strong><span> This Wiki describes both current development work and the long-term vision. Planned features are not available yet. Preview features may be incomplete or change before release.</span></p></blockquote><div><hr></div><h2><span>⚒️ What Is Bjornhjarta?</span></h2><p><span>Bjornhjarta is more than a blueprint editor. It is being developed as an all-in-one toolkit for builders, modders, explorers, server administrators, and community members.</span></p><p><span>Instead of relying on multiple applications, the goal is to provide one unified environment for everything related to building, managing, and exploring Enshrouded.</span></p><h2><span>🏰 Main Features &amp; Modules</span></h2>
Module | Description | Status
-- | -- | --
Dashboard | Centralized access to all tools, game status, and project information. | Early implementation
Blueprint Forge | Advanced 2D and 3D construction editors with blueprint management and building tools. | Development preview
Image-to-Blueprint | Generate editable building suggestions from floor plans and reference images. | Experimental
Placeables & Model Asset Library | Building elements, furniture, decorations, and locally imported 3D models. | Early implementation
EML Mod Manager | Manage Enshrouded Mod Loader for both the game client and dedicated server. | Development preview
Creative Tools | Advanced construction utilities, area selection, and building management. | Planned
Item Vault | Searchable database of items, equipment, building materials, and resources. | Planned
World Explorer | Interactive world map, points of interest, resources, and navigation. | Planned
Loadouts | Character builds, weapons, armor, and skill configurations. | Planned
Dedicated Server Manager | Server configuration, monitoring, maintenance, backups, and administration. | Planned
Community Hub | Share blueprints, resources, guides, and community creations. | Planned

<h2><span>🔨 Blueprint Forge</span></h2><p><span>Blueprint Forge is the building-design module at the heart of Bjornhjarta.</span></p><p><span>Its development focuses on:</span></p><ul><li><p><strong><span>2D Editor:</span></strong><span> Top-down construction planning, grid snapping, selection, and group editing.</span></p></li><li><p><strong><span>3D Editor:</span></strong><span> Interactive placement, model previews, camera navigation, and grid-based building.</span></p></li><li><p><strong><span>Advanced editing:</span></strong><span> Multi-selection, drag-and-drop positioning, copying, pasting, and undo/redo.</span></p></li><li><p><strong><span>Placeables Library:</span></strong><span> Foundations, walls, roofs, stairs, doors, furniture, magic chests, lighting, storage, and decorations.</span></p></li><li><p><strong><span>Image-to-Blueprint:</span></strong><span> Experimental reconstruction of building layouts from reference images.</span></p></li><li><p><strong><span>Model Asset Library:</span></strong><span> Local GLB model imports and associations with blueprint elements.</span></p></li><li><p><strong><span>Building measurements:</span></strong><span> Grid-based dimensions, positioning, and construction planning.</span></p></li></ul><p><span>The long-term goal is to let players design entire castles, villages, houses, fortresses, and complex structures using authentic Enshrouded building pieces and materials.</span></p><p><strong><span>Please note:</span></strong><span> Accurate reconstruction from a single photograph is not yet available. Game Type IDs, building dimensions, and original material support require verified data.</span></p><h2><span>🧩 Enshrouded Mod Loader Integration</span></h2><p><span>Bjornhjarta uses </span><strong><span>Enshrouded Mod Loader (EML)</span></strong><span> as its selected mod-loading framework.</span></p><p><span>The EML Manager is designed around separate profiles for:</span></p><ul><li><p><span>Enshrouded Game Client</span></p></li><li><p><span>Enshrouded Dedicated Server</span></p></li></ul><p><span>Development includes installation detection, mod-folder scanning, manifest validation, configuration management, backups, and EML command-line integration.</span></p><p><span>Advanced mod installation, dependency management, compatibility checks, and mod profiles are planned for future versions.</span></p><h2><span>🚀 Getting Started</span></h2><p><span>Bjornhjarta is currently under active development and is not yet a finished, fully tested release.</span></p><ol start="1"><li><p><span>Visit the </span><a href="https://github.com/Bjornhjarta/Bjornhjarta_toolbox"><span>GitHub repository</span></a><span>.</span></p></li><li><p><span>Check for available development source packages, documentation, or future releases.</span></p></li><li><p><span>Install the </span><strong><span>.NET 10 SDK</span></strong><span> if building from source.</span></p></li><li><p><span>Open PowerShell inside the extracted project directory.</span></p></li><li><p><span>Build and launch the application:</span></p></li></ol><pre><code><span>dotnet restore .\Bjornhjarta.sln
dotnet build .\Bjornhjarta.sln
dotnet run --project .\src\Bjornhjarta.Desktop\Bjornhjarta.Desktop.csproj</span></code></pre><p><strong><span>Warning:</span></strong><span> Development previews are intended for testing. Always back up your blueprints, game files, configuration files, and dedicated-server data before performing operations that modify files.</span></p><h2><span>🛠️ Development Roadmap</span></h2><p><span>Current and upcoming priorities include:</span></p><ol start="1"><li><p><span>Improving Image-to-Blueprint recognition, scaling, and editing.</span></p></li><li><p><span>Expanding the Placeables Library with verified building-piece data.</span></p></li><li><p><span>Improving the 3D Editor with authentic Enshrouded models and materials.</span></p></li><li><p><span>Stabilizing EML Client and Dedicated Server integration.</span></p></li><li><p><span>Expanding mod installation and management capabilities.</span></p></li><li><p><span>Developing Creative Tools, Item Vault, World Explorer, and Loadouts.</span></p></li><li><p><span>Building dedicated-server administration and community-sharing systems.</span></p></li></ol><p><strong><span>Target public release:</span></strong><span> November 30, 2026, at 19:00 (UTC+01:00), subject to development and testing.</span></p><h2><span>🤝 Community &amp; Contributions</span></h2><p><span>Bjornhjarta is a community-focused project. Feedback, suggestions, bug reports, and contributions are welcome.</span></p><p><strong><span>Useful links:</span></strong></p><ul><li><p><a href="https://github.com/Bjornhjarta/Bjornhjarta_toolbox"><span>GitHub Repository</span></a></p></li><li><p><a href="https://github.com/Bjornhjarta/Bjornhjarta_toolbox/issues"><span>Bug Reports &amp; Feature Requests</span></a></p></li><li><p><a href="https://github.com/Bjornhjarta/Bjornhjarta_toolbox#readme"><span>Complete Feature Overview &amp; Product Vision</span></a></p></li></ul><p><span>When reporting an issue, please include the application version, Windows version, reproduction steps, and relevant errors or screenshots.</span></p><h2><span>🛡️ Credits &amp; Disclaimer</span></h2><p><span>Bjornhjarta – Enshrouded ToolBox is inspired by </span><strong><span>Embervale Toolkit</span></strong><span>, created by </span><strong><span>@grannymaster69</span></strong><span>.</span></p><p><span>This is an unofficial community project and is not developed, endorsed, or affiliated with Keen Games.</span></p><p><em><span>Enshrouded</span></em><span> and its original game assets belong to their respective rights holders. Original game assets are not bundled with Bjornhjarta.</span></p><div><hr></div><h3><span>BJORNHJARTA — THE BERSERKER FORGE</span></h3><p><em><span>One toolbox. Endless possibilities.</span></em></p><!--EndFragment-->
</body>
</html># Welcome to Bjornhjarta – Enshrouded ToolBox

> **Forged for builders. Built for explorers. Created for the Enshrouded community.**

**Bjornhjarta – Enshrouded ToolBox** is a community-driven Windows desktop companion for *Enshrouded*. Its goal is to bring building design, mod management, exploration tools, dedicated-server administration, and community resources together in one application.

**Project status:** Active development  
**Latest development preview:** v0.12.0  
**Target platform:** Windows 10/11

> **Important:** This Wiki describes both current development work and the long-term vision. Planned features are not available yet. Preview features may be incomplete or change before release.

---

## ⚒️ What Is Bjornhjarta?

Bjornhjarta is more than a blueprint editor. It is being developed as an all-in-one toolkit for builders, modders, explorers, server administrators, and community members.

Instead of relying on multiple applications, the goal is to provide one unified environment for everything related to building, managing, and exploring Enshrouded.

## 🏰 Main Features & Modules

| Module | Description | Status |
|---|---|---|
| **Dashboard** | Centralized access to all tools, game status, and project information. | Early implementation |
| **Blueprint Forge** | Advanced 2D and 3D construction editors with blueprint management and building tools. | Development preview |
| **Image-to-Blueprint** | Generate editable building suggestions from floor plans and reference images. | Experimental |
| **Placeables & Model Asset Library** | Building elements, furniture, decorations, and locally imported 3D models. | Early implementation |
| **EML Mod Manager** | Manage Enshrouded Mod Loader for both the game client and dedicated server. | Development preview |
| **Creative Tools** | Advanced construction utilities, area selection, and building management. | Planned |
| **Item Vault** | Searchable database of items, equipment, building materials, and resources. | Planned |
| **World Explorer** | Interactive world map, points of interest, resources, and navigation. | Planned |
| **Loadouts** | Character builds, weapons, armor, and skill configurations. | Planned |
| **Dedicated Server Manager** | Server configuration, monitoring, maintenance, backups, and administration. | Planned |
| **Community Hub** | Share blueprints, resources, guides, and community creations. | Planned |

## 🔨 Blueprint Forge

Blueprint Forge is the building-design module at the heart of Bjornhjarta.

Its development focuses on:

- **2D Editor:** Top-down construction planning, grid snapping, selection, and group editing.
- **3D Editor:** Interactive placement, model previews, camera navigation, and grid-based building.
- **Advanced editing:** Multi-selection, drag-and-drop positioning, copying, pasting, and undo/redo.
- **Placeables Library:** Foundations, walls, roofs, stairs, doors, furniture, magic chests, lighting, storage, and decorations.
- **Image-to-Blueprint:** Experimental reconstruction of building layouts from reference images.
- **Model Asset Library:** Local GLB model imports and associations with blueprint elements.
- **Building measurements:** Grid-based dimensions, positioning, and construction planning.

The long-term goal is to let players design entire castles, villages, houses, fortresses, and complex structures using authentic Enshrouded building pieces and materials.

**Please note:** Accurate reconstruction from a single photograph is not yet available. Game Type IDs, building dimensions, and original material support require verified data.

## 🧩 Enshrouded Mod Loader Integration

Bjornhjarta uses **Enshrouded Mod Loader (EML)** as its selected mod-loading framework.

The EML Manager is designed around separate profiles for:

- Enshrouded Game Client
- Enshrouded Dedicated Server

Development includes installation detection, mod-folder scanning, manifest validation, configuration management, backups, and EML command-line integration.

Advanced mod installation, dependency management, compatibility checks, and mod profiles are planned for future versions.

## 🚀 Getting Started

Bjornhjarta is currently under active development and is not yet a finished, fully tested release.

1. Visit the [[GitHub repository](https://github.com/Bjornhjarta/Bjornhjarta_toolbox)](https://github.com/Bjornhjarta/Bjornhjarta_toolbox).
2. Check for available development source packages, documentation, or future releases.
3. Install the **.NET 10 SDK** if building from source.
4. Open PowerShell inside the extracted project directory.
5. Build and launch the application:

```powershell
dotnet restore .\Bjornhjarta.sln
dotnet build .\Bjornhjarta.sln
dotnet run --project .\src\Bjornhjarta.Desktop\Bjornhjarta.Desktop.csproj
```

**Warning:** Development previews are intended for testing. Always back up your blueprints, game files, configuration files, and dedicated-server data before performing operations that modify files.

## 🛠️ Development Roadmap

Current and upcoming priorities include:

1. Improving Image-to-Blueprint recognition, scaling, and editing.
2. Expanding the Placeables Library with verified building-piece data.
3. Improving the 3D Editor with authentic Enshrouded models and materials.
4. Stabilizing EML Client and Dedicated Server integration.
5. Expanding mod installation and management capabilities.
6. Developing Creative Tools, Item Vault, World Explorer, and Loadouts.
7. Building dedicated-server administration and community-sharing systems.

**Target public release:** November 30, 2026, at 19:00 (UTC+01:00), subject to development and testing.

## 🤝 Community & Contributions

Bjornhjarta is a community-focused project. Feedback, suggestions, bug reports, and contributions are welcome.

**Useful links:**

- [[GitHub Repository](https://github.com/Bjornhjarta/Bjornhjarta_toolbox)](https://github.com/Bjornhjarta/Bjornhjarta_toolbox)
- [[Bug Reports & Feature Requests](https://github.com/Bjornhjarta/Bjornhjarta_toolbox/issues)](https://github.com/Bjornhjarta/Bjornhjarta_toolbox/issues)
- [[Complete Feature Overview & Product Vision](https://github.com/Bjornhjarta/Bjornhjarta_toolbox#readme)](https://github.com/Bjornhjarta/Bjornhjarta_toolbox#readme)

When reporting an issue, please include the application version, Windows version, reproduction steps, and relevant errors or screenshots.

## 🛡️ Credits & Disclaimer

Bjornhjarta – Enshrouded ToolBox is inspired by **Embervale Toolkit**, created by **@grannymaster69**.

This is an unofficial community project and is not developed, endorsed, or affiliated with Keen Games.

*Enshrouded* and its original game assets belong to their respective rights holders. Original game assets are not bundled with Bjornhjarta.

---

### BJORNHJARTA — THE BERSERKER FORGE

*One toolbox. Endless possibilities.*