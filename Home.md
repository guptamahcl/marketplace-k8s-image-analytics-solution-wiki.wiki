**Image Analytics Solution**

**(Getting Started Guide)**

**GCP Marketplace Kubernetes Deployment**

**Version No.: 1.1**

**Date: 11^th^ Mar 2019**

**Copyright Notice**

This document contains proprietary information of HCL Technologies Ltd.
No part of this document may be reproduced, stored, copied, or
transmitted in any form or by means of electronic, mechanical,
photocopying or otherwise, without the express consent of HCL
Technologies. This document is intended for internal circulation only
and not meant for external distribution.

[]{#_gjdgxs .anchor}Contents

Introduction
============

> The Image Analytics Solution is an online portal for analysis of
> images. The images are analyzed on various parameters such as landmark
> recognition, facial expression recognition, safe-search, text
> extraction, logo detection, label application etc. The user is
> required to upload images and the analysis of the same will be
> returned on the web page. Google Cloud APIs will be used in the
> background to perform the image analysis. The web application just
> accepts images from the user, sends them to the Google Vision API,
> receives response and displays it on the web page.

Purpose
-------

> []{#_3znysh7 .anchor}This quick start guide is provided to the user to
> assist user in understanding the Image Analytics Solution available
> marketplace.

Solution
--------

> []{#_tyjcwt .anchor}The solution will consist of two container images
> with dependent software’s. One container work as deployer of the
> solution and another container holds the application integrating with
> GCP Vision API for analytics.

Pricing
=======

> The default configuration allows you to run a fully functional
> portal. You can customize the configuration later when deploying this
> solution. Estimated costs are based on 30-day, 24 hours per day usage
> in Central US region. Sustained use discount is included.The
> Kubernetes itself is free and user is charged only for VMs that are
> used in the Kubernetes Cluster.

  **Item**                                                        **Estimated costs**
  --------------------------------------------------------------- ---------------------
  The web Portal does not charge usage fees from the end-users.   \$0.00/month
  Google Compute Engine Costs
  VM instance: 1 shared vCPU + 1.7 GB memory (g1-small)           \$19.71/month
  Standard Persistent Disk: 10GB                                  \$0.40/month
  Sustained use discount                                          − \$5.91/month
  Total                                                           \$14.20/month

\
=

Prerequisites to Installation
=============================

-   The application requires following scopes to be applied to the
    > cluster:

    -   [*https://www.googleapis.com/auth/cloud-platform*](https://www.googleapis.com/auth/cloud-platform)

        -   If the above mentioned scope is not present on the cluster
            > then the application would not be able to access the
            > Google Cloud Vision API and image analysis would not be
            > performed. This results in undefined behaviour of the
            > application.

-   The application requires that Google Cloud Vision API is enabled in
    > the project. You can enable the API by visiting this link:
    > [*https://console.cloud.google.com/apis/library/vision.googleapis.com*](https://console.cloud.google.com/apis/library/vision.googleapis.com)

Overview of Installation
========================

-   As a subscriber you visit [*GCP
    > Marketplace*](https://cloud.google.com/marketplace/) to search or
    > navigate to product that runs on [*Google Cloud
    > Platform*](https://cloud.google.com/).

-   The software can be available in many forms, including [*Virtual
    > Machines*](https://cloud.google.com/compute/docs/instances/) and
    > [*Kubernetes
    > Applications*](https://cloud.google.com/marketplace/docs/kubernetes-apps/).
    > When you choose a product, you are taken to the product’s listing
    > page.

-   The page has information about the product, pricing, usage, support,
    > and product reviews. To subscribe to the product, you click on the
    > CONFIGURE button.

-   Once the subscription is processed, you can configure fulfillment
    > options, software versions, and regions you want to use the
    > product on, and then launch the product.

-   You can find your product by visiting the [*Google Cloud
    > Console*](https://console.cloud.google.com/home/dashboard?project=hcl-vm-public)
    > or through [*gcloud*](https://cloud.google.com/sdk/gcloud/)
    > command line. The installed product is listed in the
    > Kubernetes &gt; Application link.

Installation Steps and Running the Application
==============================================

a)  Kubernetes Clusters: Where the Kubernetes Applications are
    > installed. For deploying Kubernetes Apps there are two options (1)
    > You use a suitable existing cluster for deploying your
    > application. (2) You create a new cluster for deploying your
    > application on it. Below is a screenshot of screen showing
    > clusters in our project.

> ![](./media/image5.png){width="6.5in" height="2.9583333333333335in"}
>
> b\) Solution details page which can be seen after clicking on solution
> icon in the marketplace.
>
> ![](./media/image3.png){width="6.5in" height="2.9722222222222223in"}
>
> Here we can see solution name, tag, company name, solution
> description, overview, about company, about Kubernetes app, pricing,
> tutorials, terms, solution type, last updated, category, repository
> path, container images, tag description.
>
> c\) On clicking the CONFIGURE button on the solution details page we are
> taken to a screen to input the required configuration and deploy the
> solution
>
> ![](./media/image6.png){width="6.5in" height="2.9722222222222223in"}
>
> Here we can see option to create a new cluster to deploy your solution
> on it, zone of cluster, namespace, app instance name, Kubernetes
> cluster name on which the solution will be deployed.
>
> d\) On clicking the select existing cluster, you are taken to a page
> where you can select an existing cluster on which you want to deploy
> your application. If you find an eligible cluster to deploy your
> application upon then you can select it from the dropdown.
>
> ![](./media/image4.png){width="6.5in" height="2.986111111111111in"}
>
> Here you have options to select an existing cluster to deploy your
> applications on, namespace, application name, Kubernetes cluster name
> which should be same as the selected cluster.
>
> e\) On clicking the ‘Deploy’ button on this screen, this solution is
> deployed on the selected cluster and the status of the same can be seen
> on the screen as shown below:
>
> ![](./media/image1.png){width="6.5in" height="2.9722222222222223in"}
>
> Wait for the solution to be deployed.
>
> f\) Once the solution is deployed successfully we are taken to the
> solution instance page as below:
>
> ![](./media/image2.png){width="6.5in" height="2.9722222222222223in"}
>
> Here we can see description, documentation and next steps to be
> followed in order to get this application up and running.
>
> g\) There are other screens which are related to the resources deployed
> by the solution instance on the cluster. Deployed workloads can be seen
> on clicking the “Workloads” button on the left hand menu:
>
> ![](./media/image13.png){width="6.5in" height="2.9583333333333335in"}
>
> h\) Also we can see deployed services in the solution instance.
>
> ![](./media/image7.png){width="6.5in" height="2.9722222222222223in"}
>
> i\) Also we can see deployed configurations across all clusters:
>
> ![](./media/image8.png){width="6.5in" height="2.9722222222222223in"}
>
> j\) To start the application go to the services page and click on the
> endpoint address of your solution instance. You will reach the homepage
> of the web server eg:
> [*http://35.200.182.118:8080/*](http://35.200.182.118:8080/)
>
> ![](./media/image12.png){width="6.5in" height="3.4722222222222223in"}
>
> You do not need to do anything on this page.
>
> j\) You shall now append “/gcpvision” to the url of the page eg:
> [*http://35.200.182.118:8080/gcpvision*](http://35.200.182.118:8080/gcpvision)
> and press enter. You will now be seeing the homepage of the web
> application Image Analytics Solution.
>
> ![](./media/image10.png){width="6.5in" height="3.4583333333333335in"}
>
> Here you can select the types of Image Analysis to perform on your
> images by clicking on buttons eg: Labels, Logos. Clicking on the
> buttons turn them blue. Now click on the browse button and select the
> images on which you want to perform analysis.
>
> k\) You shall see the results of analysis on this page.
>
> ![](./media/image9.png){width="6.5in" height="3.4722222222222223in"}
>
> To perform the analysis again, you can press the browse button and
> select more images for analysis.

Maintenance & Support
=====================

> Provides technical support for installation and setup issues
> through our support center.
>
> [*hcl.gcp.pilot@gmail.com*](mailto:hcl.gcp.pilot@gmail.com). 

Terms of service
================

> By using this product you agree to the GCP Marketplace Terms of
> Service and the terms and conditions of the 3rd party software
> license.

Tools Required
==============

> Operating System :- Windows/Linux OS
>
> Application: Web Browser Application (Firefox/Chrome)

References
==========

> [*https://cloud.google.com/vision/docs/*](https://cloud.google.com/vision/docs/)
