# Task 3: Scale the Tic-Tac-Toe App

## What this does

Kubernetes adds more Tic-Tac-Toe app copies when CPU use is high. It keeps at least 2 and no more than 10 app copies. MongoDB stays at 1 copy.

## Before you start

- Start Docker Desktop and its Kubernetes cluster.
- Open PowerShell in this folder.
- Check that Kubernetes is connected:

```powershell
kubectl get nodes
```

The node should show `Ready`.

## 1. Turn on CPU measurements

The autoscaler needs CPU measurements to decide when to add app copies. Check whether they are available:

```powershell
kubectl top pods
```

If this says the Metrics API is unavailable, install Metrics Server:

```powershell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

This Docker Desktop lab also needed the following setting because its kubelet certificate was not trusted:

```powershell
kubectl patch deployment metrics-server -n kube-system --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment/metrics-server -n kube-system
kubectl top pods
```

**Local test only:** this setting skips checking the kubelet certificate. Do not use it on a production cluster.

## 2. Start the app and autoscaler

Run these commands from this folder:

```powershell
kubectl apply -f ttt-deploy.yml
kubectl apply -f ttt-service.yml
kubectl apply -f ttt-hpa.yml
```

Check that the app starts with 2 copies, MongoDB has 1 copy, and the autoscaler is active:

```powershell
kubectl get deployments,pods,services,hpa
kubectl get service ttt-service
```

The autoscaler watches CPU use and controls only `ttt-deployment`. Its CPU target is 50% of the app's 100m CPU request. It can scale the app from 2 to 10 copies.

## 3. Send test traffic

Run Apache Bench inside the cluster to send 50,000 requests to the app:

```powershell
kubectl run hpa-ab --image=alpine:3.21 --restart=Never --command -- sh -c 'apk add --no-cache apache2-utils && ab -n 50000 -c 20 http://ttt-service:3000/'
```

While it runs, open another PowerShell window and watch the autoscaler and app copies:

```powershell
kubectl get hpa ttt-hpa -w
kubectl get pods -l app=ttt-app -w
```

When the test finishes, read its results:

```powershell
kubectl logs hpa-ab
```

## What happened in this test

- Apache Bench sent 50,000 requests in 44.5 seconds. No requests failed. The average was 1,123 requests per second.
- CPU use reached 494% against the 50% target. Kubernetes increased the app from 2 to 4, then 8, then 10 copies. It did not go above 10.
- MongoDB stayed at 1 copy.
- After the test, CPU use fell to 3%. The app was still at 10 copies while Kubernetes waited before scaling down.
- A first test with 100 simultaneous requests had connection errors. The 20-at-a-time test above completed successfully.

## 4. Remove the test pod

```powershell
kubectl delete pod hpa-ab --ignore-not-found
```

To remove the Kubernetes exercise later:

```powershell
kubectl delete -f ttt-hpa.yml
kubectl delete -f ttt-service.yml
kubectl delete deployment ttt-deployment ttt-mongo
kubectl delete pvc ttt-mongo-pvc
kubectl delete pv ttt-mongo-pv
```

The PV keeps its files when the PV object is removed.

## Files in this folder

- `ttt-deploy.yml` — app, MongoDB, and saved database storage.
- `ttt-service.yml` — network access to the app and MongoDB.
- `ttt-hpa.yml` — app scaling rules.
- `app/` and `Dockerfile` — copied Tic-Tac-Toe app files.

## More information

[Kubernetes: Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
