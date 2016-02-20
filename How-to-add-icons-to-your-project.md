## For iOS:

Add the **fontawesome-webfont.ttf** to **Resources** and set it to **"Always copy"**. Just like in the sample app.

Then add this to your **info.plist** file:

```
<key>UIAppFonts</key>
	<array>
		<string>fontawesome-webfont.ttf</string>
	</array>
```

**NOTE:** It seems there is another option for **info.plist**, the **'Fonts provided by application'** entry.



## For Android:

Create a class 
~~~
/Renderers/CustomFontLabelRenderer.cs 
~~~
take the content from Grial's sample project.


Add the 
~~~
fontawesome-webfont.ttf
~~~
to the 
~~~
/Assets/
~~~
 folder. 

Select the file, and make sure the Build Action is set to **"AndroidAsset"** in the Properties tab. Should be like that by default.

Add the **CustomFontLabelRenderer** to your **AssemblyInfo**:

`[assembly: ExportRenderer(typeof(Label), typeof(YourCustomNamepaceHere.Renderers.CustomFontLabelRenderer))]`

