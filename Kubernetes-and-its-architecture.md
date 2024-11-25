## Kubernetes ?

<img src="https://github.com/user-attachments/assets/d71257a0-10b5-4d90-ac23-233f598dc4cd" width="600">
<img src="https://github.com/user-attachments/assets/afd98056-f99f-4543-8f4e-0141076458cf" width="600">
<img src="https://github.com/user-attachments/assets/fbf44530-d2c8-44ed-8231-b5c2923b37d7" width="600">

### Kubernetes API :
***

<img src="https://github.com/user-attachments/assets/0582be85-4eb4-479a-8b05-64bba0b78497" width="600">
<img src="https://github.com/user-attachments/assets/a6144a2d-4551-4c9f-b3f7-31f84409a7ae" width="600">

### API Objects : Pods: 

<img src="https://github.com/user-attachments/assets/0136fe51-ab7a-4c74-bbbb-4f137c002651" width="600">
<img src="https://github.com/user-attachments/assets/bfb5ead9-b727-4530-b0e4-0876437cee59" width="600">
<img src="https://github.com/user-attachments/assets/17c5a9c5-e035-4f9d-9072-7a7bfb1f50b7" width="600">

### Control plane node is same as Master node 

<img src="https://github.com/user-attachments/assets/aeb3d2ed-e75e-4850-a88a-3c8264e83370" width="600">
<img src="https://github.com/user-attachments/assets/fea06696-c085-4107-9161-2f97e758192a" width="600">
<img src="https://github.com/user-attachments/assets/736a5a20-ef14-4908-b986-7c6e8717ec3b" width="600">
<img src="https://github.com/user-attachments/assets/eedd9e0b-39df-41eb-9975-1c0590c83b3a" width="600">
<img src="https://github.com/user-attachments/assets/cb986f1e-78fd-4ff2-a910-9592fc5c3610" width="600">

### Understanding Kubernetes Pod Scheduling and Replica Management

In a Kubernetes cluster, we have a **master node** (control plane) and several **worker nodes**. This section explains how Kubernetes handles deployments, replica management, and pod scheduling.

---
#### 1. **Creating a Deployment**

Using `kubectl`, we submit a request to Kubernetes to create a **Deployment**. For example, we define that we want **3 replicas** of our pod.  
- The request is sent to the **API server**, which stores the desired state in **etcd**.  
- The **controller manager** ensures the actual state matches the desired state. It processes the request and notifies the **scheduler** to determine where the pods will run.  
- The **scheduler** assigns the pods to worker nodes based on:  
  - **Resource requests** (CPU, memory, etc.) defined in the pod specifications.  
  - **Available resources** on the nodes in the cluster.  

Once scheduled, the **kubelets** on the respective nodes query the API server for work and spin up the pods on their assigned nodes.

---

#### 2. **What Happens if a Node Goes Down?**

If a worker node becomes unavailable and stops reporting its state:  

- The **controller manager** detects that the cluster is no longer in the desired state.  
- It identifies the missing pods and submits a request to create new ones to maintain the specified replica count.  
- The **scheduler** assigns the new pods to other available nodes, ensuring that the deployment remains compliant with its replica set.  

---

#### 3. **Why Aren't Pods Scheduled on the Master Node?**

By default, Kubernetes taints the **master node** to ensure that only **system-critical pods** (e.g., control plane components) can run on it.  

- User pods are typically scheduled on **worker nodes**.  
- However, this behavior can be overridden by removing the taint on the master node or explicitly tolerating it in the pod specification.

This separation ensures that the master node remains dedicated to cluster management and remains unaffected by user workloads.

---
<img src="https://github.com/user-attachments/assets/3ae4a362-83e7-45a4-86b1-2e1cab22ccae" width="600">

