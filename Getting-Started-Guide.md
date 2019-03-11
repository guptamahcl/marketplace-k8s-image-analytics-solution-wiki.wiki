Overview
========
This quick start guide is provided to the user to assist user in understanding the Image Analytics Solution available marketplace. 

Copyright Notice
================

> This document contains proprietary information of HCL Technologies Ltd.
No part of this document may be reproduced, stored, copied, or
transmitted in any form or by means of electronic, mechanical,
photocopying or otherwise, without the express consent of HCL
Technologies. This document is intended for internal circulation only
and not meant for external distribution.

Solution Information
====================

The Image Analytics Solution is an online portal for analysis of images. The images are analyzed on various parameters such as landmark recognition, facial expression recognition, safe-search, text extraction, logo detection, label detection etc. The user is required to upload images and the analysis of the same will be returned on the web page. Google Cloud APIs will be used in the background to perform the image analysis. The solution just accepts images from the user, sends them to the Google Vision API, receives response and displays it on the web page.

The solution will consist of two container images with dependent software’s. One container work as deployer of the solution and another container holds the deployment integrating with GCP Vision API for analytics.

Pricing
=======

The default configuration allows you to run a fully functional portal. You can customize the configuration later when deploying this solution. Estimated costs are based on 30-day, 24 hours per day usage in Central US region. Sustained use discount is included.The Kubernetes itself is free and user is charged only for VMs that are used in the Kubernetes Cluster. 

|  **Item**                                                        |**Estimated costs**|
|  --------------------------------------------------------------- |-------------------|
|  The web Portal does not charge usage fees from the end-users.   |\$0.00/month       |
|  **Google Compute Engine Costs**                                                     |
|  VM instance: 1 shared vCPU + 1.7 GB memory (g1-small)           |\$19.71/month      |
|  Standard Persistent Disk: 10GB                                  |\$0.40/month       |
|  Sustained use discount                                          |− \$5.91/month     |
|  Total                                                           |\$14.20/month      |


Prerequisites to Installation
=============================

- The solution requires following scopes to be applied to the cluster:
  - **cloud-platform** [*https://www.googleapis.com/auth/cloud-platform*](https://www.googleapis.com/auth/cloud-platform)
    - This solution consumes Google Cloud Vision API. 
    - The cluster in which we are deploying this solution should have aforesaid (cloud-platform) scope.
    - In case cloud-platform scope is not available on the cluster then the solution would not be able to perform image analysis. Hence users will see unexpected behavior.

- As mentioned above, this solution uses Google Cloud Vision API. This API should be enabled in the project. You can enable the API by visiting this link: [*https://console.cloud.google.com/apis/library/vision.googleapis.com*](https://console.cloud.google.com/apis/library/vision.googleapis.com)

Quick Installation with Google Marketplace
==============================================

1. Solution details page which can be seen after clicking on solution icon in the marketplace.

> ![](./media/image3.png)
> 
> Here we can see solution name, tag, company name, solution description, overview, about company, about Kubernetes app, pricing, tutorials, terms, solution type, last updated, category, repository path, container images, tag description.

2. On clicking the **CONFIGURE** button on the solution details page , it will navigate to a screen for specifying configuration. These configuration will be use to deploy our solution.

> ![](./media/image6.png)
> 
> Here we can see option to create a new cluster to deploy your solution on it, zone of cluster, namespace, app instance name, Kubernetes cluster name on which the solution will be deployed. 

3. If you want, you can select existing cluster by clicking **Select Existing Cluster**. The selected cluster from the drop down will be use to deploy the solution. Or you can select appropriate zone and click on **Create new cluster**. This will create a new cluster for your solution's deployment. **Note: The new cluster may not have the required scope as mentioned in the prerequisites. Thus you may need to create new node-pool with cloud-platform scope in it.**

> ![](./media/image4.png)
> 
> Here you have options to select an existing cluster to deploy your solution on, namespace, solution name, Kubernetes cluster name which should be same as the selected cluster name.

4. You can click ‘Deploy’ button on this screen after verifying cluster and respective details. Once you click on **Deploy** button the solution will start deploying and status of the same can be seen on the screen as shown below:

> ![](./media/image1.png)
> 
> Wait for the deployment to be completed in your cluster. 

5. You are taken to the solution instance page as below after sucessful deployment:

> ![](./media/image2.png)
> 
> Here we can see description, documentation and next steps to be followed in order to get this solution up and running.

### Post Deployment Verification

1. **Workloads :** Deployed workloads can be seen on clicking the “Workloads” button on the left hand menu.

> ![](./media/image13.png)

2. **Services :** Check you have got all services of the solution instance as shown in image shown below.

> ![](./media/image7.png)

3. **Configurations :** Verify configurations across all clusters and match it with the image shown below. 

> ![](./media/image8.png)

### Starting Image Analytics Solution

1. Go to the services page and click on the endpoint address of your solution instance. 

2. You will be navigate to the homepage of the web server eg: [*http://35.200.182.118:8080/*](http://35.200.182.118:8080/) as shown in image below.

> ![](./media/image12.png)
> 
> You do not need to do anything on this page.

3. You shall now append “/gcpvision” to the url of the page eg: [*http://35.200.182.118:8080/gcpvision*](http://35.200.182.118:8080/gcpvision) and press enter. You will now be seeing the homepage of the Image Analytics Solution.

> ![](./media/image10.png)
> 
> Here you can select the types of Image Analysis to perform on your images by clicking on buttons eg: Labels, Logos. Clicking on the buttons turn them blue. Now click on the browse button and select the images on which you want to perform analysis.

4. You shall see the results of analysis on this page.

> ![](./media/image9.png)
> 
> To perform the analysis again, you can press the browse button and select more images for analysis.

Command line instructions
=========================
You can use [Google Cloud Shell](https://cloud.google.com/shell/) or a local workstation in the further instructions.

[![Open in Cloud Shell](./media/google-cloud-shell.svg)](https://console.cloud.google.com/cloudshell/editor?cloudshell_git_repo=https://github.com/guptamahcl/gcpvision-k8s-marketplace&cloudshell_working_dir=gcpvision)

### Install Docker from Official Website
Install [docker](https://docs.docker.com/install/)
### Create a Kubernetes Cluster
Create a Kubernetes Cluster
```
export CLUSTER=cluster-1
export ZONE=asia-south1-b

gcloud container clusters create "$CLUSTER" --zone "$ZONE"
```

Configure `kubectl` to connect to the new cluster:
```
gcloud container clusters get-credentials "$CLUSTER" --zone "$ZONE"
```

### Clone this repo
Clone this repo
```
git clone https://github.com/guptamahcl/gcpvision-k8s-marketplace.git
```

### Install the Application resource definition
An Application resource is a collection of individual Kubernetes components, such as Services, Deployments, and so on, that you can manage as a group.

To set up your cluster to understand Application resources, run the following command:
```
kubectl apply -f "https://raw.githubusercontent.com/GoogleCloudPlatform/marketplace-k8s-app-tools/master/crd/app-crd.yaml"
```

You need to run this command once.

The Application resource is defined by the [https://github.com/kubernetes/community/tree/master/sig-apps](Kubernetes SIG-apps) community. The source code can be found on [https://github.com/kubernetes-sigs/application](github.com/kubernetes-sigs/application).

### Deploy the Image Analytics Solution
Navigate to the `image-analytics-solution` directory:
```
cd gcpvision/
```

### Configure the app with environment variables
Choose an registry name, [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) for the app. In most cases, you can use the `default` namespace.
```
export REGISTRY=gcr.io/$(gcloud config get-value project | tr ':' '/')
```
Set the below environment variables as it is
```
export APP_NAME=image-analytics-solution
export TAG=1.5
```
Pull our [marketplace-k8s-app-tools](https://github.com/GoogleCloudPlatform/marketplace-k8s-app-tools) dev container. It contains everything necessary for deploying the solution
```
docker pull gcr.io/cloud-marketplace-tools/k8s/dev
```
Extract the helper script for running the dev tools.
```
mkdir $HOME/bin
BIN_FILE="$HOME/bin/mpdev"
docker run \
  gcr.io/cloud-marketplace-tools/k8s/dev \
  cat /scripts/dev > "$BIN_FILE"
chmod +x "$BIN_FILE"
```
Run the following to diagnose and correctly setup your environment.
```
mpdev /scripts/doctor.py
```
Replace values corresponding to `name, namespace, GCP_CLUSTER_NAME, GCP_IMAGE_PATH` according to your own values. Run the following command to deploy your application. The `gcr.io/hcl-vm-public` corresponds to the `REGISTRY` variable above. `image-analytics-solution` corresponds to `APP_NAME` variable above. `1.5` refers to the `TAG` variable above.
```
mpdev /scripts/install \
  --deployer=$REGISTRY/$APP_NAME/deployer:$TAG \
  --parameters='{"name": "test-deployment", "namespace": "default", "GCP_CLUSTER_NAME": "cluster-1", "GCP_IMAGE_PATH": "gcr.io/hcl-vm-public/image-analytics-solution:1.5"}'
```

Maintenance & Support
=====================

Provides technical support for installation and setup issues through our support center. [*hcl.gcp.pilot@gmail.com*](mailto:hcl.gcp.pilot@gmail.com). 

Terms of service
================

By using this product you agree to the [GCP Marketplace Terms of Service](https://console.cloud.google.com/tos?id=launcher) and the terms and conditions of the 3rd party software license.

Tools Required
==============

Operating System :- Windows/Linux OS

Application: Web Browser Application (Firefox/Chrome)

References
==========

[*https://cloud.google.com/vision/docs/*](https://cloud.google.com/vision/docs/)
