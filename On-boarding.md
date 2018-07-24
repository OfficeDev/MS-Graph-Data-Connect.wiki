Before using Office 365 data, an Office 365 Admin must take 2 actions, both of which are related to this system's integration with [Privileged Access Management (PAM)](https://docs.microsoft.com/en-us/Office365/Enterprise/privileged-access-management-in-office-365#managed-access-to-microsoft-graph-in-microsoft-azure):
1. Give consent to opt-in to Managed Access to Microsoft Graph in Azure in preview and allow data movement requests from Office 365 to Azure (i.e. keep full control over the data, but allow Azure resources to access it)
2. Set an approver group within the Office 365 subscription. The approver group will be tasked with approving specific requests for access to data. 
   > **NOTE:** Currently only users with administrator access can approve requests. 

```
Privileged Access Management (PAM) allows for granular access control over privileged tasks in Office 365.
Users can request highly scoped and time bound Just-In-Time (JIT) access to privileged tasks.
This gives users Just Enough Access (JEA) to perform the task at hand.
```

1. Go to https://portal.office.com/adminportal/home#/groups
2. Click "Add a group"
3. Select "Mail-enabled security"
4. Enter a name for the group (E.g. Privileged Access Management approver group)
5. Enter a email address for the group (E.g. approvers@contoso.com)
6. Click "Save"
7. Go to https://portal.office.com/adminportal/home#/Settings/ServicesAndAddIns
8. Open "Managed access for Microsoft Graph in Microsoft Azure Preview" (If you don’t see "Managed access for Microsoft Graph in Microsoft Azure Preview" in the list, please contact us.)
9. Flip the switch to "On"
10. Enter a mail enabled security group (E.g. approvers@contoso.com) under "Group of users to make approval decisions"
11. Click "Save"
12. Wait until the settings update confirmation message is displayed (E.g. "Managed access for Microsoft Graph in Microsoft Azure Preview settings have been updated.")

Here are images of the user interface:

> Note: The text for each page may not match the text you see in the admin portal as we are continually making improvements to the text.

![Services and Add-ins](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/adminSettingsUI_0.PNG)

![ManagedMsGraph](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/adminSettingsUI_1.PNG)

![Add approver group](https://github.com/OfficeDev/ManagedAccessMSGraph/blob/master/docs/images/adminSettingsUI_2.PNG
)
