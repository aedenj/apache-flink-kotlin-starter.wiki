```
brew install minikube
```

```
brew install helm
```


```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-release bitnami/kafka
```



```
helm repo add kafka-ui https://provectus.github.io/kafka-ui
helm install kafka-ui kafka-ui/kafka-ui --set envs.config.KAFKA_CLUSTERS_0_NAME=my-kafka --set envs.config.KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=my-release-kafka-headless:9092 --set envs.config.KAFKA_CLUSTERS_0_ZOOKEEPER=my-release-zookeeper-headless:2181
```

```

helm install --set kafka.bootstrapServers="PLAINTEXT://unhinged-robin-cp-kafka-headless:9092" cp-helm-charts/charts/cp-schema-registry
```


References:
* https://github.com/confluentinc/cp-helm-charts/blob/master/charts/cp-schema-registry/README.md

