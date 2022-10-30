Profiling is a powerful way of understanding what's going on inside a Flink process. This allows one to troubleshoot issues in depth as the process is running or just clarify understanding of Flink concepts like tasks, slots and parallelism etc.

```
brew install --cask --appdir="~/Applications" jdk-mission-control`
```

### Observing the Standalone Process
1. Run the job using `make run`
2. Open Java Mission Control (JMC)
3. Expand the dashboard if needed and double-click on the node
`apache.flink.kotlin.starter.FlinkAppKt > MBean Server`

### Observing the Job Cluster
1. Add the following to `flink-conf.yaml`
```
env.java.opts: -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.host=0.0.0.0 -Djava.rmi.server.hostname=0.0.0.0
env.java.opts.jobmanager: -Dcom.sun.management.jmxremote.port=9999 -Dcom.sun.management.jmxremote.rmi.port=9999
env.java.opts.taskmanager: -Dcom.sun.management.jmxremote.port=10000 -Dcom.sun.management.jmxremote.rmi.port=10000
```
2. We now need to map the ports from the configuration above in
`flink-job-cluster.yml`,

In the `jobmanager` service add,
```
    ....
    ports:
      - "9999:9999"   # JMX RMI Remote Port
```

In the `taskmanager` service add,
```
    ....
    ports:
      - "10000:10000"   # JMX RMI Remote Port
```
3. Run the cluster using `make flink-start`
4. Open Java Mission Control (JMC)
5. You can create a connection by clicking `File > Connect`. The  job
manager url is `localhost:9999`
    and the task manager url is `localhost:10000`.

Note that this setup currently only works with one task manager.

See the [Useful References](#useful-references) section for further
resources on using JMC.

# Troubleshooting 

### Connection Test Fails in JMC

Some of the common reasons for this are, 

* Another program is using the mapped port. Verify this is not the case by inspecting the output of running `sudo lsof -i -n -P | grep TCP`.  
* The port exposed to the host has to be the same as the port set in the setting,
  ```
  -Dcom.sun.management.jmxremote.rmi.port=XXXX`
  ```
  Meaning you can't do port mappings like `50123:9900`, which also rules out using Docker 
  ephemeral ports. This is due to the nature of the handshake in RMI. 

# References

[JDK Mission Control Tutorials](https://github.com/thegreystone/jmc-tutorial) - These tutorials provide plenty of examples and material to help you learn JDK Mission Control
