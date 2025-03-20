Welcome to the kubernetes wiki!

What is Kubernetes?

Ans: Kubernetes is also known as "K8s" is an open source container orchestration platform developed by google.It is designed to automate the deployment, scaling, and management of containerized applications across a cluster of nodes.
Kubernetes provides a consistent and reliable way to manage applications, regardless of whether they are running on-premises in the cloud or in hybrid environments.

Docker vs kubernetes

We run multiple containers in docker host(server)
we host our application on single docker host what if docker host fails. containers also fail. To avoid service disruption and for high availability we need to setup multiple docker hosts to manage those multiple hosts we need a automation tool we have docker swarm in docker but google created kubernetes with more efficient to manage multiple hosts.

Forming a cluster by combining multiple docker hosts into single entity is called Kubernetes.
Scheduling multiple containes on docker hosts
To start containers automatically if they stop

What are microservices?

Microservices are a software architecture pattern that structures applications as a collection of small, independently deployable services.

Each microservice is designed to perform a specific function or business capability and communicates with other services over well-defined APIs or protocols.

Kubernetes Architecture

![image](https://github.com/user-attachments/assets/cee80e14-ddb3-4e3b-959d-999afc229cd8)

![image](https://github.com/user-attachments/assets/aff2c9d2-8cd1-43f0-bb0e-198625f7fd3d)

![image](https://github.com/user-attachments/assets/37ef7676-b20f-4582-8a28-b1a37541a7f5)



