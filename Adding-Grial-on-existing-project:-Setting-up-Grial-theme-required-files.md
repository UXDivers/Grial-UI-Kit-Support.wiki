##Setting up Grial theme

###iOS
You need to copy **"Appearance.cs"** file from Grial sample to your iOS folder on your project.
This file is the responsible for the styling iOS apps. Update the namespace in the copied file according to your application, e.g. 'namespace MyApp.iOS'.
 
If you take a look at it you will find the different native controls globally styled most of them using the **"AccentColor"** color (that one you set on **"App.xaml"**).

So for instance if  you need to change the navigation bar color to use a different color than the **"AccentColor"** you simply change the value on this file.

![image](https://cloud.githubusercontent.com/assets/15996999/11451822/eb2bf4ca-95b1-11e5-8fb5-8cf91a38546e.png) 

![image](https://cloud.githubusercontent.com/assets/15996999/11451823/f3ee2c72-95b1-11e5-86c9-08992ee70963.png)

Finally, you will need to call

    Appearance.Configure() 

from the AppDelegate.cs.

![image](https://cloud.githubusercontent.com/assets/15996999/11451883/ad75b1f0-95b3-11e5-86b7-9c0f2e4622ac.png)

Now the required files to support the theme are set.

#### AssemblyInfo.cs
If you take over all the content of the App.xaml from the sample project, your app will crash on startup with an exception about not finding the 
~~~
UXDivers.Artina.Shared.iOS.dll.
~~~

Even though you have added a reference to the file in your **iOS project**, the linker cannot see it as you are not using directly from code, but only via the **XAML** files.
Therefore you need to add the AssemblyInfo.cs file from the sample project, which will make the linker include the
~~~
UXDivers.Artina.Shared.iOS.dll
~~~
 in your iOS build.


###Android

You will need to copy two files, both named **"Style.xml"**. 

These are the responsible for setting the styles on Android apps.

From the values-directory, also copy the content of file **"Colors.xml"** into a new file **"Colors.xml"** in your values-directory.

![image](https://cloud.githubusercontent.com/assets/15996999/16044791/36ddf1b4-321c-11e6-9d0c-da8dc436fb11.png)

Also, you will need to copy the files on the **layout** folder:

![image](https://cloud.githubusercontent.com/assets/15996999/16045918/ee896ba0-3220-11e6-8574-3b125d2695ec.png)

Finally, you will need to set the theme as one of the attributes of `MainActivity.cs`:

~~~
    [Activity (
		Label = "Artina Grial",
		Theme = "@style/AppTheme",
		Icon="@android:color/transparent",
		MainLauncher = false)
	]
~~~

Make sure you are using AppCompatV7 on you project:

![image](https://cloud.githubusercontent.com/assets/15996999/16045033/23be0aa0-321d-11e6-8f48-4060c209507c.png)

...and you will need to extend `MainActivity` from `FormsAppCompatActivity`:

`public class MainActivity : FormsAppCompatActivity`

![image](https://cloud.githubusercontent.com/assets/15996999/11451894/f912dbb0-95b3-11e5-9758-829aff93bae6.png)

Just take a look at the MainActivity.cs provided with Grial sample app.

Last but not least also copy file **"SplashActivity.cs"** into your Droid Project and update the namespace accordingly, e.g. 'namespace myApp.Droid'. Make also sure you have put a **"splash.png"** at least in your drawable directory (higher resolution images copied into the other drawable-directories is optional).
