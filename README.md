# wilsonchirwa
all people want to learn about ICT program am hear name: Build and deploy Node.js app to Azure WebApp
env:
  AZURE_WEBAPP_NAME: MY_WEBAPP_NAME
  AZURE_WEBAPP_PACKAGE_PATH: '.'
  NODE_VERSION: '14.x'

on:
  push:
    branches: [main]

jobs:
  build:
    steps:
    - uses: actions/checkout@v6
    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ env.NODE_VERSION }}
    - name: npm install and build
      run: npm install && npm run build
  deploy:
    steps:
    - name: Deploy to Azure
      uses: azure/webapps-deploy
      with:
        app-name: ${{ env.AZURE_WEBAPP_NAME }}
        publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
