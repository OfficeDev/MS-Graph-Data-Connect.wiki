Azure Data Factory allows you to bring the rich organizational data in your Office 365 tenant into Azure in a scalable way and build analytics applications and extract insights based on these valuable data assets.  Integration with Privileged Access Management provides secured access control for the valuable curated data in Office 365.  For more information on Managed Access to Microsoft Graph in Microsoft Azure, please refer to this link.

This article outlines how to use the Copy Activity in Azure Data Factory to copy data from Office 365 into Azure.  It builds on the [copy activity overview article](https://docs.microsoft.com/en-us/azure/data-factory/copy-activity-overview) that presents a general overview of copy activity.

For now, you can only copy data from Office 365 into [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage), [Azure Data Lake Storage Gen1](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store), and [Azure Data Lake Storage Gen2 (Preview)](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage) in [JSON format](https://docs.microsoft.com/en-us/azure/data-factory/supported-file-formats-and-compression-codecs#json-format) (type setOfObjects).  If you want to load Office 365 into other types of data stores or in other formats, please [let us know](https://feedback.azure.com/forums/270578-data-factory).

## Important
    
* Only Office 365 tenants located in North American Office 365 region are supported at this time.
* The Azure subscription containing the data factory and the sink data store must be under the same Azure Active Directory (Azure AD) tenant as Office 365.
* The Azure subscription containing the data factory and the sink data store must be located in Azure US (East US 2, Central US, etc.).  
* If you are loading Office 365 data into Azure Data Lake Storage Gen1 as destination, make sure you are using [service principal authentication](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store#using-service-principal-authentication) when defining the Linked Service to Azure Data Lake Storage Gen1 and not using [managed service identity authentication](https://docs.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store#using-managed-service-identity-authentication).

## Prerequisites
To copy data from Office 365 into Azure, you need to complete the following prerequisite steps:
* Complete the onboarding steps described [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/On-boarding).
* Create and configure an Azure AD web application in Azure Active Directory.  For instructions, see [Create an Azure AD application](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal#create-an-azure-active-directory-application).
   > **NOTE:** While creating credentials set the expiry to "Never Expire". Otherwise all installed instances of your azure marketplace application will fail once the creds expire.

* Make note of the following values, which you will use to define the linked service for Office 365:
  * Tenant ID.  For instructions, see [Get tenant ID](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal#get-tenant-id).
  * Application ID and Application key.  For instructions, see [Get application ID and authentication key](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal#get-application-id-and-authentication-key).
  * Add the user identity who will be making the data access request as the owner of the Azure AD web application (from the Azure AD web application > Settings > Owners > Add owner).

![Adding owner](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/managedapp-appowners.png)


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
|office365TenantId|Azure AD tenant ID to which the Office 365 account belongs.|Yes|
|servicePrincipalTenantId|Specify the tenant information under which your Azure AD web application resides.|Yes|
|servicePrincipalId|Specify the application's client ID.|Yes|
|servicePrincipalKey|Specify the application's key. Mark this field as a SecureString to store it securely in Data Factory.|Yes|
|connectVia|The Integration Runtime to be used to connect to the data store.  If not specified, it uses the default Azure Integration Runtime.|No|

   > **NOTE:** When publishing a managed application to the Azure Marketplace, the office365TenantId will be the installer's Azure AD tenant ID (which is the same as the Office 365 tenant ID) and the servicePrincipalTenantId will be the application developer's Azure AD tenant ID. 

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

## Samples

Listed below are samples that should enable you to bootstrap into successfully copying data from Office 365.

1. [Create a pipeline via the ADF UX](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Using-Azure-Data-Factory-UI-to-configure-pipeline-for-copying-Office-365-data-into-Azure)

2. [Create a pipeline with ARM template and deploy with Powershell](https://github.com/OfficeDev/ManagedAccessMSGraph/tree/master/ARMTemplates) : The following include samples to do the following and more! 
   * Hello World Sample
   * Incremental sync using
       * SQL watermark table
       * Tumbling Window Trigger 
   * Samples for different support sinks
       * Azure Blob
       * ADLS Gen 1
       * ADLS Gen 2

If you have requests for other samples or would like to contribute, please reach out to us [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us)
      
