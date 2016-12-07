# T4 Compilation issues
Grial uses its own colors compiler based on T4 templates. This was created aiming to ease the work of updating colors on all platforms and it was very useful, but, on latest releases of both Xamarin and Visual Studio things started to work different and as a result the compilation fails. 

## How to fix this ?
In order to see the right colors for your app you will need to manually update colors, that means no more T4 compilation.

NOTE: Everytime you change your AccentColor on App.xaml (theme) you will need to repeat this process for each platform to keep your theme in sync.

### Android
Locate the file `Colors.xml` and change your colors to match your theme's color on App.xaml:

![image](https://cloud.githubusercontent.com/assets/15996999/20970323/c43d0eb2-bc6b-11e6-8fa6-229e89e726ab.png)

### iOS
Locate the file `Colors.cs` on the PCL folder, and change your colors to match your theme's color on App.xaml.

**NOTE:** Probably you will need to change the way you set colors to use Hexadecimal colors, in such case use the following syntax

using Xamarin.Forms;

```
namespace UXDivers.Artina.Grial
{
   public static class ExportedColors {
		public static readonly Color AccentColor = Color.FromHex("#FFDA125F"); 	
		public static readonly Color InverseTextColor = Color.FromHex("#FFFFFF"); 
	}
}
```