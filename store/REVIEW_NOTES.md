# App Review Notes for Grinfinder

## What the app does

Grinfinder is a visual search game based on classic psychology research. The player sees a grid of schematic faces — all unfriendly except one — and must find the single smiling face as quickly as possible. Each round the grid is freshly randomised. The app has no backend, no accounts, no user data collection, and no network requests during gameplay.

## How to test

No sign-in required. Launch the app and tap "Let's Go" to begin.

- **Finding the smiling face:** tap it. The face animates and a "You found it!" banner appears. Tap "Next Round →" to continue.
- **Wrong tap:** tap any other face. It flashes red and shakes briefly, then the game continues.
- **Score:** shown in the top right; increments each correct find.
- **Home:** tap the ← arrow at the top left to return to the start screen.

## Sign-in required?

No.

## Special hardware required?

No.

## Notes

- All faces are hand-drawn SVG shapes — no photographs or external image assets.
- Haptic feedback is used on correct and incorrect taps.
- No in-app purchases, subscriptions, or ads.
- No data leaves the device.
