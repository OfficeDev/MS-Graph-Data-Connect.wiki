Azure Data Factory allows you to bring the rich organizational data in your Office 365 tenant into Azure in a scalable way and build analytics applications and extract insights based on these valuable data assets.  Integration with Privileged Access Management provides secured access control for the valuable curated data in Office 365.  For more information on Managed Access to Microsoft Graph in Microsoft Azure, please refer to this link.

This article outlines how to use the Copy Activity in Azure Data Factory to copy data from Office 365 into Azure.  It builds on the [copy activity overview article](https://docs.microsoft.com/en-us/azure/data-factory/copy-activity-overview) that presents a general overview of copy activity.
Supported Scenarios

For now, you can only copy data from Office 365 into [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage), [Azure Data Lake Storage Gen1](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store), and [Azure Data Lake Storage Gen2 (Preview)](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage) in [JSON format](https://docs.microsoft.com/en-us/azure/data-factory/supported-file-formats-and-compression-codecs#json-format) (type setOfObjects).  If you want to load Office 365 into other types of data stores or in other formats, please [let us know](https://feedback.azure.com/forums/270578-data-factory).

## Important
* Only Office 365 tenants located in North American Office 365 region are supported at this time.
* The Azure subscription containing the data factory and the sink data store must be under the same Azure Active Directory (Azure AD) tenant as Office 365.
* The Azure subscription containing the data factory and the sink data store must be located in the East US 2 region.  
* If you are loading Office 365 data into Azure Data Lake Storage Gen1 as destination, make sure you are using [service principal authentication](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store#using-service-principal-authentication) when defining the Linked Service to Azure Data Lake Storage Gen1 and not using [managed service identity authentication](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store#using-managed-service-identity-authentication).

## Prerequisites
To copy data from Office 365 into Azure, you need to complete the following prerequisite steps:
* Complete the onboarding steps described [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/On-boarding).
* Create and configure an Azure AD web application in Azure Active Directory.  For instructions, see [Create an Azure AD application](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal#create-an-azure-active-directory-application).
* Make note of the following values, which you will use to define the linked service for Office 365:
  * Tenant ID.  For instructions, see [Get tenant ID](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal#get-tenant-id).
  * Application ID and Application key.  For instructions, see [Get application ID and authentication key](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal#get-application-id-and-authentication-key).
  * Add the user identity who will be making the data access request as the owner of the Azure AD web application (from the Azure AD web application > Settings > Owners > Add owner).
## Getting started
You can create a pipeline with a copy activity by using one of the following tools or SDKs.  Select a link to go to a tutorial with step-by-step instructions to create a pipeline with a copy activity. 
* [Azure portal](https://docs.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
* [.NET SDK](https://docs.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-dot-net)
* [Python SDK](https://docs.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python)
* [Azure PowerShell](https://docs.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-powershell)
* [REST API](https://docs.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-rest-api)
* [Azure Resource Manager template](https://docs.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template)

The following sections provide details about properties that are used to define Data Factory entities specific to Office 365 connector.

## Linked service properties

The following properties are supported for Office 365 linked service:

|Property       |Description                                |Required|
|---------------|-------------------------------------------|:------:|
|type|The type property must be set to: Office365|Yes|
|office365TenantId|Azure tenant ID to which the Office 365 account belongs.|Yes|
|servicePrincipalTenantId|Specify the tenant information under which your Azure AD web application resides.|Yes|
|servicePrincipalId|Specify the application's client ID.|Yes|
|servicePrincipalKey|Specify the application's key. Mark this field as a SecureString to store it securely in Data Factory.|Yes|
|connectVia|The Integration Runtime to be used to connect to the data store.  If not specified, it uses the default Azure Integration Runtime.|No|

### Example:  
    {  
        "name": "Office365LinkedService",
        "properties": {
            "type": "Office365",
            "typeProperties": {
                "office365TenantId": "<Office 365 tenant id>",
                "servicePrincipalTenantId": "<AAD app service principal tenant id>",
                "servicePrincipalId": "<AAD app service principal id>",
                "servicePrincipalKey": {
                    "type": "SecureString",
                    "value": "<AAD app service principal key>"
                }
            }
        }
    }

## Dataset properties
To copy data from Office 365, set the type property of the dataset to Office365Table.  The following properties are supported:

|Property|	Description|	Required|
|---------------|-------------------------------------------|:------:|
|type|The type property of the dataset must be set to: Office365Table|Yes|
|tableName|Name of the dataset to extract from Office 365.  The following datasets are currently supported: <ul><li>BasicDataSet_v0.Contact_v0</li><li>BasicDataSet_v0.Event_v0</li><li>BasicDataSet_v0.Message_v0</li><li>BasicDataSet_v0.SentItem_v0</li><li>BasicDataSet_v0.User_v0</li></ul>|Yes|
|predicate|A predicate expression that can be used to filter the specific rows to extract from Office 365.  The predicate is supported on the following columns of Office 365 dataset:<ul><li>BasicDataSet_v0.Contact_v0<ul><li>CreatedDateTime</li><li>LastModifiedDateTime</li></ul><li>BasicDataSet_v0.Event_v0<ul><li>CreatedDateTime</li><li>LastModifiedDateTime</li></ul><li>BasicDataSet_v0.Message_v0<ul><li>CreatedDateTime</li><li>LastModifiedDateTime</li><li>ReceivedDateTime</li><li>SentDateTime</li></ul><li>BasicDataSet_v0.SentItem_v0<ul><li>CreatedDateTime</li><li>LastModifiedDateTime</li><li>ReceivedDateTime</li><li>SentDateTime</li></ul><li>BasicDataSet_v0.User_v0<ul><li>None</li></ul></li></ul>|No|

The predicate expression is defined as two predicates joined by an AND operator. 
### Example:
    {
        "name": "Office365Table1",
        "properties": {
            "type": "Office365Table",
            "linkedServiceName": {
                "referenceName": "<Office 365 linked service name>",
                "type": "LinkedServiceReference"
            },
            "structure": [
                {
                    "name": "ReceivedDateTime",
                    "type": "datetime"
                },
                {
                    "name": "SentDateTime",
                    "type": "datetime"
                },
                {
                    "name": "HasAttachments",
                    "type": "boolean"
                },
                {
                    "name": "InternetMessageId",
                    "type": "string"
                },
                {
                    "name": "Subject",
                    "type": "string"
                },
                {
                    "name": "Importance",
                    "type": "string"
                },
                {
                    "name": "ParentFolderId",
                    "type": "string"
                },
                {
                    "name": "Sender",
                    "type": "string"
                },
                {
                    "name": "From",
                    "type": "string"
                },
                {
                    "name": "ToRecipients",
                    "type": "string"
                },
                {
                    "name": "CcRecipients",
                    "type": "string"
                },
                {
                    "name": "BccRecipients",
                    "type": "string"
                },
                {
                    "name": "ReplyTo",
                    "type": "string"
                },
                {
                    "name": "ConversationId",
                    "type": "string"
                },
                {
                    "name": "UniqueBody",
                    "type": "string"
                },
                {
                    "name": "IsDeliveryReceiptRequested",
                    "type": "boolean"
                },
                {
                    "name": "IsReadReceiptRequested",
                    "type": "boolean"
                },
                {
                    "name": "IsRead",
                    "type": "boolean"
                },
                {
                    "name": "IsDraft",
                    "type": "boolean"
                },
                {
                    "name": "WebLink",
                    "type": "string"
                },
                {
                    "name": "CreatedDateTime",
                    "type": "datetime"
                },
                {
                    "name": "LastModifiedDateTime",
                    "type": "datetime"
                },
                {
                    "name": "ChangeKey",
                    "type": "string"
                },
                {
                    "name": "Categories",
                    "type": "string"
                },
                {
                    "name": "Id",
                    "type": "string"
                },
                {
                    "name": "Attachments",
                    "type": "string"
                }
            ],
            "typeProperties": {
                "tableName": "BasicDataSet_v0.Message_v0",
                "predicate": "CreatedDateTime >= 2018-07-11T16:00:00.000Z AND CreatedDateTime <= 2018-07-18T16:00:00.000Z"
            }
        }  
    }

## Copy activity properties
For a full list of sections and properties available for defining activities, see the [Pipelines](https://docs.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities) article.  No additional properties are supported in the copy activity source section.
### Example:
        "activities": [
            {
                "name": "CopyFromO365ToBlob",
                "type": "Copy",
                "inputs": [
                    {
                        "referenceName": "<Office 365 input dataset name>",
                        "type": "DatasetReference"
                    }
                ],
                "outputs": [
                    {
                        "referenceName": "<output dataset name>",
                        "type": "DatasetReference"
                    }
                ],
                "typeProperties": {
                    "source": {
                        "type": "Office365Source"
                    },
                    "sink": {
                        "type": "BlobSink"
                    }
                }
            }
        ]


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

* If this is the first time you are requesting data for this context, you will see the status as “RequesetingConsent”. For steps on how to approve the request using Privileged Access Management, see [Privileged Access Management](https://docs.microsoft.com/en-us/Office365/Enterprise/privileged-access-management-in-office-365#managed-access-to-microsoft-graph-in-microsoft-azure).
 
* Once the consent is provided, the pipeline run will show as completed.
![Validate](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/validate.png)

* Now go to the destination Azure Blob Storage and verify that Office 365 data has been extracted in JSON format.
