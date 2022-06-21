### Install EPEL repository on Rocky Linux
```
sudo dnf install git epel-release
sudo dnf upgrade
```

### Install snapd
```
sudo dnf install snapd
sudo systemctl enable --now snapd.socket
# Enables classic snap support
sudo ln -s /var/lib/snapd/snap /snap
```
### Install and configure microk8s
```
sudo snap install microk8s --classic
sudo usermod -a -G microk8s <username>
microk8s enable storage dns ingress
sudo snap alias microk8s.kubectl kubectl
```
### Install Kustomization
```
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh"  | bash
```
# Create kustomization.yaml in current working directory with the contents
./kustomize build . | kubectl apply -f -

# View pods 
kubectl get pods -n awx

# Set namespace
kubectl config set-context --current --namespace=awx

# create awx-uis.yaml with the contents in the other file. Make sure to uncomment section in kustomzation.yaml to enable the file as well

./kustomize build . | kubectl apply -f -

# View the operator beginning to create resources
kubectl get pods -l "app.kubernetes.io/managed-by=awx-operator"

# View running services the operator is spinning up.
kubectl get svc -l "app.kubernetes.io/managed-by=awx-operator"
