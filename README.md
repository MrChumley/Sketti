# Sketti - a Kopernicus planet, with its moon Isicium

For Kerbal Space Program 1.12.x. Requires Kopernicus and Module Manager.
By MrChumley.

Sketti is the lost noodle moon from the old Kronkus `SkettiBack` branch, rebuilt as its own
planet on the Asclepius 1.12 layout:

- Orbits the Sun at 59,000,000 km, between Kronkus (50.05 Gm) and Jool (68.77 Gm)
- Radius 220 km, 0.65 g, 22 km oxygen atmosphere with Asclepius's dramatic pressure curve:
  thick (~110 kPa) down in the valleys, thinning sharply above 2-4 km
- Hazy cherry-red atmosphere colours
- Big, smooth, domed noodle mountains (heightmap 0 to 6,800 m) with only gentle 120 m noise
- Rings: inner ring from 1.45 to 2.35 Sketti radii (yellow inside through orange to red-orange),
  a wide clean gap from 2.35 to 2.95 radii, and an outer cherry-red ring from 2.95 to 3.35 radii
- Biomes: Down In It, Up Above It

Isicium, the meatball moon, is Kruel from Asclepius with a dirt brownish-red colour map.
It keeps Kruel's biome map, heightmap, normal map, craters and tidal lock.
It orbits inside the wide ring gap at 583 km (2.65 Sketti radii), on a nearly circular orbit
(eccentricity 0.01, lowered from Kruel's 0.332 so it stays in the gap).

Optional visuals (not included): Scatterer (`Sketti_Scatterer.cfg`) and Environmental Visual
Enhancements / Blackrack V5 (`Sketti_Clouds.cfg`, low cherry-red valley soup haze and the
Isicium eclipse shadow). Both are guarded with :NEEDS and only reference stock V5 textures.

## Install

Copy the `GameData/Sketti` folder into `KSP/GameData`.
