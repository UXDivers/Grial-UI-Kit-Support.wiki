## Overview

Typically Grial makes use of:

* Styles from App.xaml
* Pages, views and templates
* Controls from UXdivers.Artina.Shared.dll
* Custom renderers from UXdivers.Artina.Shared.dll
* Specific styles for each platform

## Basic project setup

* In your PCL add references to:
 * UXdivers.Artina.Grial.dll

* In your Android project add references to: 
 * UXdivers.Artina.Grial.dll
 * UXdivers.Artina.Grial.Droid.dll

* In your iOS project add references to:
 * UXdivers.Artina.Grial.dll
 * UXdivers.Artina.Grial.iOS.dll

## Theming

### Android

You will need to copy specific files from the Grial.droid Resources folder to your Android project and set the theme on the MainActivity.cs file.

For more detailed info please refer to the [Setting up Grial theme required files for Android](https://github.com/UXDivers/Grial-UI-Kit-Support-And-Issues/wiki/Adding-Grial-on-existing-project:-Setting-up-Grial-theme-required-files#android).


### iOS

You will need to copy Appearance.cs file from the Grial.iOS project to your iOS project and you will need to invoke it from AppDelegate.cs file in order to get the styles applied.

For more detailed info please refer to the [Setting up Grial theme required files for iOS](https://github.com/UXDivers/Grial-UI-Kit-Support-And-Issues/wiki/Adding-Grial-on-existing-project:-Setting-up-Grial-theme-required-files#ios).

### Custom Renderers

Grial makes use of several custom renderers declared on each platform through its own AssemblyInfo.cs file.
So in order to get them available for your project you will need to add them to your AssemblyInfo.cs files on each project (PCL, Android, iOS).

**NOTE:** Depending on your needs, you could need to customize the Grial theme for your app. Also you could not need some of the custom renderers so in such case you can simply not declare them on your project.

### Styles on App.xaml file

App.xaml file centralizes all the theme resources used (colors, values, images, styles, etc.) on Grial sample.
So what we recommend is just to copy them to your App.xaml file on your new project.
Probably you will not use all of them but you can do that optimization part -remove not used resources, move resources to specific pages that uses them- later. The easiest way to make everything work at first will be just to copy everything.

## Adding pages and templates to your project

Now that you have the needed infrastructure for Grial theme it is time for you to use the pages and templates.

Basically you will need to copy and paste pages -ContentPages- and its templates -ContentViews- from Grial Sample to your project.

Pages reference templates using xml namespaces defined on the header of the document. This is typically something like the following:

~~~
xmlns:views="clr-namespace:UXDivers.Artina.Grial;assembly=UXDivers.Artina.Grial"
~~~

Since your pages will be on another assembly, you will need to change at least the assembly name by the one from the PCL assembly where these pages will be.

If you need to change the namespace on the templates -ContentViews- you will need to change also the "clr-namespace".
It will be also neccessary to change x:Class as the code behind.

Grial provides 30+ templates which target common patterns in apps UIs. Each one of them is fully functional page sample, with its code behind and data bindings to help bootstrapping your app or prototype.

Basically the templates fit two categories, the Common ones:

~~~
   Grial
    |_ Views
        |_ Common
~~~
...and the specific ones:

~~~
   Grial
    |_ Views
        |_ Articles
        |_ Dashboards
        |_ Ecommerce
        |_ Logins
        |_ Messages
        |_ Navigation
        |_ Settings
        |_ Social
        |_ Theme
        |_ Walkthrough
~~~

Inside each category folder you will find sample pages and in most cases item templates (used as items in repeaters controls such as ListViews). Take a look at the Dashboards folder as an example:
~~~
   Grial
    |_ Views
        |_ Dashboards
            |_ Templates
            |   |_ DashboardItemTemplate.xaml
            |
            |_ DashboardWithImages.xaml
            |_ Dashboard.xaml
            |_ DashboardFlat.xaml
~~~

The "DashWidgetView.xaml" contains the common template that will be used in all of the dashboards pages.

The common views

Common views are ContentViews that are used often more than once in an app.

~~~
   Grial
    |_ Views
        |_ Common               
            |_ Badge.xaml
            |_ BrandBlock.xaml
            |_ CircleIcon.xaml
            |_ CustomNavBar.xaml
~~~

To visualize them simply run the sample app and go to:

~~~
Grial Theme > Grial Common Views
~~~