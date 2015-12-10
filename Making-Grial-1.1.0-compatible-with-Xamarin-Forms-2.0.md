## Making Grial 1.1.0 compatible with Xamarin Forms 2.0
**Question:** How can I make Grial run over Xamarin Forms 2.0?"**

**Answer:** 
You will have to find and replace globally in your project: 

- **XAlign** for **HorizontalTextAlignment** 

and 

- **YAlign** for **VerticalTextAlignment**.
 
And that will be all :)

For more info check:
https://developer.xamarin.com/releases/xamarin-forms/xamarin-forms-2.0/2.0.0/