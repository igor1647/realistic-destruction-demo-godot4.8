# Realistic Destruction — Tech Demo (Godot 4.8 .NET + Jolt 3D)

### 👉 [Download Windows x64 Demo (Latest Release)](https://github.com/igor1647/realistic-destruction-demo-godot4.8/releases/latest)

A playable structural destruction tech demo built on **Godot 4.8 Mono (C#)** and **Jolt Physics 3D**, inspired by *Red Faction: Guerrilla* and *Battlefield: Bad Company 2*.

Buildings are not pre-baked animations: every structure runs a real-time load-bearing graph (compression, shear, tension, bending, and weight redistribution) combined with dynamic mesh fracturing, heavy vehicle ramming, fragile fixtures, and a custom GPU volumetric dust simulation.

## Key Features
- **Real-time structural solver:** Support connectivity, load redistribution, overhangs, cables/rebar, and internal stress fracturing of falling sections.
- **Scale & performance:** 40 active destructible buildings + 257 background buildings in Český Krumlov, dynamic debris budgeting, LOD, and rubble baking.
- **Fragile fixtures & small arms:** Glass shatters on impact; wooden doors, shutters, and balconies splinter into physical pieces; rifle rounds and hand grenades chip plaster and blow out openings without collapsing thick masonry walls.
- **Drivable 28-ton tank:** Drive through buildings with real mass physics, fire 125mm shells, and cut aerodynamic wakes through dust clouds.
- **GPU volumetric dust:** Custom 3D compute shader (`RenderingDevice`) + raymarching volumetric dust driven by collapse mass and blasts.
- **6 playable levels:** Český Krumlov, Harbour Port (with cable-stayed quay crane), U Slunce House (293 modules with interior), U Slunce Row (4-house stress test, 1,172 modules), Physics Testing Range, and Legacy v0.13 House.

## Controls
- **1–6:** Tools (`1` Remove, `2` Hammer, `3` RPG, `4` Push, `5` Rifle, `6` Hand Grenade)
- **WASD / V / Space:** Walk / Fly toggle / Jump
- **C:** Enter / Exit Tank (`WASD` drive, `Shift` ram/boost, `V` gunner sight, `LMB / Space` fire)
- **G:** Structural load heatmap
- **F1:** Diagnostics & FPS stats · **R:** Reset level · **Esc:** Pause menu & **RU / EN** language switch

## Requirements & Launch
- Windows 10/11 (64-bit), DirectX 12 GPU.
- Download `RealisticDestructionDemo-Windows-x64.zip` from [Releases](https://github.com/igor1647/realistic-destruction-demo-godot4.8/releases/latest), extract it, and run `RealisticDestructionDemo.exe` (self-contained, no .NET install required).

---

# Realistic Destruction — технодемка разрушений (RU)

Играбельная технодемка физически обоснованного разрушения зданий на **Godot 4.8 (C#)** и **Jolt 3D**, вдохновлённая *Red Faction: Guerrilla* и *Battlefield: Bad Company 2*.

### Что внутри
- **6 уровней:** Чешский Крумлов (40 разрушаемых зданий + 257 фоновых), Порт с краном на тросах, детальный 293-модульный дом *U Slunce*, квартал из 4 домов *U Slunce* (1 172 модуля), Полигон физики и ранний дом v0.13.
- **Арсенал и танк:** кувалда, РПГ, автомат, осколочная граната и управляемый 28-тонный танк с 125-мм пушкой и тараном.
- **Хрупкие элементы и мелкий калибр:** окна бьются с пули, деревянные двери, ставни и балкончики раскалываются на щепки, а от автомата и гранат со стен сыплется побелка и остаются следы, не ломая толстую кирпичную кладку.
- **Объёмная GPU-пыль:** кастомный 3D compute-шейдер + реймарчинг, реагирующий на обрушения, взрывы и проезжающий танк.
- **Меню выбора уровней и переключение языка RU / EN** (в главном меню и по `Esc`).

### Управление
- `1–6` — инструменты (`5` автомат, `6` граната, `3` РПГ) · `C` — сесть/выйти из танка
- `WASD` — движение · `V` — полёт/ходьба · `G` — карта нагрузок · `F1` — статистика · `R` — сброс · `Esc` — пауза и смена языка

**Запуск:** скачайте `RealisticDestructionDemo-Windows-x64.zip` в разделе [Releases](https://github.com/igor1647/realistic-destruction-demo-godot4.8/releases/latest), распакуйте и запустите `RealisticDestructionDemo.exe` (Windows 10/11 x64, DirectX 12).

---

## License & Credits

**Tech Demo — All Rights Reserved.**  
You are free to download, play, share links to this demo, and record screenshots, videos, or streams. Commercial redistribution, resale, or extracting binaries/assets for use in other projects without permission is not allowed.

### Third-Party Attributions
- **Godot Engine** — licensed under the [MIT License](https://godotengine.org/license/).
- **Jolt Physics** — licensed under the [MIT License](https://github.com/jrouwe/JoltPhysics/blob/master/LICENSE).
- **Český Krumlov street & footprint layout** — map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL).
- **Terrain elevation data** — EU-DEM (Copernicus Land Monitoring Service).
