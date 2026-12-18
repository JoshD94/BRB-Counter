# BRB Counter for Android

An Android app that checks whether your Cornell Big Red Bucks spending is on pace for the semester.

<p align="center">
  <img src="docs/screenshots/calculator.webp" width="320" alt="BRB Counter showing semester progress, BRBs used and projected spending">
</p>

## Features

- Enter your starting BRBs and current balance, pick the semester, and tap Calculate
- Shows how much of the semester has passed next to how much of your BRBs you've used
- Projects the weekly and daily amount you can spend to finish the semester at zero
- Tells you plainly whether you're spending too fast or too slowly
- All math runs on the phone; no account needed

The web version is live at [brbcounter.com](https://www.brbcounter.com) ([source](https://github.com/JoshD94/BRB-Counter-web)).

## Tech stack

- Kotlin, Android Views (ConstraintLayout, Material 3)
- Gradle Kotlin DSL; min SDK 24, target SDK 34

## Run locally

This repo holds the `app` module of an Android Studio project.

1. In Android Studio, create a new **Empty Views Activity** project (Kotlin, min SDK 24).
2. Replace its `app/` folder with the contents of this repo.
3. Run it on an emulator or a phone.

Semester start and end dates are set in `src/main/java/com/joshdirga/brbcounter/MainActivity.kt` (currently Fall 2023 and Spring 2024); update them for the current term.

## License

[MIT](LICENSE)
