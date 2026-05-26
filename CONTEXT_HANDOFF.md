# Session Context Handoff

## What we're building
Tower Defense Roguelite game. Two Claude instances are working in parallel:
- **This instance** — Blender assets + minor Unity code additions
- **Other instance** — Unity project code/logic

---

## Unity Project
**Path:** `C:\Users\nibrc\My project`
**Engine:** Unity 6 (6000.0.3.7f1), URP, Windows Standalone 64-bit, C# .NET Standard 2.1

### Assembly structure (from CLAUDE.md)
```
TDR.Core      → GameManager, GameStateMachine, EventBus, GameConfigData, RunManager
TDR.Combat    → IDamageable, Health, WeaponData, MeleeWeapon, RangedWeapon, Projectile, WeaponHolder
TDR.Player    → PlayerController, PlayerMotor, PlayerInputHandler, ThirdPersonCamera, PlayerStats
TDR.Enemy     → EnemyController, EnemySpawner, WaveManager, WaveConfig, EnemyData
TDR.Building  → BuildingGrid, BuildingPlacer, BuildingGhost, PlacedBuilding, Turret
TDR.Roguelite → RunManager, UpgradeManager, UpgradeData, MetaProgressionManager, SaveData
TDR.UI        → HUDController, BuildMenuUI, UpgradeSelectionUI, GameOverUI
```

### Prefabs (Assets/_Game/Art/Prefabs/)
- Building: Turret, SpikeTrap, Wall
- Enemies: BasicEnemy, RangedEnemy, RusherEnemy, SwarmEnemy, TankEnemy
- Projectiles: Arrow

### Current art state
Placeholder solid-color materials only (DarkBlue, Green, Purple, Yellow). No 3D meshes yet.
**Assets/_Game/Art/Models/ does not exist yet** — needs to be created when importing FBX files.

---

## Blender Asset Work (this session)
**Asset source path:** `C:\Dev\TDGameAssets` (working directory for this Claude instance)

### Folder structure
```
Source/      → .blend source files
  Buildings/ → Turret_Sentinel.blend, Turret_Spire.blend
Export/      → .fbx files (not yet exported)
Textures/    → texture source files
Reference/   → concept art
```

### Art style: Cyberpunk / Neon
- Dark/near-black base geometry (`#0a0a0f`)
- Neon emissive accents: **cyan** `#00FFFF` for basic turret, **magenta** `#FF00FF` for sniper
- Hard-surface, angular/geometric shapes. Low-to-mid poly.
- Unity materials: URP Lit, dark Albedo + Emission channel + Bloom post-process

### Assets created so far

#### Turret_Sentinel.blend — CURRENT IMPLEMENTATION TURRET
`C:\Dev\TDGameAssets\Source\Buildings\Turret_Sentinel.blend`
- Low-profile twin-barrel design, CYAN neon
- Hexagonal base plate with raised inner platform + cyan ring trim
- Stepped octagonal body with two cyan horizontal vent bands
- U-shaped gun yoke with cyan pivot pin
- Twin barrels: base block → shaft → muzzle flare, 2 cyan cooling rings each, cyan muzzle tips
- Sensor details: front eye slit, top node, side antenna nubs, armour panel with edge line
- Materials: `Sentinel_Dark` (metallic dark blue-black), `Sentinel_Cyan` (emission 1.5, color #00D9FF)
- **Status:** Refined, saved. Not yet exported to FBX or wired into Unity prefab.

#### Turret_Spire.blend — FUTURE SNIPER TOWER
`C:\Dev\TDGameAssets\Source\Buildings\Turret_Spire.blend`
- Tall angular tower, single barrel, MAGENTA neon
- Square stepped base, tall tower with 4 corner glow strips, octagonal rotating head
- **Status:** Prototype saved. Not refined yet.

---

## Unity code change made this session
**File:** `Assets/_Game/Scripts/Building/Turret.cs`
**Change:** Added barrel blowback animation on fire. Minimal — only this file was touched.

Specifically added:
1. `using System.Collections;` at the top
2. `private Vector3 _barrelOriginLocalPos;` field
3. In `Start()`: caches `barrelPivot.localPosition`
4. In `Fire()`: calls `StartCoroutine(BlowbackRoutine())`
5. New `BlowbackRoutine()` coroutine: kicks barrel back 0.12u over 50ms, returns over 120ms

**Still needs:** `barrelPivot` slot on the Turret prefab wired to the barrel assembly child transform in Unity Editor.

---

## Blender MCP Setup
- Add-on: ahujasid/blender-mcp v1.2, installed at `C:\Users\nibrc\AppData\Roaming\Blender Foundation\Blender\5.1\scripts\addons\addon.py`
- Port: 9876
- MCP config: `C:\Dev\TDGameAssets\.mcp.json` → `uvx blender-mcp`
- **Note:** Blender MCP server does NOT auto-start on reboot. Must re-enable add-on in Blender Preferences → Add-ons → Blender MCP, then start server from N-panel in 3D Viewport.

---

## Next steps (not yet done)
- [ ] Export Turret_Sentinel as FBX to `Export/Buildings/Building_Turret_Base.fbx`
- [ ] Import FBX into Unity under `Assets/_Game/Art/Models/`
- [ ] Wire mesh into existing `Turret.prefab`, assign URP materials with emission
- [ ] Enable Bloom in URP Volume post-process
- [ ] Build remaining assets: enemies, SpikeTrap, Wall, Arrow projectile
