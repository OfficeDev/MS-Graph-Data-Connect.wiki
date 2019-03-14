Pipelines that extract data from Office 365 into Azure must be approved by a member of a data access request approver group. 

## Using Powershell
### Prerequisities

1. Install the Exchange Online Powershell mode. See [here](https://docs.microsoft.com/en-us/powershell/exchange/exchange-online/connect-to-exchange-online-powershell/mfa-connect-to-exchange-online-powershell?view=exchange-ps#what-do-you-need-to-know-before-you-begin) for installation instructions.

2. Connect to Exchange Online Powershell using multi-factor authentication. See [here](https://docs.microsoft.com/en-us/powershell/exchange/exchange-online/connect-to-exchange-online-powershell/mfa-connect-to-exchange-online-powershell?view=exchange-ps#what-do-you-need-to-know-before-you-begin) for instructions.
    >**NOTE**: You do not need to enable Multi-Factor authentication for your Organization to use these steps while connecting to Exchange Online PowerShell. Connecting with MFA creates an OAuth token that is used by PAM for signing your requests.

### Approving Requests
1. Login with your account. Note that you must be part of the configured data access approver group in order to be able to approve, deny or revoke requests. Guest users cannot approve requests, even if they are in the approver group. 

   ```powershell
   Connect-EXOPSSession
   ```

2. Find all pending requests
   >**NOTE:** The value in the Identity property will be used to identify and approve or deny the request. Note this value and use it in the -RequestId parameter. 

   ```powershell
   Get-ElevatedAccessRequest | ?{$_.RequestStatus -eq 'Pending'}
   ```

3. Take a closer look at the **context** field of the request you are interested in. 
   >**NOTE:** The context field of the data access request describes the parameters and properties of the copy activity.

   ```powershell
   (Get-ElevatedAccessRequest -RequestId $requestId).Context | ConvertFrom-Json
   ```

   You'll get a response like:

   ```powershell
   Key                          Value
   ---                          -----
   ApplicationName
   ComplianceStatus             [{"Timestamp":"2018-05-02T18:29:21.5705664Z","RequirementName":"adlsEncryption","PolicyComplianceState":"Compliant","Violations":0},{"Timestamp":"2018-05-02T...
   ApplicationMarketPlaceUri
   OutputUri                    adl://myadlserumvrroyspmq.azuredatalakestore.net/targetFolder/Event
   ApplicationPrivacyPolicyUri  http://www.wkw.com/privacy
   ApplicationTermsOfServiceUri http://www.wkw.com/tos
   InstallerIdentity            a89885c3-4b0e-499e-86ed-14d7ed9147c2@942229f8-4656-4fb0-828b-e938dad4019a
   SourceTenantId               942229f8-4656-4fb0-828b-e938dad4019a
   UserScopeQuery               tenant in (942229f8-4656-4fb0-828b-e938dad4019a)
   ApplicationId
   DataTable                    Calendar Events
   DestinationTenantId          942229f8-4656-4fb0-828b-e938dad4019a
   Columns                      Subject:string, HasAttachments:bool, End:DateTime, Start:DateTime, ResponseStatus:string, Organizer:Object, Attendees:string, Importance:string, Sensitivity:...
   ```

4. Approve/Deny the request using the value for Identity for the -RequestId parameter

   ```powershell
   Approve-ElevatedAccessRequest -RequestId $requestId -Comment "Yay!!"
   Deny-ElevatedAccessRequest -RequestId $requestId -Comment "Nay!!"
   ```

5. Approve the request with denied list

   ```powershell
   $request = Get-ElevatedAccessRequest -RequestId
   $hash = $request.Context
   $hash["DenyList"] = <Object ID of denied user group>;
   Approve-ElevatedAccessRequest -RequestId $requestId -Comment "Yay!!" -RequestContext $hash
   Deny-ElevatedAccessRequest -RequestId $requestId -Comment "Nay!!"
   ```


### Revoking Requests
Data Access Approvers can revoke the approval for a previously approved request.

1. Find the request for which approval needs to be revoked. This can be done by inspecting all requests or by looking for requests that have ApprovalStatus set to true.

   ```powershell 
   Get-ElevatedAccessRequest | ?{$_.ApprovalStatus -eq 'Approved'}
   ```
   The response will have two fields indicating that the request has been approved.
   ```powershell
   ApprovalStatus              : Approved
   RequestStatus               : Completed
   ```
2. Revoke this request. Similar to approving requests, the value for Identity is what is required in the -RequestId parameter. 
   ```powershell 
   Revoke-ElevatedAccessAuthorization -Comment "Revoking this request!" -RequestId $requestId
   ```
   You'll see a response like :
   ```powershell
   AuthorizedBy          : user@tenant.onmicrosoft.com
   Type                  : Task
   AuthorizedAccess      : Data Access Request
   StartTimeUtc          : 7/24/2018 6:02:42 PM
   EndTimeUtc            : 10/22/2018 6:02:42 PM
   Revoked               : True
   RevocationDateTimeUtc : 7/24/2018 9:12:55 PM
   RevokedBy             : NAMPR00A001.prod.outlook.com/Microsoft Exchange Hosted  Organizations/tenant.onmicrosoft.com/user
   RevocationComment     : Revoking this request!
   Identity              : bda75607-0d87-43cb-bdf1-284b18446b34
   DateCreatedUtc        : 1/1/0001 12:00:00 AM
   DateUpdatedUtc        : 7/24/2018 9:12:55 PM
   ```
3. If you now query the request again, you'll see that the two fields indicating approval have changed.
   ```powershell 
   Get-ElevatedAccessRequest -RequestId $requestId
   ```
   The response will have now two fields like
   ```powershell
   ApprovalStatus              : Approved
   RequestStatus               : Canceled
   ```

## Using UX
1. Log into office365 portal using admin credentials and navigate to Privileged Access page specified below. This will show you all the access requests (pending/approved/expired/denied)
 https://admin.microsoft.com/AdminPortal/Home#/Settings/PrivilegedAccess

![Publish internally or externally](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/images/PAM_page1.png)

2. Click on the request that you are interested in

![Publish internally or externally](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/images/PAM_page2.png)

3. To select deny list for privacy scrubbing, click on the “DenyList” dropdown, and select the group that needs to be scrubbed, and then click “Approve”

![Publish internally or externally](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/images/PAM_page3.png)

4. To approve, click “Approve”

5. To deny request, click “Deny”

6. To revoke a previously approved request, click on the approved request that needs to be revoked, and click “Revoke”

![Publish internally or externally](https://github.com/OfficeDev/MS-Graph-Data-Connect/blob/master/docs/images/PAM_page4.png)

