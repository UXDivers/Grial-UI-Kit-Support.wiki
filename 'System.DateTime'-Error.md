This problems occurs on `"ThemePage.xaml"` when **XAMLC** is enabled (in our sample).

You will need to remove the following:

`"xmlns:sys="clr-namespace:System;assembly=mscorlib""`

...then you will need to remove this too:

`"Date="{x:Static sys:DateTime.Now}"`

If you need that for some reason you will need to find another way to set the Date property (like for instance through a Binding).