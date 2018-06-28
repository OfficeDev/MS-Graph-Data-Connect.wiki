To start prototyping you need to first onboard a test office tenant and an azure subscription

## Onboarding steps

1. Create an enterprise tenant at <https://demos.microsoft.com>. Sign in with your account that is registered as a Microsoft Partner.
2. Log in with that demo admin account at <https://portal.azure.com>.
3. Open the Subscriptions blade. Select Add.
![](https://github.com/OfficeDev/EuclidSampleAppExternal/blob/master/docs/images/onboard-add-subscription.png)
4. Go through the steps to create a subscription.
![](https://github.com/OfficeDev/EuclidSampleAppExternal/blob/master/docs/images/onboard-signup-azure.png)
5. Open the Cost Management + Billing to get the subscription ID.
![](https://github.com/OfficeDev/EuclidSampleAppExternal/blob/master/docs/images/onboard-subid.png)
6. Open the Azure Active Directory blade.
7. Under Managed, select Properties. The tenant ID that we need is the Directory ID.
![](https://github.com/OfficeDev/EuclidSampleAppExternal/blob/master/docs/images/onboard-tenantid.png)
8. Send us the Subscription ID from step 5 and the Directory ID from step 7.
9. The features will be enabled in 1-2 weeks and you will receive a communication from us about the same.
10. **After** you receive a communication from us, you need to setup Managed Access. For security reasons, your copy activity won't have access to Office 365 data until *after* setting up Managed Access.

------

## Setup Managed Access (Required)

### Before using Office 365 data, an Office 365 Admin must take 2 actions:
1. Give consent for copying data from Office 365 to Azure (i.e. keep full control over the data, but allow Azure resources to access it)
2. Set an approver group within the Office 365 subscription. The approver group will be tasked with approving specific requests for access to data.

```
Privileged Access Management (PAM) allows for granular access control over privileged tasks in Office 365.
Users can request highly scoped and time bound Just-In-Time (JIT) access to privileged tasks.
This gives users Just Enough Access (JEA) to perform the task at hand.
```