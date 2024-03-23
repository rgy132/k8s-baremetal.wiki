# Overview
This guide chronicles installation of a RKE2 cluster on bare metal using RHEL9.3 (RockyLinux, AlmaLinux), and then goes on to add additional "edge" workers including a Raspberry Pi 5, Raspberry pi 3b, and an Nvidia Jetson Nano.

Hardware is as follows:
* One control plane
* 3 GPU workers
* NFS backed storage for K8s
* RKE2 with Rancher

# OS Installation
* Install your preferred RHEL9, we used Rocky9 for all machines.
* Set a static IP, hostname, and admin user during installation.
* ```sudo dnf update``` before moving on with this guide.


## Guide config
* Control Plane:  rl9cp01 / 192.168.14.10
* Workers 1-3:  rl9w01-rl9w03 / 192.168.14.101-103
* NAS system:  Truenas / 192.168.14.5

## Basic Configuration (All systems)

### Update the System
```
sudo dnf install epel-release
sudo crb enable
sudo dnf makecache
sudo dnf update
```

### Basic packages
I install from the minimal image, so need to add a few.
```
sudo dnf install -y wget curl tar nmap traceroute git git-lfs rsync rsnapshot vim pciutils
```

### Disable Firewalld
* On every node

It's best to just turn off the firewalld and use an external firewall.
```
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```

## Network Manager config
You don't want network manager messing with the Kubernetes networking (calico, flannel, etc), so white-list them from interference.
```
cat <<EOF | sudo tee /etc/NetworkManager/conf.d/rke2-canal.conf
[keyfile]
unmanaged-devices=interface-name:cali*;interface-name:flannel*
EOF

sudo systemctl restart NetworkManager
```

### SELinux
* On every node

Set SELinux to permissive.
```
sudo setenforce 0
sudo sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/sysconfig/selinux
```

# Reboot
It's likely the updates did some work on the kernel, so just reboot now to be safe.  Check ```uname -r``` before and after, but something RHEL is weird about this.

# Control Plane
* SSH into your control plane

### Run the RKE2 installer
```
curl -sfL https://get.rke2.io | sudo sh -
```
 
### Optional configuration
If you want to change the cluster CIDR or pod network, now is the time to do it.   Before you start the cluster you can edit /etc/rancher/rke2/config.yaml to apply any configs.
```
cat<<EOF | sudo tee /etc/rancher/rke2/config.yaml
write-kubeconfig-mode: "0644"
cluster-cidr: "172.22.0.0/16"
service-cidr: "172.23.0.0/16"
cluster-dns: "172.23.0.10"
cluster-domain: "domain1.com"
tls-san:
  - "domain1.com"
  - "domain2.com"
  - "comain3.com"
EOF
```

### Enable and start the server agent (Control Plane nodes only):
```
sudo systemctl enable rke2-server.service
sudo systemctl start rke2-server.service
```

### Link binaries
I like to be able to manage my cluster from the control plane, so we need a kube config and the binaries linked up here.   By default, RKE2 doesn't link them on your path so you have to do it manually.   If you prefer to manage your cluster from another location, you can do that using whatever method you prefer.
```
sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
sudo ln -s /var/lib/rancher/rke2/bin/crictl /usr/local/bin/crictl
sudo ln -s /var/lib/rancher/rke2/bin/ctr /usr/local/bin/ctr
```

### Set up kube config
By default RKE2 doesn't install the kube config, so we have to do it here.
```
mkdir ~/.kube
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
sudo chown user1:user1 ~/.kube/config
```
### Create a blank config file
You may want to edit this later.
```
sudo touch /etc/rancher/rke2/config.yaml
```

### Install helm
```
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### Get the node token
To join workers you need the node token.   Get it here:
```
sudo cat /var/lib/rancher/rke2/server/node-token
```

# Storage Backing
Every K8s cluster needs storage backing.   Here we use simple NFS backed by a separate TrueNAS installation.   A better option for scaled use might be the "Democratic CSI" for TrueNAS, but NFS backing will work fine for our small cluster's needs.

1) Install the driver
```
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs --namespace kube-system
```

2) Install the storage class
```
cd ~/
mkdir kube-storage-classes
cd kube-storage-classes

cat > nfs-storage-class.yaml << EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-fast
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.14.5
  share: /mnt/tank/k8s-csi-vols
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
 - nfsvers=4.1
EOF
```
 
The above command creates a script for a default storage class provider, and marks it as default.   Edit it to match your storage shares and then apply it (IP and mount path usually need to be changed).   Setting up a NFS storage server is outside the scope of this guide, but generally you need to export the share and also manage permissions for the users.   In most cases using NFS version 4.1 will work best, so make sure you TrueNas options include NFS 4.0, and enable non-root mounts.
 
```
kubectl apply -f nfs-storage-class.yaml
kubectl get sc
```

## Create a test PVC
A Persistent Volume Claim will use your storage controller to map a volume.   Here we make a simple one to validate it's all working properly together.   Do not move on to deploying Kubeflow or other things that need storage until this is all working.

```
mkdir -p ~/kube-storage-classes
cd ~/kube-storage-classes
cat <<EOF | tee pvc-test.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-test
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
EOF
```

Now deploy it to the cluster.
```
kubectl apply -f pvc-test.yaml
```


Now you can view the PVC and binding with ```kubectl get pvc``` - it should show a Bound volume.   If it's Pending, then something is wrong and needs to be fixed.
```
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
pvc-test   Bound    pvc-823555f0-2aed-468f-b3e6-91c66a25b84a   1Gi        RWX            nfs-fast       7s
```

Clean it up and delete the pvc when you're done.
```
kubectl delete pvc pvc-test
```


# GPU & Non-GPU Worker Nodes
Workers are added after the control plane is set up.   All worker nodes need the basic configuration, but GPU workers need additional configuration shown later as well.

## Run the installer
```
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_TYPE="agent" sh -
```

## Configure the node
Set the IP and the join token you got from your control plane installation, then run the script to generate a config.
```
CPLANE_IP=192.168.14.10
NODE_TOKEN=<Your token here>
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
server: https://$CPLANE_IP:9345
token: $NODE_TOKEN
EOF
```

## Enable and start the agent
```
sudo systemctl start rke2-agent.service
sudo systemctl enable rke2-agent.service
```

# GPU Worker Nodes
We have GPU workers, and on RHEL9 it's not supported yet to use the full NVIDIA gpu-operator helm install with drivers.   The most direct path is to simply install the drivers on each worker node that needs them, install the NVidia container toolkit, and then manually leverage the nvidia-device-plugin capabilities to perform auto-detection and assist in scheduling.

## Blacklist Nouveau
Nouveau is the open source GPU driver, and if you've booted the worker into a fresh install it probably got loaded by default.   Unfortunately it conflicts with NVIDIA's display and CUDA driver.   To disable it, blacklist it in modules.d and then update the kernel initramfs.   
```
cat <<EOF | sudo tee /etc/modprobe.d/blacklist-nouveau.conf
blacklist nouveau
options nouveau modeset=0
EOF

echo 'omit_drivers+=" nouveau "' | sudo tee /etc/dracut.conf.d/blacklist-nouveau.conf
```

Now rebuild initramfs and update the module deps
```
sudo dracut --regenerate-all --force
sudo depmod -a
```

And Reboot to apply.   Don't skip this step or you'll have problems later.
```
sudo reboot now
```

## Install Nvidia Drivers
Lots of ways to accomplish this, but the best is from the binary Runfile.  The RHEL9 repos are a mess of kernels and driver versions that probably conflict in some way, so I recommend skipping any of the RPM or Yum driver distributions.   Make sure to blacklist Nouveau and rebuild the initramfs before trying to install.   

### Update the system
You're going to rebuild the kernel, so you want everything up to date before starting.   If you skipped this earlier, make sure to do it now.
```
sudo dnf update
```

### Install the driver package
You need epel, crb, and kernel dev tools to successfully build the driver.   550.54.14 is stable and comes with CUDA 12.3 at the time of writing.
```
sudo dnf install epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install -y wget tar gcc kernel-devel
mkdir ~/nvidia-drivers
cd ~/nvidia-drivers
wget https://us.download.nvidia.com/XFree86/Linux-x86_64/550.54.14/NVIDIA-Linux-x86_64-550.54.14.run
chmod +x NVIDIA-Linux-x86_64-550.54.14.run
sudo ./NVIDIA-Linux-x86_64-550.54.14.run
```

Follow the installer prompts.   You probably don't need 32-bit compatibility or have to worry about Vulcan.   It may complain if you didn't successfully disable nouveau earlier, just follow the prompts to disable it and you're usually okay to proceed.


### Check GPU function
Run  ```nvidia-smi``` and it should give you an output of the cards available in the system.   If it doesn't, reboot and check again, but this should generally work without reboot if you followed the instructions above.
```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 550.54.14              Driver Version: 550.54.14      CUDA Version: 12.4     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Tesla P40                      Off |   00000000:03:00.0 Off |                  Off |
| N/A   22C    P0             51W /  250W |       0MiB /  24576MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  Tesla P40                      Off |   00000000:83:00.0 Off |                  Off |
| N/A   22C    P0             49W /  250W |       0MiB /  24576MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
                                                                                         
+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI        PID   Type   Process name                              GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```


## Install gpu-operator
The drivers are installed now, and the worker has joined the cluster, but there is no way to spawn Cuda-capable containers yet, and there's no feature detection to aid the scheduler.   For this functionality we use Nvidia's gpu-operator helm manifest.  

RKE2 uses different locations for some files than the standard K8S usually does, so we need to advise the installer of the changes. 

For RKE2 1.27 you need to pass in the additional arguments as below:
```
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia \
    && helm repo update
    
helm install gpu-operator -n gpu-operator --create-namespace \
  nvidia/gpu-operator $HELM_OPTIONS \
    --set toolkit.env[0].name=CONTAINERD_CONFIG \
    --set toolkit.env[0].value=/var/lib/rancher/rke2/agent/etc/containerd/config.toml.tmpl \
    --set toolkit.env[1].name=CONTAINERD_SOCKET \
    --set toolkit.env[1].value=/run/k3s/containerd/containerd.sock \
    --set toolkit.env[2].name=CONTAINERD_RUNTIME_CLASS \
    --set toolkit.env[2].value=nvidia \
    --set toolkit.env[3].name=CONTAINERD_SET_AS_DEFAULT \
    --set-string toolkit.env[3].value=true \
    --set driver.enabled=false \
    --set toolkit-version=1.14.6-ubi9
```
Generally this tells the installer how to interact with our environment, how to override containerd to allow nvidia-containers to be created, and blocks installing other drivers.


This should be enough, but there's a bug in gpu-operator that prevents it from running, so we need to do a workaround to get it working.   ldconfig.real is a file that exists on ubuntu systems and is sym-linked to ldconfig....  but on RHEL9 the real file is actually ldconfig, and ldconfig.real doesn't exist.   To get it running on RHEL9, you need to create a symlink for ldconfig.real as shown below on **each GPU worker node.**
```
sudo ln -s /sbin/ldconfig /sbin/ldconfig.real
```

With this patch in place, you should be able to see the containers starting up in the namespace "gpu-operator":   ```watch kubectl get pods -o wide -n gpu-operator```


## GPU Test Workload
The usual way to verify GPU capability is run the vector addition on a GPU.   You can do this with the following yaml.
```
mkdir ~/gpu-test-workload
cd ~/gpu-test-workload
cat<<EOF | tee gpu-test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cuda-vectoradd
spec:
  restartPolicy: OnFailure
  containers:
  - name: cuda-vectoradd
    image: "nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda11.7.1-ubuntu20.04"
    resources:
      limits:
        nvidia.com/gpu: 1
EOF

kubectl apply -f gpu-test.yaml
watch kubectl get pods -o wide
```

```kubectl logs cuda-vectoradd``` will give you the output.   You should see a successful completion here and a "Test PASSED" output.


# Install Rancher
Rancher is a cluster manager and pretty useful dashboard.   It's easily installed into the cluster from helm.

You definitely should change the hostname and the bootstrapPassword fields.   Depending on your setup you may want to skip cert-manager or jetstack.
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.4/cert-manager.crds.yaml
helm repo add jetstack https://charts.jetstack.io
helm repo update
 helm install cert-manager jetstack/cert-manager   --namespace cert-manager   --create-namespace
 
 helm install rancher rancher-latest/rancher   --namespace cattle-system   --set hostname=k8s.domain1.com   --set replicas=1   --set bootstrapPassword="SuperSecretPa55w0rd"
```

## Patch in an external IP
Since we're self hosted, we need to make this accessible on the local network.   Simply do this by patching in the rancher service.
```
kubectl patch svc rancher -p '{"spec":{"externalIPs":["192.168.14.10"]}}'
```

## Access Rancher
Simply visit https://192.168.14.10 and log in.

```
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
kubectl create namespace cattle-system

```

# Install Kubeflow from Manifests

Pull the release manifests
```
cd ~ && mkdir kubeflow-install
cd ~/kubeflow-install
sudo dnf install -y wget

wget https://github.com/kubeflow/manifests/archive/refs/tags/v1.8.0.tar.gz
tar -xzf v1.8.0.tar.gz
cd manifests-1.8.0
```

Install kustomize
```
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh"  | bash

sudo mv kustomize /usr/bin/
```

Do the install
```
while ! kustomize build example | kubectl apply -f -; do echo "Retrying to apply resources"; sleep 10; done
```

Roll back the install (If it fails)
```
while ! kustomize build example | kubectl delete -f -; do echo "Retrying to delete resources"; sleep 10; done
```



# Raspberry Pi Workers
These work fine with the normal RKE2 installation script, but do need a bit more configuration to properly work.

* Use Raspbian 64-bit or Ubuntu LTS 64-bit
* Set the host name and create a user during flash
* Enable cgroup v2 (this is not enabled by default in Raspbian64)
* Install iptables (if not present)
* Enable other modules (net.ifnames for Ubuntu, for example)

I have successfully run tests on a Raspberry Pi 3b with 1GB of RAM.   Although it's a bit slow, it works fine.

## Raspian 64-bit
This was tested on a Raspberry Pi 5 / 4gb

### Enable Cgroupv2
To enable cgroupv2, edit the file ```/boot/firmware/cmdline.txt``` and add the following to the end of the line with the default options:
```
cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1
```

On a default installation, the file should look like this, all on one line:
__/boot/firmware/cmdline.txt__
```
console=serial0,115200 console=tty1 root=PARTUUID=76d3aa33-02 rootfstype=ext4 fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1
```

### Install IPTables
Without IPtables the calico and flannel networks won't work, and most Pi images do not include iptables by default.
```
sudo apt install iptables
```

## Ubuntu 22.04 (Tested on RPi3b)

### Enable CgroupV2 and ifnames
Edit the file ```/boot/firmware/cmdline.txt``` and add the following:
```
cgroup_enable=memory cgroup_memory=1 net.ifnames=1
```

### Install special packages for Ubuntu
If you're using Ubuntu, you may need to install "extra" linux modules.   Raspbian 64-bit typically don't need this.
```
sudo apt install linux-modules-extra-raspi
```

### Install Iptables
```
sudo apt install iptables
```


### Reboot
To apply these changes you must reboot the Raspberry pi, so do that now.

### Install RKE2
Now you can install and start RKE2 using the same script as before:
```
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_TYPE="agent" sh -
```

### Configure Node
Export your node token and master / control plane IP as environment variables.
```
NODE_TOKEN=<your token here>
CPLANE_IP=192.168.14.10
```

And then use them to generate the config file:
```
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
server: https://$CPLANE_IP:9345
token: $NODE_TOKEN
EOF
```

### Start the node
Now you can start and enable the rke2-agent service, and you're all set.
```
sudo systectl start rke2-agent
sudo systemctl enable rke2-agent
```

You should see it start, and then appear in the cluster:
```
$ kubectl get nodes
NAME      STATUS   ROLES                       AGE    VERSION
rl9cp01   Ready    control-plane,etcd,master   2d1h   v1.27.11+rke2r1
rl9w01    Ready    <none>                      2d1h   v1.27.11+rke2r1
rl9w02    Ready    <none>                      47h    v1.27.11+rke2r1
rl9w03    Ready    <none>                      45h    v1.27.11+rke2r1
rp5w01    Ready    <none>                      19m    v1.27.11+rke2r1
```


### ARM64 Architecture Notes
If you're working on a normal x86 / AMD64 server, you have to build images that can also run on ARM64 architectures.   Using Podman, this is done by first declaring a manifest, and then building cross-platform installation and tying those images to the manifest.   If you're building from scratch then the --all-platforms tag will not work, but in most cases where you have a well supported base image its a good shortcut.

```
podman manifest create myapp
podman build --all-platforms --manifest localhost/myapp .
podman image push localhost/myapp domain1.com/myapp
```

You should now be able to use this image in any of the provided architectures and the worker node will automatically pull the appropriate one it needs.


# Building an image with Podman
We'll walk through building and deploying an image to our cluster now using Podman.   For the test workload, we'll use a short python script that calculates Pi to 2000 places.

## The App
Here's a short script based on Spigot's algorithm to calculate Pi.   We have it set to calculate 2000 digits, which should be a nice short test workload that is easy to verify.

*picalc.py*
```
import time
DIGITS = 2000

# calc pi digits using spigots algorithm
def pi_digits(x):
    """Generate x digits of Pi."""
    k,a,b,a1,b1 = 2,4,1,12,4
    while x > 0:
        p,q,k = k * k, 2 * k + 1, k + 1
        a,b,a1,b1 = a1, b1, p*a + q*a1, p*b + q*b1
        d,d1 = a/b, a1/b1
        while d == d1 and x > 0:
            yield int(d)
            x -= 1
            a,a1 = 10*(a % b), 10*(a1 % b1)
            d,d1 = a/b, a1/b1

st = time.time()
digits = [str(n) for n in list(pi_digits(DIGITS))]
ttime = time.time()-st
len_digits = len(digits)

print("%s.%s\n" % (digits.pop(0), "".join(digits)))
print(f"Printed {len_digits} digits in {ttime} seconds")
```

## Dockerfile
```
FROM python:3.11-alpine3.18
COPY picalc.py .
ENTRYPOINT ["python3", "picalc.py"]
```

## Build & Push
Create a manifest, do a multi architecture build and tie it to the manifest, and then push it to the image registry.   You can use whatever registry you want, but I'm using my private registry domain1.com, and have already logged in to it.
```
podman manifest create picalc
podman build --manifest localhost/picalc --all-platforms .
podman image push localhost/picalc domain1.com/picalc
```

## Registry Credentials in Kubernetes
If you need to login to use your registry (docker login / podman login), then you will have to give this information to Kubernetes to be able to pull the images.  Here we create a secret called regcred (used below to deploy).   Without it you'll get an image pull error.
```
kubectl create secret docker-registry regcred --docker-server=<your-registry-server> --docker-username=<your-name> --docker-password=<your-pword>
```

## Deploy to RKE2
You can deploy our test workload to the cluster using a simple pod based yaml file.   Here we create a simple pod and provide the regcred secret to download from our private repository.   If using a public repo then you can skil the imagePullSecrets section.

***picalc.yaml***
```
apiVersion: v1
kind: Pod 
metadata:
   name: picalc
spec:
  restartPolicy: OnFailure
  containers:
  - name: picalc
    image: domain1.com/picalc
  imagePullSecrets:
  - name: regcred
```


## Using Node Affinity to Select Specific Nodes
In some cases we may want to only have an app run on specific nodes.   There are a few ways to accomplish that, but for 1:1 node selection the node affinity and node labels is the best.

### Tag the nodes
Assume the Raspberry pi we installed is a specific display, and we want to have it display a particular image on the edge.   Let's tag it:
```
kubectl tag node rp5w01 andon-wsff-jv-mgt
```

Now, we edit our yaml file to ensure this application only runs on that node by including a section for nodeAffinity:

***picalc.yaml***
```
apiVersion: v1
kind: Pod 
metadata:
   name: picalc
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
            - key: nodetype
              operator: In
              values:
                - andon-wsff-jv-mgt
  restartPolicy: OnFailure
  containers:
  - name: picalc
    image: domain1.com/picalc
  imagePullSecrets:
  - name: regcred
```


## Deploy
```kubectl apply -f picalc.yaml``` and then watch the progress with ```kubectl get pods -o wide``` to ensure the scheduler puts it on the right node.

You should see it scheduled for the only node which it has affinity for, as it matches the tag andon-wsff-jv-mgt on only the Raspberry pi node we labeled earlier.





# The End

---

---

# Old method / Archives
Described below is some trial and error I'm not ready to delete yet, but you don't probably need to do any of this.


## Install Nvidia Container Toolkit
* On every GPU worker node

The toolkit allows Nvidia GPU use inside a container.
```
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo |   sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo dnf install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=containerd
```


## Configure containerd to use Nvidia Toolkit
* On every GPU worker node

Apply the following template.  This matches the standard RKE2 and NVidia defaults, and will allow RKE2 to use nvidia containers.
```
sudo mv /var/lib/rancher/rke2/agent/etc/containerd/config.toml.tmpl /var/lib/rancher/rke2/agent/etc/containerd/config.toml.tmpl.old
cat<<EOF | sudo tee /var/lib/rancher/rke2/agent/etc/containerd/config.toml.tmpl
[plugins.opt]
  path = "/var/lib/rancher/rke2/agent/containerd"

[plugins.cri]
  stream_server_address = "127.0.0.1"
  stream_server_port = "10010"
  enable_selinux = false
  sandbox_image = "index.docker.io/rancher/pause:3.6"

[plugins.cri.containerd]
  snapshotter = "overlayfs"
  disable_snapshot_annotations = true
  default_runtime_name = "nvidia"

[plugins.cri.containerd.runtimes.runc]
  runtime_type = "io.containerd.runc.v2"

[plugins.cri.containerd.runtimes."nvidia"]
  runtime_type = "io.containerd.runc.v2"
[plugins.cri.containerd.runtimes."nvidia".options]
  BinaryName = "/usr/bin/nvidia-container-runtime"
EOF

sudo systemctl restart rke2-agent.service
```



## Deploy Nvidia-Device-Plugin
* On every GPU worker

With the toolkit and drivers installed, the plugin will allow for GPU workloads.   We also enable automated feature discovery for Nvidia GPU's.

```
helm upgrade -i nvdp nvdp/nvidia-device-plugin   --namespace nvidia-device-plugin   --create-namespace --set gfd.enabled=true
```

You can watch to see the nodes start up: ```kubectl get pods -o wide -n nvidia-device-plugin```



# Network Services
As a bare-metal kubernetes cluster, you don't automatically get things like provisioned load balancers from GCP or AWS.   As a result, most of your LoadBalancer services will never receive an "externalIP" and will not work properly.

We can fix this by deploying MetalLB to our cluster, which is pretty straight forward.

## Install MetalLB from Manifests
```
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.3/config/manifests/metallb-native.yaml
```

You can also use helm, see the MetalLB docs.

## Configure an IP Range
On this cluster I've assigned the routable IP range in the 192.168.8.10-192.168.8.254 range.   

At this point we're getting into cluster config, and you should have a git repo and a directory to hold these  configurations.

Make the file ***metallb-conf.yaml***:
```
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.8.10-192.168.8.254
  
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: example
  namespace: metallb-system
```

And apply it:  ```kubectl apply -f metallb-conf.yaml```

Now you should be able to create a simple loadbalancer type service, and it will receive a routable IP address from the pool you specified.  This script defines a pool and does the L2 advertisement configuration as well.




# Resizing Disks in Xen
When creating VM's you want to use a disk of about 16gb for a basic install, and 24gb for a GPU installation.   If you used one that's too small and you're running out of space, you can resize if in Xen Orchestra and on the command line for the worker node.

## Resizing
* In XO VM view, disconnect the disk and click the current size, type the new size.   Reconnect the disk and you should get no errors.   Now SSH into the VM and ```sudo su``` to get root for the next steps.
* Check partitions: sudo lsblk
* Grow the relevant partition: sudo growpart /dev/xvda 2
* Check again: sudo lsblk
* fdisk -l
* pvresize /dev/xvda2
* lvdisplay
* lvextend -l +100%FREE /dev/almalinux/root
* xfs_growfs /dev/almalinux/root
* final check df -h

