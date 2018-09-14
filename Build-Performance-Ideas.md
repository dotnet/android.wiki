Xamarin.Android build times are a key pain point for developers.

Parts of the build Xamarin.Android does not have control over:
- `aapt` to process Android resources
- `javac` to compile Java code to `*.class` files
- `dx` (or soon `d8`)  to convert compiled Java code to Android dex
  format

But there are still quite a few places we *can* improve, so we should
do that!

# Where are we today?

I used a fork of the SmartHotel360 sample app, with a quick powershell script to build [here](https://github.com/jonathanpeppers/SmartHotel360-mobile-desktop-apps/compare/master...jonathanpeppers:msbuild-timing).

Here are the results of Visual Studio 15.8.2 on my machine:

| Build                     | Time     | Logs                                                    |
| ---                       | ---      | ---                                                     |
| First build (fresh)       | 01:24.93 | [binlog](logs/smarthotel360/first-build-15.8.binlog)    |
| First package             | 00:28.81 | [binlog](logs/smarthotel360/first-package-15.8.binlog)  |
| First install             | 00:34.09 | [binlog](logs/smarthotel360/first-install-15.8.binlog)  |
| Second build (no changes) | 00:22.20 | [binlog](logs/smarthotel360/second-build-15.8.binlog)   |
| Second package            | 00:28.70 | [binlog](logs/smarthotel360/second-package-15.8.binlog) |
| Second install            | 00:34.27 | [binlog](logs/smarthotel360/second-install-15.8.binlog) |
| Third build (change XAML) | 00:34.45 | [binlog](logs/smarthotel360/third-build-15.8.binlog)    |
| Third package             | 00:33.12 | [binlog](logs/smarthotel360/third-package-15.8.binlog)  |
| Third install             | 00:40.62 | [binlog](logs/smarthotel360/third-install-15.8.binlog)  |

_TODO: we will soon have a Xamarin.Android build of what will be in 15.9 P3, and I will add numbers for comparison here_

What are first/second/third builds?
* First: similates a build after an initial checkout, after nuget restore.
* Second: a build with no changes
* Third: modify a XAML file, build

Targets:
* Build: the `/t:Build` target
* Package: the `/t:SignAndroidPackage` target
* Install: the `/t:Install` target

_NOTE: `Install` depends on `SignAndroidPackage`, and `SignAndroidPackage` depends on `Build`. If some of Xamarin.Android's targets are "running always" that time will be present in all three top-level targets. A developer could commonly hit Ctrl+B (build) and then later hit F5 (play button), so they will experience this._

"Hello World" Xamarin.Android app (not Xamarin.Forms), a second example:

| Build                     | Time     | Logs                                                 |
| ---                       | ---      | ---                                                  |
| First build (fresh)       | 00:36.06 | [binlog](logs/helloworld/first-build-15.8.binlog)    |
| First package             | 00:05.29 | [binlog](logs/helloworld/first-package-15.8.binlog)  |
| First install             | 00:04.40 | [binlog](logs/helloworld/first-install-15.8.binlog)  |
| Second build (no changes) | 00:02.20 | [binlog](logs/helloworld/second-build-15.8.binlog)   |
| Second package            | 00:02.17 | [binlog](logs/helloworld/second-package-15.8.binlog) |
| Second install            | 00:02.20 | [binlog](logs/helloworld/second-install-15.8.binlog) |
| Third build (change AXML) | 00:07.37 | [binlog](logs/helloworld/third-build-15.8.binlog)    |
| Third package             | 00:07.35 | [binlog](logs/helloworld/third-package-15.8.binlog)  |
| Third install             | 00:07.02 | [binlog](logs/helloworld/third-install-15.8.binlog)  |

Source code for this found [here](https://github.com/jonathanpeppers/HelloWorld). The only difference being I changed an Android XML file instead of a XAML file.

# What can developers do today?

The SmartHotel360 app was using Xamarin.Forms 2.5.x and Xamarin.Build.Download 0.4.7.

We have MSBuild improvements in both of these packages. After the [changes here](https://github.com/jonathanpeppers/SmartHotel360-mobile-desktop-apps/commit/fa0f0b9b7103d8e5756f888c62e3df9cd71e6f60), I saw drastic improvements to incremental build times:

| Build                     | Before   | After    | Logs (After)                                                  |
| ---                       | ---      | ---      | ---                                                           |
| First build (fresh)       | 01:24.93 | 01:11.05 | [binlog](logs/smarthotel360-nuget/first-build-15.8.binlog)    |
| First package             | 00:28.81 | 00:10.47 | [binlog](logs/smarthotel360-nuget/first-package-15.8.binlog)  |
| First install             | 00:34.09 | 00:15.64 | [binlog](logs/smarthotel360-nuget/first-install-15.8.binlog)  |
| Second build (no changes) | 00:22.20 | 00:03.41 | [binlog](logs/smarthotel360-nuget/second-build-15.8.binlog)   |
| Second package            | 00:28.70 | 00:03.42 | [binlog](logs/smarthotel360-nuget/second-package-15.8.binlog) |
| Second install            | 00:34.27 | 00:03.42 | [binlog](logs/smarthotel360-nuget/second-install-15.8.binlog) |
| Third build (change XAML) | 00:34.45 | 00:11.05 | [binlog](logs/smarthotel360-nuget/third-build-15.8.binlog)    |
| Third package             | 00:33.12 | 00:07.91 | [binlog](logs/smarthotel360-nuget/third-package-15.8.binlog)  |
| Third install             | 00:40.62 | 00:08.29 | [binlog](logs/smarthotel360-nuget/third-install-15.8.binlog)  |

Changes that made this possible:
* [Xamarin.Forms PR #2230](https://github.com/xamarin/Xamarin.Forms/pull/2230):
  XamlC builds incrementally
* [Xamarin.Forms PR #2755](https://github.com/xamarin/Xamarin.Forms/pull/2755):
  XamlG builds incrementally
* General XamlC perf improvements in Xamarin.Forms:
[PR #1875](https://github.com/xamarin/Xamarin.Forms/pull/1875), 
[PR #1899](https://github.com/xamarin/Xamarin.Forms/pull/1899), 
[PR #2025](https://github.com/xamarin/Xamarin.Forms/pull/2025)
* [Xamarin.Build.Download commit fe5b0aeba](https://github.com/xamarin/XamarinComponents/commit/fe5b0aeba5f68cb36ea88481adc297f171b3c5dc#diff-332b748ec103017f77d412b153b7937c):
  Added stamp files to `FileWrites`, otherwise caused targets to always re-run

Update your NuGet packages!

# In-Depth Measurements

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

# Improvements In Progress

* [PR 2128](https://github.com/xamarin/xamarin-android/pull/2128):
  `_CopyIntermediateAssemblies` improvements
* [PR 2129](https://github.com/xamarin/xamarin-android/pull/2129):
  Split up the work in `ConvertResourcesCases`, so some can be skipped
* [PR 2150](https://github.com/xamarin/xamarin-android/pull/2150):
  More cleanup in `ConvertResourcesCases`
* [PR 2148](https://github.com/xamarin/xamarin-android/pull/2148):
  Improve Mono.Cecil usage in `BuildApk` task
* [PR 2162](https://github.com/xamarin/xamarin-android/pull/2162):
  Consolidate `StripEmbeddedLibraries` task with the linker, helps release builds
* [PR 2174](https://github.com/xamarin/xamarin-android/pull/2174):
  Merge the `CheckTargetFrameworks` task into `ResolveAssemblies`

# Improvements Released

15.9 P1/P2:
* [PR 1957](https://github.com/xamarin/xamarin-android/pull/1957):
  Design-time builds were causing *full* builds to "always build" and
  not building incrementally.
* [PR 1938](https://github.com/xamarin/xamarin-android/pull/1938):
  `ResolveSdks` caches the output of `java -version` and `javac -version`
  in memory, speeding up builds with multiple Xamarin.Android projects.

15.9 P3 (future):
* [PR 2088](https://github.com/xamarin/xamarin-android/pull/2088):
  Fix incremental builds for Xamarin.Forms projects.
* [PR 2093](https://github.com/xamarin/xamarin-android/pull/2093):
  Improve LINQ usage in `ConvertResourcesCases`
* [PR 2130](https://github.com/xamarin/xamarin-android/pull/2130):
  Move inline C# MSBuild task to a compiled assembly
* [PR 2131](https://github.com/xamarin/xamarin-android/pull/2131):
  Remove unnecessary MSBuild target, simplify inputs to `_CompileToDalvik` 
* [PR 2132](https://github.com/xamarin/xamarin-android/pull/2132):
  The `_BuildLibraryImportsCache` target was *always* running
* [PR 2140](https://github.com/xamarin/xamarin-android/pull/2140)
  Leave `classes.zip` uncompressed, to speed up `javac` and `dx`
* [PR 2105](https://github.com/xamarin/xamarin-android/pull/2105):
  Java.Interop is no longer a PCL.

[Release Notes for Xamarin.Android 9.1](https://developer.xamarin.com/releases/android/xamarin.android_9/xamarin.android_9.1/)

# Ideas for Future Releases

## New D8/R8 Android Dex Compilers

Java compilation steps in all Android apps do the following:
1. `javac` compiles to `*.class` files
2. `*.class` files go to a single `*.jar` (or in Xamarin.Android's case `classes.zip`)
3. `dx.jar` converts compiled Java bytecode to Android "dex" format

Google has released a new tool to handle step No. 3, [d8](https://android-developers.googleblog.com/2017/08/next-generation-dex-compiler-now-in.html).

It should give us the following benefits:
- `d8` should have some minor performance improvements over `dx`
- `r8` (you could think of as an extension of `d8`) can perform code shrinking and dexing at the same time.
  This gives apps that currently use `ProGuard` a performance boost.
- Google will likely drop support for `dx` at some point in the future.

We have a spec for supporting `d8`/`r8` in Xamarin.Android [here](https://github.com/xamarin/xamarin-android/issues/2040).

## Aapt2

We should investigate using a system-wide `Aapt2` cache on NuGet
packages. This would speed up `<Aapt />` build times across projects.

See the [Github
issue](https://github.com/xamarin/xamarin-android/issues/2101) for
details.

There is a general perf issue, posted [here](https://github.com/xamarin/xamarin-android/issues/2121).

## ~ConvertResourcesCases~ [DONE]

~This task runs twice during the build:~
- ~Once before `<Aapt />` to fix casing~
- ~Once after `<GenerateJavaStubs />` to replace custom view package names~

1. ~The work in this task doesn't need to happen in both places. So we
   should split this into two MSBuild tasks.~

2. ~The current task uses 2x sets of temp files. When refactoring we
   should avoid this being needed.~

~See the [Github issue](https://github.com/xamarin/xamarin-android/issues/2100)
for more detail.~

## GenerateJavaStubs

1. ~A list of assemblies is passed to
   [JavaTypeScanner](https://github.com/xamarin/java.interop/blob/80b4f4eb578283a1eefa1f476474dccb15769e5b/src/Java.Interop.Tools.JavaCallableWrappers/Java.Interop.Tools.JavaCallableWrappers/JavaTypeScanner.cs#L30)
   in Java.Interop. We should investigate if `Parallel.ForEach` would
   help here.~

~[PR 365 here](https://github.com/xamarin/java.interop/pull/365)~

_It turns out it is not possible to implement this with Mono.Cecil not
being thread-safe. See discussion [here](https://github.com/xamarin/java.interop/pull/365#pullrequestreview-152080665)._

2. ~We should investigate if we can pass in *less* assemblies. For
   example, we don't need to look at `netstandard`, PCLs, etc.~

_After investigation, I determined most all of these assemblies were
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

[PR 2162](https://github.com/xamarin/xamarin-android/pull/2162)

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

## ResolveLibraryProjectImports and GetAdditionalResourcesFromAssemblies

The `ResolveLibraryProjectImports` MSBuild task runs before `Compile`,
and its main job is to extract `__AndroidLibraryProjects__.zip` for
all referenced assemblies.

`GetAdditionalResourcesFromAssemblies` runs after
`ResolveLibraryProjectImports`, and mostly provides functionality for
downloading files for older versions of the support libraries (24.x
and older). Newer versions of the support library use
Xamarin.Build.Download in its place.

Both of these MSBuild tasks uses Mono.Cecil to open every assembly.

Some thoughts to speed things up:
- Could we run a task at the beginning of the build, in which its main
  job is to look at incoming assemblies and "classify" them with
  existing metadata?
- Could these tasks be skipped entirely in some cases?

Classifications for each assembly such as:
- Does the assembly need `GetAdditionalResourcesFromAssemblies`?
- Does the assembly need `ResolveLibraryProjectImports`?
- Does the assembly have native libraries? (To be used in `BuildApks`)

## BuildApks

This MSBuild task's main job is to create the final APK file.

One of the parts that could use improvement, is that `BuildApk` uses
Mono.Cecil to look at every referenced assembly and copy native
libraries (so files) directory from `EmbeddedResource` to the APK
file.

Some ideas:
- Could this happen in an earlier task?
- Could we extract these files to disk so this work can be done
  incrementally?

The goal here would be that we shouldn't need to look at every
assembly each time an APK is built, but only during the first build.

## General Ideas

* Are there any MSBuild tasks that can run in the background? So other
  tasks can run in parallel while the work is done?
* One to mention is `GetPrimaryCpuAbi`, which is in the proprietary
  source of Xamarin.Android.

## Embrace Reference Assemblies

MSBuild and Roslyn support generating [reference assemblies](https://github.com/dotnet/roslyn/blob/master/docs/features/refout.md) by setting the `$(ProduceReferenceAssembly)` MSBuild property to True.

Why do we care?  What's this mean?

Assume you have a solution with two projects.  Project `Referenced.csproj` has no further references.  Project `Referencer.csproj` has a `@(ProjectReference)` to `Referenced.csproj`.

The developer makes a change to something within `Referenced.csproj`.

Question: Does `Referencer.csproj` need to be rebuilt?

In the "original" MSBuild world -- the world that Xamarin.Android still lives in -- the answer is *yes*, `Referencer.csproj` *must **always*** be rebuilt, because the change to `Referenced.csproj` *may* contain an API breaking change which would prevent `Referencer.csproj` from building.

In the new `$(ProduceReferenceAssembly)=True` world order, the answer is instead ***maybe***: `Referencer.csproj` *only* needs to be built if the reference assembly produced as part of the `Referenced.csproj` build is updated, which in turn only happens when the *public* API changes.  Meaning if a change *doesn't* alter the public API -- adding comments, fixing a method implementation, adding `private`/`internal` members, etc. -- then `Referencer.csproj` need not be rebuilt *at all*.

In more concrete terms, assume you have a Xamarin.Forms solution containing a Xamarin.Forms PCL project and a referencing Android App project.  *Currently*, whenever the PCL project is changed, the App project must *always* be rebuilt.  In a `$(ProduceReferenceAssembly)=True` order, the App project would need to be rebuilt *less often*.

So let's just export `$(ProduceReferenceAssembly)=True`!  What's holding us back?

The problem is that our current build model is that a `.csproj` has *only **one** output*: the assembly.  The assembly contains *everything* useful: native libraries (embedded `.zip` resource), Android Resources (embedded `.zip` resource), environment files, etc.  This means that a reference assembly would be *unusable*: everything requires that the assembly be a *full* assembly, not some stubbed out reference assembly.  Updates to Android Resources would thus be ignored, etc.

Thus, to support `$(ProduceReferenceAssembly)=True`, we need to change our build system's view of `.csproj` files.  They can no longer "just" produce a `.dll`.  Instead, they need to produce *lots* of things: native libraries, Android resources, etc.

*Then* we can update our build system to use reference assemblies for compilation, and go "around" the reference assemblies to pull in referenced assets, as needed.

# Silly Ideas:

Should we move the linker to a separate process?