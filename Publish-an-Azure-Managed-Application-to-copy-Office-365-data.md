# Overview

Azure Managed Applications enables you to offer your cloud solutions to internal and external customers. You define the infrastructure for the solution and the terms for ongoing management of the solution. The billing for your solution is handled through Azure billing. For more information about Managed Applications go [here](https://docs.microsoft.com/en-us/azure/managed-applications/overview).

## Types of Managed Applications
* **Service catalog**: The service catalog is an internal catalog of approved solutions for users in an organization. 
* **Marketplace**: Vendors wishing to bill for their services can make a managed application available through the Azure marketplace. After the vendor publishes an application, it's available to users outside the organization. 

![Publish internally or externally](https://docs.microsoft.com/en-us/azure/managed-applications/media/overview/manage_app_options.png)

For more information, see [Create service catalog application](https://docs.microsoft.com/en-us/azure/managed-applications/publish-service-catalog-app) and [Create a marketplace application](https://docs.microsoft.com/en-us/azure/managed-applications/publish-marketplace-app)

## Azure Managed Application to copy Office 365 data

The Azure Managed App on Office 365 can be broken down into 3 components:

- Data ingestion from Office 365 via Microsoft Graph data connect
- Data processing/analytics to produce intelligent data
- UX to surface the intelligent data

This article contains a high-level overview of creating a managed application to copy Office 365 data and includes a sample.

## Recommended Reading

We recommend you familiarize yourself with the following concepts before proceeding to the next section:

- [Azure Data Factory](https://docs.microsoft.com/en-us/azure/data-factory/)
- [Azure Data Lake Analytics](https://docs.microsoft.com/en-us/azure/data-lake-analytics/)
- [Azure Managed App](https://docs.microsoft.com/en-us/azure/managed-applications/)
- [Running an Azure Data Factory Pipeline to copy Office 365 Data](https://docs.microsoft.com/en-us/azure/data-factory/connector-office-365)

## Create a Managed Application to Copy Office 365 data

### Overview

In order to create a managed application, you need to perform the following steps:

> 
> * Create a data factory with a pipeline to copy Office 365 data
> * Create a managed application
> * Publish a managed application application.

### Step 1: Create a data factory with a pipeline to copy Office 365 data

Please following the instructions [here](https://docs.microsoft.com/en-us/azure/data-factory/connector-office-365) to create a pipeline to move data from Office 365 into Azure. You should use the data factory to perform data processing to output intelligent data for consumption.

Please save the ARM template created in this step. This will need to be used in the **mainTempate.json** file for the service catalog deployment.

### Step 2: Create a managed application 

Please follow the instructions to
1. [Create the resource template](https://docs.microsoft.com/en-us/azure/managed-applications/publish-service-catalog-app#create-the-resource-template), the rest of this section go into details on how to customize the resource template with the core components of an application built on top of Microsoft Graph data connect.
2. [Create the user interface definition](https://docs.microsoft.com/en-us/azure/managed-applications/publish-service-catalog-app#create-the-user-interface-definition)

#### Office 365 Data Pipeline

Please put the referenced ARM template in Step 1 in **mainTempate.json**

#### Office 365 Destination ADLS Account

In your **mainTempate.json** this creates the destination Data Lake store in the customer's subscription used in the ADF pipeline for the data output. The account also creates `diagnosticSettings` with `AuditStorageAccount` as the store to collect `audit` and `requests` logs.

> * Note: Please make sure the data factory from Step 1 uses the same destination ADLS account.

```
   {
      "type": "Microsoft.Storage/storageAccounts",
      "name": "[variables('auditStorageAccountName')]",
      "apiVersion": "2016-01-01",
      "location": "[resourceGroup().location]",
      "sku": {
        "name": "[variables('auditStorageAccountSku')]"
      },
      "kind": "Storage",
      "properties": {}
    },
    {
      "type": "Microsoft.DataLakeStore/accounts",
      "name": "[variables('destinationAdlsAccountName')]",
      "comments": "Creates the destination Data Lake store in the customer's subscription used in the ADF pipeline for the data output.",
      "location": "[resourceGroup().location]",
      "dependsOn": [
        "[variables('auditStorageAccountName')]"
      ],
      "apiVersion": "2016-11-01",
      "properties": {
        "initialUser": "<The AAD ID of the SPN to be granted access to the destination Data Lake store>",
        "newTier": "Consumption",
        "encryptionState": "Enabled",
        "encryptionConfig": {
          "type": "ServiceManaged"
        }
      },
      "resources": [
        {
          "type": "providers/diagnosticSettings",
          "name": "Microsoft.Insights/current",
          "dependsOn": [
            "[concat('Microsoft.DataLakeStore/accounts/', variables('destinationAdlsAccountName'))]",
            "[concat('Microsoft.Storage/storageAccounts/', variables('auditStorageAccountName'))]"
          ],
          "apiVersion": "2017-05-01-preview",
          "properties": {
            "name": "current",
            "storageAccountId": "[resourceId('Microsoft.Storage/storageAccounts', variables('auditStorageAccountName'))]",
          }
        }
      ]
    }
```

#### Schedule deployment to start trigger

The ARM template created in Step 1, only deploys the resource for the trigger definition. In order, to invoke the trigger on app installation you will need to add the following to the the **mainTempate.json** for the same named trigger. 

> * Unless you have a preset time as your trigger start time, a parameter in the **createUiDefinition.json** can be used to pass in a desired start time to run your pipeline

```
    {
      "type": "Microsoft.DataFactory/factories/triggers/status",
      "name": "[concat(variables('dataFactoryName'), '/', variables('triggerName'), '/start')]",
      "apiVersion": "2017-09-01-preview",
      "dependsOn": [
        "[concat('Microsoft.DataFactory/factories/', variables('dataFactoryName'), '/triggers/', variables('triggerName'))]"
      ],
      "properties": {}
    },
```

### Step 3: Publish a managed application

* To publish your application for consumption within your organization: [Publish a service catalog application](https://docs.microsoft.com/en-us/azure/managed-applications/publish-service-catalog-app#package-the-files)
* To publish your application for all Azure customers in the Azure Marketplace: [Publish an Azure Marketplace application](https://docs.microsoft.com/en-us/azure/managed-applications/publish-marketplace-app) 

### Sample

For a more detailed example that creates a managed application using Office 365 data to express, via a web application, the relationship strength between employees in an organization, please look at the [WhoKnowsWho sample](https://github.com/OfficeDev/MS-Graph-Data-Connect/tree/master/ManagedApp).