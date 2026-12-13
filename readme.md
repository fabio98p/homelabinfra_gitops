# install k3s
```
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644 --tls-san 192.168.122.132
kubectl get po -A --server=https://192.168.122.132:6443

kubectl get pods --server=https://192.168.122.132:6443
```


# local to cluster

ssh-keygen -R 192.168.122.132
scp debian@192.168.122.132:/etc/rancher/k3s/k3s.yaml ~/.kube/config

sed -i 's/127.0.0.1/192.168.122.132/' ~/.kube/config
chmod 600 ~/.kube/config

kubectl get nodes

kubectl expose deployment first-app --type=LoadBalancer --port=8080 
kubectl scale deployment/first-app --replicas=6

# intall argocd
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# configure argocd
kubectl apply -f application.yaml

# interact with ui
kubectl port-forward -n argocd svc/argocd-server 8080:443
see localhost:8080

# login
user admin
password:
❯ kubectl get secret argocd-initial-admin-secret -n argocd -o yaml
❯ echo {{password}} | base64 --decode
OhiDbvVnOYfWeLXU

