This document outlines a variety of different capabilities that the platform currently supports. 

## Datasets 
Microsoft Graph data connect supports the following data sets today. To view the schemas for each data set, create a new data set in ADF and use the Schema tab to view it. More detailed steps are found in the UX walk through at the bottom of [Run Azure Data Factory pipelines to copy Office 365 Data](https://docs.microsoft.com/en-us/azure/data-factory/connector-office-365). 

If you would like to see additional data sets supported, please [let us know](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Contact-Us).

|Data set name|Description|
|-------------|-----------|
|BasicDataSet_v0.Contact_v0|This table contains contact information from each user's address book. The schema for these entities corresponds to the [Microsoft Graph personal contacts schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/contact)| 
|BasicDataSet_v0.Event_v0|This table contains the events in each user's calendar. The schema for these entities corresponds to the [Microsoft Graph calendar events schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/event)| 
|BasicDataSet_v0.Message_v0|This table contains the message in each user's mailbox. The schema for these entities corresponds to the [Microsoft Graph messages schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/message)| 
|BasicDataSet_v0.SentItem_v0|This table contains the messages sent from each user's mailbox. The schema for these entities corresponds to the [Microsoft Graph messages schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/message)| 
|BasicDataSet_v0.User_v0|This table contains user information (DisplayName, UserPrincipalName, etc).| 
|BasicDataSet_v0.MailboxSettings_v0|This table contains the mailbox settings of each user. The schema for these entities corresponds to the [Microsoft Graph mailbox settings schema](https://docs.microsoft.com/en-us/graph/api/resources/mailboxsettings?view=graph-rest-1.0)| 
|BasicDataSet_v0.MailFolder_v0|This table contains the mail folders from each user's mailbox. The schema for these entities corresponds to the [Microsoft Graph mail folders schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/mailfolder)|
|BasicDataSet_v0.Manager_v0|This table contains user information for the manager of each user. The schema for these entities corresponds to [Microsoft Graph user schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/user)|
|BasicDataSet_v0.DirectReport_v0|This table contains user information about the employees that directly report to each user. The schema for these entities corresponds to the [Microsoft Graph user schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/user)|
|BasicDataSet_v0.User_v1|This table contains user information. The schema for these entities corresponds to the [Microsoft Graph user schema](https://developer.microsoft.com/en-us/graph/docs/api-reference/v1.0/resources/user)|    

To play around further with the Graph API, check the [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)

## ADF Sinks
The following Sinks are supported for a copy activity with Office 365 as the source:
- Azure Data Lake Storage Gen 1
- Azure Storage Blob
- Azure Data Lake Storage Gen 2

Refer [here](https://github.com/OfficeDev/MS-Graph-Data-Connect/tree/master/ARMTemplates) for samples of each sink type.

A few additional important points to note are: 
- The output files will be of format Json lines. The output format is fixed and there is no support for modifying the format of the output.
- Service Principal authentication is the only supported authentication mechanism for all sink types in a copy activity with Office 365 as the source. 
- When using Azure Storage Blob as the sink, you must ensure that your application has Storage Blob Data Contributor access to the Azure Storage Blob location. 

## Policies
The following Azure policies are supported for an Azure Managed Application built using Office 365 data:
- [ADLS Gen1 Encryption Required Policy](https://docs.microsoft.com/en-us/azure/azure-policy/scripts/enforce-datalakestore-encryption)

Inclusion of the following policies is coming soon:
- [Blob Encryption Required Policy](https://docs.microsoft.com/en-us/azure/azure-policy/scripts/req-store-acct-enc)
- [SQL Encryption Required Policy](https://docs.microsoft.com/en-us/azure/azure-policy/scripts/sql-database-encryption-audit)
- [SQL Auditing Enabled Policy](https://docs.microsoft.com/en-us/azure/azure-policy/scripts/sql-server-audit)

When you select any of the policies during Azure marketplace publishing, the policy compliance status will be checked and enforced for all installations of your application.  All selected policies that are compliant will be shown to the data approvers as part of the data request. Any policy compliance violation would cause the pipeline run to fail and stop the data movement.

## User Selection

In the `SourceLinkedService`, you can specify a list of groups to reduce the scope of the pipeline from your entire organization to only the members of the groups. To do so, add a new field `allowedGroups` under `typeProperties` and set this to a list of up to 10 groups' `Object Ids`. To see how to create a group, refer to [Create a group and add members in Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-groups-create-azure-portal).

If no groups are specified by default data will be extracted for the entire organization.

Example of a `SourceLinkedService` with two groups:
```
{
    "type": "linkedservices",
    "name": "[variables('sourceLinkedServiceName')]",
    "comments": "Creates the link to O365 which is used as the source of the data extraction. Using service principal supplied by the source ADLS owner.",
    "dependsOn": [
        "[variables('dataFactoryName')]"
    ],
    "apiVersion": "2017-09-01-preview",
    "properties": {
        "type": "Office365",
        "description": "Source O365 linked service",
        "typeProperties": {
            "office365tenantId": "[subscription().tenantId]",
            "PrivacyPolicyUri": "http://www.wkw.com/privacy",
            "TermsOfUseUri": "http://www.wkw.com/tos",
            "servicePrincipalId": "[variables('sourceLinkedServicePrincipalId')]",
            "servicePrincipalKey": {
                "type": "SecureString",
                "value": "[variables('sourceLinkedServicePrincipalKey')]"
            },
            "servicePrincipalTenantId": "[variables('sourceLinkedServicePrincipalTenantId')]",
            "allowedGroups": ["a61c9441-7298-4d30-9847-ef8ff8482083","ee018a32-8e5d-4c4e-a3b4-4788a4a2582c"]
        }
    }
}
```
Only users within the Office 365 organization being queried are supported. Guest users are not supported, even if they are in the same Office 365 organization being queried. 

## Filters
A filter or predicate expression that evaluates to True or False can be used to filter out rows of data extracted from the Office 365 dataset. 

Currently, predicate based filtering is supported on the following columns of Office 365 datasets:

| Dataset Name                | Columns that support filtering                                              | 
|-----------------------------|-----------------------------------------------------------------------------| 
| BasicDataSet_v0.Event_v0    | CreatedDateTime<br>LastModifiedDateTime                                     | 
| BasicDataSet_v0.Message_v0  | CreatedDateTime<br>LastModifiedDateTime<br>ReceivedDateTime<br>SentDateTime | 
| BasicDataSet_v0.SentItem_v0 | CreatedDateTime<br>LastModifiedDateTime<br>ReceivedDateTime<br>SentDateTime | 

- Predicate expression is mandatory for the above datasets. If no predicate is provided, the last 30 days worth of data is provided.
- For datasets that do not have a predicate (not in the above list), all the data is fetched.

The predicate expression specified in the ARM template must follow these rules:
- There should be two predicates per expression, separated by AND or && operator and each must evaluate to a boolean value
- Each predicate should be in the format `<Filterable column of table> <Predicate operator> <Datetime value>`
- **Filterable column of table** - This should be one of the filterable columns of the table that needs to be extracted. Please refer to the table above to see the list of filterable columns for each supported table.
- **Predicate operator** - This can be one of the following: `>=`, `<=`, `ge`, `le`
- **DateTime value** - This is the value of the columns that the rows will be filtered on. The following datetime patterns are supported
    - Short date pattern, example: `2016/10/28`
    - General date/time pattern (long time), example: `6/15/2009 1:45:30 PM`
    - Roundtrip date/time pattern, examples: `2018-06-20T00:00:27Z`, `2018-06-20`, `2017-10-28T08:50:27`, `2017-10-28T08:50:27.000`, `2017-10-28T08:50:27.0000000+03:00`
- Examples of valid predicates for BasicDataSet_v0.Event_v0 dataset:
    - `CreatedDateTime >= 2016-10-28T15:50:27 && LastModifiedDateTime <= 2018-06-20T08:50:27.000`
    - `CreatedDateTime ge 2016/10/28 10:50:27 AM AND CreatedDateTime le 2018-06-20`
- Expressions and functions can also appear inside predicate, using a feature called string interpolation where expressions are wrapped in @{ ... }, for details refer to [Expressions and functions in Azure Data Factory](https://docs.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions):
    - `CreatedDateTime >= @{formatDateTime(adddays(utcnow(), -10), 'yyyy-MM-dd')} AND  CreatedDateTime le @{formatDateTime(utcnow(), 'yyyy-MM-dd')} `

In the `InputDataset`, you can add a `predicate` field under `typeProperties` of Office365Table source dataset. Here's an example of the Office365Table source dataset with a predicate:
```
{
    "type": "datasets",
    "name": "[variables('inputEventDatasetName')]",
    "dependsOn": [
        "[variables('dataFactoryName')]",
        "[variables('sourceLinkedServiceName')]"
    ],
    "apiVersion": "2017-09-01-preview",
    "properties": {
        "published": false,
        "type": "Office365Table",
        "linkedServiceName": {
            "referenceName": "[variables('sourceLinkedServiceName')]",
            "type": "LinkedServiceReference"
        },
        "structure": [
            {
                "name": "Subject",
                "type": "string"
            },
            {
                "name": "HasAttachments",
                "type": "boolean"
            },
            {
                "name": "End",
                "type": "string"
            },
            {
                "name": "Start",
                "type": "string"
            },
            {
                "name": "ResponseStatus",
                "type": "string"
            },
            {
                "name": "Organizer",
                "type": "string"
            },
            {
                "name": "Attendees",
                "type": "string"
            },
            {
                "name": "Importance",
                "type": "string"
            },
            {
                "name": "Sensitivity",
                "type": "string"
            },
            {
                "name": "Recurrence",
                "type": "string"
            },
            {
                "name": "WebLink",
                "type": "string"
            }
        ],
        "typeProperties": {
            "tableName": "BasicDataSet_v0.Event_v0",
            "predicate": "CreatedDateTime >= 2016-10-20T00:00:27Z AND CreatedDateTime <= 2018-06-20T10:10:27Z"
        },
        "external": true
    }
}
```

## Data Regions
Every data factory has a Azure Integration runtime that is auto resolved as the default behavior unless an Azure IR is explicitly defined. For the auto resolved Azure IR, the region will be location of the sink and if not detectable it will be the region of the data factory.
Refer [here](https://docs.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime#integration-runtime-location) to understand more details of how ADF computes the data movement region.

For connecting to Office 365, the data movement region determined above should be the same region where the **Office365Tenant** users' mailbox is located. Users' mailbox that are not located in the computed data movement region are dropped during extraction. In the event that none of the users' mailbox matches the azure data movement region, the pipeline will fail. Below is a mapping between the Office Region and the Azure Regions.

| Office Region                    | Azure Region                                |
|----------------------------------|---------------------------------------------|
| **North America**                | EAST US                                     |
|                                  | EAST US 2                                   |
|                                  | Central US                                  |
|                                  | North Central US                            |
|                                  | South Central US                            |
|                                  | West Central US                             | 
|                                  | West US                                     |
|                                  | West US 2                                   |  
|                                                                                |
| **Europe**                       | North Europe                                |
|                                  | West Europe                                 |
|                                                                                |
| **Asia-Pacific**                 | East Asia                                   |
|                                  | Southeast Asia                              |
|                                                                                |
| **Australia**                    | *Australia East                             |
|                                  | *Australia Southeast                        |

[*] - These regions only support blob as destination sink
## Integration with Privileged Access Management
### Overview
Pipelines that copy data from Office 365 into Azure must be approved by a member of a data access request approver group. Refer [here](https://developer.microsoft.com/en-us/graph/docs/concepts/data-connect-get-started) on how to set up the data access approver group. Approvals persist for 6 months, and one approval is needed per copy activity in the pipeline. 

Approval request emails will be sent to the each member of the approver group to notify them when copy activities request access to extract Office 365 data. Refer [here](https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Approving-data-access-requests) on how to approve requests. Approvers can approve or deny these requests, specify a user group that should be scrubbed out of extracted data or revoke a previously approved request.

Every request will always include details about the data set and the users from whom data is being extracted:
* `DataTable`: The data set being extracted (e.g Sent Items)
* `Columns`: The list of columns being extracted from the data table (e.g Sent DateTime)
* `AllowedGroups`: The group(s) of users against whom the pipeline is extracting data. If the list of groups is empty, then the pipeline is requesting access to data from ALL users in the tenant.
* `OutputUri`: The output path in which the extracted data will be stored.
* `SourceTenantId`: The tenant ID whose data is being extracted.
* `InstallerIdentity`: The identity of the app installer.

There are also some fields in the request that will be available only in some cases:
* Application Name and the Marketplace URI (available only for Azure Marketplace Applications)
* Links to the application's privacy policy and terms of service (available only if the application provides it)
* The compliance policies that the application enforces, such as data encryption at rest in the output storage location. (available only for Azure Marketplace Applications)
* Deny List: The user group that can be scrubbed out of the extracted data. This field is empty as a part of the request for datasets that support privacy scrubbing of extracted data. It can be populated by the member of the approver group who approves the request. To see how to specify the deny list during approval, please refer [here]( https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Approving-data-access-requests)

### Privacy Scrubbing
The member of the approver group who approves the request can specify the name of one user group whose data would be scrubbed out of extracted data. The rows containing email addresses corresponding to the members of the denied group will be scrubbed out of extracted data. Groups nested within the denied group will be expanded and only users will be scrubbed out. For more details on how to specify the denied group during approval, please refer [here]( https://github.com/OfficeDev/MS-Graph-Data-Connect/wiki/Approving-data-access-requests)

The following table shows the names of the datasets and the columns whose contents are checked for privacy scrubbing:

| Dataset name                     | Columns used for deny-list based scrubbing               |
|----------------------------------|----------------------------------------------------------|
| **BasicDataSet_v0.Message_v0**   | Sender, From, ToRecipients, CcRecipients, BccRecipients  |                                                                               
| **BasicDataSet_v0.SentItem_v0**  | Sender, From, ToRecipients, CcRecipients, BccRecipients  |
| **BasicDataSet_v0.Event_v0**     | Organizer, Attendees                                     |
| **BasicDataSet_v0.Contact_v0**   | EmailAddresses                                           |

### Approval Behavior
Approval requests are based on the Azure Data Factory, Pipeline and Copy Activity names. Every copy activity run will 
verify that the Office 365 admin has approved the copy activity's request to access Office data, and will validate the important parameters of the copy activity run against the parameters of the approval.

Under certain conditions, a new approval request will automatically be triggered. A Office 365 Data Access approver will have to approve the new request before the copy activity can access Office 365 data.
* If the data factory, pipeline or copy activity names change, then a new approval request will be triggered.
* If the parameters of the copy activity run changes, then a new approval request will be triggered.  
  For example: A new approval will be required if the data table or set of columns that the copy activity is accessing changes.
* Copy activities will have to be approved once every 6 months. If the original approval was approved 6 months ago, then a new approval request will automatically be triggered.

If an Office 365 Data Access approver has denied an approval request or revoked a previously approved request, then the copy activity will fail continually. You should work with the approver to understand the reason for the denial or revocation and fix the parameters of the copy activity accordingly. A new copy activity will have to deployed, or the name of the existing copy activity will have to be changed in order to trigger a new approval request for approval.

An approval request will expire in 24 hours unless a Office 365 data access approver acts on the request. A new request will be submitted once every 24 hours for approval. If you see your copy activity waiting for approval (in the Consent Pending stage), then work with Office 365 data access approvers to get your request approved.