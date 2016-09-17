## For iOS:

Add the **fontawesome-webfont.ttf** to **Resources** and set it to **"Always copy"**. Just like in the sample app.

Then add this to your **info.plist** file:

```
<key>UIAppFonts</key>
	<array>
		<string>fontawesome-webfont.ttf</string>
	</array>
```

**NOTE:** The display name for the **UIAppFonts** in the **info.plist** editor is **'Fonts provided by application'**.



## For Android:

Copy the **CustomFontLabelRenderer.cs** from Grial's sample project (located **Grial.Droid/Renderers/**). 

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

Register the **CustomFontLabelRenderer** custom renderer to your **AssemblyInfo**:

`[assembly: ExportRenderer(typeof(Label), typeof(YourCustomNamepaceHere.Renderers.CustomFontLabelRenderer))]`

