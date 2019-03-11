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

The Image Analytics Solution is an online portal for analysis of images. The images are analyzed on various parameters such as landmark recognition, facial expression recognition, safe-search, text extraction, logo detection, label application etc. The user is required to upload images and the analysis of the same will be returned on the web page. Google Cloud APIs will be used in the background to perform the image analysis. The web application just accepts images from the user, sends them to the Google Vision API, receives response and displays it on the web page.

The solution will consist of two container images with dependent software’s. One container work as deployer of the solution and another container holds the application integrating with GCP Vision API for analytics.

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

- The application requires following scopes to be applied to the cluster:
  - **cloud-platform** [*https://www.googleapis.com/auth/cloud-platform*](https://www.googleapis.com/auth/cloud-platform)
    - This application consumes Google Cloud Vision API. 
    - The cluster in which we are deploying this application should have aforesaid (cloud-platform) scope.
    - In case cloud-platform scope is not available on the cluster then the application would not be able to complete image analysis which is the end objective of application. Hence users will get unexpected behaviour.

- As mentioned above, this application requires that Google Cloud Vision API. These API should be enabled in the project. You can enable the API by visiting this link: [*https://console.cloud.google.com/apis/library/vision.googleapis.com*](https://console.cloud.google.com/apis/library/vision.googleapis.com)

Quick Installation with Google Marketplace
==============================================

1. Kubernetes Clusters: Where the Kubernetes Applications are installed. For deploying Kubernetes Apps there are two options (1) You use a suitable existing cluster for deploying your application. (2) You create a new cluster for deploying your application on it. Below is a screenshot of screen showing clusters in our project.

> ![](./media/image5.png)

2. Solution details page which can be seen after clicking on solution icon in the marketplace.

> ![](./media/image3.png)
> 
> Here we can see solution name, tag, company name, solution description, overview, about company, about Kubernetes app, pricing, tutorials, terms, solution type, last updated, category, repository path, container images, tag description.

3. On clicking the CONFIGURE button on the solution details page we are taken to a screen to input the required configuration and deploy the solution

> ![](./media/image6.png)
> 
> Here we can see option to create a new cluster to deploy your solution on it, zone of cluster, namespace, app instance name, Kubernetes cluster name on which the solution will be deployed. 

4. On clicking the select existing cluster, you are taken to a page where you can select an existing cluster on which you want to deploy your application. If you find an eligible cluster to deploy your application upon then you can select it from the dropdown.

> ![](./media/image4.png)
> 
> Here you have options to select an existing cluster to deploy your applications on, namespace, application name, Kubernetes cluster name which should be same as the selected cluster.

5. On clicking the ‘Deploy’ button on this screen, this solution is deployed on the selected cluster and the status of the same can be seen on the screen as shown below:

> ![](./media/image1.png)
> 
> Wait for the solution to be deployed. 

6. Once the solution is deployed successfully we are taken to the solution instance page as below:

> ![](./media/image2.png)
> 
> Here we can see description, documentation and next steps to be followed in order to get this application up and running.

7. There are other screens which are related to the resources deployed by the solution instance on the cluster. Deployed workloads can be seen on clicking the “Workloads” button on the left hand menu:

> ![](./media/image13.png)

8. Also we can see deployed services in the solution instance.

> ![](./media/image7.png)

9. Also we can see deployed configurations across all clusters: 

> ![](./media/image8.png)

10. To start the application go to the services page and click on the endpoint address of your solution instance. You will reach the homepage of the web server eg: [*http://35.200.182.118:8080/*](http://35.200.182.118:8080/)

> ![](./media/image12.png)
> 
> You do not need to do anything on this page. 

11. You shall now append “/gcpvision” to the url of the page eg: [*http://35.200.182.118:8080/gcpvision*](http://35.200.182.118:8080/gcpvision) and press enter. You will now be seeing the homepage of the web application Image Analytics Solution.

> ![](./media/image10.png)
> 
> Here you can select the types of Image Analysis to perform on your images by clicking on buttons eg: Labels, Logos. Clicking on the buttons turn them blue. Now click on the browse button and select the images on which you want to perform analysis.

12. You shall see the results of analysis on this page.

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

### Install the Application
Navigate to the `image-analytics-solution` directory:
```
cd gcpvision/
```

### Configure the app with environment variables
Choose an registry name, [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) for the app. In most cases, you can use the `default` namespace.
```
export REGISTRY=gcr.io/$(gcloud config get-value project | tr ':' '/')
export NAMESPACE=default
```
Set the below environment variables as it is
```
export APP_NAME=image-analytics-solution
export TAG=1.5
```
Pull our [marketplace-k8s-app-tools](https://github.com/GoogleCloudPlatform/marketplace-k8s-app-tools) dev container. It contains everything necessary for deploying the application.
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

Maintenance & Support
=====================

Provides technical support for installation and setup issues through our support center. [*hcl.gcp.pilot@gmail.com*](mailto:hcl.gcp.pilot@gmail.com). 

Terms of service
================

By using this product you agree to the GCP Marketplace Terms of Service and the terms and conditions of the 3rd party software license.

Tools Required
==============

Operating System :- Windows/Linux OS

Application: Web Browser Application (Firefox/Chrome)

References
==========

[*https://cloud.google.com/vision/docs/*](https://cloud.google.com/vision/docs/)
