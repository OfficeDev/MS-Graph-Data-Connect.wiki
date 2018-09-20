## Microsoft Graph Data Connect
#### Using Office 365 data with Azure analytics to build intelligent applications 

## Introduction 

Microsoft Graph Data Connect brings Office 365 data and Azure resources to software developers. This system enables both Independent Software Vendors (ISVs) and enterprise developers to build intelligent applications with organizations' most valuable data using best-in class development tools in Azure. Office 365 customers will gain innovative or industry-specific applications that enhance their productivity while keeping full control over their data.


This wiki contains important information to help you get started using Data Connect. Reference the side bar for important content and our documentation on the Microsoft Graph site for more overview information.

## Value

Managed Access to Microsoft Graph in Microsoft Azure brings Office 365 data and Azure resources to developers through a core data connection. This enables them to easily build intelligent applications with Microsoft's most valuable data and best development tools, all within the Microsoft secure cloud.

Office 365 contains the richest data in the world about workers and their workplace. It contains information on how people work, how they communicate, collaborate and manage their time. Bringing this data to Azure means that developers have the world's best development and hosting tools to work with this data. Microsoft is bringing along the secured control that customers expect to keep over their data.

Please refer to the sidebar (on the right) for details on the how to [configure your environment](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/On-boarding) for Managed Access to Microsoft Graph in Microsoft Azure, key concepts, background information, and samples with step-by-step tutorials.

## Scenarios

Managed Access to Microsoft Graph in Microsoft Azure caters to two primary personas: 
* ISVs building intelligent applications for all Office 365 customers
* Enterprise developers building intelligent applications on top of their own Office 365 data for everyone inside of their organization.

### Develop a pipeline with Office 365 data
This system enables developers to create new types of applications based on Office 365 data using the best tools available with Microsoft Azure. Developers can use Azure Data Factory to move Office 365 data into popular Azure data stores: Azure Data Lake Generation 1, Generation 2 or Azure Blob Storage. Once the data resides there, developers can then process the data with tools like HDInsight, analyze it with tools like Power BI or move it into an additional store, like Azure SQL Database. This data can then be utilized to service your application's end user scenario. 

Before the Azure Data Factory pipeline can move data from Office 365, a data request consent is sent to customer's Office 365 administrator-designated data approvers.  Data movement begins only upon approval by the data approvers. 

To get started developing with our platform, reference our getting started section on [setting up an ADF pipeline with Office 365 data](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Run-Azure-Data-Factory-pipelines-to-copy-Office-365-Data). 

### Publish your application 
After developing an application using this system, developers can make that application available to others (either in their organization or more broadly). Managed Access to Microsoft Graph in Microsoft Azure leverages [Azure Managed Applications](https://docs.microsoft.com/en-us/azure/managed-applications/overview) to make these applications available to others through the Microsoft Azure Marketplace.  Azure Managed Applications allows ISVs and enterprise developers to deliver turn-key solutions to their customers.  Customers deploy these managed applications in their subscriptions while the vendors (ISV and Enterprise developer) will manage and support these applications. Application vendors can also apply [policies](https://docs.microsoft.com/en-us/azure/managed-applications/overview#azure-policy) to their applications, such as encryption or auditing, to give their customers the peace of mind that their data is being handled in a secure and compliant manner. Applications can be published either to [Azure Marketplace](https://docs.microsoft.com/en-us/azure/managed-applications/publish-marketplace-app) or the [Azure service catalog](https://docs.microsoft.com/en-us/azure/managed-applications/publish-service-catalog-app).

Customers installing the application will see the terms of service, the data that is required, and price for each application SKU. Once the purchaser specifies the users to process, the resources are provisioned. This includes the Data Factory pipeline that begins extracting data. The purchaser is given a ReadMe from the developer author about when to expect the installation to be complete, how to use the application, and how to get support.

## Providing feedback 
We welcome contributions by submitting bug reports, suggesting new features, commenting on new ideas, or even by submitting pull requests.

If you have any questions, feedback or are having trouble finding any information, please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us). We want to hear from you!