**Cordova app**

The "Doctor" mobile app is written using Visual Studio Tools for Apache Cordova. The same code runs on Android devices, Windows Phone and iPhone.   

Open solution 05_Demos_Cordova in Visual Studio. If the "Dependencies" folder in Solution Explorer shows "Not installed", right click on Dependencies > Restore Packages.  

Run the default Gulp task: open Task Runner Explorer in Visual Studio, and you will see the list of tasks.  
![](https://github.com/alinapopa/Images/blob/master/HealthClinicWiki/Cordova/defaulttask.png)  

Right-click the "default" task then click on "Run". Build the solution.  
To run the Cordova application on Android emulator: set "Solution Platform" to Android, then choose VS Emulator.  
![](https://github.com/alinapopa/Images/blob/master/HealthClinicWiki/Cordova/androidemulator.png)

To run on Windows Phone emulator, set "Solution Platform" to Windows Phone, then choose "Mobile Emulator".  
![](https://github.com/alinapopa/Images/blob/master/HealthClinicWiki/Cordova/windowsphoneemulator.png)  

The application will look like below:  
![![](https://github.com/alinapopa/Images/blob/master/HealthClinicWiki/Cordova/wp.png)  

To be able to build the Cordova app for iOS, the Mac needs to have Node.js, XCode and the VS Remote Agent installed. Visual Studio connects to the remote agent on the Mac to build the application. Detailed instructions for set up and run are at https://taco.visualstudio.com/en-us/docs/ios-guide/. 

