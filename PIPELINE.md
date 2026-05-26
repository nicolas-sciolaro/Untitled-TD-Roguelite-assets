# TD Game — Blender Asset Pipeline

## Unity Project
`C:\Users\nibrc\My project`  
Unity 6 (6000.0.3.7f1) · URP · Windows Standalone 64-bit

## Assets to Build
| Category    | Assets |
|-------------|--------|
| Buildings   | Turret, SpikeTrap, Wall |
| Enemies     | BasicEnemy, RangedEnemy, RusherEnemy, SwarmEnemy, TankEnemy |
| Projectiles | Arrow |
| Player      | (TBD) |
| Environment | (TBD) |

## Folder Structure
```
Source/      → .blend source files (by category)
Export/      → .fbx files ready to drop into Unity
Textures/    → texture source files (PSD / PNG)
Reference/   → concept art, reference images
```

## Art Style: Cyberpunk / Neon
- **Base geometry:** near-black / dark gray, hard-surface angular shapes
- **Neon accents:** cyan `#00FFFF`, magenta `#FF00FF`, electric green `#00FF88`, hot orange `#FF6600`, purple `#9900FF`
- **Unity materials:** URP Lit shader — dark Albedo + Emission channel enabled + Bloom post-process
- **Blender preview:** Principled BSDF with Emission socket for viewport feedback
- **Textures:** minimal — flat albedo + emission map, or pure material slots (no UVs required for simple geo)

## Blender Export Settings (FBX → Unity)
- **Units:** Metric, Scale 1.0
- **Apply transforms** before export (Ctrl+A → All Transforms)
- **Format:** FBX Binary
- **Axis:** Forward = -Z Forward, Up = Y Up  
  *(or use the Blender FBX exporter's "Unity" preset)*
- **Smoothing:** Face or Edge (NOT Normals)
- **Armatures:** include only when mesh has a rig

## Unity Import Destination
`Assets/_Game/Art/Models/` (create this folder in Unity)  
Prefabs live in `Assets/_Game/Art/Prefabs/` — drag the imported mesh in.

## Naming Convention
`[Category]_[AssetName]_[Variant].fbx`  
Examples: `Building_Turret_Base.fbx`, `Enemy_BasicEnemy.fbx`
