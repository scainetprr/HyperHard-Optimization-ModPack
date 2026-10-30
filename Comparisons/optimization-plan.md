## Optimization Plan for Hydra Studio Opti‑Modpack (v1.2.5)

1. **Update render settings**
   - Set `renderDistance` and `simulationDistance` to **6** in `options.txt` (already applied).
   - Ensure `entityShadows` is **false** (already set).
   - Keep `clouds` **false** and `particles` at minimal.
2. **Core performance mods** (must stay enabled):
   - `Sodium`, `Lithium`, `C2ME`, `Alternate‑Current`, `ImmediatelyFast`, `ModernFix`, `FastQuit`, `Krypton`, `EntityCulling`, `MoreCulling`, `CullLeaves`, `LY Clumps`.
3. **Optional mods** – move to `optional/` directory and **do not load by default**:
   - `Iris` (shaders)
   - `Nvidium` (NVIDIA ray‑tracing)
   - `Voice Chat`
   - `Shoulder‑Surfing Reloaded`
   - `Litematica`
   - `MiniHUD`
   - `Tweakeroo`
   - `ViaFabric` (optional for older servers)
   - `Nvidium` also requires an NVIDIA GPU – add warning in `README.md`.
4. **Configuration cleanup**
   - Remove duplicate `iris.properties` and stray `reeses_sodium_options.json` from overrides (they are not used by default).
   - Ensure `sodium-options.json` matches the performance‑focused values (already present).
   - Delete the `_opcional` directory from the final .mrpack; users can install those mods manually if desired.
5. **Version bump**
   - Increment version to **1.2.5** in `modrinth.index.json` (`version_id` and `name`).
   - Update `modlist.txt` to reflect the final core list.
6. **Testing**
   - Launch the pack locally with the new `.mrpack` and verify no startup errors (already confirmed).
   - Measure FPS in an empty world; target ≥ 560 FPS.
   - If FPS target not met, consider disabling `fastershadowmapper` (already optional) and review any remaining heavy mods.
7. **Publish**
   - Commit changes, push to GitHub (force‑push to sync history).
   - Upload the new `.mrpack` to Modrinth via API (see below).
   - Update the Modrinth project description with the new version and a note about the optional mod warnings.
8. **Documentation**
   - Add a `CORE_MODS.md` file listing required mods.
   - Add an `OPTIONAL_MODS.md` file with install instructions and GPU requirements.
   - Update `README.md` with the new performance goals and installation steps.
