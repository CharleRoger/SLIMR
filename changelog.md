# 0.2.1
- Updated to Part Patch Utils 1.2.0.
- Added a tank mass multiplier which applies to any residual mass on a "tank" part separate to the actual tank volume mass.
- Added separate probe part mass handling.
- Added bespoke changes for Bluedog Design Bureau parts:
  - Apollo Command Module Boilerplate
# 0.2.0
- Updated to Part Patch Utils 1.1.0.
- Added support for Ignition 1.3.0.
- Added constant parameters to `SLIMRConfig`, which generally should be zero but can offer some useful control (`podConstant` is set to a default value of 0.2 for example).
- Improved support for Bluedog Design Bureau and Chemical Propulsion by handling everything natively.
- Moved patch ordering to just after Part Patch Utils so that other late-running mods can follow later, namely Chemical Core 1.5.2 and Chemical Propulsion 1.7.1.
# 0.1.1
- Adjusted default tank densities:
  - LqdMethane: 0.000020625 → 0.00002375
  - LqdHydrogen: 0.000008125 → 0.000013125
  - MonoPropellant: 0.000028125 → 0.00002875
  - SolidFuel: 0.000038125 → 0.000035625
- Redefined tank density formula parameters for Chemical Core
- Fixed hydrolox tank density
# 0.1.0
- Initial pre-release.