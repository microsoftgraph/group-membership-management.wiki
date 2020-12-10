# Create Resource Groups and prerequisites (prereqs) keyvault
## Resource groups

GMM logically separates the resources it uses into three groups.

-   prereqs
-   data
-   compute

The naming convention for the resource groups is `<SolutionAbbreviation>`-`<ResourceGroupName>`-`<EnvironmentAbbreviation>`, i.e gmm-data-ua, gmm-data-prod, gmm-compute-prod.

A PowerShell script has been provided to create the resource groups, see section `'Resource Groups and prereqs keyvault creation script'`.

We create these resource groups in order for the ARM templates to be able to create additional resources and deploy the code.

You will need to replace `<SolutionAbbreviation>` and `<EnvironmentAbbreviation>` with the values you would like to use.

### Note:

Currently `<SolutionAbbreviation>` default value is 'gmm' to change this see `solutionAbbreviation` variable in vsts-cicd.yml file. You can make this change as part of 'Getting GMM code ready' step.

`<SolutionAbbreviation>` currently support names of 2 or 3 characters long. `<EnvironmentAbbreviation>` currently support names from 2 to 6 characters long. This can be changed in the ARM templates (template.json) by updating the `minLength` and `maxLength` settings for `solutionAbbreviation` and `environmentAbbreviation` parameters.

We recommend trying to use a unique `<SolutionAbbreviation>` name, some resources in Azure require to have unique names globally so it is possible to have name collisions.

## Prereqs keyvault

Each resource group will have a corresponding keyvault; The naming convention for the keyvault is the same as the resource groups.
In this step we are going to create only the `<SolutionAbbreviation>`-prereqs-`<EnvironmentAbbreviation>` keyvault since it needs to be populated before deploying the ARM templates. The keyvault must be created under the corresponding resource group, in this case `<SolutionAbbreviation>`-prereqs-`<EnvironmentAbbreviation>` resource group.

These two keyvaults are created by the ARM templates, so no action is needed for these two.

-   `<SolutionAbbreviation>`-data-`<EnvironmentAbbreviation>`
-   `<SolutionAbbreviation>`-compute-`<EnvironmentAbbreviation>`

## Resource Groups and prereqs keyvault creation script

This script is going to create
From your PowerShell command prompt navigate to the Scripts folder then type these commands:

    1. . ./Set-Environment.ps1
    2. Set-Environment  -solutionAbbreviation "<solutionAbbreviation>" `
                        -environmentAbbreviation "<environmentAbbreviation>" `
                        -objectId "<objectId>" `
                        -resourceGroupLocation "<resourceGroupLocation>"

`<objectId>` is the Azure Object Id of the user, group or service principal to which access to the prereqs keyvault is going to be granted.  
`<resourceGroupLocation>` is an optional parameter to specify the Azure location where the resources are going to be created. The default location in the script is "West US 2".
