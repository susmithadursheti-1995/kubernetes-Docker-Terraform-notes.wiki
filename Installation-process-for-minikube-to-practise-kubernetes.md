https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download#Service

Install minikube from above site

Run cmd line as administrator

run minikube start
![image](https://github.com/user-attachments/assets/166d75bf-8b1f-4e23-bd5a-b572207da867)

minikube can be deployed as a VM, a container, or bare-metal.

Install virtualbox or hyperv or docker

https://minikube.sigs.k8s.io/docs/drivers/virtualbox/

after installing virtualbox run below commands

minikube start --driver=virtualbox

minikube config set driver virtualbox

minikube start

![image](https://github.com/user-attachments/assets/6924f10e-0d22-478f-83e6-bea199affa6a)

minikube start --no-vtx-check

![image](https://github.com/user-attachments/assets/f814fcef-cf9b-4c3f-86e6-a37096fbbe65)

