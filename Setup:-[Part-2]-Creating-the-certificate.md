### Creating the certificate

We need to create a certificate that is going to be used for authentication, we are going to use the prereqs keyvault to create and store the certificate. Take note of the certicate name since we need to provide it in the next step.
See [Quickstart: Set and retrieve a certificate from Azure Key Vault using the Azure portal](https://docs.microsoft.com/en-us/azure/key-vault/certificates/quick-create-portal) documentation.

You can also use and existing certificate an upload it to the prereqs keyvault, you will need to provide a friendly certificate name that we will need in the next step.

### Create `<solutionAbbreviation>`-Graph-`<environmentAbbreviation>` Azure Application

Once the certificate is created, we need to run this PowerShell script in order to create a new application that is going to enable GMM to access Microsoft Graph API, it will also save these settings in the prereqs keyvault.

-   graphAppClientId
-   graphAppCertificateName
-   graphAppTenantId

From your PowerShell command prompt navigate to the Scripts folder then type these commands:

    1. . ./Set-GraphCredentialsAzureADApplication.ps1
    2. Set-GraphCredentialsAzureADApplication	-SubscriptionName "<SubscriptionName>" `
                                                -SolutionAbbreviation "<SolutionAbbreviation>" `
                                                -EnvironmentAbbreviation "<EnvironmentAbbreviation>" `
                                                -TenantIdToCreateAppIn "<TenantId>" `
                                                -TenantIdWithKeyVault "<TenantId>" `
                                                -CertificateName "<CertificateName> `
                                                -Verbose

    Follow the instructions on the screen.

Once your application is created we need to grant the requested permissions to use Microsoft Graph API.

1. In the Azure Portal navigate to your 'Azure Active Directory'. If you don't see it on your screen you can use the top search bar to locate it.
2. Navigate to 'App registrations' blade on the left menu.
3. Click on 'All applications" to locate and open your `<solutionAbbreviation>`-Graph-`<environmentAbbreviation>` application.
4. On your application screen click on 'API permissions' blade on the left menu.
5. Click on the 'Grant admin consent for `<YourOrganizationName>`' button.
6. You might need to refresh the page to see the permissions status updated.