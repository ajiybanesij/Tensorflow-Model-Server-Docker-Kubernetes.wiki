# Deploy The Tensorflow Model Image to Kubernetes

## Installation of Docker
   * Docker installation can be accessed with  [this link.](https://vitux.com/install-and-deploy-kubernetes-on-ubuntu/)   

## 1. Creation of deployment.yaml File
   * [deployment.yaml ](https://github.com/ajiybanesij/Tensorflow-Model-Server-Docker-Kubernetes/blob/master/kubernetesFiles/deployment.yaml)

## 2. Deploy deployment.yaml File
   *  This command is used to load deployment.yaml to the kubernetes cluster.   
   `kubectl apply –f deployment.yaml`

## 3. Creation of service.yaml File
   * [service.yaml ](https://github.com/ajiybanesij/Tensorflow-Model-Server-Docker-Kubernetes/blob/master/kubernetesFiles/service.yaml)

## 4. Deploy service.yaml File
   *  This command is used to load service.yaml to the kubernetes cluster.   
   `kubectl apply –f service.yaml`