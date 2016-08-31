### Answer:
Assembly loading can be tricky when you are working with XAML in iOS. Xamarin expects all required assemblies to be loaded when a given XAML is loaded, and only loads an assembly when it is referenced in code. 

If you only reference the assembly from the XAML Xamarin will throw an exception stating it could not found it or one of its dependencies.

### The Workaround:
Simply add this before the `LoadApplication` in the `AppDelegate.cs` to force loading the assembly into memory:

`var workaround = typeof(UXDivers.Artina.Shared.CircleImage);`