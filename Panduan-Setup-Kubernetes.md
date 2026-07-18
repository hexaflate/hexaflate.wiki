
# Kubernetes Setup (K3s)

Menjalankan Hexaflate dengan 3 replica dan load balancing otomatis.

## Install K3s

```bash
curl -sfL https://get.k3s.io | sh -

# Setup kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config

# Verifikasi
kubectl get nodes
```

## Setup Storage

```bash
sudo mkdir -p /opt/hexaflate-data
sudo chmod -R 777 /opt/hexaflate-data
```

## Deploy

Buat `hexaflate.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hexaflate
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hexaflate
  template:
    metadata:
      labels:
        app: hexaflate
    spec:
      containers:
        - name: hexaflate
          image: ghcr.io/hexaflate/hexaflate:latest
          imagePullPolicy: Always
          args: ["--token", "YOUR_AUTH_TOKEN"]
          ports:
            - containerPort: 7630
          volumeMounts:
            - name: hexaflate-data
              mountPath: /home/appuser
      volumes:
        - name: hexaflate-data
          hostPath:
            path: /opt/hexaflate-data
            type: DirectoryOrCreate
---
apiVersion: v1
kind: Service
metadata:
  name: hexaflate
spec:
  type: NodePort
  selector:
    app: hexaflate
  ports:
    - port: 7630
      targetPort: 7630
      nodePort: 30030
```

Deploy:
```bash
kubectl apply -f hexaflate.yaml
kubectl get pods -w
```

## Test

```bash
# Cek node IP
kubectl get nodes -o wide

# Test API
curl http://<NODE-IP>:30030/health
```

## Management

```bash
# Status
kubectl get pods
kubectl logs -l app=hexaflate

# Update image
kubectl set image deployment/hexaflate hexaflate=ghcr.io/hexaflate/hexaflate:latest

# Scale
kubectl scale deployment hexaflate --replicas=6

# Restart
kubectl rollout restart deployment hexaflate
```

