11/13/2026

# What did I do?

Implemented a CI/CD pipeline that automates the process of linting, testing, and building a docker image that automatically pushes to Azure Container Registry

# What worked?

OIDC eliminates the need to use long lived credentials as the Github actions workflow requests for an OIDC token and presents it to Azure. If the claims within the token, match with what Azure expects, Azure returns a short-lived access token and the workflow build job can then push to Azure Container registry.

Furthermore, a docker image gets built only when a push to main occurs and not when a pull request is made. This ensures that pushes to main are valid builds with no bugs in them.

# What I struggled with, and how did I solve it?

An issue that I encountered was that the azure/login action failed in the build job. Because the subject claims were not matching. 

```
Run azure/login@v3
Running Azure CLI Login.
/usr/bin/az cloud set -n azurecloud
Done setting cloud: "azurecloud"
Federated token details:
 issuer - https://token.actions.githubusercontent.com
 subject claim - repo:nathanpee2006@152486286/journal-starter@1346871011:pull_request
 audience - api://AzureADTokenExchange
 job_workflow_ref - nathanpee2006/journal-starter/.github/workflows/ci.yml@refs/pull/9/merge
Attempting Azure CLI login by using OIDC...
Error: AADSTS700213: No matching federated identity record found for presented assertion subject 'repo:nathanpee2006@152486286/journal-starter@1346871011:pull_request'. Check your federated identity credential Subject, Audience and Issuer against the presented assertion. https://learn.microsoft.com/entra/workload-id/workload-identity-federation Trace ID: 8ef561cb-80d6-423e-ba3d-6efa965d4600 Correlation ID: 48f8d56f-630d-4570-8c47-07913326ac06 Timestamp: 2026-11-12 01:52:46Z

Error: Run the command below to authenticate interactively; additional arguments may be added as needed:
az logout
az login

Error: Login failed with Error: The process '/usr/bin/az' failed with exit code 1. Double check if the 'auth-type' is correct. Refer to https://github.com/Azure/login#readme for more information.
```

First thing that I checked was the federated credential within the managed identity. It turned out that the subject claim that I provided did not match with what Azure expected. I replaced it with `repo:nathanpee2006@152486286/journal-starter@1346871011:ref:refs/heads/main`. The reason I chose main over a pull request was because I did not want the ACR to be cluttered with builds that might have bugs with them. I wanted to treat the main branch as the clean, production-ready branch.

Another issue that I encountered was where Github actions was not able to retrieve an ACR access token. It was able to successfully authenticate with Azure but was not able to find the container registry resource, a control plane issue.

```
Run ACR_TOKEN=$(az acr login --name crjournalprodnewzealandnorth001 --expose-token --output tsv --query accessToken)
WARNING: The resource with name 'crjournalprodnewzealandnorth001' and type 'Microsoft.ContainerRegistry/registries' could not be found in subscription 'Basic (***)'.
Using 'crjournalprodnewzealandnorth001.azurecr.io' as the default registry login server.
ERROR: Could not connect to the registry login server 'crjournalprodnewzealandnorth001.azurecr.io'. Please verify that the registry exists and the URL 'https://crjournalprodnewzealandnorth001.azurecr.io/v2/' is reachable from your environment.
Try running 'az acr check-health -n crjournalprodnewzealandnorth001 --yes' to diagnose this issue.
```

I ran the command locally on my machine, and it was able to return a token. I also ran `az acr check-health -n crjournalprodnewzealandnorth001 --yes` and it was able to resolve the IP of the ACR. So based from this, it tells me that the managed identity that Github actions uses lacked the necessary permissions to read resources within the subscription. I updated permissions of managed identity to allow Reader role access. After a push to main, the docker image build appeared in ACR.