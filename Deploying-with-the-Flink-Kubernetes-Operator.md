In this how-to we'll take everything from the main readme and deploy it on Minikube and use the community supported [Flink Kubernetes Operator](https://github.com/apache/flink-kubernetes-operator) to deploy the starter application. 


## Pre-requisites

#### Resources

This is a fairly memory intensive setup so it's recommended that you have at least 32GB of RAM. However the more the better.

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

At a terminal run, 

```
minikube start 
```

Once this command finishes you should see output like this,

<img width="750" alt="Screen Shot 2022-04-09 at 3 45 51 PM" src="https://user-images.githubusercontent.com/193116/162593978-60a48520-8dea-49de-bc15-fc5751ef9c4d.png">


You can check on the status of the Minikube cluster by running
```
minikube status
```
If everything went well you should see output similar to,
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

And finally, we run a dashboard that will allow us to see the resources and configuration of our cluster by running,
```
minikube dashboard 
```

For more on Minikube checkout the [Minikube Handbook](https://minikube.sigs.k8s.io/docs/handbook/)

#### Install Kafka Infrastructure

```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-release bitnami/kafka
```

```
helm repo add rhcharts https://ricardo-aires.github.io/helm-charts/
helm install kafka --set kafka.enabled=false --set kafka.bootstrapServers="PLAINTEXT://my-release-kafka-headless:9092" --set servers.kafka.port=8085  rhcharts/schema-registry
```


```
helm repo add kafka-ui https://provectus.github.io/kafka-ui
helm install kafka-ui kafka-ui/kafka-ui --set envs.config.KAFKA_CLUSTERS_0_NAME=my-kafka --set envs.config.KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=my-release-kafka-headless:9092 --set envs.config.KAFKA_CLUSTERS_0_ZOOKEEPER=my-release-zookeeper-headless:2181 --set envs.config.KAFKA_CLUSTERS_0_SCHEMAREGISTRY=http://kafka-schema-registry:8085

```

## Deploying the App






References:
* https://minikube.sigs.k8s.io/docs/handbook/
* https://helm.sh/docs/
* https://github.com/bitnami/charts/tree/master/bitnami/kafka/#installing-the-chart
* https://github.com/provectus/kafka-ui/blob/master/charts/kafka-ui/README.md
* https://ricardo-aires.github.io/helm-charts/charts/schema-registry/

