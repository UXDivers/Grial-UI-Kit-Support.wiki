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

## Custom Renderers

Grial makes use of several custom renderers declared on each platform through its own AssemblyInfo.cs file.
So in order to get them available for your project you will need to add them to your AssemblyInfo.cs files on each project (PCL, Android, iOS).