# Xamarin.Android Roadmap 2018

This roadmap outlines our anticipated major feature releases and planned on-going service releases.

## Release Cadence

Xamarin.Android ships **minor updates roughly every six weeks**. These updates typically include new features, bug fixes, and support for new Android platforms. To find which minor update you are running, you can open `Help -> About Microsoft Visual Studio` and find a version number such as **15.7 or 15.8**.

Xamarin.Android also releases **servicing updates roughly every week** to provide bug fixes. To find which service update you are running, you can open `Help -> About Microsoft Visual Studio` and find a service release version number such as **15.7.1 or 15.7.2**.

[More details on the Visual Studio Release Rhythm](https://docs.microsoft.com/en-us/visualstudio/productinfo/vs2017-release-rhythm)

## Roadmap Legend

| Mark | Description |
| ------------- | ------------- |
| 🛑  | work not started |
| ✔️  | work completed |
| ⌛️  | on-going work |

> **Disclaimer:** We will continue to do our best to deliver these features on time. Items may change depending on priority, quality standards, etc. We plan to actively communicate these changes in the case that our plans change.

## Xamarin.Android 9.0 (Visual Studio 2017 15.8)

- ✔️  [Improved incremental resource processing using AAPT2](https://github.com/xamarin/xamarin-android/pull/1573)
- ✔️  [Android P Support](https://github.com/xamarin/xamarin-android/pull/1821)
- ✔️  [Code-Behind Support](https://github.com/xamarin/xamarin-android/pull/1238)
- ⌛️   [Runtime Performance Improvements](https://github.com/xamarin/xamarin-android/issues?q=is%3Aissue+label%3A%22Area%3A+Performance%22+label%3A%22Area%3A+App+Runtime%22+milestone%3Ad15-8+is%3Aclosed)
- ⌛️   [Build Performance Improvements](https://github.com/xamarin/xamarin-android/issues?q=is%3Aissue+label%3A%22Area%3A+Performance%22+label%3A%22Area%3A+App%2BLibrary+Build%22+milestone%3Ad15-8+is%3Aclosed)

## Xamarin.Android 9.1 (Visual Studio 2017 15.9)

- 🛑  [MSBuild project SDK support](https://github.com/xamarin/xamarin-android/projects/5)
- ✔️  OpenJDK Support
- ⌛️   [Next-generation Dex Compiler (D8)](https://github.com/xamarin/xamarin-android/pull/1489)
- ⌛️   [Next-generation Proguard (R8)](https://github.com/xamarin/xamarin-android/pull/1489)
- ⌛️   [Runtime Performance Improvements](https://github.com/xamarin/xamarin-android/issues?q=is%3Aissue+label%3A%22Area%3A+Performance%22+label%3A%22Area%3A+App+Runtime%22+milestone%3Ad15-9+is%3Aclosed)
- ⌛️   [Build Performance Improvements](https://github.com/xamarin/xamarin-android/issues?q=is%3Aissue+label%3A%22Area%3A+Performance%22+label%3A%22Area%3A+App%2BLibrary+Build%22+milestone%3Ad15-9+is%3Aclosed)

## Future

- 🛑  [Build Bundle MSBuild Support (bundletool)](https://github.com/google/bundletool)
- ⌛️   [Unstable Android Frameworks NuGet Package](https://github.com/xamarin/xamarin-android/pull/1439)
- ⌛️   [Instant Run Support](https://github.com/xamarin/xamarin-android/pull/609)

## Interested in contributing?

There are many ways to contribute to the Xamarin.Android project such as [logging issues](https://github.com/xamarin/xamarin-android/wiki/Submitting-Bugs,-Feature-Requests,-and-Pull-Requests#where-to-file-an-issue), [submitting pull requests](https://github.com/xamarin/xamarin-android/wiki/How-to-Contribute), and [creating suggestions](https://github.com/xamarin/xamarin-android/wiki/Submitting-Bugs,-Feature-Requests,-and-Pull-Requests#feature-requests).