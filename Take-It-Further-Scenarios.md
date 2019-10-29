## Scenario 1
Questions that require filter or multi turns. Example: Same question can have different answers when asked for different geography or domain.

**Suggested Solution:**  While setting up the KB, add in relevant metadata so the KB is able to filter on the questions based on the criteria provided. Before adding Qna pair inside Knowledge base follow the steps below to add metadata for each question:
-   click on “View Options” and then select “Show metadata”.
-   Next, select the + sign to add the key-value pair.

![KB MultiTurnUI](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/wiki/images/KB_MultiTurnUI.png)

For Ex: if you want the KB to be setup based on region and enable the KB answer user question depending on the user’s region, you can add the metadata as Region: US for the QnA pairs pertaining to the US region.

**Code Changes:**  Modify the app code to read data which will help to determine which QnA pairs can be retrieved from Knowledge Base depending on the filter criteria.

**Pros:**  Extensibility – Same app and knowledge base can be used for different regions, departments etc.

**Cons:**  The would be development effort costs associated to add the functionality to read user’s attributes or the data which will be used as the filter criterion.

## Scenario 2
 Change the default images used in the HR links tab to the ones of your choice.
 
**Suggested Solution:**  Default images used in HR links tab are stored in azure blob storage which was created during app deployment. To change these images, follow the steps outlined below:

-   Open [Microsoft Azure Explorer](https://portal.azure.com)
-   Navigate to same azure blob storage which was setup during deployment and select “tileimages” container

![Azure Blob UI](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/wiki/images/UploadBlobUI.png)

-   Upload new images in this container
-   Open the associated configurator web app. You will be able to see the new images when adding/editing a tile under the Image Url section in the data grid.   
 
 ![Azure Blob UI](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/wiki/images/HelpTiles.png)

**Pros:**  No code changes required and the updated images will be immediately visible to the config User in the config web app.

## Scenario 3
  Customize the app to deploy for a different department. For Ex: IT aka Contoso IT Support.

**Suggested Solution:**  Please follow the steps as outlined below to configure the app to be used for different departments:

-   Change the text references in the associated resource(.resx) files from HR to the department to which it should cater to.
-   Upload new images in same blob storage which was created during app deployment.
-   Update the app name, description, tab name and other details in the associated manifest json files for End User and Expert Team respectively.
-   Change welcome message as desired in configurator web app.

**Pros:**  Very minimal changes required.

## Scenario 4
Pin an existing HR policy site as a tab

**Suggested Solution:**  Please follow the steps as outlined below to add a static tab to the bot. If you do not have App Studio installed, please check the documentation provided [here](https://docs.microsoft.com/en-us/microsoftteams/platform/get-started/get-started-app-studio) on how to install it 


 1. Open App Studio on Teams by clicking on the three dots icon found in the left-hand ribbon on Teams. You will see the app you want to edit in the list of recently created apps in App Studio
 
 ![Azure Blob UI](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/wiki/images/app-studio.png)
 
 2. If the App that you are looking for is not there, Click on Import an Exiting App and navigate to the physical location of the [manifest](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/blob/master/Manifest/manifest_enduser.json) file and click on OK
 
 ![Azure Blob UI](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/wiki/images/app-studio2.png)
 
 3. Once you open the app in App Studio, go to Capabilities > Tabs
 
 ![Azure Blob UI](https://github.com/OfficeDev/microsoft-teams-hrsupport-app/wiki/images/app-studio3.png)
 
 4. Click on Add a personal tab and enter the following details and click on Save
     -  Name -  the name shown on the tab, 
     - Entity ID  - A user-defined ID that uniquely identifies the tab
     - Content URL - The content URL to show in the tab
     - WebsiteURL - The URL to the full chrome content to display in the default browser
 5. Ensure the URLs you add are referenced in the ValidDomains section of the manifest. If the domains are not added,it could result in a blank tab
 
 If you need any more details on adding static tabs, please check the documentation provided [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/tabs/tabs-static)