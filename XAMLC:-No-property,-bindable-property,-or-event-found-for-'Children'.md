Hi guys...BTW happy new year :)

We are making a big progress with Grial's update.

I lost a lot of time yesterday with a CRAZY bug related to XAMLC.
At least with my Xamarin Studio version 5.10.1 (build 6) on Windows I found this error while compiling:

**No property, bindable property, or event found for 'Children'**

What triggers that bug seems to be comments inside your XAML code!

Hope this could help someone else since it took me a lot of time to find the reason.

### Update

I found the specific reason:

![image](https://cloud.githubusercontent.com/assets/15996999/12086588/580f6eae-b2aa-11e5-9a2f-f7c0aeab302a.png)

While I was adding comments I accidentally commented something within a comment...sadly there where no visual clues on editor to let me know that and the compilation message was absolutely confusing!
