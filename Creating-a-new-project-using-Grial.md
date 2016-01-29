## Overview

Typically Grial makes use of:

* Styles from App.xaml
* ContentViews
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

You will need to copy specific files from the Grial.droid Resources folder to your Android project.

For more detailed info please refer to the [Setting up Grial theme required files for Android](https://github.com/UXDivers/Grial-UI-Kit-Support-And-Issues/wiki/Adding-Grial-on-existing-project:-Setting-up-Grial-theme-required-files#android).
