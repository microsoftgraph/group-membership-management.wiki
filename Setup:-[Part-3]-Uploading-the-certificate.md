### Upload the certificate to your `<solutionAbbreviation>-Graph-<environmentAbbreviation>` application.

We need to upload the certificate to the `<solutionAbbreviation>-Graph-<environmentAbbreviation>` application, in order to do that we need to export it from the prerqs keyvault.

Exporting the certificate:

1. In the Azure Portal navigate to your prereqs keyvault, it will be named following this convention `<solutionAbbreviation>-prereqs-<environmentAbbreviation>`.
2. Locate and click on the Certificates blade on the left menu.
3. Click on your certificate from the list.
4. Click on the latest version.
5. On the top menu click on 'Download in CER format' button to download the certificate.

If you need more details on how to export the certificate please see [Quickstart: Set and retrieve a certificate from Azure Key Vault using the Azure portal](https://docs.microsoft.com/en-us/azure/key-vault/certificates/quick-create-portal) documentation.

Uploading the certificate:

1. In the Azure Portal navigate to your 'Azure Active Directory'. If you don't see it on your screen you can use the top search bar to locate it.
2. Navigate to 'App registrations' blade on the left menu.
3. Click on 'All applications" to locate and open your `<solutionAbbreviation>-Graph-<environmentAbbreviation>` application.
4. On your application screen click on 'Certificates and secrets' blade on the left menu.
5. Click on the 'Upload certificate' button.
6. Locate and add your certificate.

### Note:

This script can also be used to create the application on a different tenant that the one that has your keyvaults for testing purposes.
If you are creating the application on the same tenant where your keyvaults are located `<TenantId>` should be the same for both arguments:

-   TenantIdToCreateAppIn
-   TenantIdWithKeyVault

You can locate your Tenant Id in the [Azure Portal](http://portal.azure.com/), from the top search bar type 'Azure Active Directory' and click on it on the search results, your Tenant Id is located in the 'Overview' blade.

The script may ask you to login to your account via a popup window, this popup sometimes is displayed behind other windows that might be open at the time, if you don't see it, minimize your other open windows.
