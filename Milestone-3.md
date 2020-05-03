## Problem Statement:
Implementing different service mesh technologies like Istio and Linkerd and their functionalities to our Weather Application project.

## Changes in the previously discussed problem statement:
Initially, we planned to compare different service meshes, but we faced lots of problems while installing and implementing service meshes on the JetStream cloud. We realized there was some version compatibility mismatch with the Kubernetes version we were using and the service mesh minimum requirements. We have to resolve that issue first before starting towards the discussed goal. Hence, due to limited time, we have to shorten our goal limits and set it to the task of resolving problems in implementing different service mesh functionalities in our Weather Application problem.

## Methodology:
The architecture of our Weather Application project before refinement was looking stable on paper, but during load testing, surprisingly we noticed, it was not able to handle more than 10 user requests at the same time. Hence, the main challenge for us to scale the application and refine the architecture in such a way that it should sustain with more load than the previous.

Our investigation of the performance issue leads us to the root cause that we were creating all containers within the same pod. That was causing a lot of problems in load balancing and making system fault tolerance. Another root cause we found that we have implemented a very complex logic of communication between the different microservices. Mostly we were using zookeeper for service discovery and then communicating via TCP connections. Synchronous communication via TCP connection was causing unnecessary delay in waiting for all microservices to respond in a serial manner.

To solve both of these issues, our combined research helped us to narrow down two separate solutions. We decided to separate out all containers in different pods and implement service mesh to handle the communication role via sidecars. This will clear the bottleneck causing in communication and load-balancing at the pod level. 

## Implementation:
### Root cause analysis and tentative solution
In the initial architectural implementation of Weather Application, we have used zookeeper for service registry and discovery and API gateway for rerouting the service request to different microservices. In this approach, the developer has to manually handle service-to-service communication connectivity in addition to business goals. In smaller applications, it might seem simple, but as soon as the application grows, it will get a more tedious and cumbersome task. It also means communication failures are harder to diagnose because the logic that governs interservice communication is hidden within each service. This causes a lot of overhead at the API gateway layer as well. The main root cause of this approach is that the same components have to handle business logic as well as communication logic. To get rid of this bottleneck, the separation of these both tasks is important.

A service mesh is capable of performing the logic separation tasks. Service mesh takes the logic governing service-to-service communication out of the individual services and abstract it to a layer of infrastructure. Service mesh achieves this by implementing an array of network proxies alongside container and each proxy server acts as a gateway to the interaction that occurs between containers and servers. 

Additionally, service mesh also supports some useful functionalities like as automatic load balancing, traffic management, and monitoring, pluggable policy layers, service discovery, telemetry, and secure connectivity within services without making any changes in source code.

### Kubernetes cluster setup
After investigating the root cause and identifying solutions, we explored different available service mesh technologies. Out of multiple available options, we decided to implement Istio and Linkerd which are the most popular service meshes; based on their provided functionalities and documentation. 

During the setup of Istio and Linkerd, we faced major compatibility issues with Kubernetes, as we used Kubernetes v1.11 with Fedora OS image provided by JetStream cloud infrastructure. After many unsuccessful tries to upgrade the Kubernetes version on an existing cluster, finally we reached the conclusion that we will need to set up a new cluster with manual installation of Kubernetes using ansible cookbook. For the same, we have used the following ansible scripts to configure cluster on multiple individual cloud instances and installation of Kubernetes server and client on it.

1. hosts (define master and workers node IP addresses which are used by master.yml and worker.yml to create cluster)
2. Kube-dependencies.yml (install Kubeadm, Kubelet, and Kubectl on the cluster)
3. master.yml (setup master node)
4. worker.yml (setup worker nodes)

**Note: All the above-mentioned files are present in the Ansible directory.**

### Separate containers in different pods

### Service mesh setup
After resolving the Kubernetes version compatibility issue, we installed Istio and Linkerd service mesh on the cluster using the below steps.

#### Istio installation and configuration steps
1. Run istio-init.yml (to install all Custom Resource Definition (CRD) for istio installation).
2. Run istio-setup.yml (to configure istio and starting all services, deployments, and pods related to istio on the cluster).
3. Run kiali-secret.yml (to setup Kiali dashboard credentials). 

**Note: All above-mentioned files are present in Istio-setup directory.**

By following the above-mentioned steps, your istio configuration will be ready to use. 

You can access the Kiali dashboard on the below link: 

``` http://<master-node IP>:31000 ```

Istio proxies can be injected in all pods by running below command: 

``` kubectl label namespace <namespace name in which application will be deployed> istio-injection=enabled --overwrite ```

Once you deploy the application, you can see that istio-proxy containers are injected into all pods. All deployed services will be visible in the Kiali dashboard. Kiali dashboard provides multiple features like monitoring traffic between the microservices, applying different traffic management rules, etc.

#### Linkerd installation and configuration steps:

1. Run ``` curl -sL https://run.linkerd.io/install | sh ```, to download the Linkerd command line interface which is used to install the control plane on the Kubernetes cluster.
2. Add Linkerd to PATH environment variable using below command:
``` export PATH=$PATH:$HOME/.linked2/bin ```
3. Run ``` linkerd check --pre ```, to check that your cluster is configured correctly and ready to install the control pane
4. Run ``` kubectl apply -f linkerd.yml ```, to configure Linkerd and starting all services, deployments, and pods related to linkerd on the cluster.

**Note: The linkerd.yml file is present in the linkerd-setup directory.**

By following the above-mentioned steps, your linkerd configuration will be ready to use. 

You can access linkerd dashboard on the below link:
``` http://<master-node IP>:31237 ```

Linkerd proxies can be injected in all pods by running below commands:

``` linkerd inject <application deployment yml file> | kubectl apply -f - ```

**Note: Application service must be in ready state before running above command.**

Once you execute the above command, it will deploy the application and inject linkerd-proxy containers in all pods. All deployed services will be visible in the Linkerd dashboard. You can monitor the traffic flowing through all micro-services on the Linkerd dashboard. You can also access the Grafana dashboard to see traffic-related information.