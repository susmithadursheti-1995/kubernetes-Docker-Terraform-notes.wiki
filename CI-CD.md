```YAML
trigger:
- main  # This specifies the branch that triggers the pipeline

pool:
  vmImage: 'ubuntu-latest'

variables:
  azureSubscription: '<Your-Azure-Service-Connection-Name>'
  containerRegistry: '<Your-Container-Registry-URL>'
  imageName: 'spring-boot-microservice'
  aksResourceGroup: '<Your-Resource-Group>'
  aksClusterName: '<Your-AKS-Cluster-Name>'
  kubernetesNamespace: 'default'  # Specify the target Kubernetes namespace

resources:
  repositories:
    - repository: self
      type: git

stages:
- stage: Build
  jobs:
  - job: Build
    steps:
    - checkout: self  # Self-checkout step to fetch the repository containing this pipeline YAML.
    - task: Docker@2
      inputs:
        containerRegistry: '$(containerRegistry)'
        repository: '$(imageName)'
        command: 'buildAndPush'
        Dockerfile: '**/Dockerfile'
        tags: |
          $(Build.BuildId)

- stage: Deploy
  jobs:
  - job: Deploy
    steps:
    - task: AzureCLI@2
      inputs:
        azureSubscription: $(azureSubscription)
        scriptType: 'bash'
        scriptLocation: 'inlineScript'
        inlineScript: |
          az aks get-credentials --resource-group $(aksResourceGroup) --name $(aksClusterName)
          kubectl apply -f k8s/deployment.yaml
          kubectl apply -f k8s/service.yaml