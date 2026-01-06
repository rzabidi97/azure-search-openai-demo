# Complete Infrastructure Files for Azure Search OpenAI Demo

Here are the complete infrastructure files for deploying the Azure Search OpenAI demo application:

## 1. infra/main.bicep

```bicep
targetScope = 'subscription'

@minLength(1)
@maxLength(64)
@description('Name of the environment that can be used as part of naming resource convention')
param environmentName string

@minLength(1)
@description('Primary location for all resources')
param location string

@description('Id of the principal to assign database and application roles')
param principalId string = ''

@description('Name of the resource group')
param resourceGroupName string = ''

@description('Name of the App Service Plan')
param appServicePlanName string = ''

@description('Name of the App Service')
param appServiceName string = ''

@description('Name of the Storage Account')
param storageAccountName string = ''

@description('Name of the Azure OpenAI Service')
param openAiServiceName string = ''

@description('Name of the Azure Cognitive Search Service')
param searchServiceName string = ''

@description('Name of the Cosmos DB Account')
param cosmosDbAccountName string = ''

@description('Name of the Cosmos DB Database')
param cosmosDbDatabaseName string = 'chathistory'

@description('Name of the Cosmos DB Container')
param cosmosDbContainerName string = 'conversations'

@description('Name of the Application Insights')
param applicationInsightsName string = ''

@description('Name of the Log Analytics Workspace')
param logAnalyticsName string = ''

@description('Name of the Computer Vision Service')
param visionServiceName string = ''

@description('Use Vision Service')
param useVision bool = false

@description('SKU name for App Service Plan')
param appServicePlanSku string = 'B1'

@description('SKU name for Azure OpenAI Service')
param openAiSkuName string = 'S0'

@description('SKU name for Azure Cognitive Search Service')
param searchServiceSku string = 'basic'

@description('SKU name for Storage Account')
param storageAccountSku string = 'Standard_LRS'

@description('SKU name for Cosmos DB')
param cosmosDbSku string = 'Standard'

@description('SKU name for Computer Vision')
param visionServiceSku string = 'S1'

@description('OpenAI GPT model name')
param chatGptModelName string = 'gpt-35-turbo'

@description('OpenAI GPT model version')
param chatGptModelVersion string = '0613'

@description('OpenAI GPT model deployment capacity')
param chatGptDeploymentCapacity int = 30

@description('OpenAI Embedding model name')
param embeddingModelName string = 'text-embedding-ada-002'

@description('OpenAI Embedding model version')
param embeddingModelVersion string = '2'

@description('OpenAI Embedding model deployment capacity')
param embeddingDeploymentCapacity int = 30

var abbrs = loadJsonContent('./abbreviations.json')
var resourceToken = toLower(uniqueString(subscription().id, environmentName, location))
var tags = {
  'azd-env-name': environmentName
}

// Organize resources in a resource group
resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: !empty(resourceGroupName) ? resourceGroupName : '${abbrs.resourcesResourceGroups}${environmentName}'
  location: location
  tags: tags
}

// Monitoring - Log Analytics Workspace
module logAnalytics './core/monitor/loganalytics.bicep' = {
  name: 'loganalytics'
  scope: rg
  params: {
    name: !empty(logAnalyticsName) ? logAnalyticsName : '${abbrs.operationalInsightsWorkspaces}${resourceToken}'
    location: location
    tags: tags
  }
}

// Monitoring - Application Insights
module applicationInsights './core/monitor/applicationinsights.bicep' = {
  name: 'applicationinsights'
  scope: rg
  params: {
    name: !empty(applicationInsightsName) ? applicationInsightsName : '${abbrs.insightsComponents}${resourceToken}'
    location: location
    tags: tags
    logAnalyticsWorkspaceId: logAnalytics.outputs.id
  }
}

// Storage Account
module storage './core/storage/storage-account.bicep' = {
  name: 'storage'
  scope: rg
  params: {
    name: !empty(storageAccountName) ? storageAccountName : '${abbrs.storageStorageAccounts}${resourceToken}'
    location: location
    tags: tags
    sku: storageAccountSku
    containers: [
      {
        name: 'content'
        publicAccess: 'None'
      }
      {
        name: 'uploads'
        publicAccess: 'None'
      }
    ]
  }
}

// Azure OpenAI Service
module openAi './core/ai/cognitiveservices.bicep' = {
  name: 'openai'
  scope: rg
  params: {
    name: !empty(openAiServiceName) ? openAiServiceName : '${abbrs.cognitiveServicesAccounts}${resourceToken}'
    location: location
    tags: tags
    sku: {
      name: openAiSkuName
    }
    kind: 'OpenAI'
    deployments: [
      {
        name: chatGptModelName
        model: {
          format: 'OpenAI'
          name: chatGptModelName
          version: chatGptModelVersion
        }
        sku: {
          name: 'Standard'
          capacity: chatGptDeploymentCapacity
        }
      }
      {
        name: embeddingModelName
        model: {
          format: 'OpenAI'
          name: embeddingModelName
          version: embeddingModelVersion
        }
        sku: {
          name: 'Standard'
          capacity: embeddingDeploymentCapacity
        }
      }
    ]
  }
}

// Azure Cognitive Search Service
module search './core/search/search-services.bicep' = {
  name: 'search'
  scope: rg
  params: {
    name: !empty(searchServiceName) ? searchServiceName : '${abbrs.searchSearchServices}${resourceToken}'
    location: location
    tags: tags
    sku: {
      name: searchServiceSku
    }
    semanticSearch: 'free'
  }
}

// Cosmos DB Account
module cosmosDb './core/database/cosmos/cosmos-account.bicep' = {
  name: 'cosmosdb'
  scope: rg
  params: {
    name: !empty(cosmosDbAccountName) ? cosmosDbAccountName : '${abbrs.documentDBDatabaseAccounts}${resourceToken}'
    location: location
    tags: tags
    databaseName: cosmosDbDatabaseName
    containerName: cosmosDbContainerName
  }
}

// Computer Vision Service (Optional)
module vision './core/ai/cognitiveservices.bicep' = if (useVision) {
  name: 'vision'
  scope: rg
  params: {
    name: !empty(visionServiceName) ? visionServiceName : '${abbrs.cognitiveServicesAccounts}vision-${resourceToken}'
    location: location
    tags: tags
    sku: {
      name: visionServiceSku
    }
    kind: 'ComputerVision'
    deployments: []
  }
}

// App Service Plan
module appServicePlan './core/host/appserviceplan.bicep' = {
  name: 'appserviceplan'
  scope: rg
  params: {
    name: !empty(appServicePlanName) ? appServicePlanName : '${abbrs.webServerFarms}${resourceToken}'
    location: location
    tags: tags
    sku: {
      name: appServicePlanSku
    }
    kind: 'linux'
    reserved: true
  }
}

// App Service
module appService './core/host/appservice.bicep' = {
  name: 'appservice'
  scope: rg
  params: {
    name: !empty(appServiceName) ? appServiceName : '${abbrs.webSitesAppService}${resourceToken}'
    location: location
    tags: union(tags, { 'azd-service-name': 'web' })
    appServicePlanId: appServicePlan.outputs.id
    runtimeName: 'python'
    runtimeVersion: '3.11'
    appSettings: {
      AZURE_STORAGE_ACCOUNT: storage.outputs.name
      AZURE_STORAGE_CONTAINER: 'content'
      AZURE_OPENAI_SERVICE: openAi.outputs.name
      AZURE_OPENAI_CHATGPT_DEPLOYMENT: chatGptModelName
      AZURE_OPENAI_EMB_DEPLOYMENT: embeddingModelName
      AZURE_SEARCH_SERVICE: search.outputs.name
      AZURE_SEARCH_INDEX: 'gptkbindex'
      AZURE_COSMOSDB_ACCOUNT: cosmosDb.outputs.name
      AZURE_COSMOSDB_DATABASE: cosmosDbDatabaseName
      AZURE_COSMOSDB_CONVERSATIONS_CONTAINER: cosmosDbContainerName
      AZURE_VISION_SERVICE: useVision ? vision.outputs.name : ''
      APPLICATIONINSIGHTS_CONNECTION_STRING: applicationInsights.outputs.connectionString
    }
    managedIdentity: true
  }
}

// Role Assignments

// Storage Blob Data Contributor role for App Service
module storageRoleAppService './core/security/role.bicep' = {
  name: 'storage-role-appservice'
  scope: rg
  params: {
    principalId: appService.outputs.identityPrincipalId
    roleDefinitionId: 'ba92f5b4-2d11-453d-a403-e96b0029c9fe' // Storage Blob Data Contributor
    principalType: 'ServicePrincipal'
  }
}

// Cognitive Services OpenAI User role for App Service
module openAiRoleAppService './core/security/role.bicep' = {
  name: 'openai-role-appservice'
  scope: rg
  params: {
    principalId: appService.outputs.identityPrincipalId
    roleDefinitionId: '5e0bd9bd-7b93-4f28-af87-19fc36ad61bd' // Cognitive Services OpenAI User
    principalType: 'ServicePrincipal'
  }
}

// Search Index Data Contributor role for App Service
module searchRoleAppService './core/security/role.bicep' = {
  name: 'search-role-appservice'
  scope: rg
  params: {
    principalId: appService.outputs.identityPrincipalId
    roleDefinitionId: '8ebe5a00-799e-43f5-93ac-243d3dce84a7' // Search Index Data Contributor
    principalType: 'ServicePrincipal'
  }
}

// Cosmos DB Data Contributor role for App Service
module cosmosDbRoleAppService './core/database/cosmos/cosmos-role.bicep' = {
  name: 'cosmosdb-role-appservice'
  scope: rg
  params: {
    accountName: cosmosDb.outputs.name
    principalId: appService.outputs.identityPrincipalId
  }
}

// Computer Vision User role for App Service (if Vision is enabled)
module visionRoleAppService './core/security/role.bicep' = if (useVision) {
  name: 'vision-role-appservice'
  scope: rg
  params: {
    principalId: appService.outputs.identityPrincipalId
    roleDefinitionId: 'b24988ac-6180-42a0-ab88-20f7382dd24c' // Cognitive Services User
    principalType: 'ServicePrincipal'
  }
}

// User role assignments (if principalId is provided)

// Storage Blob Data Contributor role for User
module storageRoleUser './core/security/role.bicep' = if (!empty(principalId)) {
  name: 'storage-role-user'
  scope: rg
  params: {
    principalId: principalId
    roleDefinitionId: 'ba92f5b4-2d11-453d-a403-e96b0029c9fe' // Storage Blob Data Contributor
    principalType: 'User'
  }
}

// Cognitive Services OpenAI User role for User
module openAiRoleUser './core/security/role.bicep' = if (!empty(principalId)) {
  name: 'openai-role-user'
  scope: rg
  params: {
    principalId: principalId
    roleDefinitionId: '5e0bd9bd-7b93-4f28-af87-19fc36ad61bd' // Cognitive Services OpenAI User
    principalType: 'User'
  }
}

// Search Index Data Contributor role for User
module searchRoleUser './core/security/role.bicep' = if (!empty(principalId)) {
  name: 'search-role-user'
  scope: rg
  params: {
    principalId: principalId
    roleDefinitionId: '8ebe5a00-799e-43f5-93ac-243d3dce84a7' // Search Index Data Contributor
    principalType: 'User'
  }
}

// Search Service Contributor role for User
module searchContribRoleUser './core/security/role.bicep' = if (!empty(principalId)) {
  name: 'search-contrib-role-user'
  scope: rg
  params: {
    principalId: principalId
    roleDefinitionId: '7ca78c08-252a-4471-8644-bb5ff32d4ba0' // Search Service Contributor
    principalType: 'User'
  }
}

// Cosmos DB Data Contributor role for User
module cosmosDbRoleUser './core/database/cosmos/cosmos-role.bicep' = if (!empty(principalId)) {
  name: 'cosmosdb-role-user'
  scope: rg
  params: {
    accountName: cosmosDb.outputs.name
    principalId: principalId
  }
}

// Computer Vision User role for User (if Vision is enabled)
module visionRoleUser './core/security/role.bicep' = if (useVision && !empty(principalId)) {
  name: 'vision-role-user'
  scope: rg
  params: {
    principalId: principalId
    roleDefinitionId: 'b24988ac-6180-42a0-ab88-20f7382dd24c' // Cognitive Services User
    principalType: 'User'
  }
}

// Outputs
output AZURE_LOCATION string = location
output AZURE_TENANT_ID string = tenant().tenantId
output AZURE_RESOURCE_GROUP string = rg.name

output AZURE_STORAGE_ACCOUNT string = storage.outputs.name
output AZURE_STORAGE_CONTAINER string = 'content'

output AZURE_OPENAI_SERVICE string = openAi.outputs.name
output AZURE_OPENAI_CHATGPT_DEPLOYMENT string = chatGptModelName
output AZURE_OPENAI_EMB_DEPLOYMENT string = embeddingModelName

output AZURE_SEARCH_SERVICE string = search.outputs.name
output AZURE_SEARCH_INDEX string = 'gptkbindex'

output AZURE_COSMOSDB_ACCOUNT string = cosmosDb.outputs.name
output AZURE_COSMOSDB_DATABASE string = cosmosDbDatabaseName
output AZURE_COSMOSDB_CONVERSATIONS_CONTAINER string = cosmosDbContainerName

output AZURE_VISION_SERVICE string = useVision ? vision.outputs.name : ''

output AZURE_APP_SERVICE string = appService.outputs.name
output AZURE_APP_SERVICE_URL string = appService.outputs.uri

output APPLICATIONINSIGHTS_CONNECTION_STRING string = applicationInsights.outputs.connectionString
output APPLICATIONINSIGHTS_NAME string = applicationInsights.outputs.name
```

## 2. infra/abbreviations.json

```json
{
  "analysisServicesServers": "as",
  "apiManagementService": "apim-",
  "appConfigurationStores": "appcs-",
  "appManagedEnvironments": "cae-",
  "appContainerApps": "ca-",
  "authorizationPolicyDefinitions": "policy-",
  "automationAutomationAccounts": "aa-",
  "blueprintBlueprints": "bp-",
  "blueprintBlueprintsArtifacts": "bpa-",
  "cacheRedis": "redis-",
  "cdnProfiles": "cdnp-",
  "cdnProfilesEndpoints": "cdne-",
  "cognitiveServicesAccounts": "cog-",
  "cognitiveServicesFormRecognizer": "cog-fr-",
  "cognitiveServicesTextAnalytics": "cog-ta-",
  "computeAvailabilitySets": "avail-",
  "computeCloudServices": "cld-",
  "computeDiskEncryptionSets": "des-",
  "computeDisks": "disk-",
  "computeDisksOs": "osdisk-",
  "computeGalleries": "gal-",
  "computeSnapshots": "snap-",
  "computeVirtualMachines": "vm-",
  "computeVirtualMachineScaleSets": "vmss-",
  "containerInstanceContainerGroups": "ci-",
  "containerRegistryRegistries": "cr",
  "containerServiceManagedClusters": "aks-",
  "databricksWorkspaces": "dbw-",
  "dataFactoryFactories": "adf-",
  "dataLakeAnalyticsAccounts": "dla-",
  "dataLakeStoreAccounts": "dls-",
  "dataMigrationServices": "dms-",
  "dBforMySQLServers": "mysql-",
  "dBforPostgreSQLServers": "psql-",
  "devicesIotHubs": "iot-",
  "devicesProvisioningServices": "provs-",
  "devicesProvisioningServicesCertificates": "pcert-",
  "documentDBDatabaseAccounts": "cosmos-",
  "eventGridDomains": "evgd-",
  "eventGridSubscriptions": "evgs-",
  "eventGridTopics": "evgt-",
  "eventHubNamespaces": "evhns-",
  "eventHubNamespacesEventHubs": "evh-",
  "hdInsightClustersHadoop": "hadoop-",
  "hdInsightClustersHbase": "hbase-",
  "hdInsightClustersKafka": "kafka-",
  "hdInsightClustersMl": "mls-",
  "hdInsightClustersSpark": "spark-",
  "hdInsightClustersStorm": "storm-",
  "hybridComputeMachines": "arcs-",
  "insightsActionGroups": "ag-",
  "insightsComponents": "appi-",
  "keyVaultVaults": "kv-",
  "kubernetesConnectedClusters": "arck-",
  "kustoClusters": "dec-",
  "kustoClustersDatabases": "dedb-",
  "loadTesting": "lt-",
  "logicIntegrationAccounts": "ia-",
  "logicWorkflows": "logic-",
  "machineLearningServicesWorkspaces": "mlw-",
  "managedIdentityUserAssignedIdentities": "id-",
  "managementManagementGroups": "mg-",
  "migrateAssessmentProjects": "migr-",
  "networkApplicationGateways": "agw-",
  "networkApplicationSecurityGroups": "asg-",
  "networkAzureFirewalls": "afw-",
  "networkBastionHosts": "bas-",
  "networkConnections": "con-",
  "networkDnsZones": "dnsz-",
  "networkExpressRouteCircuits": "erc-",
  "networkFirewallPolicies": "afwp-",
  "networkFirewallPoliciesWebApplication": "waf-",
  "networkFirewallPoliciesRuleGroups": "wafrg-",
  "networkFrontDoors": "fd-",
  "networkFrontdoorWebApplicationFirewallPolicies": "fdfp-",
  "networkLoadBalancersExternal": "lbe-",
  "networkLoadBalancersInternal": "lbi-",
  "networkLoadBalancersInboundNatRules": "rule-",
  "networkLocalNetworkGateways": "lgw-",
  "networknatGateways": "ng-",
  "networkNetworkInterfaces": "nic-",
  "networkNetworkSecurityGroups": "nsg-",
  "networkNetworkSecurityGroupsSecurityRules": "nsgsr-",
  "networkNetworkWatchers": "nw-",
  "networkPrivateDnsZones": "pdnsz-",
  "networkPrivateLinkServices": "pl-",
  "networkPublicIPAddresses": "pip-",
  "networkPublicIPPrefixes": "ippre-",
  "networkRouteFilters": "rf-",
  "networkRouteTables": "rt-",
  "networkRouteTablesRoutes": "udr-",
  "networkTrafficManagerProfiles": "traf-",
  "networkVirtualNetworkGateways": "vgw-",
  "networkVirtualNetworks": "vnet-",
  "networkVirtualNetworksSubnets": "snet-",
  "networkVirtualNetworksVirtualNetworkPeerings": "peer-",
  "networkVirtualWans": "vwan-",
  "networkVpnGateways": "vpng-",
  "networkVpnGatewaysVpnConnections": "vcn-",
  "networkVpnGatewaysVpnSites": "vst-",
  "notificationHubsNamespaces": "ntfns-",
  "notificationHubsNamespacesNotificationHubs": "ntf-",
  "operationalInsightsWorkspaces": "log-",
  "operationsManagementSolutions": "sol-",
  "portalDashboards": "dash-",
  "powerBIDedicatedCapacities": "pbi-",
  "purviewAccounts": "pview-",
  "recoveryServicesVaults": "rsv-",
  "resourcesResourceGroups": "rg-",
  "searchSearchServices": "srch-",
  "serviceBusNamespaces": "sb-",
  "serviceBusNamespacesQueues": "sbq-",
  "serviceBusNamespacesTopics": "sbt-",
  "serviceEndPointPolicies": "se-",
  "serviceFabricClusters": "sf-",
  "signalRServiceSignalR": "sigr-",
  "sqlManagedInstances": "sqlmi-",
  "sqlServers": "sql-",
  "sqlServersDataWarehouse": "sqldw-",
  "sqlServersDatabases": "sqldb-",
  "sqlServersDatabasesStretch": "sqlstrdb-",
  "storageStorageAccounts": "st",
  "storageStorageAccountsVm": "stvm",
  "storSimpleManagers": "ssimp-",
  "streamAnalyticsCluster": "asa-",
  "synapseWorkspaces": "syn-",
  "synapseWorkspacesAnalyticsWorkspaces": "synw-",
  "synapseWorkspacesSqlPoolsDedicated": "syndp-",
  "synapseWorkspacesSqlPoolsSpark": "synsp-",
  "timeSeriesInsightsEnvironments": "tsi-",
  "webServerFarms": "plan-",
  "webSitesAppService": "app-",
  "webSitesAppServiceEnvironment": "ase-",
  "webSitesFunctions": "func-",
  "webStaticSites": "stapp-"
}
```

## 3. infra/main.parameters.json

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "environmentName": {
      "value": "${AZURE_ENV_NAME}"
    },
    "location": {
      "value": "${AZURE_LOCATION}"
    },
    "principalId": {
      "value": "${AZURE_PRINCIPAL_ID}"
    },
    "resourceGroupName": {
      "value": "${AZURE_RESOURCE_GROUP=}"
    },
    "appServicePlanName": {
      "value": "${AZURE_APP_SERVICE_PLAN_NAME=}"
    },
    "appServiceName": {
      "value": "${AZURE_APP_SERVICE_NAME=}"
    },
    "storageAccountName": {
      "value": "${AZURE_STORAGE_ACCOUNT=}"
    },
    "openAiServiceName": {
      "value": "${AZURE_OPENAI_SERVICE=}"
    },
    "searchServiceName": {
      "value": "${AZURE_SEARCH_SERVICE=}"
    },
    "cosmosDbAccountName": {
      "value": "${AZURE_COSMOSDB_ACCOUNT=}"
    },
    "cosmosDbDatabaseName": {
      "value": "${AZURE_COSMOSDB_DATABASE=chathistory}"
    },
    "cosmosDbContainerName": {
      "value": "${AZURE_COSMOSDB_CONVERSATIONS_CONTAINER=conversations}"
    },
    "applicationInsightsName": {
      "value": "${AZURE_APPLICATIONINSIGHTS_NAME=}"
    },
    "logAnalyticsName": {
      "value": "${AZURE_LOG_ANALYTICS_NAME=}"
    },
    "visionServiceName": {
      "value": "${AZURE_VISION_SERVICE=}"
    },
    "useVision": {
      "value": "${USE_VISION=false}"
    },
    "appServicePlanSku": {
      "value": "${AZURE_APP_SERVICE_PLAN_SKU=B1}"
    },
    "openAiSkuName": {
      "value": "${AZURE_OPENAI_SKU=S0}"
    },
    "searchServiceSku": {
      "value": "${AZURE_SEARCH_SERVICE_SKU=basic}"
    },
    "storageAccountSku": {
      "value": "${AZURE_STORAGE_ACCOUNT_SKU=Standard_LRS}"
    },
    "cosmosDbSku": {
      "value": "${AZURE_COSMOSDB_SKU=Standard}"
    },
    "visionServiceSku": {
      "value": "${AZURE_VISION_SERVICE_SKU=S1}"
    },
    "chatGptModelName": {
      "value": "${AZURE_OPENAI_CHATGPT_MODEL=gpt-35-turbo}"
    },
    "chatGptModelVersion": {
      "value": "${AZURE_OPENAI_CHATGPT_MODEL_VERSION=0613}"
    },
    "chatGptDeploymentCapacity": {
      "value": "${AZURE_OPENAI_CHATGPT_DEPLOYMENT_CAPACITY=30}"
    },
    "embeddingModelName": {
      "value": "${AZURE_OPENAI_EMB_MODEL=text-embedding-ada-002}"
    },
    "embeddingModelVersion": {
      "value": "${AZURE_OPENAI_EMB_MODEL_VERSION=2}"
    },
    "embeddingDeploymentCapacity": {
      "value": "${AZURE_OPENAI_EMB_DEPLOYMENT_CAPACITY=30}"
    }
  }
}
```

## Usage Instructions

### Prerequisites
- Azure CLI installed
- Azure Developer CLI (azd) installed (optional but recommended)
- Appropriate Azure subscription with necessary permissions

### Deployment Steps

#### Option 1: Using Azure Developer CLI (azd)

```bash
# Initialize the environment
azd init

# Set environment variables
azd env set AZURE_ENV_NAME <your-environment-name>
azd env set AZURE_LOCATION <azure-region>

# Provision infrastructure
azd provision

# Deploy application
azd deploy
```

#### Option 2: Using Azure CLI directly

```bash
# Login to Azure
az login

# Set variables
LOCATION="eastus"
ENV_NAME="myazuresearch"
PRINCIPAL_ID=$(az ad signed-in-user show --query id -o tsv)

# Create deployment
az deployment sub create \
  --name "${ENV_NAME}-deployment" \
  --location "$LOCATION" \
  --template-file infra/main.bicep \
  --parameters environmentName="$ENV_NAME" \
  --parameters location="$LOCATION" \
  --parameters principalId="$PRINCIPAL_ID"
```

## Key Features

### Infrastructure Components
1. **App Service & Plan** - Hosts the Python web application
2. **Storage Account** - Stores document content and uploads
3. **Azure OpenAI** - Provides GPT and embedding models
4. **Cognitive Search** - Enables semantic search capabilities
5. **Cosmos DB** - Stores chat history and conversations
6. **Computer Vision** (optional) - For image analysis capabilities
7. **Application Insights** - Application monitoring and diagnostics
8. **Log Analytics** - Centralized logging

### Security Features
- Managed Identity for App Service
- Role-based access control (RBAC) assignments
- Secure communication between services
- No hardcoded secrets or connection strings

### Customization Options
- Adjustable SKUs for all services
- Optional Computer Vision integration
- Configurable OpenAI model versions and capacities
- Custom resource naming

## Environment Variables

The following environment variables can be set in your `.env` file or through `azd env set`:

```bash
AZURE_ENV_NAME=<environment-name>
AZURE_LOCATION=<azure-region>
AZURE_PRINCIPAL_ID=<user-principal-id>
AZURE_OPENAI_CHATGPT_MODEL=gpt-35-turbo
AZURE_OPENAI_EMB_MODEL=text-embedding-ada-002
USE_VISION=false
AZURE_APP_SERVICE_PLAN_SKU=B1
AZURE_SEARCH_SERVICE_SKU=basic
```

## Next Steps

1. Create the core module files referenced in main.bicep (in `infra/core/` directory)
2. Set up application code with proper environment variable integration
3. Configure CI/CD pipelines for automated deployments
4. Set up monitoring and alerting rules

Let me know if you need the core module files or any additional configuration files!
