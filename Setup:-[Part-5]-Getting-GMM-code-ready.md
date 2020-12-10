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
