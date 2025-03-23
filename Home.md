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

https://github.com/nextopsvideos/kubernetesyt/blob/main/04_namespaces/ResourceControl/pod.yaml

Pod:

1. apiVersion: v1
Specifies the version of the Kubernetes API you are using. In this case, v1 indicates the stable version of the API.

2. kind: Pod
Defines the type of Kubernetes resource. Here, Pod represents the smallest deployable unit in Kubernetes, consisting of one or more containers.

3. metadata
Contains metadata about the Pod.

name: nginx-pod: The unique name of your Pod within the namespace. It identifies the Pod.

labels: Labels are key-value pairs used to categorize and organize resources.

name: nginx-pod: A label that assigns the key name with the value nginx-pod. Labels are useful for selecting and filtering resources.

4. spec
Specifies the desired behavior and configuration of the Pod.

containers: Defines the container(s) within the Pod.

- name: nginx: The name of the container. This helps identify the container inside the Pod.

image: nginx: Specifies the Docker image to use for the container. In this case, it's the nginx image from the default Docker registry.

ports: Specifies the port(s) exposed by the container.

containerPort: 80: Indicates that the container listens on port 80 for incoming traffic.

resources: Defines resource requests and limits for the container.

requests: Represents the minimum resources required for the container.

cpu: "60m": Requests 60 millicores (0.06 cores) of CPU.

memory: "68Mi": Requests 68 MiB (Mebibytes) of memory.

limits: Specifies the maximum resources that the container can use.

cpu: "120m": Limits the container to use 120 millicores (0.12 cores) of CPU.

memory: "130Mi": Limits the container to use 130 MiB of memory.

This configuration defines a Pod named nginx-pod that runs an nginx container, exposes port 80, and sets resource requests and limits to ensure optimal resource allocation. Let me know if you have further questions or need help tweaking this!

![image](https://github.com/user-attachments/assets/468e3c73-6f45-4ce0-a82f-effe25c5e349)

![image](https://github.com/user-attachments/assets/02256c31-84e1-4452-8c9a-f101f1a6b732)

Replicaset maintain the desired state even we delete one pod it will again create the pod according to the configuration. 

![image](https://github.com/user-attachments/assets/f38093c6-964a-425f-866b-7ad0ebe17807)

![image](https://github.com/user-attachments/assets/9c8e8569-bb80-42b0-9186-cfdba26da7a4)

![image](https://github.com/user-attachments/assets/e7723c90-0998-42d6-a1b8-0f4963f53847)

![image](https://github.com/user-attachments/assets/5a52e3a1-edf8-4628-9ab9-20c81a58798d)

![image](https://github.com/user-attachments/assets/f31fc126-1919-4994-a036-d6492a6c186c)

![image](https://github.com/user-attachments/assets/df3c5569-a100-4607-8a14-cd5de6cab3c9)

![image](https://github.com/user-attachments/assets/ebe25bcf-ee1c-4e69-8ce8-2399c2d0302a)

![image](https://github.com/user-attachments/assets/85c7d848-7bc3-4f90-8fe7-bb2759404df1)

![image](https://github.com/user-attachments/assets/ac2b5ea3-b41e-40c6-acb7-9a28f35bc47e)

![image](https://github.com/user-attachments/assets/99184ecd-8cc6-4302-8727-213917349212)

![image](https://github.com/user-attachments/assets/03863f7a-b60b-421f-8a3b-4b043e1285d4)

![image](https://github.com/user-attachments/assets/01c2858f-da28-41af-b8d7-2fa330f0b41c)

![image](https://github.com/user-attachments/assets/f76b12c1-4ab1-4a9a-a624-bb516b86fbf8)

![image](https://github.com/user-attachments/assets/3977d440-0c05-4c27-922e-961b3ecb8254)

![image](https://github.com/user-attachments/assets/b8d778ab-d4f3-40fe-8683-5018b5187f11)

![image](https://github.com/user-attachments/assets/e7f1a020-9282-47d4-91a1-4ffade7d133a)

![image](https://github.com/user-attachments/assets/73ab5420-9402-4ff0-b5bd-db15f2bfa4fa)

![image](https://github.com/user-attachments/assets/11587c40-9612-4980-82b1-10ba76beb921)

![image](https://github.com/user-attachments/assets/1a59a8af-a9d2-4080-9e51-2f19829537d9)

![image](https://github.com/user-attachments/assets/88c17cc1-3c9d-464b-8f89-58aa5fefb599)

![image](https://github.com/user-attachments/assets/b78fc9f4-d12d-47cf-87a4-f517ee670df3)

![image](https://github.com/user-attachments/assets/0378b4bf-c9fa-4ec4-a963-9acacae96b57)

![image](https://github.com/user-attachments/assets/3c8f744c-222f-48d6-820b-bf06c11ed641)

![image](https://github.com/user-attachments/assets/0b912a2d-73ca-439e-847b-064d1517463e)

![image](https://github.com/user-attachments/assets/ba338af7-674a-4618-8649-8ffe3b03ae11)

![image](https://github.com/user-attachments/assets/c91412fc-ef59-451f-aae6-17edea50ff7b)

![image](https://github.com/user-attachments/assets/7acff5b0-0cc3-4b31-9f93-3b6086d3e064)

![image](https://github.com/user-attachments/assets/ee3e6e8f-1506-4ac1-b040-056339cd1c56)

![image](https://github.com/user-attachments/assets/65e5c780-e6ad-4b6b-ad52-0c957c79a666)

![image](https://github.com/user-attachments/assets/30076b0b-47b0-4639-bc2a-fb549436e9c4)

![image](https://github.com/user-attachments/assets/7f97baa4-63ca-4d8c-94d0-20a59f08ea6d)

![image](https://github.com/user-attachments/assets/cf1ffd7a-9b02-4c72-acf8-13503d3c2590)

![image](https://github.com/user-attachments/assets/b7259036-629c-4afa-a396-9226c2a4b9ce)

![image](https://github.com/user-attachments/assets/ef3ba2be-6891-448c-a716-3e173d31e40e)

![image](https://github.com/user-attachments/assets/bd668a11-3b45-4638-9e8a-20f53c23d7cd)

![image](https://github.com/user-attachments/assets/3180aa59-af49-4c1d-bee4-30485986d31a)

![image](https://github.com/user-attachments/assets/f4ac8a4e-e439-44e2-89b1-72ec05776ea1)

![image](https://github.com/user-attachments/assets/a81c14d5-882a-4b36-8dc9-9533564ce133)

![image](https://github.com/user-attachments/assets/961d7a22-4ea7-436b-a547-06a1c027570f)
