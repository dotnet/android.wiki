<!--
Commit: https://github.com/xamarin/xamarin-android/commits/a9a71901b672bd5c5e4fabee8d4eed8e25da7b43
-->

- [Application build and deployment](#application-build-and-deployment)
- [Preview bindings for Android 12 Developer Preview 2](#preview-bindings-for-android-12-developer-preview-2)
- [Binding project build](#binding-project-build)
- [Notable issues fixed](#notable-issues-fixed)


#### Application build and deployment

- [Developer Community 1288717](https://developercommunity.visualstudio.com/t/VS-2019-1690-Error-XA0130-XamarinAndr/1359238):
  *Support Fast Deployment for System Applications.*
  Added support for fast deployment while building system based
  applications. Applications developed in this mode need to be
  signed with a platform key and set
  [`/manifest/@android:sharedUserId`](https://developer.android.com/guide/topics/manifest/manifest-element#uid)
  to `android.uid.system` within `AndroidManifest.xml`:

    ```xml
            <manifest xmlns:android="http://schemas.android.com/apk/res/android"
                android:sharedUserId="android.uid.system"
                …>
            </manifest>
    ```

- [Developer Community 1363149](https://developercommunity.visualstudio.com/t/illegal-character-exception-in-xamarinandroid-afte/1363149):
  `System.ArgumentException` when `%PATH%` or `%PATHEXT%` contain `"`.

- [GitHub PR 5304](https://github.com/xamarin/xamarin-android/pull/5304):
  Add support for producing a ProGuard _mapping.txt_ file to the build system.
  This file can be used by users to remove this warning:

      "This App Bundle contains Java/Kotlin code, which might be obfuscated."

  ... when uploading packages to the Google Play Store.

  In order to opt-in to this behavior, set the `AndroidProguardMappingFile`
  MSBuild property in your project file to the path of the file you want
  generated:

  ```xml
  <PropertyGroup>
    <AndroidProguardMappingFile>$(OutputPath)\mapping.txt</AndroidProguardMappingFile>
  </PropertyGroup>
  ```

- [GitHub PR 5327](https://github.com/xamarin/xamarin-android/pull/5327):
  Allow users to specify additional app bundle "modules" when
  building using `$(AndroidPackageFormat)` set to `aab`.

- [GitHub Issue 5562](https://github.com/xamarin/xamarin-android/issues/5562):
  Fix `NullReferenceException` from `<LinkAssembliesNoShrink/>` task.

- [GitHub Issue 5627](https://github.com/xamarin/xamarin-android/issues/5627):
  Allow multiple `r-classes.jar` files to be included in a build.

- [GitHub Issue 5633](https://github.com/xamarin/xamarin-android/issues/5633):
  Support `$(AndroidUseInterpreter)` under .NET 6.

- [GitHub Issue 5710](https://github.com/xamarin/xamarin-android/issues/5710):
  `Command too long` error when deploying an app with lots of localization assemblies.

- [GitHub Issue 5723](https://github.com/xamarin/xamarin-android/issues/5723):
  `BuildVersionCodes.R` had the wrong value.

- [GitHub Issue 5751](https://github.com/xamarin/xamarin-android/issues/5751):
  On .NET 6, the default value for `$(SuppressTrimAnalysisWarnings)` is True.

- [GitHub PR 5726](https://github.com/xamarin/xamarin-android/pull/5726):
  An external contribution by [@mfranke-moba](https://github.com/mfranke-moba),
  which adds support for `out` and `inout` array parameters in AIDL files.
  Fixes [GitHub Issue 4717](https://github.com/xamarin/xamarin-android/issues/4717)
  and [GitHub Issue 5079](https://github.com/xamarin/xamarin-android/issues/5079).

#### Preview bindings for Android 12 Developer Preview 2

This version includes preview bindings for the
[second Developer Preview of Android 12][android-12-preview-2] from Google.
See the [Android 12 Developer Preview documentation][android-12-upstream] for
additional information about the behavior and API changes in this new Android version.
To try the bindings for the new APIs in a Xamarin.Android project, set the
`$(TargetFrameworkVersion)` to `v11.0.99` in the `.csproj` file:

```xml
<TargetFrameworkVersion>v11.0.99</TargetFrameworkVersion>
```

[android-12-preview-2]: https://android-developers.googleblog.com/2021/03/android-12-developer-preview-2.html
[android-12-upstream]: https://developer.android.com/about/versions/12

#### Binding project build

- [GitHub Issue 767](https://github.com/xamarin/java.interop/issues/767):
  When using `@(JavaSourceJar)`, `generator` will extract parameter names from the Java source code.

- [GitHub Issue 790](https://github.com/xamarin/java.interop/issues/790):
  Allow `Metadata.xml` files to affect Kotlin visibility.

- [GitHub Issue 2745](https://github.com/xamarin/xamarin-android/issues/2745):
  `error MSB3375` when using `@(JavaDocJar)`.

- [GitHub Issue 5474](https://github.com/xamarin/xamarin-android/issues/5474):
  Fix `@(JavaDocJar)` when using JDK 11.


#### Notable issues fixed

<!--
    Fixes: https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1277223
    Fixes: https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1282920
    Fixes: https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1288593
    Fixes: https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1290584
    Fixes: https://github.com/xamarin/monodroid/issues/1123
    Fixes: https://github.com/xamarin/monodroid/issues/1147
    Fixes: https://github.com/xamarin/monodroid/issues/1150
-->

- [GitHub Issue 4929](https://github.com/xamarin/xamarin-android/issues/4929):
  Fix `make prepare` on Ubuntu release 20.

- [GitHub Issue 5400](https://github.com/xamarin/xamarin-android/issues/5400):
  Remove `System.Linq.Expressions` usage within `Java.Interop.JniRuntime`.

- [GitHub Issue 5409](https://github.com/xamarin/xamarin-android/issues/5409):
  On .NET 6, a Debug build of `Java.Interop.dll` causes a Xamarin.Forms app to crash
  because of bad typemaps.

- [GitHub Issue 5518](https://github.com/xamarin/xamarin-android/issues/5518):
  Allow the [xamarin/xamarin-android](https://github.com/xamarin/xamarin-android/)
  repo to build on Apple Silicon.
