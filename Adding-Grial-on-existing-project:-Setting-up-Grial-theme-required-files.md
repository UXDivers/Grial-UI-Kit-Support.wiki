##Setting up Grial theme

###iOS
You need to copy **"Appearance.cs"** file from Grial sample to your iOS folder on your project.
This file is the responsible for the styling iOS apps.
 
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
If you take over all the content of the App.xaml from the sample project, you app will crash on startup with an exception about not finding the 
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
You will need to copy two files, both named **"Styles.xml"**. 

These are the responsible for setting the styles on Android apps.

![image](https://cloud.githubusercontent.com/assets/15996999/11451831/32005ff8-95b2-11e5-82ec-b33486c6302e.png)

Finally, you will need to set the theme as one of the attributes of MainActivity.cs:

    [Activity ( Theme = "@style/AppTheme" )]

![image](https://cloud.githubusercontent.com/assets/15996999/11451894/f912dbb0-95b3-11e5-9758-829aff93bae6.png)
