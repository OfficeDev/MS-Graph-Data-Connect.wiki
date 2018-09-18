Please follow the steps below to help self-diagnose issues. If you still cannot find the solution to your issue here or in the [FAQ](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/FAQ), please reach out to us [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us)

## Error Handling

_**UnauthorizedAccess**_

| Error Message | Instructions | 
|---------------|--------------|
|No OAuth identity or application to validate were found.|This error is surfaced when a valid OAuth identity is not passed to Office 365 via ADF. Please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue.|

_**BadRequest**_

| Error Message | Instructions | 
|---------------|--------------|
|Office365LinkedService.ServicePrincipalTenantId should match Office365LinkedService. Office365TenantId.|"If this is a not a Marketplace application, please ensure that within the Office 365 Linked Service in your ARM template the following parameters are equal. * servicePrincipalTenantId *office365tenantId  If this is a Marketplace Application, please make sure that you have setup the application correctly as instructed [here](https://github.com/OfficeDev/ManagedAccessMSGraph/tree/master/ManagedApp)"|
|Failed to get a valid application from datavault because the installer identity or consumer name is empty|Failed because unable to find the identity of the installer or name of the consumer. Please ensure that these fields aren't empty.|
|Failed to get a valid application from datavault because the privacy policy is empty|Failed because unable to find PrivacyPolicyLink for this managed application. Please ensure that this is correctly included in the ARM template.|
|Failed because managed application kind is not supported|Only managed applications and service catalog applications are supported in having ManagedApplicationEnrollment. Please ensure if this is enrolled as a managed application then it is either a service catalog application or a market place application|
|Failed because at least one compliance status was found to be violated|Failed because one or more application installments violated the compliance requirements. Please ensure all installments of this application don't violate the policy requirements|
|Failed to get Compliance Status from DataVault after attempting for [{0}] minutes|"Successfully received the application context for this resource group but was unable to receive a compliance status for this consumer. This could potentially be caused by latency in the time it takes to create the compliance status after creating application context. If these were just created, please rerun the job to see if the compliance status is able to be found. If not, please ensure that a compliance status is set up for this consumer"|

_**TenantLockboxInvalidStatus**_

| Error Message | Instructions | 
|---------------|--------------|
|Could not get TenantConsentStatus for RequestId [GUID]|Please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue.|
|Unable to create a tenant consent request with RequestId [GUID]|Please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue.|
|Tenant lockbox returned an invalid status (RequestId:[GUID])|Please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue.|

_**TenantLockboxConsentRequestFailed**_

| Error Message | Instructions | 
|---------------|--------------|
|Failed to create tenant consent request. RequestId:[GUID]|Please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue.|

_**TenantLockboxConsentDenied**_

| Error Message | Instructions | 
|---------------|--------------|
|A Office365 data access approver rejected the consent request with Id: [GUID]. ApproverComment:[Comment].|1. Reach out to the Office365 admin or members of the data access approver group to get him/her to approve the consent.<br>2. Resubmit a new pipeline to trigger a new PAM flow.<br> See [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Capabilities#approval-behavior) to understand the nuances of Managed Access to MSGraph's integration with Privileged Access Management|

_**TenantLockboxConsentExpired**_

| Error Message | Instructions | 
|---------------|--------------|
|The tenant consent request expired before it was approved. RequestId [GUID]| 1.  Reach out to the Office365 admin or members of the data access approver group to get him/her to approve the consent. A new PAM flow will automatically be triggered every 24 hours per copy activity. <br> See [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Capabilities#approval-behavior) to understand the nuances of Managed Access to MSGraph's integration with Privileged Access Management|

_**TenantLockboxConsentRevoked**_

| Error Message | Instructions | 
|---------------|--------------|
|A member of the Office365 data access approver group rejected the approval request with Id: [GUID]. ApproverComment:[Comment].|1. The approval was revoked after it was approved. <br> 2. Reach out to the data access approver group to know why. <br> 3. Resubmit a new pipeline to trigger a new PAM flow. <br> See [here](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Capabilities#approval-behavior) to understand the nuances of Managed Access to MSGraph's integration with Privileged Access Management|

_**TenantLockboxDisabled**_

| Error Message | Instructions | 
|---------------|--------------|
|Tenant lockbox is not enabled for the tenant�|Ensure you have completed the [onboarding steps](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/On-boarding) to enable Managed Access to Microsoft Graph in Microsoft Azure. |

_**ExpandUserGroupFailure**_

| Error Message | Instructions | 
|---------------|--------------|
|Group Expansion failed due to invalid uri.|Please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue.|
|Group Expansion Failed.|"Ensure the specified groups contain users. Once validated, please [contact us](https://github.com/OfficeDev/ManagedAccessMSGraph/wiki/Contact-Us) to report this issue."|


