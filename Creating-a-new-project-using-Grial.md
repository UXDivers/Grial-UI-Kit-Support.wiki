## Overview

Typically Grial makes use of:

* Styles from App.xaml
* Pages, views and templates
* Controls from UXDivers.Artina.Shared.dll
* Custom renderers from UXDivers.Artina.Shared.dll
* Specific styles for each platform

## Basic project setup

* In your PCL add references to:
 * UXDivers.Artina.Shared.dll

* In your Android project add references to: 
 * UXDivers.Artina.Shared.dll
 * UXDivers.Artina.Shared.Droid.dll

* In your iOS project add references to:
 * UXDivers.Artina.Shared.dll
 * UXDivers.Artina.Shared.iOS.dll

## Theming

### Android

You will need to copy specific files from the Grial.droid Resources folder to your Android project and set the theme on the `MainActivity.cs` file.

For more detailed info please refer to the [Setting up Grial theme required files for Android](https://github.com/UXDivers/Grial-UI-Kit-Support-And-Issues/wiki/Adding-Grial-on-existing-project:-Setting-up-Grial-theme-required-files#android).


### iOS

You will need to copy Appearance.cs file from the Grial.iOS project to your iOS project and you will need to invoke it from `AppDelegate.cs` file in order to get the styles applied.

For more detailed info please refer to the [Setting up Grial theme required files for iOS](https://github.com/UXDivers/Grial-UI-Kit-Support-And-Issues/wiki/Adding-Grial-on-existing-project:-Setting-up-Grial-theme-required-files#ios).

Theme and branding of your app

Grial offers a simple way to customize the overall look and feel by providing an easy and extensible theme. It provides several colors and styles that will ease your UI tweaks.

To start customizing your app's look and feel, please refer to App.xaml file located in the following location:
~~~
   Grial
    |_ App.xaml
~~~

Inside the file you will find the colors, styles and images references keys we created:

~~~
<ResourceDictionary x:Name="ThemeDictionary">
    ...

    <!-- COLORS -->
    <Color x:Key="BrandColor">#ad1457</Color>

    ...

    <!-- BASE STYLES -->
    <Style x:Key="FontIcon" TargetType="Label">
        <Setter Property="FontFamily" Value="{x:Static artina:FontAwesome.FontName}" />
    </Style>

    ...

    <!-- STATIC IMAGES -->
    <FileImageSource x:Key="BrandImage">logo.png</FileImageSource>
    ...
~~~

The most important color is the AccentColor, which is used across the whole theme/app. Basically changing its value will affect the overall look and feel.

~~~
    <!-- 

        EXPORTED COLORS

        Everytime you change any of the exported colors
        you MUST compile (Right click on "Colors.tt" > Tools > Process T4 Templates)
        to see your changes on your App
    -->
    <!-- Export AccentColor -->
    <Color x:Key="AccentColor">#FFDA125F</Color>
    <!-- Export InverseTextColor -->
    <Color x:Key="InverseTextColor">White</Color>
~~~

**Important: Changing the AccentColor value requires to manually export colors**

Due to some limitations on Xamarin Forms it is not possible to style everything right from App.xaml. To work around this limitation we created a color compiler for Android and iOS.

Manually exporting colors

Once you change any exported color (AccentColor and/or InverseTextColor) you will need to manually trigger the colors compilation BEFORE you run the app.

Otherwise you won't see changes reflected on your app.

Manually trigger the exported colors compilation by locating the following files on the solution:

~~~
   Grial
    |_ Colors.tt

   Grial.Droid
    |_ Resources
        |_ values
            |_ Colors.tt
~~~

...then right click on each of them and select

~~~
Tools > Process T4 Templates
~~~

To visualize the theme simply run the sample app and go to:

~~~
Grial Theme > Native Controls
Grial Theme > Native Renderers
Grial Theme > Grial Common Views
~~~

### Custom Renderers

Grial makes use of several custom renderers declared on each platform through its own `AssemblyInfo.cs` file.
So in order to get them available for your project you will need to add them to your `AssemblyInfo.cs` files on each project (PCL, Android, iOS).

**NOTE:** Depending on your needs, you could need to customize the Grial theme for your app. Also you could not need some of the custom renderers so in such case you can simply not declare them on your project.

### Styles on App.xaml file

App.xaml file centralizes all the theme resources used (colors, values, images, styles, etc.) on Grial sample.

So what we recommend is just to copy them to your App.xaml file on your new project.

Probably you will not use all of them but you can do that optimization part -remove not used resources, move resources to specific pages that uses them- later. 

The easiest way to make everything work at first will be just to copy everything.

## Adding pages and templates to your project

Now that you have the needed infrastructure for Grial theme it is time for you to use the pages and templates.

Basically you will need to copy and paste pages -ContentPages- and its templates -ContentViews- from Grial Sample to your project.

Pages reference templates using xml namespaces defined on the header of the document. This is typically something like the following:

~~~
xmlns:views="clr-namespace:UXDivers.Artina.Grial;assembly=UXDivers.Artina.Grial"
~~~

Since your pages will be on another assembly, you will need to change at least the assembly name by the one from the PCL assembly where these pages will be.

If you need to change the namespace on the templates -ContentViews- you will need to change also the `"clr-namespace"`.

It will be also neccessary to change `x:Class` as the code behind.

On your project's code behind typically you will need to replace the sample data view models  with your app's ones.

Finally, if you are using [Gorilla Player](http://gorillaplayer.com) remember to copy the `SampleData.json` file from the Grial sample to your project to allow previewing it. 

You will probably need to update your `SampleData.json` file to correctly feed your views with data according to your pages/templates names and data structures.