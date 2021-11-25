# Getting started

I run Terraform using a service principal which is [simple enough to create](https://github.com/klagan/samples-powershell/blob/master/samples/Add-Service-Principal.ps1).

I found the service principal had issues in creating AAD objects like application registrations or even querying the directory for objects when using data resources.  

I was missing the correct Azure roles on the service principal and found [a link](https://techcommunity.microsoft.com/t5/itops-talk-blog/what-s-the-difference-between-azure-roles-and-azure-ad-roles/ba-p/2363647) that helped.

## Create a definition of the new custom Azure role

Create a file as below, editing what you need.  The `Id` needs to be a unique GUID:

```json
{
  "Name": "DevOps Contributor",
  "Id": "aaaaaaaa-bbbb-bbbb-bbbb-cccccccccccc",
  "IsCustom": true,
  "Description": "Grants full access to manage all resources and assign roles in Azure RBAC, but does not allow you to manage assignments in Azure Blueprints, or share image galleries.",
  "Actions": [
    "*"
  ],
  "NotActions": [
    "Microsoft.Blueprint/blueprintAssignments/write",
    "Microsoft.Blueprint/blueprintAssignments/delete",
    "Microsoft.Compute/galleries/share/action"
  ],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/d95eedb9-9f6e-4823-9911-e4b3416a65af"
  ]
}
```

Now we can run a powershell command to apply this to Azure:

```powershell
New-AzRoleDefinition -InputFile rbac.json
```

We can check it exists by running:

```powershell
Get-AzRoleDefinition -Name "DevOps Contributor"
```

Now, we can go to the IAM tab of the Azure subscription to apply this custom Azure role to the service principal which will then be able to query and create Azure directory object.
