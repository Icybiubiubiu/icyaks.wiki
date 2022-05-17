# What is Kured: 
Kubernetes Reboot Daemonset
Kured is an open-source project by Weaveworks. Please direct issues to the kured GitHub. Additional support can be found in the #weave-community Slack channel.
Aims to watch for Linux nodes that require a reboot, then automatically handle the rescheduling of running pods and node reboot process.
 
 
# AKS node upgrade:
To protect your clusters, security updates are automatically applied to Linux nodes in AKS. **These updates include OS security fixes or kernel updates**. Some of these updates require a node reboot to complete the process. AKS doesn't automatically reboot these Linux nodes to complete the update process.
 
The process to keep Windows Server nodes up to date is a little different. Windows Server nodes don't receive daily updates. 
 
 
In an AKS cluster, your Kubernetes nodes run as Azure virtual machines (VMs). These Linux-based VMs use an Ubuntu image, with the OS configured to automatically check for updates every night. If security or kernel updates are available, they are automatically downloaded and installed.
 
 
 
Some security updates, such as kernel updates, require a node reboot to finalize the process. **A Linux node that requires a reboot creates a file named /var/run/reboot-required**. This reboot process doesn't happen automatically.
 
 
#Node Image upgrade:
Unattended upgrades apply updates to the Linux node OS, **but the image used to create nodes for your cluster remains unchanged**. If a new Linux node is added to your cluster, the original image is used to create the node. This new node will receive all the security and kernel updates available during the automatic check every night but will remain unpatched until all checks and restarts are complete.
 
 
#Deploy:
# Add the Kured Helm repository
helm repo add kured https://weaveworks.github.io/kured
 
# Update your local Helm chart repository cache
helm repo update
 
# Create a dedicated namespace where you would like to deploy kured into
kubectl create namespace kured
 
# Install kured in that namespace with Helm 3 (only on Linux nodes, kured is not working on Windows nodes)
helm install kured kured/kured --namespace kured --set nodeSelector."kubernetes\.io/os"=linux
 
#Result:
 
![image](https://user-images.githubusercontent.com/61815812/168758569-2493549d-80eb-4067-a7f6-935d5180cc16.png)

![image](https://user-images.githubusercontent.com/61815812/168758599-c89c30da-a539-4768-925a-0791ebcc426b.png)

 
 
 
 
