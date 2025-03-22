Welcome to the kubernetes wiki!

# What is Kubernetes?

Ans: Kubernetes is also known as "K8s" is an open source container orchestration platform developed by google.It is designed to automate the deployment, scaling, and management of containerized applications across a cluster of nodes.
Kubernetes provides a consistent and reliable way to manage applications, regardless of whether they are running on-premises in the cloud or in hybrid environments.

# Docker vs kubernetes

We run multiple containers in docker host(server)
we host our application on single docker host what if docker host fails. containers also fail. To avoid service disruption and for high availability we need to setup multiple docker hosts to manage those multiple hosts we need a automation tool we have docker swarm in docker but google created kubernetes with more efficient to manage multiple hosts.

Forming a cluster by combining multiple docker hosts into single entity is called Kubernetes.
Scheduling multiple containes on docker hosts
To start containers automatically if they stop

# What are microservices?

Microservices are a software architecture pattern that structures applications as a collection of small, independently deployable services.

Each microservice is designed to perform a specific function or business capability and communicates with other services over well-defined APIs or protocols.

# Kubernetes Architecture

![image](https://github.com/user-attachments/assets/cee80e14-ddb3-4e3b-959d-999afc229cd8)

![image](https://github.com/user-attachments/assets/aff2c9d2-8cd1-43f0-bb0e-198625f7fd3d)

![image](https://github.com/user-attachments/assets/37ef7676-b20f-4582-8a28-b1a37541a7f5)

# Controller Manager

The Kubernetes Controller Manager (often referred to as kube-controller-manager) is a core component in Kubernetes. It acts as a daemon that runs control loops, which are responsible for managing the state of the cluster. These control loops continuously monitor the cluster's current state via the API Server and work to align it with the desired state defined in the cluster's configuration2.

Some examples of controllers managed by this component include:

Replication Controller: Ensures the specified number of pod replicas are running.

Namespace Controller: Handles the lifecycle of namespaces.

Service Accounts Controller: Manages service accounts for pods.

In essence, the Controller Manager is like the "brain" behind the scenes, ensuring everything in the cluster operates as intended. If you'd like, I can dive deeper into any specific controller!

![image](https://github.com/user-attachments/assets/b1e25329-d8a1-40b8-a218-37c874a21eb2)

![image](https://github.com/user-attachments/assets/5819bee3-e306-4a10-abf4-457527c83539)

![image](https://github.com/user-attachments/assets/2daa1994-2c9f-4f65-b396-e7ba1346b67c)

![image](https://github.com/user-attachments/assets/2b795539-1e15-43a2-8a4f-ed2629e096ca)

![image](https://github.com/user-attachments/assets/ed268390-9a53-4e0d-b10a-1ff6cb5a2520)

We create or use Deployment when we want to replicate the similar pod.For high availabilty and scalability we create pod replicas.

![image](https://github.com/user-attachments/assets/d2f7810a-6e0c-45e7-baf0-eb6f5962db84)

To maintain replicas we use Replicasets

![image](https://github.com/user-attachments/assets/7b883692-0162-405a-816d-0e7afd2bb94c)
