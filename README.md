Om de applicatie vanaf nul te laten draaien, gebruikt u deze commando's:

```bash
git clone https://github.com/PavelsZUCLL/cloud-computing.git
cd cloud-computing
cp .env.example .env
docker compose up -d --build
docker compose ps
curl http://localhost:8000/health
docker compose down

kubectl create namespace proef
kubectl apply -f k8s/ -n proef
kubectl get pods -n proef
kubectl get services -n proef
kubectl get deployments -n proef

kubectl port-forward service/<naam-van-app-service> 8000:8000 -n proef

kubectl delete namespace proef
```