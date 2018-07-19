# Overview

Azure Managed Applications enables you to offer your cloud solutions to internal and external customers. You define the infrastructure for the solution, and the terms for ongoing management of the solution. The billing for your solution is handled through Azure billing. For more information about Managed Applications go [here](https://docs.microsoft.com/en-us/azure/managed-applications/overview).

### Types of Managed Applications
* **Service catalog**: The service catalog is an internal catalog of approved solutions for users in an organization. 
* **Marketplace**: Vendors wishing to bill for their services can make a managed application available through the Azure marketplace. After the vendor publishes an application, it's available to users outside the organization. 

![Publish internally or externally](https://docs.microsoft.com/en-us/azure/managed-applications/media/overview/manage_app_options.png)

For more information, see [Create service catalog application](https://docs.microsoft.com/en-us/azure/managed-applications/publish-service-catalog-app) and [Create a marketplace application](https://docs.microsoft.com/en-us/azure/managed-applications/publish-marketplace-app)

### Azure Managed Application to copy Office 365 data

The Azure Managed App on Office 365 can be broken down into 3 components:

- Data Ingestion from Office 365 via Managed access to Microsoft Graph in Microsoft Azure
- Data processing/analytics to produce intelligent data
- UX to surface the intelligent data

We will be covering here, a high-level overview of creating a managed application to copy Office 365 data and share a sample.

### Recommended Reading

- [Azure Data Factory](https://docs.microsoft.com/en-us/azure/data-factory/)
- [Azure Data Lake Analytics](https://docs.microsoft.com/en-us/azure/data-lake-analytics/)
- [Azure Managed App](https://docs.microsoft.com/en-us/azure/managed-applications/)
- [Running an Azure Data Factory Pipeline to copy Office 365 Data](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Run-Azure-Data-Factory-pipelines-to-copy-Office-365-Data)