# VialVault Calculator product visuals

Real product assets sourced from the VialVault Calculator application
project (`flutterprojects/vialvault_calculator`). Do not add mock
interfaces or fabricated screenshots.

## Active website assets

| File | Source | Use |
| --- | --- | --- |
| `app-icon.png` / `app-icon.webp` | iOS `AppIcon` 1024×1024, resized to 512 | Hero icon, Open Graph |
| `screenshot-inputs.png` / `.webp` | `VialVault_AppStore_1.png` | Held back. The released image contains “Coming soon to the App Store and Google Play.” Do not publish it. Replace it only with a screenshot from a Calculator build that is already public and does not contain that line. |
| `screenshot-results.png` / `.webp` | `VialVault_AppStore_2.png` | Gallery — draw volume + syringe |
| `screenshot-concentration.png` / `.webp` | `VialVault_AppStore_4.png` | Gallery — concentration + syringe |

Screenshots are resized to 720×1557 for web delivery. Prefer the WebP
variants in `<picture>` elements; PNG remains the fallback.

## Source locations (application project)

- Icon: `ios/Runner/Assets.xcassets/AppIcon.appiconset/Icon-App-1024x1024@1x.png`
- Also available: `assets/images/VialVault_Calculator_Icon.png` (512)
- App Store screenshots: `assets/images/VialVault_AppStore_1.png` … `_4.png`
- Google Play feature graphic: `assets/images/vialvault-google-play-feature-graphic.png`

Original full-resolution files remain in the application repository.
They are intentionally not duplicated at full size in this website repo.

## Unused but available

- `VialVault_AppStore_3.png` — additional results screenshot (similar to 2/4)
- Google Play feature graphic — landscape store banner, not used on the product page yet
