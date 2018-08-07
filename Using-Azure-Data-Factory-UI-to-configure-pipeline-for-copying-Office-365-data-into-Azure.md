
## Step-by-step instructions for using Azure Data Factory UI to configure pipeline for copying Office 365 data into Azure

### Create a data factory
1. On the left menu, select New > Data + Analytics > Data Factory:
![New Data Factory](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/New%20Data%20Factory.png)

2. In the New data factory page, provide values for the fields that are shown in the following image:
![Data Factory field population](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/New%20Data%20Factory%20Fields.png)

* **Name**: Enter a globally unique name for your Azure data factory. If you receive the error "Data factory name "LoadADLSDemo" is not available," enter a different name for the data factory. For example, you could use the name yournameADFTutorialDataFactory. Try creating the data factory again. For the naming rules for Data Factory artifacts, see [Data Factory naming rules](https://docs.microsoft.com/en-us/azure/data-factory/naming-rules).
* **Subscription**: Select your Azure subscription in which to create the data factory. 
* **Resource Group**: Select an existing resource group from the drop-down list, or select the Create new option and enter the name of a resource group. To learn about resource groups, see [Using resource groups to manage your Azure resources](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview). 
* **Version**: Select V2.
* **Location**: Select the location for the data factory. Only supported locations are displayed in the drop-down list. The data stores that are used by data factory can be in other locations and regions. 
3.	Select **Create**.
4.	After creation is complete, go to your data factory. You see the Data Factory home page as shown in the following image:
![Data Factory home page](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/Data%20Factory%20home%20page.png)

5.	Select the Author & Monitor tile to launch the Data Integration Application in a separate tab.
6.	Add the following feature flag to the end of the browser URL and hit enter:
https://datafactoryv2.azure.com....&feature.office365=true

### Create Pipeline
* On the Let's get started page, select Create pipeline.
![Create pipeline](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/Create%20pipeline.png)

* In the General tab for the pipeline, enter CopyPipeline for Name of the pipeline.
* In the Activities tool box, expand the Data Flow category, and drag and drop the Copy activity from the tool box to the pipeline designer surface. Specify CopyFromOffice365ToBlob as activity name.
![Copy activity name](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/copy%20activity%20general.png)

### Configure source
* Go to the Source tab. Select + New to create a source dataset. 
* In the New Dataset window, select Office 365, and then select Finish.
![Office 365 Dataset](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/configure%20source.png)
 
* You see a new tab opened for blob dataset. On the General tab at the bottom of the Properties window, enter SourceOffice365Dataset for Name.  
![Dataset name](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/copy%20activity%20name.png)

* Go to the Connection tab of the Properties window. Next to the Linked service text box, select + New.
![Dataset connection](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/copy%20activity%20new%20connection.png)

* In the New Linked Service window, enter Office365LinkedService as name, enter the service principal ID and service principal key, then select Save to deploy the linked service.
![Service principal](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/copy%20activity%20service%20principal%20id%20and%20key.png)
 
* After the linked service is created, you are back in the dataset settings.  Next to “Table”, choose the down-arrow to expand the list of available Office 365 datasets, and choose BasicDataSet_v0.Contact_v0 from the drop-down list:
![Select table](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/copy%20activity%20contact%20dataset.png)
 
* Go to the Schema tab of the Properties window and select Import Schema.  Notice that the schema and sample values for Contact dataset is displayed.
![Schema](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/copy%20activity%20schema.png) 

* Now, go back to the pipeline Source tab, confirm that SourceBlobDataset is selected.
![Confirm](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/confirm%20source.png)

### Configure sink
* Go to the Sink tab, and select + New to create a sink dataset.
![New sink](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/new%20sink.png)

* In the New Dataset window, select Azure Blob Storage and then select Finish.  In this tutorial, you copy Office 365 data into an Azure Blob Storage.
![Sink type](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/sink%20type.png)
 
* On the General tab of the Properties window, in Name, enter OutputBlobDataset.
* Go to the Connection tab of the Properties window. Next to the Linked service text box, select + New.
![Sink linked service](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/sink%20linked%20service.png)

* In the New Linked Service window, enter AzureStorageLinkedService as name, select your storage account from the Storage account name list, then select Save to deploy the linked service.
![Sink storage account](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/sink%20storage%20account.png)

* After the linked service is created, you are back in the dataset settings. Next to File path, select Browse to choose the output folder where the Office 365 data will be extracted to.  Under “File Format Settings”, next to File Format, choose “JSON format”, and next to File Pattern, choose “Set of objects”.
![Sink settings](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/sink%20connection%20config.png)
   > **NOTE:** Output folders per copy activity must be unique if there are multiple copy activities in one pipeline.

Go to the tab with the pipeline, and in Sink Dataset, confirm that OutputBlobDataset is selected.

### Validate the pipeline
To validate the pipeline, select Validate from the tool bar.
You can see the JSON code associated with the pipeline by clicking Code on the upper-right.

### Publish the pipeline
In the top toolbar, select Publish All. This action publishes entities (datasets, and pipelines) you created to Data Factory.
![Publish](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/publish.png)

### Trigger the pipeline manually
* Select Trigger on the toolbar, and then select Trigger Now. On the Pipeline Run page, select Finish. 
* Go to the Monitor tab on the left. You see a pipeline run that is triggered by a manual trigger. You can use links in the Actions column to view activity details and to rerun the pipeline.
![Manual trigger](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/manual%20trigger.png)

* To see activity runs associated with the pipeline run, select the View Activity Runs link in the Actions column. In this example, there is only one activity, so you see only one entry in the list. For details about the copy operation, select the Details link (eyeglasses icon) in the Actions column.
![View activity runs](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/activity%20runs.png)

* If this is the first time you are requesting data for this context, you will see the status as “RequestingConsent”. For steps on how to approve the request using Privileged Access Management, see [Privileged Access Management](https://docs.microsoft.com/en-us/Office365/Enterprise/privileged-access-management-in-office-365#managed-access-to-microsoft-graph-in-microsoft-azure).
 
* Once the consent is provided, the pipeline run will show as completed.
![Validate](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/validate.png)

* Now go to the destination Azure Blob Storage and verify that Office 365 data has been extracted in JSON format.
