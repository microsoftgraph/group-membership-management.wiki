# Post-Deployment Tasks

Once the pipeline has completed building and deploying GMM code and resources to your Azure resource groups, we need to make some final configuration changes.

### Grant SecurityGroup function access to the Queue and Topic

Once your Function App `<SolutionAbbreviation>`-compute-`<EnvironmentAbbreviation>`-SecurityGroup has been created we need to grant it access to the Queue and Topic.

    QueueName: membership
    TopicName: syncjobs
    FunctionAppName: <SolutionAbbreviation>-compute-<EnvironmentAbbreviation>-SecurityGroup

    1. . ./Set-ServiceBusManagedIdentityRoles.ps1
    2. Set-ServiceBusManagedIdentityRoles  -SolutionAbbreviation "<SolutionAbbreviation>" `
                                        -EnvironmentAbbreviation "<EnvironmentAbbreviation>" `
                                        -FunctionAppName "<FunctionAppName>" `
                                        -QueueName "membership" `
                                        -TopicName "syncjobs" `
                                        -Verbose

In the event that you need to grant access to the queue and topic to an Azure active directory group (i.e. a group that contains your development team) in your tenant, you may need to use the provided powershell script below:

    1. . ./Set-ServiceBusManagedIdentityRolesToADGroup.ps1
    2. Set-ServiceBusManagedIdentityRolesToADGroup  -SolutionAbbreviation "<SolutionAbbreviation>" `
                                        -EnvironmentAbbreviation "<EnvironmentAbbreviation>" `
                                        -GroupName "<GroupName>" `
                                        -QueueName "membership" `
                                        -TopicName "syncjobs" `
                                        -Verbose