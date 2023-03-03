# General
## Structuring
I'm a fan of MVVM and Clean Architecture. As such, modules for the application are split into self-contained feature-based packages. No package interacts with other packages outside of the core package. Any packages that require to be referenced from other packages will be placed into the core package. The idea is that you could copy and paste a package into a new project and it'd work as well as possible.

## Libraries
As mentioned, Troupetent leans heavily into KMM for the benefit of shared code. I hate repeating myself, and I hate repeating code.

With this in mind, libraries that were previously used when Troupetent targeted Android are now being replaced with libraries that support KMM. This includes [Dagger/Hilt](https://dagger.dev/hilt/) and [Room](https://developer.android.com/jetpack/androidx/releases/room), and potentially [Compose Destinations](https://github.com/raamcosta/compose-destinations) and [Coil](https://coil-kt.github.io/coil/).

At the moment, I'm still evaluating different libraries to see which ones I like most.

UI libraries will very likely be platform-specific to make full use of each platform's features.

## Android SDK Support
Troupetent currently requires a minimum SDK of 23 for usage of [Keystore](https://developer.android.com/training/articles/keystore)-related functions.

I'm looking into a multiplatform approach for encrypting a user's data. If one were to be used, the minimum SDK may be lowered.