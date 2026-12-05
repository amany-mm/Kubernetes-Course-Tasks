# Task Session 3 & 4

To build Task Session 3 & 4, start by clearing out the old Task 2 objects and `/data/webapp-mysql` on `minikube-m02`, build and load the task3 images, set up the `dev-user` client certificate and RBAC permissions, stage the updated manifests in a working folder, and package them into the `webapp-stack` Helm chart before installing release webapp as `dev-user`.

## Steps 1 & 2: Reset Task 2 Objects and Load task3 Images

Run these admin commands first so Helm can manage the new resources cleanly and `mysql-write` starts with a clean data directory:

```bash
minikube start
kubectl get pods -n kube-system -l k8s-app=calico-node

kubectl config use-context minikube
kubectl delete -n webapp-stack ingress/webapp-ingress \
  deploy/webapp-api deploy/mysql svc/webapp-api svc/mysql \
  configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
kubectl delete pv mysql-pv
minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
```

From the task folder containing `webapp/` and `mysql/`, build and load the task3 images while keeping task2:

```bash
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image ls

```

Verify that both `task2` and `task3` tags for `webapp-api` and `webapp-mysql` appear in `minikube image ls`.

## Steps 3, 4 & 5: Create dev-user Certificate, RBAC, and Kubeconfig Context

# Step 3: Create the user `dev-user`

Generate the key and CSR for `dev-user` (`CN=dev-user`, `O=webapp-devs`), sign it via a Kubernetes `CertificateSigningRequest`, and save `dev-user.crt`:

```bash
# On Linux/macOS (or Git Bash with MSYS_NO_PATHCONV=1)
openssl genrsa -out dev-user.key 2048
openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=webapp-devs"

CSR_B64=$(base64 < dev-user.csr | tr -d '\n')
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: dev-user
spec:
  request: ${CSR_B64}
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 2592000
  usages:
    - client auth
EOF

kubectl certificate approve dev-user
kubectl get csr dev-user
kubectl get csr dev-user -o jsonpath='{.status.certificate}' | base64 -d > dev-user.crt
```

# Step 4: Give the user rights (as admin)

Create the namespace `webapp-stack` (if removed), the `webapp-developer` Role and `RoleBinding` inside `webapp-stack`, and the `pv-manager` ClusterRole and ClusterRoleBinding for cluster-scoped PersistentVolumes:

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-authorization.yaml
```

### Testing

```bash
kubectl api-resources | grep -E "networkpolicies|ingresses|deployments"

kubectl auth can-i create deployments -n webapp-stack --as dev-user # yes
kubectl auth can-i create persistentvolumes --as dev-user # yes
kubectl auth can-i get nodes --as dev-user # no
```

![Testing](./images/4-dev-user-rights-added.png)

# Step 5: Add the user to your kubeconfig

Add a cluster `k8s-lab` and `dev-user@k8s-lab` to your kubeconfig and switch to `dev-user@k8s-lab`

```bash
SERVER_URL=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
CA_PATH="$HOME/.minikube/ca.crt"

kubectl config set-cluster k8s-lab \
  --server="$SERVER_URL" \
  --certificate-authority="$CA_PATH" \
  --embed-certs=true

kubectl config set-credentials dev-user \
  --client-certificate=dev-user.crt \
  --client-key=dev-user.key \
  --embed-certs=true

kubectl config set-context dev-user@k8s-lab \
  --cluster=k8s-lab \
  --user=dev-user \
  --namespace=webapp-stack

kubectl config use-context dev-user@k8s-lab
kubectl auth whoami
```

### Testing

```bash
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'   # API server address
kubectl config get-contexts    # check: dev-user@k8s-lab is current
kubectl auth whoami            # check: dev-user, group webapp-devs
```

![Testing](./images/5-dev-usr-added_to_kubeconfig.png)

# Steps 6 – 12: Stage Manifests and Build the Helm chart

Build the Helm Chart first (step 12) then override it's configurations and templates by your manifests(step 6 -11)

## Step 12: Build the Helm chart

Create the chart skeleton and remove the default templates:

```bash
helm create webapp-stack
rm -rf webapp-stack/templates/*
```

## Step 6 : Update the Secret and the ConfigMap

Write `webapp-stack/values.yaml` with the required defaults

Create the template files inside `webapp-stack/templates/` (do not apply them directly with `kubectl apply` before Helm installs them)

Add `webapp-stack/templates/secret-configmap.yaml`

## Step 7 : Create the PV and PVC

Add `webapp-stack/templates/storage.yaml`

## Step 8 : Create the write server `mysql-write`

Add `webapp-stack/templates/mysql-write.yaml`

## Step 9 : Create the read servers `mysql-read`

Add `webapp-stack/templates/mysql-read.yaml`

## Step 10 : Update the app

Add `webapp-stack/templates/webapp-api.yaml`

## Step 11 : Create the NetworkPolicy

Add `webapp-stack/templates/networkpolicy-ingress.yaml`

Lint and render the chart before installing:

```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack     # check the rendered YAML
```
Verify that `helm lint webapp-stack` passes with zero errors and `helm template` renders all Kubernetes resources cleanly.

![Testing](./images/12-helm-lint.png)

# Step 13: Install as `dev-user` and Verify

Install the chart as release `webapp` in `webapp-stack`, from the `dev-user` context.


```bash
kubectl config current-context
helm install webapp ./webapp-stack -n webapp-stack
```

```bash                     # check: dev-user@k8s-lab
kubectl get pods -n webapp-stack -w                    # Ctrl+C to stop
kubectl logs deploy/mysql-read -n webapp-stack         # look for the replication messages
helm list -n webapp-stack                              # check: webapp deployed
helm status webapp -n webapp-stack                     # shows the NOTES of the chart
```
![Testing](./images/13-Install-helm-chart-as-dev-user.png)
![Testing](./images/13.2-Install-helm-chart-as-dev-user.png)

Open the app through the Ingress as in Task 2. `dev-user` can't port-forward in `ingress-nginx`, so use the admin context:

In a second terminal, port-forward the Ingress Controller using the `minikube` admin context:

```bash
kubectl --context minikube port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80   # second terminal
```
1.Check Terminal 2 Output and Listening Port 8080
Verification: Terminal 2 prints Forwarding from `127.0.0.1:8080 -> 80` (`and [::1]:8080 -> 80`) without exiting, and the check shows a process listening on `127.0.0.1:8080`.

2.Send a Test Request Through Port 8080
```bash
curl -i -s http://localhost:8080/api/info | head -n 15
echo ""
```
![Testing](./images/13.3-Install-helm-chart-as-dev-user.png)


# Verification

Run as `dev-user` unless the row says admin.

## 1. Identity

```bash
kubectl auth whoami 
```
Expected: `dev-user`, group `webapp-devs`
![Verification](./images/verification/1.Identity.png)

## 2. Rights inside

```bash
kubectl auth can-i create ingresses -n webapp-stack
kubectl auth can-i create persistentvolumes
```
Expected: yes, yes
![Verification](./images/verification/2.Rights-inside.png)

## 3. No rights outside

```bash
kubectl get nodes
```
Expected: Forbidden
![Verification](./images/verification/3.No-rights-outside.png)

## 4. Release

```bash
helm list -n webapp-stack
```
Expected : `webapp`, `deployed`
![Verification](./images/verification/4.Release.png)

## 5. Objects
```bash
kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack
```
Expected : 3 Deployments, 3 Services, `mysql-pvc`, `mysql-secret`, `webapp-config`, `webapp-ingress`, `mysql-allow-app`
![Verification](./images/verification/5.Objects.png)

## 6. Replicas and images
```bash
kubectl get deploy -n webapp-stack -o wide
```
Expected : `webapp-api 2/2`, `mysql-write 1/1`, `mysql-read 2/2`, tag `task3`
![Verification](./images/verification/6.Replicas-and-images.png)

## 7. Folders (admin)
```bash
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql /data/webapp-mysql/read
```
Expected : `read write`, one folder per read Pod
![Verification](./images/verification/7.Folders(admin).png)

## 8. Replication
```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c \
  'mysql -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"' | \
  grep -E "Replica_IO_Running|Replica_SQL_Running|Source_Log_File|Read_Source_Log_Pos|Exec_Source_Log_Pos|Seconds_Behind_Source|Last_IO_Errno|Last_SQL_Errno"```
```
Expected: `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`

![Verification](./images/verification/8.Replication.png)

## 9. Read-only replica
```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE test"'
```
Expected: `ERROR 1290 ... --super-read-only`
![Verification](./images/verification/9.Read-only-replica.png)

## 10.App config
```bash
kubectl exec -n webapp-stack deploy/webapp-api -- env
```
Expected: `MYSQL_WRITE_HOST`, `MYSQL_READ_HOST`, no `MYSQL_HOST`
![Verification](./images/verification/10.App-config.png)

## 11. App info
```bash
curl http://localhost:8080/api/info
```
Expected : `"version": "task3"`, `write_db read_only: 0`, `read_db read_only: 1`
![Verification](./images/verification/11.App-info.png)

## 12. Write / read
```bash
curl -s -X POST http://localhost:8080/api/messages \
  -H "Content-Type: application/json" \
  -d '{"author":"student","content":"hello"}'
echo ""
curl -s http://localhost:8080/api/messages
echo ""
```
Expected : `written_to: mysql-write-...`, then your message with `served_by: mysql-read-...`
![Verification](./images/verification/12.Write-read.png)

## 13. App reaches MySQL
```bash
kubectl exec -n webapp-stack deploy/webapp-api \
  -- python -c "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"
```
Expected: `connected`
![Verification](./images/verification/13.App-reaches-MySQL.png)

## 14. Others blocked
```bash
kubectl run nettest -n webapp-stack \
  --rm -it --restart=Never --image=busybox:1.36 -- nc -zv -w 3 mysql-write 3306
```
Expected: Timeout
![Verification](./images/verification/14.Others-blocked.png)

## 15. Helm values
```bash
helm upgrade webapp ./webapp-stack -n webapp-stack --set app.replicaCount=3

kubectl get deploy webapp-api -n webapp-stack
```
Expected: `READY 3/3` (`helm rollback webapp -n webapp-stack` to undo)
![Verification](./images/verification/15.Helm-values.png)