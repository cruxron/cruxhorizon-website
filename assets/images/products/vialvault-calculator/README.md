# VialVault Calculator product visuals

Real product assets from VialVault Calculator 1.1.0 (build 7). Do not add
mock interfaces or fabricated screenshots.

## Active website assets

| File | Source | Use |
| --- | --- | --- |
| `app-icon.png` / `app-icon.webp` | iOS `AppIcon` 1024×1024, resized to 512 | Hero icon, Open Graph |
| `screenshot-units.png` / `.webp` | Simulator capture of the released 1.1.0 unit-choice screen | Gallery — milligrams or micrograms, neither selected |
| `screenshot-results.png` / `.webp` | Simulator capture of the 1.1.0 calculation screen | Gallery — sample entries 10 mg, 3 mL, 2 mg; 0.60 mL and concentration |
| `screenshot-inputs.png` / `.webp` | Simulator capture of the 1.1.0 calculator scrolled to Explore VialVault | Gallery — live button. No “Coming soon” line |

Screenshots are 1320×2868 device captures, resized to 720×1564 for web
delivery. Prefer the WebP variants in `<picture>` elements; PNG remains
the fallback.

The earlier input screenshot was held back because it said “Coming soon
to the App Store and Google Play.” That file has been replaced.
`screenshot-concentration` was removed because the 1.1.0 calculation
screen already shows concentration, and the older image predated this
release.

## How the 1.1.0 captures were made

A copy of `flutterprojects/vialvault_calculator` at version 1.1.0+7 was
run outside that repository, on an iPhone 17 Pro Max simulator. The
application repository was not modified. The captures show the shipping
unit-choice screen, a calculation from entered sample values, and the
Explore VialVault button with no coming-soon state.

## Source locations (application project)

- Icon: `ios/Runner/Assets.xcassets/AppIcon.appiconset/Icon-App-1024x1024@1x.png`
- Also available: `assets/images/VialVault_Calculator_Icon.png` (512)

Original full-resolution files remain in the application repository.
They are intentionally not duplicated at full size in this website repo.
