In this how-to we'll take everything from the main readme and deploy it on MiniKube and use the community supported [Flink Kubernetes Operator](https://github.com/apache/flink-kubernetes-operator) to deploy the starter application. 

## Pre-requisites

#### Resources

This is a fairly memory intensive setup so it's recommended that you have at least 32GB of RAM. However the more the better.

#### Verify Vt-x Support
First, let's make sure that virtualization is supported. It's enabled by default on MacOS these days.

```
sysctl -a | grep -E --color 'machdep.cpu.features|VMX'
```

If you see VMX in the output, the VT-x feature is enabled on your machine. This helps to run multiple operating systems on a computer simultaneously. In the intel processors, it's referred to as Vt-x but in the case of AMD processors, we will see AMD-V or Hyper-V. If you *don't* see VMX you'll need to Google for support on how to enable it.

#### Install MiniKube
We'll be running everything on MiniKube so let's get that installed.

```
brew install minikube
brew install kubernetes-cli
brew link --overwrite kubernetes-cli
```

Now let's fire up a cluster.
```
minikube start --driver=docker --nodes 2
```


```
brew install helm
```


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



References:
* https://github.com/bitnami/charts/tree/master/bitnami/kafka/#installing-the-chart
* https://github.com/provectus/kafka-ui/blob/master/charts/kafka-ui/README.md
* https://ricardo-aires.github.io/helm-charts/charts/schema-registry/
* https://helm.sh/docs/chart_best_practices/conventions/

