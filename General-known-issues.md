## Grial on Xamarin.Forms 2.3.3.+ issues
* [Cannot compile T4 templates](https://github.com/UXDivers/Grial-UI-Kit-Support/wiki/Can't-compile-T4-templates)
* ['System.DateTime' Error](https://github.com/UXDivers/Grial-UI-Kit-Support/wiki/'System.DateTime'-Error)
* ['Grial may slow down your iPhone' Error](https://github.com/UXDivers/Grial-UI-Kit-Support/issues/118)
 
## iOS app crashes 
https://github.com/UXDivers/Grial-UI-Kit-Bugs-1.1.0/wiki/App-will-crashes-on-startup-with-an-exception-about-not-finding-the-UXDivers.Artina.Shared.iOS.dll

## Visual Studio 2015 Community

### Grial theme compilation generates blank lines 

**Issue:** 
> When I “run custom tool” on the colors.tt file in the sample solution It generates an XML file with a dozen or so blank links at the top. That in turn generates some compiler errors.

**Solution:** The current workaround is just to remove extra lines manually after compilation.

---

**Issue:**
> The Xamarin.Forms version in a File->New Solution in Xamarin Studio is not the same as in the Grial Sample. If updating the new solution, Xamarin.Forms 2.0 is downloaded, which isn't supported yet.

**Solution:** Run the follwing command in the Package Console in Visual Studio, when you have your newly created solution open:
~~~
Update-Package Xamarin.Forms -version 1.5.0.6447
~~~
Sadly this is only possible in Visual Studio (on Windows), as the Package Console cannot be used in Xamarin Studio.

---