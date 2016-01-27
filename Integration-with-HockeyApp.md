**Integration with HockeyApp**

The Xamarin.iOS application in the HealthClinic.biz sample uses the [HockeyApp SDK](http://hockeyapp.net/apps/) to report crashes and feedback. In file [src\MyHealth.Client.iOS\AppDelegate.cs](https://github.com/Microsoft/HealthClinic.biz/blob/master/src/MyHealth.Client.iOS/AppDelegate.cs), check the method FinishedLaunching() to view the code that HockeyApp needs in the application to report crashes. Here is the place where it´s necessary to set the App ID of the application created in HockeyApp.  

To use  this application with HockeyApp:  
Create a HockeyApp account at http://hockeyapp.net, check the box "I'm a developer". After creating the account, click on "New App" and you will be able to upload a build. For the iOS application, you will need to create an .ipa package.
To create the .ipa package: Open the Project Properties of the iOS project, select "iOS IPA Options" and select Ad-Hoc from the Configurations dropdown list. Check the box "Build Ad-Hoc IPA". Pair with the Mac and build the project. Look for the .ipa file in the Bin directory, and upload the file to the HockeyApp.
