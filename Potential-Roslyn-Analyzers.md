It may be beneficial to create a built-in set of Roslyn Analyzers for .NET for Android applications that can be used to steer users away from patterns that are less than ideal or flat-out will not work.  Often times, .NET doesn't provide a better way to message these things outside of (ab)using `[Obsolete]` to surface warnings to users.

We often mention something would be a good candidate and then forget about it, so this page is where we can collect proposals should we create an Analyzer pack.

Potential candidates for Analyzers:

- [Do Not Override Application.AttachBaseContext (Context)](https://developercommunity.visualstudio.com/t/XamarinAndroids-ApplicationAttachBase/1593471) - `Application.AttachBaseContext (Context)` is used by Xamarin.Android startup, and overriding it can make the application unable to start up.
- [Application subclasses must provide activation constructor](https://github.com/xamarin/xamarin-android/issues/8410) - When subclassing `Android.App.Application`, the "Activation Constructor" `(IntPtr handle, JniHandleOwnership transfer)` must also be provided. Failure to do so will result in runtime errors.