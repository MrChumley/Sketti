# Sketti - a Kopernicus planet, with its moon Isicium
Sketti planet and its moon Isicium (v0.1.0-alpha) for Kerbal Space Program 1.12.x
REQUIRES Kopernicus and ModuleManager!

By MrChumley.

Sketti Github: https://github.com/MrChumley/Sketti

Sketti is the lost noodle moon from the old Kronkus `SkettiBack` branch, rebuilt as its own
planet on the Asclepius 1.12 layout.

**This is an alpha pre-release for testing.** Please report anything odd.

INCLUDES:
1 Planet
*Sketti

1 Moon
*Isicium

## Sketti
- Orbits the Sun at 59,000,000 km, between Kronkus (50.05 Gm) and Jool (68.77 Gm)
- Radius 220 km, 0.65 g, 22 km oxygen atmosphere with Asclepius's dramatic pressure curve:
  thick (~110 kPa) down in the valleys, thinning sharply above 2-4 km
- Hazy cherry-red atmosphere colours
- Big, smooth, domed noodle mountains (heightmap 0 to 6,800 m) with only gentle 120 m noise
- Rings on a single Kronkus-style ring node: inner ring from 1.45 to 2.35 Sketti radii
  (yellow inside through orange to red-orange), a wide clean gap from 2.35 to 2.95 radii,
  and an outer cherry-red ring from 2.95 to 3.35 radii
- Biomes: Down In It, Up Above It
- Expanded science definitions (`SkettiSci.cfg`)

## Isicium
Isicium, the meatball moon, is Kruel from Asclepius with a dirt brownish-red colour map.
It keeps Kruel's biome map, heightmap, normal map, craters and tidal lock.
It orbits inside the wide ring gap at 583 km (2.65 Sketti radii), on a nearly circular orbit
(eccentricity 0.01, lowered from Kruel's 0.332 so it stays in the gap).
- Biomes: Trident Mark, Herb Fields, Seared Ridges, Simmer Basins
- Science definitions (`IsiciumSci.cfg`)

## Requirements
Required:
- Kerbal Space Program 1.12.x
- Kopernicus for KSP 1.12.x (https://github.com/Kopernicus/Kopernicus, maintained by R-T-B),
  including the ModularFlightIntegrator and Harmony packages it ships with
- Module Manager (https://github.com/sarbian/ModuleManager)

Optional (not bundled):
- Scatterer (`Sketti_Scatterer.cfg`, cherry-red atmospheric scattering)
- Environmental Visual Enhancements / EVE-Redux and the Stock Volumetric Clouds V5 pack
  (`Sketti_Clouds.cfg`, low cherry-red valley soup haze and the Isicium eclipse shadow).
  Configs only reference V5 textures by path; this pack does not bundle any V5 files.

Both optional configs are guarded with :NEEDS, so they are skipped when those mods are not installed.

## Installation
To add Sketti to Kerbal Space Program, copy the Sketti folder into your (KSP directory)/GameData folder.
Kopernicus will build the Cache/*.bin files on first launch.

Requires Kopernicus and Module Manager to work!

License: CC0.
