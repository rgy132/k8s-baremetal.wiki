This guide assumes a fresh, base installation of RockyLinux 9 (should also work for AlmaLinux 9), and will walk you through building a basic single-node GPU compute cluster running Kubernetes and Kubeflow with support for Nvidia GPU's.

# Bios options
It's best to disable secure boot, as it tends to interfere with things.   I had it off already, but mention it in case you're getting into some weird issues that I don't have.

# OS Basics

## Create a user
Add a non-root user and grant it sudo
```
useradd derek
groupmod -Ag wheel derek
```

## Hostname
Configure networking, and set the hostname.   In this guide we set the hostname to rl9c01 (RockyLinux9Cluster01).
```
hostname rl9c01
cat "rl9c01" >> /etc/hostname
```

## Hosts file
Now edit the hosts file to make sure it's shown here.
```
sudo vi /etc/hosts
```

Hosts:
```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 rl9c01
```

## SELinux
Selinux needs to be set to permissive.
```
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
```

## Turn off Swap
Kubernetes doesn't mesh well with Swap, if you run out of memory you want the container to crash and re-start instead of bring the cluster to a crawl.
```
swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#/g' /etc/fstab
```

## Configure firewall
By default the firewall is enabled. We need to open the relevant ports for both control plane and worker node access. Additional workers joined to the cluster do not need all these ports, but combination worker and control plane do.
```
sudo firewall-cmd --permanent --add-port=6443/tcp
sudo firewall-cmd --permanent --add-port=2379-2380/tcp
sudo firewall-cmd --permanent --add-port=10250/tcp
sudo firewall-cmd --permanent --add-port=10259/tcp
sudo firewall-cmd --permanent --add-port=10257/tcp
sudo firewall-cmd --permanent --add-port=30000-32767/tcp
sudo firewall-cmd --reload
```

Note:  If you join future workers, you really only need ports 30000-32767 and port 10250 open for pure worker nodes.   We are using a control plane and worker node all in one, so need the controlplane ports open as well as above.

## Update system
```
sudo dnf update -y
```

## Load needed modules
Kubernetes networking needs a few modules.   Load them and make them persist.
```
sudo modprobe overlay
sudo modprobe br_netfilter
sudo modprobe ip_vs
sudo modprobe ip_vs_rr
sudo modprobe ip_vs_wrr
sudo modprobe ip_vs_sh
sudo modprobe nf_conntrack

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
ip_vs
ip_vs_rr
ip_vs_wrr
ip_vs_sh
nf_conntrack
EOF
```

## ISTIO configuration
ISTIO is an ingress gateway used in Kubeflow and many other applications.  It needs additional modules to let it work properly, in particular as it needs to edit iptables.   Load these and make them persist.   This may not be necessary if you're installing network fabric like cilium or calico, but for a single node this lets it work, and network fabrics were not investigated.

Load modules:
```
sudo modprobe nf_nat
sudo modprobe xt_REDIRECT
sudo modprobe xt_owner
sudo modprobe iptable_nat
sudo modprobe iptable_mangle
sudo modprobe iptable_filter
```

Persist them:
```
sudo cat > /etc/modules-load.d/istio-iptables.conf << EOF
nf_nat
xt_REDIRECT
xt_owner
iptable_nat
iptable_mangle
iptable_filter
EOF
```

## Configure IP Tables
IPTables will block IP forwarding on virtual interfaces by default, which prevents the standard Kubernetes networking from working properly. Enable netfilter and overlay modules to allow internal routing on the Kubernetes network.   On Rocky9 you also need to set max user watches and instances as shown, this avoids a "max files" error that crops up otherwise.

```
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
fs.inotify.max_user_watches=1048576
fs.inotify.max_user_instances=1024
EOF
```

Apply sysctl params without reboot.
```
sudo sysctl --system
```

# Install NVIDIA drivers
I used the run-file NVIDIA-Linux-x86_64-535.154.05.run, which comes with CUDA 12.0 and supports most GPUs.  It does not support vGPU from what I can tell, so if you prefer datacenter drivers and vGPU then try them out, but it's outside the scope of this guide.

```
wget https://us.download.nvidia.com/XFree86/Linux-x86_64/535.154.05/NVIDIA-Linux-x86_64-535.154.05.run

sudo ./NVIDIA-Linux-x86_64-535.154.05.run
```

If successful you should get output from  ```nvidia-smi``` that matches your system.


# Install CRI-O
CRI-O is a container runtime for Kubernetes.  Other options are containerd or dockerd, but CRI-O seems to be the most reliable.   Version 1.28 is current at the time of this writing.

## Add CRIO repo
```
KUBERNETES_VERSION=v1.28

sudo cat <<EOF | sudo tee /etc/yum.repos.d/cri-o.repo
[cri-o]
name=CRI-O
baseurl=https://download.opensuse.org/repositories/isv:/kubernetes:/addons:/cri-o:/stable:/$KUBERNETES_VERSION/rpm/
enabled=1
gpgcheck=1
gpgkey=https://download.opensuse.org/repositories/isv:/kubernetes:/addons:/cri-o:/stable:/$KUBERNETES_VERSION/rpm/repodata/repomd.xml.key
EOF
```

## Install CRIO
We also install se-linux for containers (container-selinux).   This is probably optional, but its better to have it.
```
sudo dnf install -y container-selinux
sudo dnf install -y cri-o 
```



# NVidia Container Runtime
To use GPU's on the node, you need to install the Nvidia-container-toolkit and use it as the default runtime for CRI-O.

## Install repo
```
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
```

## Install
```
sudo yum install -y nvidia-container-toolkit
```

## Tell CRI-O to use nvidia-container
CRI-O will by default use runc directly, but we need it to use nvidia-container to get it working with Nvidia GPU.   Create a 99-nvidia.conf that will override the default 10-crun.conf that is included with CRI-O.  nvidia-ctk has a utility to generate the configuration, so use it like this:
```
sudo nvidia-ctk runtime configure --runtime=crio --set-as-default --config=/etc/crio/crio.conf.d/99-nvidia.conf
```

## Start & Enable CRIO
```
sudo systemctl start --now crio
sudo systemctl enable crio
```


# Install Kubernetes
We will install v1.28.  This should match the version of CRI-O that you installed above.   v1.29 it also available as of this writing, but seemed to have issues with Kubeflow.

## Add kubernetes repo
```
KUBERNETES_VERSION=v1.28

sudo cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/$KUBERNETES_VERSION/rpm/repodata/repomd.xml.key
EOF
```

## Install kubernetes
```
sudo dnf install -y kubelet kubeadm kubectl
```


## Bootstrap the cluster
Typical kubernetes, just set the node name and IP address you want.   As this is a single GPU compute node we're not going to bother with any fabric agents like Calico.   If you want to change the default network CIDR then I think you'd do it here, or it will use 10.85.0.0/16 as it's base.
```
NODE_NAME=rl9c01
sudo kubeadm init --node-name $NODE_NAME --control-plane-endpoint 192.168.13.12:6443 --pod-network-cidr=172.16.25.0/16
```

## Add host to local kube config
You need to do this to interact with the cluster.
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

If you also want to administer remotely, copy the contents of /etc/kube/admin.conf into your local computer's ~/.kube/config file.   Alternatively if you have a few kubernetes clusters then you'll need to merge them, which you can google for.

## Untaint
By default, the control plane and master nodes are tainted and will not run jobs.   But we want to allow jobs to run on this, so we untaint them.
```
NODE_NAME=rl9c01
kubectl taint nodes $NODE_NAME node-role.kubernetes.io/master-
kubectl taint nodes $NODE_NAME  node-role.kubernetes.io/control-plane-
```

## Persist Kubernetes
Kubelet should start on its own, but if it's not running or doesn't run after a reboot, you may need to start it manually.
```
sudo systemctl start kubelet
sudo systemctl enable kubelet
```

## Install nfs driver
This kubernetes node is backed by NFS from another server.   The share has been set up and exported.   Alternately, you can set up a local NFS server and serve to yourself off this server, but I don't cover that here.   Local storage and Hostpath generally don't work with dynamic provisioning, so you'll need NFS or Rook/Ceph and the appropriate CSI drivers.

### Add Repo
We use the recommended vanilla nfs csi driver according to their docs.  4.6.0 is current as of this writing.
```
cd ~ && mkdir csi-nfs-driver
cd ~/csi-nfs-driver/

git clone https://github.com/kubernetes-csi/csi-driver-nfs.git
cd csi-driver-nfs
./deploy/install-driver.sh v4.6.0 local
```

### Storage controller
Kubernetes dynamic provisioning depends on having a default storage controller class installed and working.   Typically in the cloud this would be done for you, but since this is a bare metal install we need to set it up ourselves.

You will need to edit this file to point to your nfs server and share.   We install two at once, one for achived data sets on spinning rust, and one for fast / SSD storage to actually back the containers.   NFS-Fast is bound as the default storageclass here.   If you have an alternate configuration, you'll need a defuault storage class (check ```kubectl get sc``` to verify) before installing Kubeflow.

Note:  For a larger scale cluster, NFS can be a bit problematic with contention issues.   It's recommended as the cluster grows that this migrates to Mayastor or Ceph, but NFS does work very well for a small few-node cluster.
```
cd ~/
mkdir kube-storage-classes
cd kube-storage-classes

cat > nfs-storage-classes.yaml << EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-fast
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.13.7
  share: /mnt/ssd-tank/k8s-fast/
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
 - nfsvers=3
---

apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-slow
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.13.7
  share: /mnt/tank/k8s-slow/
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
 - nfsvers=3

EOF
```

# Install Kustomize
Kustomize is a build flow facilitator that is generally handy for complex Kubernetes deployments, and we need it to install Kubeflow later.
```
cd ~ && mkdir kustomize
cd ~/kustomize/

curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh"  | bash

sudo mv kustomize /usr/bin/
```

# Install Helm
Helm is a package manager for Kubernetes to make it much easier for significant deployments.   It is used for several deployments -- We use this later for deploying our GPU's to the cluster.

```
cd ~ && mkdir helm
cd ~/helm/

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```


# Install Kubeflow
We pull the latest Kubeflow from the repo, v1.8.0 as of this writing.
```
cd ~ && mkdir kubeflow-install
cd ~/kubeflow-install

wget https://github.com/kubeflow/manifests/archive/refs/tags/v1.8.0.tar.gz
tar -xzf v1.8.0.tar.gz
cd manifests-1.8.0
```

And install it with their single-command install from the docs.
```
while ! kustomize build example | kubectl apply -f -; do echo "Retrying to apply resources"; sleep 10; done
```
This will run for a while and eventually complete and return you to the shell.

## Allow traffic ingress
Kubeflow is normally only exposed inside the cluster, but we want to put it behind a separate https reverse proxy and expose it to our network.   A few changes are needed to do this, and they're kind of a pain to do.

### Patch istio gateway with an external IP
ISTIO is an ingress controller used by Kubeflow, and by default it is set up as a nodeport.   We want it to be of type LoadBalancer and to have our local server's IP address as the ingress gateway address.   Alter below to match your server's IP address (for me, 192.168.13.12).
```
kubectl patch svc istio-ingressgateway -n istio-system -p '{"spec":{"type":"LoadBalancer", "externalIPs": ["192.168.13.12"]}}'
```

### Turn off secure cookies.
The default kubeflow apps have a setting (JWA_)APP_SECURE_COOKIES=true, and we need to change it to false since we're not using HTTPS inside the deployment.   Our architecture has a separate HTTPS proxy that handles the certificates and domains, so this is safe to do.

To fix this we have to edit each of the web applications in the kubeflow manifests files and change it.   I found three relevant files, all named params.env, and changed the secure cookies settings to "false".

The apps are
- Volumes web app (volumes-web-app)
- tensorboard web app
- jupyter web app

I don't have a great way to automate this yet, but generally you can find the right files by running the below command (in the manifests directory):
```
grep -Ril "SECURE_COOKIE" ./
```

Output for me:
```
./README.md
./apps/jupyter/jupyter-web-app/upstream/base/deployment.yaml
./apps/jupyter/jupyter-web-app/upstream/base/kustomization.yaml
./apps/jupyter/jupyter-web-app/upstream/base/params.env
./apps/tensorboard/tensorboards-web-app/upstream/base/deployment.yaml
./apps/tensorboard/tensorboards-web-app/upstream/base/kustomization.yaml
./apps/tensorboard/tensorboards-web-app/upstream/base/params.env
./apps/volumes-web-app/upstream/base/deployment.yaml
./apps/volumes-web-app/upstream/base/kustomization.yaml
./apps/volumes-web-app/upstream/base/params.env
```

Now edit the params.env files to disable secure cookies, and save them, and you're done with this step.


### Patch Device maps
The Kubeflow distribution I got for some reason has the GPU vendor selection commented out in its configmap, which disabled GPU selection in Jupyterhub.   Fix this manually by uncommenting these lines.

Open the configmap to edit it:
```
kubectl edit cm jupyter-web-app-config-h4bh7454m6 -n kubeflow
```

Uncomment the vendors definitions.   If they're already uncommented then you can save and close it.   If you don't have or plan to install any AMD GPUs you can leave the AMD part commented out.
```
vendors:
  - limitsKey: "nvidia.com/gpu"
    uiName: "NVIDIA"
  - limitsKey: "amd.com/gpu"
    uiName: "AMD"
```

Restart the deployment
```
kubectl rollout restart deployment jupyter-web-app-deployment -n kubeflow
```




# Deploy GPUs to K8s
There's a few ways to do this, but the simplest is to deploy the k8s-device-plugin repo using helm.

## Add repo
```
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update
```

## Install
We set one option: gfd.enabled=true.   This is an automatic assistant for "GPU Feature Discovery" that simplifies the configuration for us.
```
helm upgrade -i nvdp nvdp/nvidia-device-plugin   --namespace nvidia-device-plugin   --create-namespace --set gfd.enabled=true
```

## Other options
Another good option for mapping GPUs to the containers is to use the gpu-operator helm installation.   I had some issues with this initially and have not tried again, it seems to not be targeted at a RHEL9 installation. 

The below comments did not wind up working for me, but I think it was due to a CRI-O misconfiguration that's been worked out.   Leaving them for future updates on other nodes if I attempt again.

(Alternate) Install nvidia gpu operator
```
kubectl create ns gpu-operator
$ kubectl label --overwrite ns gpu-operator pod-security.kubernetes.io/enforce=privileged


helm repo add nvidia https://helm.ngc.nvidia.com/nvidia \
    && helm repo update

helm install --wait --generate-name \
    -n gpu-operator --create-namespace \
    nvidia/gpu-operator
```


# Nginx Proxy for Kubeflow
We are using a separate VM and load balancer for the kubeflow distribution, and making it available to the WAN.   For this we're using NGINX, and the reverse proxy server block looks like this.   Install certs using certbot like normal to enable HTTPS through the DMZ.

```
server {                                                
        server_name kf.<mydomain>.com;    
        location / {                                
                client_max_body_size 500M;                                 
                proxy_http_version 1.1;                                  
                proxy_set_header Upgrade $http_upgrade;                
                proxy_set_header Connection "upgrade";                     
                proxy_set_header Host $host;                               
                proxy_set_header X-Forwarded-Host $host;                   
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;                 
                proxy_set_header X-Real-IP $remote_addr;                   
                proxy_buffering off;                                       
                proxy_pass http://192.168.13.12;                      
        }
}
```

# Logging into Kubeflow
At this point, you should be able to access the kubernetes dashboard at http://192.168.13.12, and login using the default credentials.

login: 	user@example.com
password:  12341234

You should also be able to access it at your domain using the NGINX proxy using https, so try that out.


# Test a Jupyter Notebook
## nvidia-smi
Start a notebook with a GPU of the appropriate brand.   You should be able to run ```nvidia-smi``` in the terminal or python console and get an appropriate output.

## Clone repo and test
Inside your Jupyter notebook, clone this repo and run it line by line:

https://github.com/rh-aiservices-bu/getting-started-with-gpus

You should see output that matches your system setup.



# Run a GPU test

This will generate a pod named gpu-pod and do some basic CUDA vector addition to test your setup.
```
cd ~/
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  restartPolicy: Never
  containers:
    - name: cuda-container
      image: nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda10.2
      resources:
        limits:
          nvidia.com/gpu: 1 # requesting 1 GPU
  tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
EOF
```

Check that it succeeded with 
```
kubectl get pods
kubectl logs gpu-pod
```

You should see the pod "Completed" and the following output:
```
[Vector addition of 50000 elements]
Copy input data from the host memory to the CUDA device
CUDA kernel launch with 196 blocks of 256 threads
Copy output data from the CUDA device to the host memory
Test PASSED
Done
```

# Time Slicing GPU's
If you want to share your GPU's across a few different processes, you can do this by applying a configmap when you launch nvidia-device-plugin via helm.

Generate a configmap to use:
```
mkdir ~/gpu-timeslice && cd ~/gpu-timeslice
cat > timeslice.yaml <<EOF
version: v1
sharing:
  timeSlicing:
    resources:
    - name: nvidia.com/gpu
      replicas: 8
EOF
```

The "replicas" field will determine how many you can share.   Here I have a system with a single P40 and it will show 8 GPUs available after applying this configmap.


Apply it to nvidia-device-plugin using the --set-file flag:
```
helm upgrade -i nvdp nvdp/nvidia-device-plugin   --namespace nvidia-device-plugin   --create-namespace --set gfd.enabled=true --set-file config.map.config=./timeslice.yaml 
```

You should see that the deployment is upgraded:
```
Release "nvdp" has been upgraded. Happy Helming!
NAME: nvdp
LAST DEPLOYED: Sat Feb 17 01:08:03 2024
NAMESPACE: nvidia-device-plugin
STATUS: deployed
REVISION: 2
TEST SUITE: None
```

And to validate, you can run ```kubectl describe node``` and look for the GPU capacity and allocatable quantities.   In this case, we find it's 8 available, and we can now run a few different loads at once.
```
...
Allocatable:
  cpu:                40
  ephemeral-storage:  67585336823
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             131230504Ki
  nvidia.com/gpu:     8
  pods:               110
...
```


# Something went wrong!
If something goes wrong, you can nuke and reinstall.

## Kubernetes do-over
Here's the script I use to completely destroy kubernetes.   If it's FUBAR and you need it, it's handy, but only run it if you're completely out of ideas.   You may also want to delete repositories and manually delete the /var/lib/containers or other contents.   Sometimes a re-boot is needed to really get rid of everything, as the resources will be locked.
```
kubeadm reset -f
sudo rm -rf /etc/cni /etc/kubernetes /var/lib/etcd /var/lib/kubelet /var/run/kubernetes ~/.kube/*
iptables -F && iptables -X
iptables -t nat -F && iptables -t nat -X
iptables -t raw -F && iptables -t raw -X
iptables -t mangle -F && iptables -t mangle -X

dnf remove kubeadm kubectl kubelet
dnf remove cri-o cri-tools
dnf remove podman
```




## Stuck namespace
If a namespace is stuck after uninstalling it, you can usually unstick it using this script.   It removes the finalize flags to allow it to be destroyed.
```
!/bin/sh

kubectl get namespace "$1" -o json \
  | tr -d "\n" | sed "s/\"finalizers\": \[[^]]\+\]/\"finalizers\": []/" \
  | kubectl replace --raw /api/v1/namespaces/$1/finalize -f -
```

## Kubeflow
The one-line install script can be reversed to get rid of Kubeflow, but sometimes you get stuck namespaces.   This script will not self-terminate like the install one will, so watch the output for a few minutes until it seems to be repeating and no resources are remaining.   If you have stuck namespaces and hung resources you'll have to delete them manually, which can be a pain, so let it run a few extra loops just to be sure when you think it's done.

Kubeflow uninstall:
```
while ! kustomize build example | kubectl delete -f -; do echo "Retrying to delete resources"; sleep 10; done
```



# Kubeflow Auth
When installed from manifests, as we have in this guide, you have to also configure the authentication sources.

KF relies on using Dex and Istio to validate the auth, and this is a very flexible auth stack.   KF also uses "profiles", which are essentially namespaces for the applications running in the cluster that can be configured to use multiple users.

## Static Auth
By default, you have static auth set up with 'user@example.com' and '12341234' as the only login.   You can simply use this if it's a private cluster and you don't want to mess with other types of auth, or maybe you'd like to customize it.

### Adding a new user
Get the default configmap:
```
cd ~/ && mkdir kubeflow-auth && cd ~/kubeflow-auth
kubectl get configmap dex -n auth -o jsonpath='{.data.config\.yaml}' > dex-config.yaml
```

You can view this file, by default it should look like this:
```
issuer: http://dex.auth.svc.cluster.local:5556/dex
storage:
  type: kubernetes
  config:
    inCluster: true
web:
  http: 0.0.0.0:5556
logger:
  level: "debug"
  format: text
oauth2:
  skipApprovalScreen: true
enablePasswordDB: true
staticPasswords:
- email: user@example.com
  hashFromEnv: DEX_USER_PASSWORD
  username: user
  userID: "15841185641784"
staticClients:
# https://github.com/dexidp/dex/pull/1664
- idEnv: OIDC_CLIENT_ID
  redirectURIs: ["/authservice/oidc/callback"]
  name: 'Dex Login Application'
  secretEnv: OIDC_CLIENT_SECRET
```


Generate a hash using the python3-bcrypt library.
```
sudo dnf install python3-bcrypt

python -c 'import bcrypt; print(bcrypt.hashpw(b"p@55w0rD", bcrypt.gensalt(rounds=10)))'

Output:
b'$2b$10$9CI5jg/8BcHYPwhFarUEFOKwSms7IlGHMucM1KlofqUXQMikYDT.e'
```

Edit the configmap file and add additional users using the following format.  The hash is a bcrypt2 hash of the password, in this case I've used "p@55w0rD" as my (poorly selected) password hash for this example.
```
 - email: derek
 hash: $2b$10$9CI5jg/8BcHYPwhFarUEFOKwSms7IlGHMucM1KlofqUXQMikYDT.e
 username: derek
```

Now you apply the configmap, and rollout restart dex to let it take effect.   Dex lives in the "auth" namespace of the kubeflow distribution, so make sure to use the right namespace.

```
kubectl create configmap dex --from-file=config.yaml=dex-config.yaml -n auth --dry-run -oyaml | kubectl apply -f -

kubectl rollout restart deployment dex -n auth
```

You can now go back to the dex login page and log in under the new name and password.  However, you'll notice that there's still a problem, there are no namespaces assigned to you yet. Kubeflow by default will not create a new namespace on your first login, and you haven't been added to any by the default group.

Note:   This by default will not persist after re-deploying the installation.

### Adding namespaces
Namespaces are used to group users or experiments, and are typically set up for various groups.   Kubeflow manages namespaces through the application of profiles (see them with ```kubectl get profile -n kubeflow```.  There are a few ways to handle namespaces including both automatic generation and manually generating.

#### Automatic - Kubeflow makes new namespaces on a users first login.
This is great if you want each user to have an individual way to run experiments and share them with other people, but is disabled by default.   When going this route, users will have full control of their own namespaces and can add collaborators.

To enable this, you have to edit the manifests and redeploy the kubeflow application.

```
vi ~/kubeflow-install/manifests/apps/centraldashboard/upstream/base/params.env
[set CD_REGISTRATION_FLOW=true and save the file]
```

And now re-deploy Kubeflow using the single-line deployment.
```
cd ~/kubeflow-install/manifests
while ! kustomize build example | kubectl apply -f -; do echo "Retrying to apply resources"; sleep 10; done
```

Now go login again and you'll see a workflow initialize to allow you to create a default namespace as the new user.

Note:  A full re-deployment like this will alter any settings you've applied that were not done inside the manifests directory (GPU vendor configuration, for example).   Go back and repeat those steps as needed to restore functionality, or edit the appropriate files in the manifest to make them persist.   This also will wipe out configmap edits for dex, for example, so you may need to re-add these users to persist them if doing manual administration like this.


#### Manual - You create the namespace and assign the users.
I want to make a new profile called "machine-learning", and deploy it to the cluster as a shared namespace for all my data scientists to collaborate on.  We will also allow the users to create a default "private" namespace as per step 1, these two can be deployed together.

Create the profile from a template, and assign it to our new user, who will be the namespace owner and administrator.   In the KF docs you can also find ways to set up limits here for CPU, disk space, or GPU usage, but we do not add any in this example.
```
cd ~/kubeflow-auth/
cat > profile1.yaml <<EOF
apiVersion: kubeflow.org/v1beta1
kind: Profile
metadata:
  name: machine-learning
spec:
  owner:
    kind: User
    name: derek   # replace with the email of the user
EOF
```

And now simply create the file (or apply it, if it already exists)
```
kubectl create -f profile.yaml

kubectl apply -f profile.yaml  #if you are modifying the profile
```

Now go log in as the new user and you should see the profile (namespace) available.   If you wish to invite other users, you can do this from the dashboard in the "Manage Contributors" bar, or do it with role bindings.

### Managing profiles manually
You can use a combination of Role Binding and Authorization Policies to manage users and profiles manually from kubectl.   This is probably not ideal for a basic cluster like we have set up here, but is useful if you want to start linking to external auth services.

The owner can add users using the "Manage Contributors" link in the dashboard, and invite them by e-mail, or you can do it from the administration by creating cluster role bindings.   The user derek has (in the dashboard) added the user@example.com to his machine-learning namespace already, but we will add a new user named "derek2" and bring it in here as well from the command line.

Documentation here: https://v1-5-branch.kubeflow.org/docs/components/multi-tenancy/getting-started/


# External Auth Providers
We ultimately want to use Kubeflow with an external auth provider, so anybody in the git repository can also use Kubeflow with the same login.   The docs on how to do this are pretty sparse unfortunately.


## Azure OIDC Provider
Docs here: https://v1-7-branch.kubeflow.org/docs/distributions/azure/authentication-oidc/

## LDAP / AD
I don't have an LDAP or AD controller, but the docs here look to cover it:

https://v0-7.kubeflow.org/docs/started/k8s/kfctl-existing-arrikto/#log-in-with-ldap-active-directory


## O-Auth2
I have an OAuth2 provider set up on the network already using Authentik, so we will use that.


### Get the Dex configmap
```
cd ~/kubeflow-auth
kubectl get configmap dex -n auth -o jsonpath='{.data.config\.yaml}' > dex-oauth2-config.yaml
```

### Edit the file
Black magic here.


### Apply the new Config
```
kubectl create configmap dex --from-file=config.yaml=dex-config-final.yaml -n auth --dry-run -oyaml | kubectl apply -f -
```


## Auth provider
I have gitea set up with some users already, and want to link them to Kubeflow.  I'd also like to link in a SAML user system to simulate using an AD account to permit users.

## Kubeflow auth method
Kubeflow intends for you to use Dex and Istio to connect to external auth providers.   By default it is set to use static passwords as added / modified in the previous sections.

## Pre-Requisites
HTTPS is required.

## Dex Edits
