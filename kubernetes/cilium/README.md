# Cilium

Source:

- <https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2025/pdf/BRKCLD-2696.pdf>

## 1. Introduction

Cilium is open source software for transparently securing the network connectivity between application services deployed using Linux container management platforms like Docker and Kubernetes.

At the foundation of Cilium is a new Linux kernel technology called eBPF, which enables the dynamic insertion of powerful security visibility and control logic within Linux itself. Because eBPF runs inside the Linux kernel, Cilium security policies can be applied and updated without any changes to the application code or container configuration.

**Use cases**

- **CNI (Container Network Interface)**: Built on eBPF, it offers several deployment options:
  - Overlay networking.
  - Native routing mode.
  - Flexible routing options.
- **Load balancing**: Cilium implements distributed load balancing for traffic between application containers and to/from external services. The load balancing is implemented in eBPF using efficient hash tables, enabling high service density and low latency at scale.
  - East-west load balancing rewrites service connections at the socket level (`connect()`), avoiding the overhead of per-packet NAT and fully [replacing kube-proxy](https://cilium.io/use-cases/kube-proxy/).
  - North-south load balancing supports XDP for high-throughput scenarios and [layer 4 load balancing](https://cilium.io/use-cases/load-balancer/) including Direct Server Return (DSR), and Maglev consistent hashing.
- **Cluster mesh**: For operators running hybrid or multi-cloud environments, Cluster Mesh ensures a consistent security and connectivity experience.
  - Global service discovery.
  - Unified identity model.
- **Network policy**: provides identity-aware enforcement across L3-L7.
- **Service mesh**: Key features include:
  - Mutual authentication with automatic identity-based encryption between workloads using IPSec or WireGuard.
  - L7-aware policy enforcement for security and compliance.
  - Deep integration with the Kubernetes Gateway API: Acts as a Gateway API compliant data plane, allowing you to declaratively manage ingress, traffic splitting, and routing behavior using Kubernetes-native CRDs.
- **Observability and Troubleshooting**.
- **Encryption and secure connectivity**.

## 2. Inside Cilium

![](https://docs.cilium.io/en/stable/_images/cilium-arch.png)

### 2.1. Cilium agent

- Runs on every node and forms the core of Cilium.
- Responsiblities:
  - Install the CNI plugin.
  - Load and manages eBPF programs and maps. The programs enforce network policy, perform NAT and load balancing, and apply encryption when Transparent Encryption is enabeld. It also reads from and writes to several maps, for example to update service backends, track identities, or collect metrics that Hubble later consumes for observability.
  - Reconcile Kubernetes state: the agent continuously monitors the desired the Kubernetes state by communicating with the `kube-apiserver` and by watching Cilium's own custom resources.
  - Apply configuration: configuration can come from both the `cilium-config` ConfigMap and Cilium's custom resource definitions (CRDs).
  - Expose debugging and troubleshooting interfaces: the agent provides a suite of tools that can be invoked via the Cilium agent pod - `cilium-dbg`.

### 2.2. Cilium CNI plugin

- Cilium is often described as a CNI, but this refers only to one part of the system: the plugin that connects Cilium to Kubernetes through the Container Network Interface framework. The CNI plugin is simply how Cilium integrates with Kubernetes to handle pod networking.
- The CNI specification defines a standard interface that allows container runtimes (containerd or CRI-O) to attach containers to a network: adding (ADD) and deleting (DEL) containers, verifying (CHECK) that the container’s network is functioning correctly, and reporting the plugin’s version (VERSION).
- The standard paths:
  - Host's configuration directory: `/etc/cni/net.d`.
  - Plugin binary is typically located in `/opt/cni/bin`.

```json
{
  "cniVersion": "0.3.1",
  "name": "cilium",
  "plugins": [
    {
      "type": "cilium-cni",
      "enable-debug": false,
      "log-file": "/var/run/cilium/cilium-cni.log"
    }
  ]
}
```

- The Cilium CNI plugin acts as the link between the container runtime and the Cilium agent. When the runtime creates or removes a pod, it executes the CNI plugin binary with the details of the request. The plugin passes this information along to the Cilium agent, which then sets up or tears down the network interface and updates the relevant eBPF maps so the new endpoint is fully registered in the datapath.

### 2.3. The Cilium operator

- While the Cilium agent operates at the node level, the Cilium operator runs at the cluster level as a deployment within the Kubernetes cluster. Certain features and environments may modify the operator’s responsibilities, but two key tasks stand out: managing custom resources defined by Cilium CRDs and handling IP address management.

### 2.4. eBPF programs and maps

- eBPF programs: user-defined, stateless, event-driven pieces of code that are triggered by specific events within the kernel.
- eBPF maps: serve as in-kernel data storage. These maps allow eBPF programs and user space processes to store the retrieve data, enabling dynamic decision making. Just as a stateless microservice might query a database to make a decision, eBPF programs can perform lookups in eBPF maps to determine how to handle packets.
- eBPF programs and maps enable Cilium to implement critical datapath functions entirely within the kernel:
  - Connection tracking and stateful inspection.
  - NAT and service load balancing.
  - Network policy enforcement.
  - Flow and event observability through Hubble.

### 2.5. Hubble

- Cilium's observability component. It provides real-time visibility into network traffic and security events by collecting flow data directly from eBPF programs running in the kernel.
- Subsystems:
  - Hubble server: runs on every node as part of the Cilium agent and observes network events locally.
  - Hubble Relay: an optional component that adds multinode visibility. It discovers Hubble instances acrross the cluster, queries their gRPC APIs, and maintains connections to each peer to present a unified view of flow events.
  - Hubble CLI and UI.

## 2.6. The Envoy proxy

- Cilium uses Envoy whenever application-layer context is required to make decisions or provide observability:
  - Ingress and Gateway API.
  - Layer 7 network policy.
  - Application protocol visibility.
- Envoy is deployed as a Daemonset, giving each node its own dedicated Envoy instance that the Cilium agent communicates with locally. Only traffic that requires application-layer inspection or policy enforcement is redirected to Envoy, while all other traffic remains within the eBPF datapath.

## 2.7. The DNS proxy

- Cilium includes a lighweight DNS proxy that enables FQDN-based policies at layer 4. The proxy intercepts DNS queries and responses, ties resolved IPs to domain names in eBPF maps, and lets Cilium enforces policies based on names rather than static IPs.

## 3. IP address management (IPAM)

### 3.1. Pod IP address allocation.

- The kubelet checks the CNI configuration on the node, located in `/etc/cni/net.d`.
- Each pod receives an IP address from subnet referred to as a PodCIDR.

![](https://cdn.sanity.io/images/xinsvxfu/production/369026094c9ad13913cce92f3635082ffe2414ed-1058x848.webp?auto=format&q=80&fit=clip&w=2560)

- Cilium supports multiple IPAM modes.
  - Kubernetes Host Scope
  - Cluster Scope (Default)
  - Multi-Pool (Beta)
  - ENI IPAM

### 3.2. Kubernetes Host scope

- Uses PodCIDRs assigned to each node by Kubernetes.

![](https://cdn.sanity.io/images/xinsvxfu/production/b2543628c23cdc4081404e0f5922a89124d3bb98-1488x454.webp?auto=format&q=80&fit=clip&w=2560)

- Limitations:
  - Can't configure the size of the PodCIDRs allocated to each node, only globally for the cluster.
  - Can't add CIDRs to or remove them from the cluster or individual nodes.

### 3.3. Cluster scope

- Cilium allocates PodCIDRs to nodes.

![](https://cdn.sanity.io/images/xinsvxfu/production/dba454503e73edeb13899b5efc677f423c0e9d1c-714x175.webp?auto=format&q=80&fit=clip&w=2560)

```sh
$ cilium config view | grep cluster-pool
cluster-pool-ipv4-cidr                            10.0.0.0/8
cluster-pool-ipv4-mask-size                       24
ipam                                              cluster-pool

$ kubectl get ciliumnode -o json | jq -r '.items[] |
    "NODE: \(.metadata.name) CIDR: \(.spec.ipam.podCIDRs[0])"'
```

- One advantage Cluster Scope has over Kubernetes Host Scope is that it can allocate multiple CIDRs to the cluster instead of just one. This mode can thus provide more flexibility, although it doesn’t necessarily overcome the problem of IP address exhaustion if the overall address pool was too small to begin with. Let’s simulate such a scenario.
- Limitations:
  - The address space assigned to the cluster is static: you can't add or expand PodCIDRs once the cluster is running, which means IP exhaustion can't be remedied without redeploying.
  - Cluster scope mode offers limited control over how pods receive IP addresses, as all pods draw from the same shared pools regardless of workload or namespace.

### 3.4. Multi pools

- It enables you to allocate PodCIDRs from multiple distinct pools, depending on user-defined workload properties such as annotations or namespaces. Pods on the same node can receive IP addresses from different ranges, and new CIDRs can be dynamically added to a node as needed.

![](https://cdn.sanity.io/images/xinsvxfu/production/4990c392f349688bcf1b40c52da00c98189f1330-1472x982.webp?auto=format&q=80&fit=clip&w=2560)

## 4. The Cilium datapath

### 4.1. Intranode connectivity

- Each pod connects to the host through a veth pair. Cilium attaches eBPF programs to the interfaces on the host side so that packets are inspected and forwarded as soon as they leave or enter the pod.
- Cilium installs a set of interfaces during initialization:
  - For traffic leaving the pod, default gateway address maps to the `cilium_host` device in the host's network namespace.
  - `cilium_net` is a companion device paired with `cilium_host`. Together, they form the two ends of a veth pair, which is why the output shows cilium_host@cilium_net and cilium_net@cilium_host. This construction allows traffic between a pod and the host to be processed by Cilium's datapath.
  - `cilium_vxlan` (or `cilium_geneve`, if Geneve is enabled) is the overlay interface used for tunneling traffic to other nodes when encapsulation mode is configured. It isn't used for intranode pod-to-pod traffic; packets that stay on the same node are forwarded via the host's network namespace without encapsulation.

### 4.2. Internode connectivity

- A fundamental rule of Kubernetes networking: _every pod must be able to communicate with every other pod using its IP address, without any form of network address translation_.
  - The source IP of a packet sent by a pod must be visible, unmodified, at the destination pod.
  - The destination pod must be reachable directly by its pod IP, not by a translated node IP or service address.
- To meet this requirement, Cilium supports two primary routing models: native routing and encapsulation routing.

#### 4.2.1. Native routing

- Packets sent by pods to other pods are routed through host networking stack, just like packets from any other local process. Once a packet exits a pod and enters the host's networking namespace, it is routed based on the host's routing table.
- Each Kubernetes node knows the PodCIDRs assigned to all other nodes (maintain explicit routes between one another), or that the underlying network can route pod IPs directly (BGP).
- For the nodes to learn about each PodCIDR, you have 3 main options:
  - **Auto route injection**.
  - **Static routing**: You can configure PodCIDRs manually using `ip route` or a configuration management tool. While simple and explicit, this approach does not scale. Whenever nodes are added, removed, or rescheduled, static routes need to be updated manually across the cluster. This quickly becomes error-prone and operationally unmanageable outside of very small test setups.
  - **Dynamic routing with BGP**: In production environments, the most scalable option is to distribute PodCIDRs dynamically using BGP. With BGP enabled, each node advertises its PodCIDRs to the network fabric.

#### 4.2.2. Encapsulation (overlay) routing

- Native routing works well when the underlying network can carry PodCIDRs directly or when you can extend the routing fabric with static routes or BGP. But in many environments, especially in cloud or multitenant infrastructures, you don't have the ability to influence the underlay. To solve this problem , Cilium provides encapsulation node, where pod traffic is tunneled between nodes.
- All nodes form a full set of overlay tunnels using UDP-based encapsulation protocol such as VXLAN or Geneve.
  - The underlay only needs to deliver UDP traffic between nodes, while the overlay preserves the original Ethernet and IP headers of pod-to-pod traffic.
  - Encapsulation mode with VXLAN:
  - Encapsulation mode with Geneve: unlike VXLAN, its header supports custom type-length-value (TLV) fields. TLVs allow Geneve to carry extra metadata in the tunnel.

## 5. Service networking

### 5.1. kube-proxy replacement

- kube-proxy supports multiple modes for programming these rules, and each mode influences how load-balancing decisions are made:
  - iptables: packets are matched against large chains of NAT rules, with a random selection from the available endpoints.
  - ipvs introduces a richer set of algorithms, such as round-robin and least connections.
  - nftables provides a more modern alternative to iptables while offering similar functionality.
- Cilium approaches service connectivity differently: eBPF-based kube-proxy replacement (_KPR_).
  - Cilium loads eBPF programs into the Linux kernel on every node. These programs attach to key networking interfaces, and intercept packets destined for a service. Instead of relying on long iptables chains, the program performs a lookup in an eBPF map that stores the current set of backends for that service.
  - Hash table lookups and insertions are done by key instead of by matching against chains of rules.

### 5.2. Agent availability and datapath resiliency

- Cilium separates control-plane work from datapath forwarding, the agent watches the Kubernetes API server and pushes updates about changes to pods and their readiness. It computes the state and writes service and backend information into eBPF maps. eBPF programs in the Linux kernel read those maps to steer packets to pod backends. The programs themselves are stateless; they do not have any built-in knowledge of pods but rely entirely on the data maintained by the agent.
- The service connectivity doesn't immediately break if the agent is restarted or temporarily unavailable.

### 5.3. KPR service behavior support

- Session affinity: services managed by KPR support session affinity, or sticky sessions. By default, when a client sends multiple requests to a service, the requests may be distributed across different pods. With session affinity enabled, the same client consistently reaches the same pod for the duration of the session.
- Traffic policies:
  - innerTrafficPolicy: default Local. This option is useful for cases where locality matters, such as when you want to direct traffic to a node-local logging daemon or metrics agent, and for avoiding the latency or cross-node transfer costs of sending traffic elsewhere.
  - externalTrafficPolicy: default Cluster. Any node that receives a connection can forward it to any ready backend in the cluster.

## 6. Ingress and Gateway API

- Ingress limitations: Ingress provides a familiar abstraction for routing external traffic into a cluster and functions well for HTTP and HTTPS routing.
  - Single shared configuration role.
  - Poor multitenancy support: Because Ingress lacks of scoping and delegation, there's no built-in mechanism to enforce tenant boundaries or isolate configuration.
  - Nonportable annotations: Much of Ingress's extended functionality relies on controller-specific annotations. These annotations are not standardized and are often tied to one specific Ingress implementation.
  - Hard to extend: It covers only basic HTTP routing and offers no first-class support for TCP, gRPC, advanced traffic shaping, or custom policy enforcement.
- Gateway API was created to overcome the limitations of Ingress. It offers a structured and centralized way to handle external traffic.
- But whereas Ingress relies heavily on annotations for advanced features, Gateway API includes these capabilities natively.
- By decomposing the monolithic Ingress resource into multiple Gateway API resources (the GatewayClass, Gateway, and HTTPRoute resources), the API enabled fine-grained access control.
  - GatewayClass plays a role simliar to IngressClass for Ingress: it declares which controller manages a class of Gateways and can carry controller defaults.
  - Gateway represents an instance of a GatewayClass and acts as the entry point for external traffic. It defines >= 1 listeners, each specifying protocol, port, hostname, and TLS settings if applicable.
  - HTTPRoute: a Gateway API type for specifying routing behavior of HTTP requests from a Gateway listener to a Kubernetes service. The specification includes a set ofrules that enable you to direct the traffic based on your requirements.
- Gateway API can be used to manage traffic entering the cluster (north-south) and within the cluster (east-west). The Gateway API for Mesh management and Administration (GAMMA) initiative extends Gateway API to support these advanced routing use case for internal traffic.

## 7. Performance networking and Traffic optimization

- _Topology-aware traffic engineering_: a routing strategy that takes into account the physical or logical location of both the client and the destination endpoints during forwarding decisions. In Kubernetes, this is enabled through the Service Traffic Distribution feature.
- While Service Traffic Distribution helps direct traffic within the same zone, reducing cross-zone charges and latency, you may want to avoid even internode traffic by directing service requests to a local backend. To achieve this, Cilium offers an eBPF-based feature called Local Redirect Policy (LRP). There are 2 policy types:
  - AddressMatcher: matches an IP:port destination and redirects locally.
  - ServiceMatcher: matches a specific service and redirect to node-local backends for that service.
- The most common use case for LRP is to optimize DNS performance alongside the NodeLocal DNSCache Kubernetes architecture. This architecture relies on a DNS caching agent running on each cluster node as a DaemonSet. With LRP you can be sure that DNS traffic from a pod goes the DNS cache running on the same node as the pod.
- Direct server return (DSR):
  - Consider a situation where a service is exposed externally (through NodePort or LoadBalancer) and the service endpoint runs on a different node (Node-2) from the node the client connects to (Node-1). When Node-1 forwards client requests to Node-2, it will source-NAT the traffic, replacing the client's IP address with its internal IP from its own PodCIDR. This has 2 negative implications:
    - Loss of observability.
    - Indirect return path.
  - Cilium's DSR feature leverages eBPF to preserve the source IP address and to ensure traffic is returned directly to the client.
  - It is only supported in native routing mode or with Geneve.
- eXPress data path (XDP) feature allows for eBPF code to be executed in hardware directly on the physical network interface, processing packets before they even transit to the CPU and the kernel.
- Maglev consistent hashing: By default, Cilium load-balances service-bound traffic randomly across backends. The problem with this approach is that, if the node handling a connection fails, the next request may land on another node that has no knowledge of which backend pod was previously selected. To address this, Maglev provides consistent hashing, ensuring that client connections identified by the same 5-tuple - source IP address, source port, destination IP address, destination port, and transport protocol - are routed to the same backend, regardless of which external node handles the request.
- Netkit: Most CNI plugins attach a Kubernetes pod to its node by a virtual Ethernet (veth) pair.
  - While veth pairs are widely adopted as the standard Linux container networking mechanism, the technology dates back over 15 years to Linux kernel 2.6.24 and carries several drawbacks. First, veth relies on layer 2 communication and uses ARP for a container to reach the peer end of the veth pair. This is unnecessary overhead: pods shouldn’t need to perform ARP resolution to reach a directly connected peer.
  - More importantly, veth introduces performance costs. When traffic exits a pod or enters it from an external node, packets must traverse multiple layers: from the container's network stack to the host namespace, and then through the host's networking stack to the physical interface. This path includes transitions between namespaces and use of per-CPU backlog queues, all of which add latency and consume CPU cycles.
  - Netkit was introduced to the Linux kernel in version 6.7. The idea is simple: move the eBPF hook points into the pod network namespace so decisions can be made earlier, then steer packets to their next hop without incurring the extra transitions typical of the veth path.
    - <https://pchaigno.github.io/ebpf/2026/09/22/netkit-paper.html>
