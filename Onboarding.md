To start prototyping you need to first onboard a test office tenant and an azure subscription

## Setup your Tenant
If you haven't already done so, please fill out the Onboarding form every time you need to start using Managed Access for Microsoft Graph for a given tenant.

## Setup Managed Access (Required)

### Before using Office 365 data, an Office 365 Admin must take 2 actions:
1. Give consent for copying data from Office 365 to Azure (i.e. keep full control over the data, but allow Azure resources to access it)
2. Set an approver group within the Office 365 subscription. The approver group will be tasked with approving specific requests for access to data.

```
Privileged Access Management (PAM) allows for granular access control over privileged tasks in Office 365.
Users can request highly scoped and time bound Just-In-Time (JIT) access to privileged tasks.
This gives users Just Enough Access (JEA) to perform the task at hand.
```