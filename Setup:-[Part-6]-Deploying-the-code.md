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
        9. Run your pipeline to build and deploy GMM code.
