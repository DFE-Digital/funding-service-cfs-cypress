# funding-service-cfs-cypress
This repo holds the cypress test suite to run the cypress automated tests on the CFS integration environment. With the CFS Int environment now being obsolete, these tests are no longer run but the test suite can be used to check the automated tests.

## Build Status

| **Environment** | **Build** | **Run** |
|:-:|:-:|:-:|
| **Integration** | [![Build Status](https://dfe-gov-uk.visualstudio.com/Funding%20Transformation%20Programme/_apis/build/status/PR/Cypress-PR?branchName=master)](https://dfe-gov-uk.visualstudio.com/Funding%20Transformation%20Programme/_build/latest?definitionId=583&branchName=master) | [![Build Status](https://dfe-gov-uk.visualstudio.com/Funding%20Transformation%20Programme/_apis/build/status/Test%20Plans/Cypress%20CI?branchName=master)](https://dfe-gov-uk.visualstudio.com/Funding%20Transformation%20Programme/_build/latest?definitionId=588&branchName=master) 


# Install dependencies
```shell  
npm install cypress --save-dev 
```  
# Configure Cypress
### Global level configuration: cypress.json
The cypress.json file is used to store configuration values. This file is tokenised to provide environment specific
values for configuration variables.

### Environment configuration: cypress.env.json
In order to run the test we would need to create cypress.env.json with the environment specific configuration. 
Values in cypress.env.json will overwrite conflicting environment variables in the configuration file (cypress.json).

Please note cypress.env.json is already ignored in .gitignore and should not be added to the project repository.

Create cypress.env.json in the root of the project with the following variables. Please ensure baseURL is pointing to
the application running locally correctly. 

All auth related variables can be left blank as cypress bypasses authentication when running locally.

Update other variables with correct values.
 
```  
{
  "environmentName": "local",
  "contentType": "application/json",
  "baseURL": "https://localhost:3000/app/",
  "BaseUrlCalcs": "https://localhost:7002/api/calcs/",
  "BaseUrlSpecs": "https://localhost:7001/api/specs/",
  "BaseUrlJobs": "https://localhost:7010/api/jobs/",
  "BaseUrlFDZ": "https://localhost:7109/",
  "policiesClientApiEndpoint": "https://localhost:7013/api/",
  "BaseUrlProfiling": "https://localhost:5001/api/",
  "BaseUrlPublishing": "https://localhost:7012/api/",
  "BaseUrlProviders": "https://localhost:7011/api/",
  "frontendApiEndpoint": "http://localhost:59846/api/",
  "externalApiEndpoint": "https://localhost:5009/api/",
  "ApiKeyCalcs": "Local",
  "ApiKeyDatasets": "Local",
  "ApiKeyJobs": "Local",
  "ApiKeyPolicy": "Local",
  "ApiKeyResults": "Local",
  "ApiKeyScenarios": "Local",
  "ApiKeySpecs": "Local",
  "ApiKeyTestEngine": "Local",
  "ApiKeyUsers": "Local",
  "ApiKeyProviders": "Local",
  "ApiKeyPublishing": "Local",
  "ApiKeyFDZ": "Local",
  "ApiKeyCalcEngine": "Local",
  "ApiKeyCosmosScaling": "Local",
  "ApiKeyGraph": "Local",
  "authurl": "http://localhost:59846",
  "authdomain": "localhost:59846",
  "authendpointurl": "https://localhost:5001/api/authtoken",
  "authusername": "admin",
  "authpassword": "",
  "CosmosDbConnectionString": "",
  "CosmosDbDatabaseName": "",
  "BlobAccount": "",
  "BlobAccountKey": "",
  "SearchServiceEndpoint": "",
  "SearchServiceKey": "",
  "CacheName": "",
  "CachePassword": "",
  "ocpApimSubscriptionKey": "Local",
  "AzureADTokenforExternalAPI": "",
  "ExternalApiScope": "",
  "ExternalApiClientId": "",
  "ExternalApiClientSecret": "",
  "ProfilingServiceScope": "",
  "ResultsFunctionClientId": "",
  "ResultsFunctionClientSecret": ""
}
``` 

# Running the tests

## Step 1 - Start local development projects and apps
Ensure all required Backend, Frontend and react projects are running and you can navigate to https://localhost:3000/app.

## Step 2 - Cypress Test Runner
Cypress provides a nice Test Runner that gives you a visual structure of suites, tests, and assertions.

You can open the test runner by using the following npx:

```  
npx cypress open  
``` 

 
