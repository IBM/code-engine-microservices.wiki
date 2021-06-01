# Title

Deploy a Microservices App to IBM Cloud Code Engine

# Quick Links

https://github.com/IBM/code-engine-microservices

# Technologies

Code Engine, Microservices, Containers

# Summary

This code pattern introduces you to [Code Engine](https://www.ibm.com/cloud/code-engine) and shows how to deploy a polyglot microservice travel application to the managed serverless platform. The travel application used in this code pattern is a part of the [Bee Travels](https://bee-travels.github.io/) project that focuses on some of the first version services of the application. The services included in this code pattern are:

* Destination v1 (Node.js)
* Car Rental v1 (Node.js)
* Hotel v1 (Python)
* UI (Node.js/React)

# Description

Bee Travels is a polyglot demo microservices-based application that is created to demonstrate key capabilities of Kubernetes, OpenShift, Istio, Knative, and many other cloud-native technologies.

Bee Travels uses best practices in the software development lifecycle and wildly used open source technologies. This application encompasses the full developer life cycle experience and is also written in recommended coding languages.

Because the Bee Travels application is a microservices application, it has services that depend on one another and the application depends on various cloud-native technologies. This is where Code Engine comes into play.

IBM Cloud Code Engine is a managed serverless platform that can run both applications that serve HTTP requests which includes web applications or microservices as well as run batch jobs that run once in order to complete a task. These workloads are built within the same Kubernetes infrastructure and take advantage of open source technology including Knative and Istio. Knative allows for Code Engine to run serverless and used to auto-scale applications. Istio is used for routing and traffic management of applications. In addition, Code Engine is integrated with LogDNA to allow for logging of your applications. As a developer, the benefit to using Code Engine is that this Kubernetes infrastructure and cluster complexity is invisible to you. No Kubernetes training is needed and developers can just focus on their code.

# Flow

![](https://github.com/IBM/code-engine-microservices/blob/main/img/architecture.png)

1. The Code Engine build feature clones the Github repo and builds the container images for the different Bee Travels microservices in the repo based on the provided Dockerfiles.
2. The newly built container images get pushed to repos on the provided image registry which in this case is Dockerhub.
3. Code Engine applications are created for the Bee Travels microservices from the newly built container images on Dockerhub.
4. The IBM load generation tool generates traffic to the Bee Travels application running in Code Engine. The auto-scaling component of Code Engine adjusts the number of running instances of the application based on the amount of incoming traffic.

# Instructions

1. Prerequisites
2. Clone the repo
3. Build and Deploy to Code Engine
4. Generate Traffic
