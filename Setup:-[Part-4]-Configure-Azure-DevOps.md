## Configure Azure DevOps

-   ### Sign in to [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)

-   ### Install Build Quality Checks

    The pipeline provided with GMM uses Build Quality Checks to add quality gates to the build process.

    You can install Build Quality Checks from [here](https://marketplace.visualstudio.com/items?itemName=mspremier.BuildQualityChecks&ssr=false&referrer=https%3A%2F%2Fapp.vssps.visualstudio.com%2F#overview).

-   ### Create a project

    -   You can use an existing project in your organization.
    -   To create a new project see [Create a project in AzureDevOps](https://docs.microsoft.com/en-us/azure/devops/organizations/projects/create-project?view=azure-devops&tabs=preview-page) documentation.

-   ### Create a repository

    -   Once your project is created in the previous step, it will have an empty repository, we are going to need a repository in the next steps, you can use this one or if you prefer to create a new one see [Create a new Git repo in your project](https://docs.microsoft.com/en-us/azure/devops/repos/git/create-new-repo?toc=%2Fazure%2Fdevops%2Forganizations%2Ftoc.json&bc=%2Fazure%2Fdevops%2Forganizations%2Fbreadcrumb%2Ftoc.json&view=azure-devops) documentation.

    Make sure to take note of your repository url since we are going to need it to push GMM code to it.

-   ### Getting GMM code ready

    GMM uses ARM templates to create all the resources it needs. It requires you to provide information specific to you Azure Subscription in order to create these resources.

    Before being able to deploy GMM code to your environment you will need to provide several parameters to the ARM templates responsible of creating the resources.

    Locate GMM code, it has the following structure.

    -   Documentation
    -   Infrastructure
        -   compute
            -   parameters
        -   data
            -   parameters
    -   Scripts
    -   Service
        -   Hosts
            -   JobTrigger
    -   yaml

    Infrastructure folder contains all the ARM templates, it has separate folders for data and compute resources, which in turn have a parameters folder.
    Please review the parameter files in these folders, they require values specific to your own environment.

    For compute you need to provide:

    -   tenantId - This is your Azure Active Directory Tenant Id

    For data you need to provide:

    -   tenantId - This is your Azure Active Directory Tenant Id
    -   keyVaultReaders - This is a list of service principals that will have access to the keyvaults. i.e. your own Azure user id, an Azure group id.

    Under Service folder, locate Hosts folder, this folder may contain one or more folders each representing a function, all of them will follow the same folder structure, open a function folder (i.e. JobTrigger) and locate the Infrastructure folder, this folder might contain a compute and data folder, similar to what we just did, review the parameters files on both compute and data folders, and provide the required values specific to your environment. This needs to be done to all the functions that may be present under Hosts folder.

    Notice vsts-cicd.yml file is the main pipeline file and is located in the root folder, currenly for each stage a condition was set that determines when that specific stage would run, one of those conditions is to run only for an specific user `startsWith(variables['Build.SourceBranch'], 'refs/heads/users/<User>/')`, following a branch naming convention `'users/<User>/<BranchName>'`. Update this to reflect your own naming convention, alternatively you could remove or add conditions to meet your requirements.

    Once you make these changes we will need to push GMM code to your repository, we will do that in the next section.

-   ### Pushing GMM code to your repository

    In order to push GMM code to your repository see [Manually import a repo](https://docs.microsoft.com/en-us/azure/devops/repos/git/import-git-repository?view=azure-devops#manually-import-a-repo) documentation.

-   ### Create an "Azure Resource Manager" Service Connection

    -   In order be able to deploy GMM resources through a pipeline we need to create a [Service Connection](https://docs.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints?view=azure-devops&tabs=yaml) and grant permissions to it.

    GMM provides a PowerShell script to accomplish this.

    1.  Set-ServicePrincipalAndServiceConnection.ps1

        This script will create a new service principal and a service connection.  
        It takes these arguments `<SolutionAbbreviation>`, `<EnvironmentAbbreviation>`, `<OrganizationName>`, `<ProjectName>`.

        `<OrganizationName>` - This is the name of your organization used in Azure DevOps.  
        `<ProjectName>` - This is the name of the project in Azure DevOps we just created in a previous step.

        From your PowerShell command prompt navigate to the Scripts folder then type these commands:

            1. . ./Set-ServicePrincipalAndServiceConnection.ps1
            2. Set-ServicePrincipalAndServiceConnection -SolutionAbbreviation "<SolutionAbbreviation>"  `
            		                              -EnvironmentAbbreviation "<EnvironmentAbbreviation>" `
            		                              -OrganizationName "<OrganizationName>" `
            		                              -ProjectName "<ProjectName>" `
            		                              -Verbose

            Follow the instructions on the screen.

        Locate the service connection name on the screen. It follows this naming convention: `<SolutionAbbreviation>-serviceconnection-<EnvironmentAbbreviation>`.

-   ### Create a pipeline

    In Azure DevOps we need to create a pipeline that will create your resources and deploy your code.

    -   See [Create your first pipeline](https://docs.microsoft.com/en-us/azure/devops/pipelines/create-first-pipeline?view=azure-devops&tabs=java%2Cyaml%2Cbrowser%2Ctfs-2018-2) documentation.
        1. On Azure DevOps left menu locate and clock on Pipelines.
        2. Click on 'Create Pipeline' or 'New Pipeline' depending on which one is presented to you.
        3. Select Azure Repos Git as your code location.
        4. Select the repository created in the previous step.
        5. From the list of options select 'Select an existing YAML file'
        6. Select your branch
        7. Select '/vsts-cicd.yml' in the Path field.
        8. Click continue
        9. Run your pipeline.
