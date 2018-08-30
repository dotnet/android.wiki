Xamarin.Android build times are a key pain point for developers.

Parts of the build Xamarin.Android does not have control over:
- `aapt` to process Android resources
- `javac` to compile Java code to `*.class` files
- `dx` (or soon `d8`)  to convert compiled Java code to Android dex
  format

But there are still quite a few places we *can* improve, so we should
do that!

# Measuring

We are working on a CI setup. More info to come when that is available.

The idea being:
- On dedicated hardware benchmark builds on a few apps.
- We generate some nice-looking graphs in PowerBI.
- We can have a benchmark of where things stand across different
  Visual Studio versions.
- Eventually this could run for CI, PR builds, etc.

@pjcollins is working on this. @jonathanpeppers to assist with getting
additional data from MSBuild when we get there.

Until then, we will continuing using our [Jenkins Plots](https://jenkins.mono-project.com/view/Xamarin.Android/job/xamarin-android/plot/Build%20times/)
and do custom measurements locally.

# Examples of "slow" MSBuild Tasks in Xamarin.Android

Some of the well-known targets that take up time are:
- [ConvertResourcesCases](https://github.com/xamarin/xamarin-android/blob/d373e31a6c7ca0132ab78d92fc4dfdd5a51be391/src/Xamarin.Android.Build.Tasks/Tasks/ConvertResourcesCases.cs)
- [GenerateJavaStubs](https://github.com/xamarin/xamarin-android/blob/d373e31a6c7ca0132ab78d92fc4dfdd5a51be391/src/Xamarin.Android.Build.Tasks/Tasks/GenerateJavaStubs.cs)

These are purely under our control, and we should improve them!

# Improvements in progress

* [PR 2105](https://github.com/xamarin/xamarin-android/pull/2105):
  Java.Interop is no longer a PCL.
* [PR 2088](https://github.com/xamarin/xamarin-android/pull/2088):
  Fix incremental builds for Xamarin.Forms projects.
* [PR 2093](https://github.com/xamarin/xamarin-android/pull/2093):
  Improve LINQ usage in `ConvertResourcesCases`
* [PR 365](https://github.com/xamarin/java.interop/pull/365)
  `JavaTypeScanner` in java.interop can use `Parallel.ForEach`

# Landed in 15.9

* [PR 1957](https://github.com/xamarin/xamarin-android/pull/1957):
  Design-time builds were causing *full* builds to "always build" and
  not building incrementally.
* [PR 1938](https://github.com/xamarin/xamarin-android/pull/1938):
  `ResolveSdks` caches the output of `java -version` and `javac -version`
  in memory, speeding up builds with multiple Xamarin.Android projects.

[Release Notes for Xamarin.Android 9.1](https://developer.xamarin.com/releases/android/xamarin.android_9/xamarin.android_9.1/)

# Ideas for Future Releases

## Aapt2

We should investigate using a system-wide `Aapt2` cache on NuGet
packages. This would speed up `<Aapt />` build times across projects.

See the [Github
issue](https://github.com/xamarin/xamarin-android/issues/2101) for
details.

## ConvertResourcesCases

This task runs twice during the build:
- Once before `<Aapt />` to fix casing
- Once after `<GenerateJavaStubs />` to replace custom view package names

1. The work in this task doesn't need to happen in both places. So we
   should split this into two MSBuild tasks.

2. The current task uses 2x sets of temp files. When refactoring we
   should avoid this being needed.

See the [Github issue](https://github.com/xamarin/xamarin-android/issues/2100)
for more detail.

## GenerateJavaStubs

1. A list of assemblies is passed to
   [JavaTypeScanner](https://github.com/xamarin/java.interop/blob/80b4f4eb578283a1eefa1f476474dccb15769e5b/src/Java.Interop.Tools.JavaCallableWrappers/Java.Interop.Tools.JavaCallableWrappers/JavaTypeScanner.cs#L30)
   in Java.Interop. We should investigate if `Parallel.ForEach` would
   help here.

[PR 365 here](https://github.com/xamarin/java.interop/pull/365)

2. We should investigate if we can pass in *less* assemblies. For
   example, we don't need to look at `netstandard`, PCLs, etc.

_NOTE: after investigation, I determined most all of these assemblies were
TargetFrameworkIdentifier=MonoAndroid anyway. No. 2 did not appear to help any._

## Mono.Cecil usage

Many times throughout the build, we use
[DirectoryAssemblyResolver](https://github.com/xamarin/java.interop/blob/master/src/Java.Interop.Tools.Cecil/Java.Interop.Tools.Cecil/DirectoryAssemblyResolver.cs)
to traverse through all the resolved assemblies.

1. We should do an experiment to be sure if we are using Mono.Cecil
   most efficiently. If we are just finding assembly references, is
   Mono.Cecil doing too much? Could a simpler approach find assembly
   references, etc.?

2. Can we cache a readonly, `InMemory` instance of
   `DirectoryAssemblyResolver` with everything loaded up? So we don't
   go find all the assemblies over and over.

## StripEmbeddedLibraries

Related to `Mono.Cecil` usage, the
[StripEmbeddedLibraries](https://github.com/xamarin/xamarin-android/blob/d373e31a6c7ca0132ab78d92fc4dfdd5a51be391/src/Xamarin.Android.Build.Tasks/Tasks/StripEmbeddedLibraries.cs)
task can take 1-2 seconds, and it mainly removes
`__AndroidLibraryProjects__.zip` from assemblies.

1. Can this work be moved to the linker? [Github issue](https://github.com/xamarin/xamarin-android/issues/1092)

2. Should this work also be done for debug builds?

When building a default Xamarin.Forms project template, I noticed
there are ~9MB of support library assemblies! I suspect a reasonable
portion of the size could be `AndroidResource` files (we should look).
Stripping these files will slow down the build, but speed up
deployment and assembly loading at runtime. The tradeoff could be
worth it.

Another thing to look into is Xamarin.Form's
[XamlC](https://github.com/xamarin/Xamarin.Forms/blob/5eef663b39e4e4aca57bc65e4df0277742d895e6/Xamarin.Forms.Build.Tasks/XamlCTask.cs)
MSBuild task. Xamarin.Forms apps using shared projects are
considerably slower running `XamlC`, because they have to load the
~9MB of support libraries. If we end up stripping the assemblies
during debug builds, we should make sure `XamlC` can take advantage of
this as well.

## CreateMultiDexMainDexClassList

Currently, `CreateMultiDexMainDexClassList` invokes proguard.bat to generate this class. If a user is also using Proguard, it seems we are calling into `proguard.bat` twice. This might be unavoidable and could potentially be improved with R8 support.

```
4>     2760 ms  CreateMultiDexMainDexClassList             1 calls
4>     2866 ms  Proguard                                   1 calls
```

## General Ideas

* Are there any MSBuild tasks that can run in the background? So other tasks can run in parallel while the work is done?
* One to mention is `GetPrimaryCpuAbi`, which is in the proprietary source of Xamarin.Android.