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