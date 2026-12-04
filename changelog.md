# Fake Rate Changelog
## v1.4.21 (2026-12-04)
- Added legendary and mythic difficulty faces for More Difficulties and Demons In Between

## v1.4.20 (2026-11-26)
- Ported to Geometry Dash v2.209 / Geode SDK v6.0.0

## v1.4.19 (2026-08-12)
- Added the new Demons In Between difficulties
- Added compatibility for the new Demons In Between update

## v1.4.18 (2026-02-19)
- Fixed a bug where the game would crash when trying to set a fake rate difficulty

## v1.4.17 (2026-02-14)
- Ported to Geometry Dash v2.208 / Geode SDK v5.0.0

## v1.4.16 (2025-10-23)
- Added support for the new "Pearl Demon" difficulty from GDDP Integration

## v1.4.15 (2025-06-22)
- Ported to Geode v4.6.1

## v1.4.14 (2025-04-14)
- Refined iOS support

## v1.4.13 (2025-04-06)
- Fixed a bug where the game would crash when removing a fake rate on Windows
- Added support for iOS

## v1.4.12 (2025-04-01)
- Internal code changes (April Fools' Day)

## v1.4.11 (2025-02-20)
- Added node IDs to the fake rate popup and its many sub-elements
- Fixed a few minor bugs

## v1.4.10 (2024-11-15)
- Ported to Geode v4.0.0-beta.1

## v1.4.10-beta.1 (2024-11-15)
- Ported to Geometry Dash v2.207

## v1.4.9 (2024-10-30)
- Fixed a bug where the game would crash when re-rating a level with a More Difficulties difficulty when More Difficulties is disabled
- Removed Animated Fire support from the fake rate popup (Waiting for Uproxide to fix the bug)

## v1.4.8 (2024-08-31)
- Fixed a bug where the animated fire in the fake rate popup would sometimes appear twice

## v1.4.7 (2024-08-29)
- Added Demons In Between legendary and mythic difficulties
- Added Animated Fire support to the fake rate popup
- Fixed a bug where removing a fake rate would not apply the background color correctly

## v1.4.6 (2024-08-19)
- Fixed a bug where the hard demon face would not display before the other demon faces in the difficulty selection popup

## v1.4.5 (2024-08-19)
- Fixed a bug where rating a level with a More Difficulties difficulty to a normal difficulty would not correctly update the difficulty face

## v1.4.4 (2024-08-19)
- Fixed the weird positioning of difficulty faces in the difficulty selection popup if More Difficulties is disabled
- Changed references of stars to moons in the set stars popup if the level is in platformer mode
- Aligned the images' widths in the about page gallery

## v1.4.3 (2024-08-18)
- Added GDDP Integration background colors
- Fixed a bug where editing a fake rate would not save the GDDP difficulty
- Added additional links to the mod info page

## v1.4.2 (2024-08-16)
- Changed the logo to reflect the new supercharged updates

## v1.4.1 (2024-08-16)
- Fixed a bug where the game would crash if a grandpa demon rate was removed
- Fixed a bug where the fake rate popup would sometimes not identify grandpa demons correctly

## v1.4.0 (2024-08-16)
- Added GDDP Integration support
- Added support for Grandpa Demon background effects and particles
- Fixed a bug where the infinity symbol would remain in the fake rate popup after changing the difficulty
- Fixed a bug where setting an override difficulty of the same type would make the difficulty faces stack

## v1.3.9 (2024-08-13)
- Added a star display to the set stars popup
- Fixed bugs relating to star input in the set stars popup

## v1.3.8 (2024-08-11)
- Fixed a bug where selecting a difficulty face in the fake rate popup would not work with an override set

## v1.3.7 (2024-08-11)
- Fixed a bug where the game would crash with More Difficulties disabled

## v1.3.6 (2024-08-10)
- Fixed a bug where More Difficulties difficulties would not display ever

## v1.3.5 (2024-08-09)
- Fixed a bug where the difficulty face would not display at all if a fake rate was set

## v1.3.4 (2024-08-09)
- Fixed a bug where the game would crash if no More Difficulties difficulties were selected
- Fixed an overlapping issue with more difficulties and other overrides (I didn't fix it in level cells LMFAO)

## v1.3.3 (2024-08-09)
- Removed override difficulty constraints
- Expanded star limit from -128/127 to -2147483648/2147483647
- Fixed a bug where the Demons In Between popup would crash if the difficulty was not a demon
- Fixed an overlapping issue with more difficulties and other overrides

## v1.3.2 (2024-08-05)
- Fixed a bug with legacy More Difficulties difficulties not displaying correctly in the fake rate popup
- Fixed a bug with auto levels not displaying difficulty faces correctly in the fake rate popup

## v1.3.1 (2024-07-30)
- Added Grandpa Demon's Infinity sprite
- Adjusted Demons In Between difficulties
- Fixed an issue with overlapping demons

## v1.3.0 (2024-07-25)
- Added Grandpa Demon and Demons In Between support
- Added the ability to customize coin verification status
- Added the ability to set negative stars
- Added a gallery to the mod's about page

## v1.2.9 (2024-07-05)
- Fixed a bug that caused two difficulty faces to be toggled in the difficulty selection popup with More Difficulties enabled
- Fixed incompatibility with the mod "GodlikeFaces" by adyagmd

## v1.2.8 (2024-07-04)
- Fixed a bug that caused the game to crash when a difficulty face in the difficulty selection popup was clicked with More Difficulties uninstalled or disabled (Somehow this bug keeps coming back)

## v1.2.7 (2024-06-29)
- Fixed a bug that caused the game to crash when a difficulty face in the difficulty selection popup was clicked with More Difficulties uninstalled or disabled (again)

## v1.2.6 (2024-06-29)
- Fixed a bug that caused the More Difficulties difficulty face to be offset in the level info page

## v1.2.5 (2024-06-28)
- Fixed a bug that caused the More Difficulties difficulty face to be offset in the level cell

## v1.2.4 (2024-06-27)
- Fixed a bug that caused orbs not to display correctly in map packs

## v1.2.3 (2024-06-27)
- Fixed a bug that caused the game to crash when a difficulty face in the difficulty selection popup was clicked with More Difficulties uninstalled or disabled

## v1.2.2 (2024-06-24)
- Fixed a bug where removing the fake rate would display the wrong difficulty face with More Difficulties enabled

## v1.2.1 (2024-06-23)
- Fixed gaps in the various fake rate popup elements

## v1.2.0 (2024-06-22)
- Revamped the fake rate popup
- Allowed independent customization of difficulty, stars, and featured status

## v1.1.9 (2024-06-14)
- Finalized the release of v1.1.9

## v1.1.9-beta.3 (2024-06-12)
- Fixed a slight alignment issue in the fake rate popup

## v1.1.9-beta.2 (2024-06-11)
- Fixed incompatibility with the mod "More Difficulties" by uproxide (Again like seriously how many times do I have to fix this)
- Fixed estimated time label not positioning correctly

## v1.1.9-beta.1 (2024-06-08)
- Fixed a few things

## v1.1.8 (2024-06-07)
- Ported to Geometry Dash v2.206

## v1.1.7 (2024-05-27)
- Fixed a few bugs with compatibilty with other mods

## v1.1.6 (2024-05-27)
- Fixed incompatibility with the mod "GDDP Integration" by Minemaker0430

## v1.1.5 (2024-05-25)
- Fixed incompatibility with the mod "Demons In Between" by me

## v1.1.4 (2024-05-24)
- Fixed incompatibility with the mod "Underrated Non-Demons" by acaruso
- Tweaked appearance of the fake rate button

## v1.1.3 (2024-05-20)
- Fixed a mistake in the manifest that caused More Difficulties 1.1.0 to not be marked as incompatible

## v1.1.2 (2024-04-30)
- Marked More Difficulties version 1.1.0 as incompatible
- Fixed position of difficulty faces

## v1.1.1 (2024-04-27)
- The only thing I hope is that Kiba doesn't release an update that breaks this mod again

## v1.1.0 (2024-04-26)
- Fixed incompatibility with the mod "More Difficulties" by uproxide
- Fixed incompatibility with the mod "Grandpa Demon" by ItzKiba

## v1.0.0 (2024-04-24)
- Initial release
