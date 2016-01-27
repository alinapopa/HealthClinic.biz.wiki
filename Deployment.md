1. Open 10_Demos_Deployment.sln solution.  

2. Click on Deploy>New Deployment.  
3. Connect to the Azure Subscription.  
4. Create a new Resource Group to contain all the backend services. The name must be unique is the selected subscription.  
5. Click on “deploy”.  
6. After completing the task, all the resources will be created inside the selected Resource Group.  
7. Open the 01_Demos_ASPNET5.sln solution to deploy the backend services.  
8. In the appsettings.json files it´s possible to change the default credentials that are needed to connect to the private web site.  
9. Select MyHealth.Web project and click on “publish”.  
10. Select the right Azure Subscription and navigate to the Azure WebApp created in the first steps.  
11. Click on “Ok”.  
12. In the Settings page, set the right DNX version: rc1-update1.  
13. Click on “Publish”.  
14. After completing the deployment a new browser will be opened with the HealthClinic WebSite.  
15. Click on “private area” and use the credentials stored in the settings file to access to this area.  
16. Open the 06_Demos_MobileApp.sln solution to the deploy the MobileApp backend.  
17. Click on “Publish” and choose the mobileapp service.  
18. Click on “Publish”. A new browser will be opened after completing the deployment.
 
