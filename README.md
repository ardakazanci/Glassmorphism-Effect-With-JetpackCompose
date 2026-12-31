# Glassmorphism Effect with Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/Glassmorphism-Effect-With-JetpackCompose?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A frosted glass card over colored circles, with a gradient border that keeps rotating. Tap the card to scale it with a spring.

<img src="https://media.giphy.com/media/wu4egOcIgzmXJ7ZpoB/giphy.gif" width="280" alt="Frosted glass card with a rotating gradient border">

## How it works

- [Haze](https://github.com/chrisbanes/haze) blurs what's behind the card, using `HazeMaterials.ultraThin()`.
- `rememberInfiniteTransition` rotates the start and end points of the border's `Brush.linearGradient`.
- `animateFloatAsState` with a spring scales the card on tap.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/glassmorphismeffect/MainActivity.kt).

## License

[MIT](LICENSE)
