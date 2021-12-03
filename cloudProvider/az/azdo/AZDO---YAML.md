## "Dry run' YAML templates before committing to a repository

Building `YAML` files is fraught with issues in basic syntax.  We can mitigate a lot of the back and forth in testing the pipeline by validating the syntax in a `what if` scenario.

We shall assume the following .yaml file as a pipeline:

```bash
trigger:
  - master
  
pool:
  vmImage: 'Ubuntu-16.04'

variables:
  buildConfiguration: 'Release'

steps:
- script: dotnet build --configuration $(buildConfiguration)
  displayName: 'dotnet build $(buildConfiguration)'
```

To check the syntax we need to `POST` THE `.YAML` to the endpoint `POST dev.azure.com/<org>/<project>/_apis/pipelines/<pipelineId>/runs?api-version=5.1-preview`.

Donovan Brown wrote a powershell library - [VSTeam](https://github.com/MethodsAndPractices/vsteam) - that helps simplify a lot of Azure DevOps interactions.  One of the modules simplifies the `.yaml` syntax validation.

```powershell
# login to azure devops
# i couldn't get this to work with a sevrice principal so had to do a manual (user) `az login`
# $pat=$(az account get-access-token --query "{accessToken:accessToken}" -o tsv)
# echo $pat | az devops login

# install the PowerShell library
Install-Module -Name VSTeam -RequiredVersion 6.4.6

# set the environment
# https://methodsandpractices.github.io/vsteam-docs/docs/modules/vsteam/commands/Set-VSTeamAccount/
# <account> is found in devops URL: https://dev.azure.com/laganslabs-it is account: laganlabs-it
Set-VSTeamAccount -Account <account> -SecurePersonalAccessToken $(ConvertTo-SecureString $pat -AsPlainText -Force)    

$pipelineName='my-pipeline'
$pipelineId=$(az pipelines list --query "[?name=='$pipelineName'].{Id:id}" -o tsv)

# run validation on pipeline $pipelineId for project MyProject with YAML azure-pipelines.yml
Test-VSTeamYamlPipeline -PipelineId $pipelineId -FilePath .\azure-pipelines.yml -ProjectName MyProject
```

## Managing versioning

This AZDO task will update the title of the build and the version number.  It is an example of being in control of the version format.

> `$offset` is a `counter` variable defined outside the snippet

```yaml
- task: PowerShell@2
  displayName: Set the name of the build (i.e. the Build.BuildNumber)
  inputs:
    targetType: 'inline'
    script: |
      [int] $buildIdWithOffset = ([int] $(Build.BuildId)) + ([int] $(offset))
      [string] $buildName = "$(major).$(minor).$buildIdWithOffset"
      Write-Host "Setting the name of the build to '$buildName'."
      Write-Host "##vso[build.updatebuildnumber]$buildName"
```

