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
### Create kustomization.yaml in current working directory with the contents
```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  # Find the latest tag here: https://github.com/ansible/awx-operator/releases
  - github.com/ansible/awx-operator/config/default?ref=<tag>
  # Add this extra line:
  #- awx-namespace.yaml

# Set the image tags to match the git version from above
images:
  - name: quay.io/ansible/awx-operator
    newTag: <tag>

# Specify a custom namespace in which to install AWX
namespace: awx
```
Change tag to reflect the current release number

### Apply Kustomization to install AWX-Operator
`./kustomize build . | kubectl apply -f -`

### View pods 
`kubectl get pods -n awx`

### Set namespace
`kubectl config set-context --current --namespace=awx`

### create awx-namespace.yaml with the contents in the other file.
```
---
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx-namespace
spec:
  service_type: nodeport
  ingress_type: ingress
  ingress_tls_secret: awx-ssl-secret
  hostname: <hostname>
```

### Uncomment the following line in kustomization.yaml
`#- awx-namespace.yaml`

### Reapply kustomization
`./kustomize build . | kubectl apply -f -`

### View the operator beginning to create resources
`kubectl get pods -l "app.kubernetes.io/managed-by=awx-operator"`

### View running services the operator is spinning up.
`kubectl get svc -l "app.kubernetes.io/managed-by=awx-operator"`

## Setup ingress and egress access
### Create ingress.yaml
```
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: awx-ingress
  annotations:
spec:
  rules:
    - host: <hostname>
      http:
        paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: awx-namespace-web
              port:
                number: <replace with port #>
```

### Create egress.yaml
```
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-all-egress
spec:
  podSelector: {}
  egress:
  - {}
  policyTypes:
  - Egress
```

### Add the new files to kustomization.yaml
```
- awx-namespace.yaml
- ingress.yaml
- egress.yaml
```

### Reapply kustomization
`./kustomize build . | kubectl apply -f -`

## There is a bug that forces migrations to have to be run manually on new intall
### Get shell access to the web container in the main AWX Pod
`kubectl exec -i -t <awx-pod-name> --container awx-namespace-web -- /bin/bash`

### Manaully run migrations
`awx-manage migrate --noinput`

## Request TLS Cert
### Create CSR
`openssl req -newkey rsa:4096 -nodes -keyout awxpriv.key -out awxcsr.csr`

### Obtain certificate from Issuer

### Generate kubernetes secret
`kubectl create secret tls awx-ssl-secret --cert=awxpub.cer --key=awxpriv.key`

### Get admin password
`kubectl get secret awx-namespace-admin-password -o jsonpath="{.data.password}" | base64 --decode`
