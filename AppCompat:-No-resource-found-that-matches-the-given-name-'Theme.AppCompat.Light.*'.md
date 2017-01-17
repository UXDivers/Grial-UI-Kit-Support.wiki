If you get errors like:
~~~
AppCompat: No resource found that matches the given name 'Theme.AppCompat.Light.*' 
~~~
![](https://cloud.githubusercontent.com/assets/5318397/16856337/3e6a26cc-4a37-11e6-9d05-833aea34e171.png)

The issue is mostly related to Android packages on Xamarin.

Sometimes it is a problem with the cache of packages in AppData, related to your .local/share/Xamarin/zips, but could be others reasons.

There are different possible solutions to this issue, some of them work for some users while others not, so you will need to try the following possible solutions.

***TIP:*** make sure you update your Xamarin Forms packages following this guide:
https://developer.xamarin.com/guides/xamarin-forms/troubleshooting/
>The correct way to update is to right-click only on the Xamarin.Forms package and choose Update. Do not update all packages in the project or solution – if you do the above error will occur. 
Other packages that you have added to your project may also be updated individually, as long as they don't cause the Xamarin.Android.Support packages to update.


## The most "typical" scenario and fix is the following:

https://forums.xamarin.com/discussion/comment/233511/#Comment_233511
> the solution is removing old zip files and libraries from Xamarin folder and re-installing to project.

> In Mac OS :

> /Users/userName/.local/share/Xamarin/ remove each file except Mono for Android.

> Remove each nugget from your project folder, also remove bin and obj folder.

> Re-install libraries from Nuget ( Support libraries for example ) and rebuild.

> It might take a while because of downloading and unzipping process, but error will be gone.

## Alternative fixes

Sometimes this could be fixed simply by updating AppCompat package:
![](https://i.stack.imgur.com/tOTcr.png)
http://stackoverflow.com/questions/37780221/xamarin-no-resource-found-that-matches-the-given-names-appcompat


In case the above don't work for you, check also the following related issues:

1. https://github.com/UXDivers/Grial-UI-Kit-Support/issues/46
 * ...and its solution
https://forums.xamarin.com/discussion/comment/199447/#Comment_199447
2. https://github.com/UXDivers/Grial-UI-Kit-Support/issues/66
3. https://github.com/UXDivers/Grial-UI-Kit-Support/issues/57#issuecomment-232807447