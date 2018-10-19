Please use this as a general guide for answers to frequently asked questions. We aim to keep this up-to-date, however, if we cannot answer your question here, then please follow the guidelines here to reach out to us [contact us](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Contact-Us).

### What is Microsoft Graph data connect?

Microsoft Graph data connect brings Office 365 data and Azure resources to developers through a core data pipeline. This enables them to easily build intelligent applications with Microsoft's most valuable data and best development tools, all within the Microsoft secure cloud.

More info [here](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/Intro-to-Euclid.md)

### What is included in the Microsoft Graph data connect preview?

While we continue to add new features and expand the availability of our platform, there are a number of limitations that you should be aware of before trying out the platform.  We apologize if these limitations affect your scenario, please do let us know if you are blocked because of any of these limitations [Contact Us](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/Contact-Us.md).

* Please see which [datasets are supported](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Capabilities#datasets). We are working as quickly as we can to add more datasets and please check back often! 
* Please see which [regions of Office 365 organizations are supported]](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Capabilities#data-regions). Only Office 365 organizations homed in these regions may be used in Microsoft graph data connect while in preview.

### Where do I find sample ARM templates?

Sample ARM templates are [here](https://github.com/OfficeDev/MS-Graph-Data-Connect/tree/master/ARMTemplates)

### I am running into `Privileged Access Management is not enabled for the tenant…`. How do I fix this?

This is because your tenant has not opted in and enabled the Privileged Access Management feature. Please follow the instructions [here]()

### I am running into `Invalid autnN type ...`
Please make sure you are connecting to Exchange Online Powershell using multi-factor authentication. Please follow the instructions [here](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Approving-a-data-access-request).
You do not need to enable multi-factor authentication for your Office 365 organization in order to do this. Connecting with multi-factor authentication creates an OAuth token that is used by Privileged Access Management for signing your requests.

### I am running into `... is not digitally signed. You cannot run this script on the current`

Please run the following before in your Powershell window

   `Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process`

### I setup triggers in my ARM template, but they do not run.

Triggers by default, are not kicked off during the ARM template deployment. Please run the trigger via the UI or Powershell. If you want to run triggers by default, on deployment, please reference the following

### I kicked off a pipeline but only one of them completed, the rest seem to be stuck...?

Pipelines, by definition, consist of a set of activities to copy Office 365 Data. Each activity generates its own Privileged Access Management (PAM) Request. Please make sure you approve requests for all activities for a given pipeline

### An approver approved a data access request, how long is this valid for?

Requests approved by Office data request approvers are valid for 6 months for data access as long as the scope of the request remains the same. After 6 months, a new request will be triggered automatically for approval. Any changes to the shape of the data will also trigger a new PAM request flow.

### I am running into `Writing to 'AzureDataLakeStore' failed.  Message: The remote server returned an error: (403) Forbidden`

Please make sure to grant the SPN access to the destination ADLS store in the ARM template of your application:

`initialUser": "[parameters('destinationServicePrincipalAadId')]`

To get the AAD Id of the SPN, run the following command in Azure Powershell: 

`Get-AzureRmADServicePrincipal -SearchString "DisplayName of the SPN" | fl Id`



### I am running into something else?

Please follow the guidelines here to reach out to us [Contact Us](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/Contact-Us.md).


