The best experience while working with Grial is to start a new project based on our sample provided with the purchased file.
This will be really smooth and fast for you to almost forget about the UI development.

In some other cases, people need to add Grial to an existing project, which could mean some extra work.

Here we will have a list of tips, workarounds, and FAQs related.

## FAQs

### Xamarin Forms 2.0 related
**Question:** While I try to run your sample I get the exception **"The propertyName of Label.XAlignProperty is not XAlign"**

**Answer:** You are using Xamarin Forms 2.0 which is not currently supported out of the box by Grial 1.1.0.
Please refer to the following page in order to fix the issue:

https://github.com/UXDivers/Grial-UI-Kit-Bugs-1.1.0/wiki/Making-Grial-1.1.0-compatible-with-Xamarin-Forms-2.0

***


### Referencing artina dlls
**Question:** I'm presumably missing a reference in the iOS project. I've looked, but I can't spot what's missing.

**Answer:** It seems you maybe forgot to reference some dll from our. xam file?

Just in case, take a look below, once you extract the content form the .xam file you will see something like the following folder structure. You need to reference the dll files inside "lib" folder in order to have Grial working properly:


![image](https://cloud.githubusercontent.com/assets/15996999/11590259/b8c7750c-9a6d-11e5-9e62-6847adef0edc.png)
 
![image](https://cloud.githubusercontent.com/assets/15996999/11590268/c48c07b8-9a6d-11e5-8ac4-b13c22a65832.png)

![image](https://cloud.githubusercontent.com/assets/15996999/11590276/ce4af0ca-9a6d-11e5-843f-e1af4e38a4c0.png)


***


### Can't see my new color applied on Grial theme
**Question:**I changed AccentColor on the resource dictionary on App.xaml, but when I compile I cannot see any change

**Answer:** You need to make sure the files "Colors.tt" are placed correctly on your project structure both on Android and iOS.

Everytime you change any of the exported colors you **MUST** compile (On Xamarin Studio, Right click on "Colors.tt" > Tools > Process T4 Templates) to see your changes on your app.

Another thing you need to keep in mind is that **colors need to be in hexadecimal format with the alpha included**.

For instance, this is correct and will work fine:

~~~
<Color x:Key="AccentColor">#FFDA125F</Color>
~~~

...but this will not work:

~~~
<Color x:Key="AccentColor">#DA125F</Color>
~~~

...neither this one:

~~~
<Color x:Key="AccentColor">Red</Color>
~~~

For additional information please refer to on "Theme and branding of your app" section on "GettingStarted.md" file provided with your purchased copy of Grial.