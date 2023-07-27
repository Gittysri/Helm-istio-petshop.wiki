## Welcome to the Helm-istio-petshop wiki!

* ### **CONNECTION TO AZURE:**

To Connect to the AZ Account

`az login`

To install the Azure CLI

`az aks install-cli`

To access the particular cluster

`az account set --subscription <Subscription_ID>`

`az aks get-credentials --resource-group <Resourcegrp_Name> --name <Cluster_Name>`

* ### **ISTIO SETUP:**

Add a new repo: 

`helm repo add istio https://istio-release.storage.googleapis.com/charts`

To Update

`helm repo update`

To Create the NameSpace and to Interact with Kube cluster

`kubectl create namespace istio-system`

