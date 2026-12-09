Om de applicatie vanaf nul te laten draaien, gebruikt u deze commando's:

```bash
git clone https://github.com/PavelsZUCLL/cloud-computing.git
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
kubectl get pods -n proef
kubectl get services -n proef
kubectl get deployments -n proef

kubectl port-forward service/<naam-van-app-service> 8000:8000 -n proef

curl http://localhost:8000/health

kubectl delete namespace proef
```