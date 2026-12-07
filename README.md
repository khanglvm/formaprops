# FormaProps

**Watertight parametric hard-surface 3D props (`GLB`, `FBX`, `OBJ`, 3D-printable `STL`, and `Blender 5.2 LTS` `.blend`) built with strict manifold CAD (`WT=ok`, `0` non-manifold edges).**

**[Live Interactive 3D Showcase](https://khanglvm.github.io/formaprops/)** | **[Free MIT Starter Pack ($0 on Whop)](https://whop.com/khang-le/formaprops-free-starter-4-watertight-3d-cad-props-glb-fbx-stl-obj-mit/)** | **[Get All 16 Props on Whop ($29 one-time)](https://whop.com/khang-le/formaprops-pro-16-watertight-3d-props/)**

![FormaProps Blender 5.2 Cycles Showcase](renders/formaprops-showcase-2x2.jpg)

## What Is Included (Free MIT Starter Kit)

The `starter/` folder ships **4 complete commercial-use MIT props** (`GLB`, `FBX`, `OBJ`, watertight `STL`, `.forma` CAD source, and `.svg` orthographic blueprint):

- `01-tactical-crate` - Armored supply crate (`2,108 tris`, `62.6 KB GLB`, `1.08m x 0.65m x 0.48m`)
- `05-fusion-cell` - Octagonal fusion power cell (`5,502 tris`, `165.0 KB GLB`, `0.74m x 0.64m x 0.97m`)
- `09-jersey-barrier` - Reinforced tactical barricade (`600 tris`, `23.1 KB GLB`, `1.94m x 0.68m x 0.98m`)
- `13-comms-beacon` - Tactical telemetry beacon (`3,164 tris`, `77.9 KB GLB`, `0.94m x 0.94m x 1.41m`)

## Quick Usage

- **Three.js / R3F / Godot / Unity**: Import `starter/<prop>/<prop>.glb` directly (metric scale, origin at base center `Z=0`, zero external textures needed).
- **Unreal Engine 5**: Import `starter/<prop>/<prop>.fbx`.
- **3D Printing (FDM / SLA)**: Import `starter/<prop>/<prop>.stl` (guaranteed watertight manifold, zero non-manifold edges).
- **Parametric Editing**: Modify `starter/<prop>/<prop>.forma` and recompile in ~40ms with `npx -y forma-3d eval --strict --out out.glb <file>.forma`.

## FormaProps Pro ($29 One-Time)

Unlocks all **16 modular hard-surface props** across 4 families (Storage & Logistics, Power & Engineering, Outpost Architecture, Hardware & Mechanical) in `GLB`, `FBX`, `OBJ`, `STL`, `Blender 5.2 .blend`, `.forma` CAD sources, and `.svg` blueprints with a 10-seat commercial license.

**Bundle and Save $28:** Get **FormaProps Pro + TerraKit Pro + StudioLume Pro** together in the [3D Creator Studio Bundle ($59 one-time on Whop)](https://whop.com/khang-le/3d-creator-studio-bundle-studiolume-terrakit-formaprops/).
