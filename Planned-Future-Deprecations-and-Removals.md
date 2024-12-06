This page serves as a reminder for things we have deprecated or intend to deprecate to ensure the removal (and thus code cleanup) eventually happens.

Sometimes this is a feature that is obsolete or no longer relevant or supported.

Sometimes we add new features that are intended to be functionally the same as the feature they replace.  In this case we occasionally add a fallback flag to allow users to "fall back" to the old implementation in case there are issues.  This flag is intended to be temporary and should be removed once we are confident with the new implementation.

If your application requires one of these fallback flags it is highly recommended to file an issue in this repository to ensure the issue is fixed before the fallback flag is removed.

## Android Applications

| Title | Warning Added | Code Removal |
| - | - | - |
| [Android Support libraries][8629] | [.NET 8][8648] | [.NET 9][8629] |
| [Xamarin.AndroidX.Migration][8629] | [.NET 8][8648] | [.NET 9][8629] |
| [`$(AndroidCreatePackagePerAbi)`][9586] | [.NET 9][9586] | .NET 10 |
| [`$(AndroidUseIntermediateDesignerFile)`][9599] | [.NET 9][9599] | .NET 10 |
| [`$(AndroidResgenFile)`][9599] | [.NET 9][9599] | .NET 10 |

[8629]: https://github.com/xamarin/xamarin-android/pull/8629
[8648]: https://github.com/xamarin/xamarin-android/pull/8648
[9586]: https://github.com/xamarin/xamarin-android/pull/9586
[9599]: https://github.com/xamarin/xamarin-android/pull/9599

## Android Bindings

| Title | Warning Added | Code Removal |
| - | - | - |
| [`$(_AndroidUseJavaLegacyResolver)` fallback flag](https://github.com/xamarin/xamarin-android/pull/6436) | [.NET 9](https://github.com/xamarin/xamarin-android/pull/8511) | .NET 10 |
| [`$(_AndroidEmitLegacyInterfaceInvokers)` fallback flag](https://github.com/xamarin/xamarin-android/pull/8339) | [.NET 9](https://github.com/xamarin/xamarin-android/pull/8511) | .NET 10 |

