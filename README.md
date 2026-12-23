# Sketti - a Kopernicus planet, with its moon Isicium
Sketti planet and its moon Isicium (v0.2.0-alpha) for Kerbal Space Program 1.12.x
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
- Huge rings on a single Kronkus-style ring node: inner ring from 1.50 to 3.30 Sketti radii
  (330-726 km; yellow inside through orange to red-orange), a huge clean gap from 3.30 to
  8.00 radii (726-1,760 km), and an outer cherry-red ring from 8.00 to 9.50 radii
  (1,760-2,090 km)
- Biomes: Down In It, Up Above It
- Expanded science definitions (`SkettiSci.cfg`)

## Isicium
Isicium, the meatball moon, is Kruel from Asclepius with a dirt brownish-red colour map.
It keeps Kruel's biome map, heightmap, normal map, craters and tidal lock.
It keeps Kruel's eccentric, inclined orbit (eccentricity 0.331998, inclination 4.485 degrees)
inside the huge ring gap, at a semi-major axis of 1,228 km (5.58 Sketti radii). Its periapsis
of ~820 km (3.73 radii) stays safely outside Sketti's fluid Roche limit of about 701 km
(3.19 radii), and its apoapsis of ~1,636 km (7.43 radii) stays inside the outer ring. Its ascending
node is rotated to 180 degrees, so the orbit is tilted about 8.5 degrees against Sketti's
4 degree rings and Isicium swings above and below the ring plane.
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
