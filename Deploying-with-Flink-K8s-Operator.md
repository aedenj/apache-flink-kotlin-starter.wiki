**(In Progress - You can stumble through it and it should work, but currently under refinement)**

In this how-to we'll use the community supported [Flink Kubernetes Operator](https://github.com/apache/flink-kubernetes-operator) to deploy the starter application on Minikube. Furthermore this setup is useful as an all around playground for understanding, developing and operating Flink jobs against Kubernetes. 


## Pre-requisites

This setup was developed on **MacOS 12.3**. Most of the instructions will work on Linux. As far as Windows I have no idea. 

#### Resources
For Minikube itself we'll need,

* 2 CPUs or more (default)
* 4GB of free memory. The default it 2GB.
* 20GB of free disk space (default)

However given everything we'll be doing this is a fairly memory intensive setup. I'd recommend no less than 32GB of RAM. 

#### Verify Vt-x Support
First, let's make sure that virtualization is supported. It's enabled by default on MacOS these days.

```
sysctl -a | grep -E --color 'machdep.cpu.features|VMX'
```

If you see VMX in the output, the VT-x feature is enabled on your machine. This helps to run multiple operating systems on a computer simultaneously. In the intel processors, it's referred to as Vt-x but in the case of AMD processors, we will see AMD-V or Hyper-V. If you *don't* see VMX you'll need to Google for support on how to enable it.

#### Install Minikube & Helm
We'll be running everything on MiniKube so let's get that installed.

```
brew install minikube
brew install kubernetes-cli
brew link --overwrite kubernetes-cli
```

[Helm](https://helm.sh/docs/) is a Kubernetes deployment tool for automating creation, packaging, configuration, and deployment of applications and services to Kubernetes clusters. It will help us deploy all the dependencies of our Flink app to Kube. Installing it is as easy as,
```
brew install helm
```

#### Start Minikube

Due to the limitations of [Docker Desktop for Mac](https://docs.docker.com/desktop/mac/networking/#known-limitations-use-cases-and-workarounds) you cannot see a `docker0` interface on the host. This interface is actually within the virtual machine. Using the HyperKit driver removes the need to use minikube tunnel or port forwarding to expose multiple Kafka brokers to the host. 

1. Run `minikube start --memory=4096 --alsologtostderr --v=2 --driver=hyperkit --container-runtime=docker`. Hypervisor requires escalated privileges so enter your password when prompted.


2. Next let's verify the cluster status by running `minikube status`. If everything went well you should see output similar to,
    ```
    minikube
    type: Control Plane
    host: Running
    kubelet: Running
    apiserver: Running
    kubeconfig: Configured
    ```

3. Run `minikube addons enable metrics-server`. While using running Minikube it's helpful to be generally aware what kind of resources the deployments are taking up. On completion you should see output like this,

   
    ```
    ▪ Using image k8s.gcr.io/metrics-server/metrics-server:v0.4.2
    🌟  The 'metrics-server' addon is enabled
    ```
For more on Minikube checkout the [Minikube Handbook](https://minikube.sigs.k8s.io/docs/handbook/)

#### Install Cert Manager

Install the [certificate manager](https://github.com/cert-manager/cert-manager) on your Kubernetes cluster to enable adding the webhook component 


    kubectl create -f https://github.com/jetstack/cert-manager/releases/download/v1.7.1/cert-manager.yaml


#### Setting Up Ingress

Now we'll set up the [ingress controller for Minikube](https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/), which is useful for managing routing for various admin tools. 

1. Run `minikube addons enable ingress`. Since we're using the Hyperkit driver this will deploy the Nginx service as NodePort and point the Minikube IP to the Ingress directly.  To test it out run `curl http://$(minikube ip)`. You should see a 404 in HTML markup.

2. Run `minikube addons enable ingress-dns`. 

#### Setting Up K8s Dashboard via Ingress

5. Finally run, `minikube dashboard`. A browser tab launch containing a dashboard that will allow us to see the resources and configuration of our cluster 





#### Install Kafka Infrastructure

1. First, we'll start up a Kafka cluster with three brokers,

    ```
    helm repo add bitnami https://charts.bitnami.com/bitnami;
    kubectl create namespace kafka
    helm install kafka-cluster bitnami/kafka -n kafka --set replicaCount=3;
    ```

2. Next, we will start the confluent schema registry
    ```
    helm repo add rhcharts https://ricardo-aires.github.io/helm-charts/
    helm install kafka-schema-registry rhcharts/schema-registry -n kafka \
        --set kafka.enabled=false \
        --set kafka.bootstrapServers="PLAINTEXT://kafka-cluster.kafka:9092" \
        --set port=8085 
    ```

3. And the last piece of Kafka infrastructure we're going to setup is a schema registry,
    ```
    helm repo add kafka-ui https://provectus.github.io/kafka-ui;
    helm install kafka-ui kafka-ui/kafka-ui -n kafka --set envs.config.KAFKA_CLUSTERS_0_NAME=local \
        --set envs.config.KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka-cluster.kafka:9092 \
        --set envs.config.KAFKA_CLUSTERS_0_ZOOKEEPER=kafka-cluster-zookeeper.kafka:2181 \
        --set envs.config.KAFKA_CLUSTERS_0_SCHEMAREGISTRY=http://kafka-schema-registry.kafka:8085 \
        --set envs.config.SERVER_SERVLET_CONTEXT_PATH="/kafka-ui" \
        --set ingress.enabled=true,ingress.ingressClassName=nginx,ingress.host=localhost,ingress.path="/kafka-ui(/|$)(.*)"
    ```

4. Now to view the Kafka UI run `kubectl port-forward svc/kafka-ui 8080:80` then open up a browser and navigate to `http://localhost:8080/`

Checkout the [Bitnami Helm chart for Kafka](https://github.com/bitnami/charts/tree/master/bitnami/kafka/#) to learn more.


## Deploying the App

#### Install the Operator
1. Now you can deploy the latest stable Flink Kubernetes Operator version using the included Helm chart:

    ```
    helm repo add flink-operator-repo https://downloads.apache.org/flink/flink-kubernetes-operator-0.1.0/
    helm install flink-kubernetes-operator flink-operator-repo/flink-kubernetes-operator
    ```

2. Verify the operator is installed and running 

    ```
    kubectl get pods | grep -E --color 'flink-kubernetes-operator'    
    ```
#### Deploy the Job


First we need to make an image available to Minikube. You can [reuse the Docker daemon inside Minikube cluster](https://minikube.sigs.k8s.io/docs/handbook/pushing/#1-pushing-directly-to-the-in-cluster-docker-daemon-docker-env). This means you don’t have to build on your host machine and push the image into a docker registry. You can just build inside the same docker daemon as Minikube which speeds up local experiments.

1. From the root of the project run `make build-job`
1. Run `eval $(minikube docker-env)` to point your terminal to use the docker daemon inside Minikube.
1. To verify your terminal is using Minikube’s docker-env run `echo $MINIKUBE_ACTIVE_DOCKERD` which should echo the value `minikube`
1. Run `docker build -t apache-flink-kotlin-starter:1.0 .` to build the image that will be used for the Flink cluster

Now let's deploy the app,

1. Deploy `kubectl apply -f kubernetes/flink-deploy.yaml` 
1. Now to view the Flink UI run `kubectl port-forward svc/flink-kotlin-starter-rest 8081`. Open up a browser and navigate to `http://localhost:8081`

To delete the deployment just run,

```
kubectl delete flinkdeployment/flink-kotlin-starter
```

## Cleaning Up

If you'd like to purge everything run,

```
minikube stop
minikube delete --all --purge
```

References:
* https://minikube.sigs.k8s.io/docs/handbook/
* https://helm.sh/docs/
* [Cert Manager for Kube](https://github.com/cert-manager/cert-manager) - A Kubernetes add-on to automate the management and issuance of TLS certificates from various issuing sources.
* [Bitnami Helm Chart for Kafka](https://github.com/bitnami/charts/tree/master/bitnami/kafka/#installing-the-chart) bootstraps a Kafka deployment on a Kubernetes cluster using the Helm package manager. 
* https://ricardo-aires.github.io/helm-charts/charts/schema-registry/
* https://github.com/provectus/kafka-ui/blob/master/charts/kafka-ui/README.md
* [Pushing images to Minikube](https://minikube.sigs.k8s.io/docs/handbook/pushing/#1-pushing-directly-to-the-in-cluster-docker-daemon-docker-env)

