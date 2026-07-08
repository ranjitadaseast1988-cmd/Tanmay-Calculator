# Tanmay Calculator — Build 1: Core Engine + UI

This is the first build pass of the full spec: the math engine, MVVM state
management, theme system scaffolding, and the primary button-grid UI.
Scientific functions, animated backgrounds, history, and settings are planned
for the following passes.

## What's included

- **`domain/CalculatorEngine.kt`** — hand-written recursive-descent expression
  parser/evaluator. Handles `+ - × ÷ % ^ ( )`, decimals, unary minus, operator
  precedence, and right-associative exponents. No `eval()` hacks.
- **`viewmodel/CalculatorViewModel.kt`** — all UI state (expression, live
  preview result, error messages) and button-press intents.
- **`ui/CalculatorScreen.kt`** — the display area (expression + live preview +
  error) and the 4-column button grid (AC, brackets, %, ⌫, digits, operators,
  equals).
- **`ui/components/CalculatorButton.kt`** — reusable premium button: gradient
  fill, soft shadow, spring scale-down press animation, ripple, haptic
  feedback.
- **`ui/theme/`** — Day/Night color palettes and a `CalculatorThemeMode` enum,
  wired through Material 3's `ColorScheme` plus a custom `CalculatorPalette`
  for the parts M3 doesn't cover (used later by the animated backgrounds).

The background in this build is a static gradient placeholder — the animated
sunrise/night-sky layer (clouds, stars, shooting stars, moon glow) is the next
build pass and will render as a layer beneath the calculator UI.

## How to open

1. Open Android Studio (Koala or newer recommended).
2. **File → Open** → select the `TanmayCalculator` folder.
3. Let Gradle sync. Android Studio will auto-generate the wrapper `.jar` on
   first sync (the `gradle-wrapper.properties` pointing at Gradle 8.7 is
   already included).
4. Run on an emulator or device with **minSdk 26** (Android 8.0) or higher.

## Requirements

- Android Studio Koala (2024.1) or newer
- JDK 17
- Kotlin 1.9.24, AGP 8.5.0, Compose BOM 2024.06.00

## Next build passes (in order)

1. Scientific functions (sin/cos/tan, log/ln, √, x², xʸ, factorial, nPr/nCr,
   memory, degree/radian toggle) — extends `CalculatorEngine` + adds an
   expandable scientific keypad panel.
2. Animated Day (sunrise) / Night (starfield + shooting stars + moon)
   backgrounds using Compose `Canvas` + `rememberInfiniteTransition`.
3. History screen (Room database) + Settings screen (DataStore).
4. Final polish pass: sound effects, decimal precision setting, copy/paste.
