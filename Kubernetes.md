# Kubernetes Architecture

## Control Plane Components

### kube-apiserver

- It is a Kubernetes control plane component that exposes the Kubernetes API. 
- The API server is the front end for the Kubernetes control plane.
- It provides Authentication, Authorization, Admission Controller & Schema Validation.
- Authentication could be LDAP (Username / Password), Certificate, Token,etc.
- Authorization could be RBAC (Role Based Access Control), ABAC (Attribute Based Access Control), Webhook, Node.
- Schema validation will be done before creating the object on the cluster, if passed resource details will be updated in etcd.
- Once a decision has been made to create/update/delete object in the cluster, api server will pass information to kubelet component running on compute plane node.
- kube-apiserver will be running as static pod on control plane node controlled by kubelet service.
- It listens on port 6443.

### etcd

- Consistent and highly-available distributed key value store used as Kubernetes backing store for all cluster data.
- Entire cluster information (actual & desired state) of k8s cluster is stored in etcd.
- etcd continuously monitors for changes on the cluster, which runs as static pod.
- It listens on port 2379.

### kube-controller-manager

- It will ensure that current state is matched with desired state stored in etcd & makes necessary decisions if mismatched.
- It handles multiple controller processes to do specific task & work together as a single binary.
- Controller - A control loop that watches the shared state of the cluster through the api server & makes changes attempting to move the current state towards the desired state.
- It talks to etcd to fetch the desired state of the cluster only thorugh API Server.
- It runs as a Static Pod.
- It listens on Port 10257.

### Types:
- Node controller: Responsible for noticing and responding when nodes go down.
- Job controller: Watches for Job objects that represent one-off tasks, then creates Pods to run those tasks to completion.
- EndpointSlice controller: Populates EndpointSlice objects (to provide a link between Services and Pods).
- ServiceAccount controller: Create default ServiceAccounts for new namespaces.

### cloud-controller-manager

- It provides access to Cloud Services.
- It embeds cloud-specific control logic & lets you link your cluster into your cloud provider's API.
- It will ensure that current state is matched with desired state stored in etcd & makes necessary decisions if mismatched.
- It handles multiple controller processes to do specific task & work together as a single binary.

### Types:
- Node controller: For checking the cloud provider to determine if a node has been deleted in the cloud after it stops responding
- Route controller: For setting up routes in the underlying cloud infrastructure
- Service controller: For creating, updating and deleting cloud provider load balancers

### kube-scheduler

- Control plane component that watches for newly created Pods with no assigned node, and selects a node for them to run on.
- It ensure the pods which are not assigned to any node will be scheduled by the kube-scheduler.
- Factors taken into account for scheduling decisions include: individual and collective resource requirements, hardware/software/policy constraints, affinity and anti-affinity specifications, data locality, inter-workload interference, and deadlines.
- Scheduling will be done on Filtering & Scoring.
- It runs as a Static Pod.
- It listens on Port 10259.

## Compute Plane Components:

### kubelet

- An agent that runs on each node (control plane & compute plane) in the cluster. 
- It makes sure that containers are running in a Pod.
- It runs as a daemon service.
- It uses pod specification, ensures that the containers described in the pod specification are running and healthy.
- Once the decision is made and Pod was schedule on a node, kubelet makes sure that containers are launched for the Pod by pulling images, create & start container.
- kubelet config files will be stored under /var/lib/kubelet.
- Static pods are controlled by kubelet service.
- It will listen on Port 10250.
- The kubelet doesn't manage containers which were not created by Kubernetes.

### CRI (Container Runtime Interface)

- It is a plugin that supports containerization tools that can be integrated into the k8s cluster.
CRI Tools:
- Docker Enginer
- containerd
- CRI-O

### kube-proxy

- It is a network proxy that runs on each node in your cluster.
- It maintains network rules on nodes. These network rules allow network communication to your Pods from network sessions inside or outside of your cluster.
- It uses the operating system packet filtering layer if there is one and it's available. Otherwise, kube-proxy forwards the traffic itself.
- It supports different proxy modes like userspace(deprecated), iptables(linux kernel) or IPVS(linux kernel features uses netlink)


## Pod

- Basic scheduling unit in Kubernetes.
- The smallest deployable units of computing that you can create and manage in Kubernetes.
- It creates a logical layer to group one or more containers to have common network & shared storage.
