# Azure Usage Documentation

<img width="217" height="114" alt="azure1" src="https://github.com/user-attachments/assets/1bb2dcf9-08a7-4f12-8715-6dcb1d64bd2c" />

The Wits Quest project leverages **Microsoft Azure** as the primary hosting platform for its web application. Azure provides scalable, reliable, and managed cloud services, enabling the project team to deploy, monitor, and manage the application efficiently.  

We are currently using a **student Azure account**, so all resources are free of charge. This document serves as a **primary reference for Azure hosting**, detailing the resources, deployment workflow, configuration, monitoring, and key metrics for the application.

https://azure.microsoft.com/en-us/ <br>
https://learn.microsoft.com/en-us/azure/app-service/ <br>
https://learn.microsoft.com/en-us/azure/developer/intro/hosting-apps-on-azure <br>

## Resource Inventory

<img width="1333" height="137" alt="azure2" src="https://github.com/user-attachments/assets/61ad2948-58d6-402e-a9f8-91f20e706e22" />

The following resources are currently in use for the Wits Quest project:

| Name        | Type           | Location     | Resource Group | Subscription       | Last Accessed |
|------------|----------------|-------------|----------------|------------------|---------------|
| witsquest  | App Service    | Brazil South | wits_quest     | Azure for Students | 12 days ago  |
| wits_quest | Resource Group | Brazil South | wits_quest     | Azure for Students | 25 days ago  |

These resources are primarily used to host the web application and manage supporting Azure services. The Brazil South region was selected because Wits’ policies currently restrict the use of South African Azure servers.


## Creating a Resource

### Create a Web Application

1. Go to the Azure portal and create a new Web App.
2. Choose the desired configuration options for your app.
    
<img width="500" height="600" alt="image (8)" src="https://github.com/user-attachments/assets/2d4eb9aa-16c6-423b-afac-85dcfaf99fa8" />
  
3. Go to **Review + Create** and then create the resource.


### Deployment Centre + GitHub Actions

1. Open your resource in the Azure portal and navigate to the **Deployment Centre**.

<img width="313" height="141" alt="image (9)" src="https://github.com/user-attachments/assets/0a4965f0-11aa-4d98-ba03-d1aec556c878" />

    
2. Choose **GitHub** as the source.
3. Log in to your GitHub account, and select your repository and branch:

<img width="600" height="500" alt="image (6)" src="https://github.com/user-attachments/assets/98285b90-c777-4e7e-a7d2-e30d8862e496" />

    
4. Use the workflow file that is generated automatically. Example workflow:

```yaml
# Docs for the Azure Web Apps Deploy action: https://github.com/Azure/webapps-deploy
# More GitHub Actions for Azure: https://github.com/Azure/actions

name: Build and deploy Node.js app to Azure Web App - witsquest

on:
  push:
    branches:
      - production
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read #This is required for actions/checkout

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js version
        uses: actions/setup-node@v3
        with:
          node-version: '22.x'

      - name: npm install, build, and test
        run: |
          npm install
          npm run build --if-present
          npm run test --if-present

      - name: Upload artifact for deployment job
        uses: actions/upload-artifact@v4
        with:
          name: node-app
          path: .

  deploy:
    runs-on: ubuntu-latest
    needs: build
    permissions:
      id-token: write #This is required for requesting the JWT
      contents: read #This is required for actions/checkout

    steps:
      - name: Download artifact from build job
        uses: actions/download-artifact@v4
        with:
          name: node-app
      
      - name: Login to Azure
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZUREAPPSERVICE_CLIENTID_DBB5B46D4B2D48DFB04273AC0AF60192 }}
          tenant-id: ${{ secrets.AZUREAPPSERVICE_TENANTID_E456F6CF62704855B3798479FD5A0718 }}
          subscription-id: ${{ secrets.AZUREAPPSERVICE_SUBSCRIPTIONID_B389B2A02EBD440092802B52D7561C24 }}

      - name: 'Deploy to Azure Web App'
        id: deploy-to-webapp
        uses: azure/webapps-deploy@v3
        with:
          app-name: 'witsquest'
          slot-name: 'Production'
          package: .

```

Go to GitHub Actions and tweak and change the files till you get a complete workflow

<img width="800" height="200" alt="image (7)" src="https://github.com/user-attachments/assets/38cde57a-370f-4687-ab2c-b09483742a36" />


## Web App Details

This section provides a detailed overview of the Wits Quest web application deployed on Azure.

### General Information
- **Name:** witsquest  
- **Publishing Model:** Code  
- **Runtime Stack:** Node.js 20 LTS  

### Domains
- **Default Domain:** [witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net](https://witsquest-hjggaxgwfgbeh0gk.brazilsouth-01.azurewebsites.net)
- **Custom Domain:** Option available to add custom domain  

### Hosting
- **Plan Type:** App Service plan  
- **Plan Name:** ASP-witsquest-bf3a  
- **Operating System:** Linux  
- **Instance Count:** 1  
- **SKU and Size:** Free (F1)  
- **Scale Options:** Scale up available  

### Deployment Center
- **Deployment Provider:** GitHub Actions  
- **Deployment Logs:** Available in Deployment Center  
- **Last Deployment:** Successful on Friday, August 29, 10:08:07 PM    

