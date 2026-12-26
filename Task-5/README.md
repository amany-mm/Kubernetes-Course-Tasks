# Task Session 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

## Description:
Take the Task 3 Helm chart to production:

- Add **probes**: Kubernetes must know when each Pod is alive and when it is ready for traffic.
- Release with **zero downtime**: a rolling update that never drops below the wanted replicas, and a Pod that shuts down gracefully.
- Add a **PodDisruptionBudget**, then **drain a node** without taking the app down.
- Move the chart into **Git** and let **Argo CD** deploy it: a change in Git is a release, a manual change is reverted, and `git revert` is the rollback.
- Release the new app image **`webapp-api:task5`** through Git, while a client keeps calling the app.

The new app (`webapp/`) is provided in this folder. MySQL keeps the `webapp-mysql:task3` image.

## Steps:
## 1. Prepare Cluster, Image & Helm Chart (Steps 1–5)


### 1. Prepare the cluster (as admin)

- Start the cluster if it is stopped. Check that the Task 3 release still runs.

```bash
minikube start
kubectl config use-context minikube
helm list -n webapp-stack                       # check: webapp deployed
kubectl get pods -n webapp-stack
```
![](./images/1.Prepare-the-cluster.png)

### 2. Build and load the task5 app image

- Run the commands from **this** task's folder. Keep the `task3` images: you will release from `task3` to `task5`, and roll back to `task3`.

```bash
docker build -t webapp-api:task5 ./webapp
minikube image load webapp-api:task5
minikube image ls | grep webapp                 # check: webapp-api task3 and task5, webapp-mysql task3
```
![](./images/2.Build-and-load-the-task5-app-image.png)


### 3. Add probes to the chart
Work in your Task 3 chart folder `webapp-stack`.

#### Requirements:
- **`webapp-api`** (port `8000`):

| Probe | Check | Settings |
|-------|-------|----------|
| `startupProbe` | `httpGet` `/health` | `periodSeconds: 2`, `failureThreshold: 30` |
| `livenessProbe` | `httpGet` `/health` | `periodSeconds: 10`, `failureThreshold: 3` |
| `readinessProbe` | `httpGet` **`{{ .Values.app.readinessPath }}`** | `periodSeconds: 5`, `failureThreshold: 2` |

- Add `app.readinessPath: /ready` to `values.yaml`. It is a value because the `task3` image has no `/ready`: your first Git version will use `/health`, the release to `task5` switches to `/ready`.
- **`mysql-write` and `mysql-read`:** `livenessProbe` with `mysqladmin ping`, `readinessProbe` with `SELECT 1`, both `exec`. Add a `startupProbe` (`mysqladmin ping`, `periodSeconds: 5`, `failureThreshold: 36`): the first start creates the database and can take a minute.

- 💡 Liveness answers "is it alive?" (fail → restart). Readiness answers "can it take traffic now?" (fail → removed from the Service, no restart). Startup holds both back until the app has booted.
- 💡 Never check the database in the liveness probe: if MySQL is slow for a minute, every app Pod restarts at the same time.
- 💡 Skeleton of an `exec` probe that needs an environment variable:

  ```yaml
  livenessProbe:
    exec:
      command: ["sh", "-c", 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"']
    periodSeconds: 10
    timeoutSeconds: 5
  ```

#### Detailed steps:
- Copy your `Task-3` chart folder `webapp-stack` into `Task-5`
- Update `webapp-stack/values.yaml`. Add `readinessPath: /ready` under `app` while keeping your existing `mysqlWrite`, `mysqlRead`, `mysql`, and `storage` settings.

```yaml
app:
  replicaCount: 2
  image:
    repository: webapp-api
    tag: task3
  pullPolicy: IfNotPresent
  readinessPath: /ready
  service:
    port: 80
    targetPort: 8000
  env:
    APP_TITLE: "hello in MLOPS MENA COMMUNITY"
    APP_ENV: "dev"
    MYSQL_WRITE_HOST: "mysql-write"
    MYSQL_READ_HOST: "mysql-read"
    MYSQL_PORT: "3306"
    MYSQL_DATABASE: "webapp"

mysqlWrite:
  replicaCount: 1
  image:
    repository: webapp-mysql
    tag: task3
  pullPolicy: IfNotPresent

mysqlRead:
  replicaCount: 2
  image:
    repository: webapp-mysql
    tag: task3
  pullPolicy: IfNotPresent

mysql:
  auth:
    rootPassword: "rootpass123"
    appUser: "webapp"
    appPassword: "webapp123"
    replicationUser: "repl"
    replicationPassword: "repl123"

storage:
  nodeName: "minikube-m02"
  hostPath: "/data/webapp-mysql"
  pv:
    size: "2Gi"
  pvc:
    size: "2Gi"
```
### 4. Release with zero downtime

In the `webapp-api` Deployment template:

- `strategy`: `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`.
- `terminationGracePeriodSeconds: 30`.
- A `preStop` hook that runs `sleep 5`.
- An env variable `APP_VERSION: {{ .Values.app.image.tag | quote }}`, so `/api/info` shows the tag you deployed.

- `maxSurge: 1` adds one new Pod at a time; `maxUnavailable: 0` never removes an old Pod before a new one is **ready**. The readiness probe decides what "ready" means.
-  When a Pod is deleted, it leaves the Service endpoints and gets `SIGTERM` at almost the same moment. The `preStop` sleep gives the Ingress Controller time to stop sending it requests.
-  Skeleton:

  ```yaml
  lifecycle:
    preStop:
      exec:
        command: ["sleep", "5"]
  ```
#### Detailed steps :
- Update deployment template (`webapp-stack/templates/webapp-api.yaml`), add `APP_VERSION`, rolling update settings, `terminationGracePeriodSeconds: 30`, `preStop (sleep 5)`, and the three HTTP probes (`startupProbe`, `livenessProbe`, `readinessProbe`).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-api
  namespace: {{ .Release.Namespace }}
spec:
  replicas: {{ .Values.app.replicaCount }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: webapp-api
  template:
    metadata:
      labels:
        app: webapp-api
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: webapp-api
          image: "{{ .Values.app.image.repository }}:{{ .Values.app.image.tag }}"
          imagePullPolicy: {{ .Values.app.pullPolicy }}
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: webapp-config
          env:
            - name: APP_VERSION
              value: {{ .Values.app.image.tag | quote }}
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: app-user
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: app-password
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "5"]
          startupProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: {{ .Values.app.readinessPath | quote }}
              port: 8000
            periodSeconds: 5
            failureThreshold: 2
```

- Put `startupProbe`, `livenessProbe`, and `readinessProbe` on the container (`spec.template.spec.containers[0]`, at the same indentation level as `volumeMounts`, `env`, and `ports`) inside both `mysql-write.yaml` and `mysql-read.yaml`. using `exec` against `127.0.0.1` (`mysqladmin ping` for startup/liveness and `SELECT` 1 for readiness).

```yaml
startupProbe:
  exec:
    command: ["sh", "-c", 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"']
  periodSeconds: 5
  failureThreshold: 36
  timeoutSeconds: 5
livenessProbe:
  exec:
    command: ["sh", "-c", 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"']
  periodSeconds: 10
  failureThreshold: 3
  timeoutSeconds: 5
readinessProbe:
  exec:
    command: ["sh", "-c", 'mysql -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SELECT 1"']
  periodSeconds: 5
  failureThreshold: 3
  timeoutSeconds: 5
```
  - Shell Invocation (`/bin/sh -c`): Kubernetes exec probes do not invoke a shell by default. Wrapping the command in `/bin/sh -c` ensures the `$MYSQL_ROOT_PASSWORD` environment variable expands properly inside the container.

  - Startup Buffer: The `startupProbe` allows up to 150 seconds (`30 * 5s`) for `MySQL` to initialize data directories or recover from a crash before `livenessProbe` takes over.

  - Readiness vs. Liveness: `mysqladmin ping` checks if the daemon is alive, while `SELECT 1` ensures the SQL engine is actually accepting queries before routing traffic to the pod.

### 5. Add a PodDisruptionBudget

- New template `templates/pdb.yaml`: PodDisruptionBudget `webapp-api`, `minAvailable: {{ .Values.app.pdb.minAvailable }}`, selector `app: webapp-api`.

- Add `app.pdb.minAvailable: 1` to `values.yaml`.

- A PDB limits voluntary disruptions (a drain, a node upgrade): `kubectl drain` waits instead of evicting the last ready Pod. It does not protect against a node crash.

#### Detailed steps:

- Create `webapp-stack/templates/pdb.yaml`:
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-api
  namespace: {{ .Release.Namespace }}
spec:
  minAvailable: {{ .Values.app.pdb.minAvailable }}
  selector:
    matchLabels:
      app: webapp-api
```

- Update `webapp-stack/values.yaml`. Add `pdb.minAvailable: 1` under `app`.

```yaml
app:
  replicaCount: 2
  image:
    repository: webapp-api
    tag: task3
  pullPolicy: IfNotPresent
  readinessPath: /ready
  pdb:
    minAvailable: 1
  service:
    port: 80
    targetPort: 8000
  env:
    APP_TITLE: "hello in MLOPS MENA COMMUNITY"
    APP_ENV: "dev"
    MYSQL_WRITE_HOST: "mysql-write"
    MYSQL_READ_HOST: "mysql-read"
    MYSQL_PORT: "3306"
    MYSQL_DATABASE: "webapp"

mysqlWrite:
  replicaCount: 1
  image:
    repository: webapp-mysql
    tag: task3
  pullPolicy: IfNotPresent

mysqlRead:
  replicaCount: 2
  image:
    repository: webapp-mysql
    tag: task3
  pullPolicy: IfNotPresent

mysql:
  auth:
    rootPassword: "rootpass123"
    appUser: "webapp"
    appPassword: "webapp123"
    replicationUser: "repl"
    replicationPassword: "repl123"

storage:
  nodeName: "minikube-m02"
  hostPath: "/data/webapp-mysql"
  pv:
    size: "2Gi"
  pvc:
    size: "2Gi"
```


- Lint and render-check the chart before moving to Git:
```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack | grep -E "kind:|Probe|preStop|maxSurge|minAvailable"
```
![](./images/3.Add-probes-to-the-chart.png)

# 2. GitOps Repository, Argo CD & Application (Steps 6–9)

### 6. Create the GitOps repository

- Create an **empty public** repository `webapp-gitops` on GitHub, with this layout:

```text
webapp-gitops/
├── charts/
│   └── webapp-stack/          # your chart (Chart.yaml, values.yaml, templates/)
├── environments/
│   └── dev/
│       └── values.yaml        # only what differs for this environment
└── argocd/
    └── application.yaml       # Step 9
```

- `environments/dev/values.yaml` starts on the **old** image, so the release in Step 10 is a real change:

  ```yaml
  app:
    image:
      tag: task3
    readinessPath: /health      # task3 has no /ready
  ```

```bash
git init -b main
git add . && git commit -m "webapp-stack chart, dev on task3"
git remote add origin git@github.com:<you>/webapp-gitops.git
git push -u origin main
```

-  Never commit real passwords to Git. For this course the chart's Secret uses the test passwords from Task 3; in real projects use Sealed Secrets or External Secrets.

### Detailed steps:
- Create an empty public GitHub repository named `webapp-gitops` and organize your GitOps folder structure as:
```
webapp-gitops/
├── charts/
│   └── webapp-stack/
├── environments/
│   └── dev/
│       └── values.yaml
└── argocd/
    └── application.yaml   #TODO: Step 9
```
Set `environments/dev/values.yaml` to start on `task3` and `/health` so the Step 10 release to `task5` and `/ready` is a real Git diff:

```yaml
app:
  image:
    tag: task3
  readinessPath: /health
```
Write `argocd/application.yaml` (replacing `spec.source.repoURL` with your GitHub repository):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<you>/webapp-gitops.git
    targetRevision: main
    path: charts/webapp-stack
    helm:
      releaseName: webapp
      valueFiles:
        - ../../environments/dev/values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-stack
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Push to GitHub
```bash
git init -b main
git add . && git commit -m "webapp-stack chart, dev on task3"
git remote add origin git@github.com:amany-mm/webapp-gitops.git
git push -u origin main
```
### 7. Remove the Task 3 release

- Argo CD will create the same objects, and two tools must not own one object. Remove the release, keep the namespace and the MySQL data:

```bash
helm uninstall webapp -n webapp-stack
kubectl get all -n webapp-stack                 # check: empty
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql     # check: write/ is still there
```

- 💡 Deleting the PV object does not delete the `hostPath` folder. When Argo CD creates the PV again, MySQL finds its data and your Task 3 messages come back.

![](./images/7.Remove-the-Task-3-release.png)

### 8. Install Argo CD (as admin)

- Install it with Helm in namespace `argocd`, release `argocd`, with a **pinned** chart version, and open the UI.

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo/argo-cd --versions | head -5          # pick a CHART VERSION
helm install argocd argo/argo-cd -n argocd --create-namespace --version <chart-version>
kubectl get pods -n argocd -w                               # Ctrl+C when all are Running

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8443:443   # second terminal, then https://localhost:8443 (user admin)
```

- 💡 `--version` pins the chart, so every cluster runs the same Argo CD.
- 💡 On Windows PowerShell, decode the password with `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("<value>"))`.

![](./images/8.1Install-Argo-CD(as-admin).png)
![](./images/8.2.Install-Argo-CD(as-admin).png)

### 9. Write the Application

- `argocd/application.yaml`: an `Application` named `webapp` in namespace `argocd`:

| Field | Value |
|-------|-------|
| `source.repoURL` / `targetRevision` / `path` | your repo / `main` / `charts/webapp-stack` |
| `source.helm.releaseName` | `webapp` |
| `source.helm.valueFiles` | `../../environments/dev/values.yaml` |
| `destination` | `https://kubernetes.default.svc`, namespace `webapp-stack` |
| `syncPolicy.automated` | `prune: true`, `selfHeal: true` |

- 💡 `valueFiles` paths are relative to the chart folder (`path`), so `../../` goes back to the repo root.
- 💡 Skeleton:

  ```yaml
  apiVersion: argoproj.io/v1alpha1
  kind: Application
  metadata:
    name: <name>
    namespace: argocd
  spec:
    project: default
    source:
      repoURL: <repo>
      targetRevision: <branch>
      path: <chart folder>
      helm:
        releaseName: <release>
        valueFiles: [<file>]
    destination:
      server: https://kubernetes.default.svc
      namespace: <namespace>
    syncPolicy:
      automated: { prune: true, selfHeal: true }
  ```

- Commit and push it, then create it. This is the **last** `kubectl apply` for the app.

```bash
kubectl apply -f argocd/application.yaml
kubectl get application webapp -n argocd -w     # Ctrl+C at Synced / Healthy
kubectl get pods -n webapp-stack
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80   # another terminal
curl -s http://localhost:8080/api/info          # "version": "task3"
```

- 💡 Argo CD renders the chart with `helm template` and applies the result, so `helm list` shows nothing: Argo CD, not Helm, owns the objects now.


#### Detailed Steps:
Write `argocd/application.yaml` (replacing <you> with your GitHub username):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<you>/webapp-gitops.git
    targetRevision: main
    path: charts/webapp-stack
    helm:
      releaseName: webapp
      valueFiles:
        - ../../environments/dev/values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-stack
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```
- Commit and push it, then create it. This is the **last** `kubectl apply` for the app.

```bash
git add argocd/application.yaml && git commit -m "Add Argo CD Application for webapp" && git push
kubectl apply -f argocd/application.yaml
kubectl get application webapp -n argocd -w     # Ctrl+C at Synced / Healthy
kubectl get pods -n webapp-stack
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80   # another terminal
curl -s http://localhost:8080/api/info          # "version": "task3"
```
![](./images/9.Write-the-Application.png)

## 3. Zero-Downtime Release, Self-Heal, Rollback & Node Drain (Steps 10–13)

### 10. Release `task5` through Git, with zero downtime

- In a **separate terminal**, keep calling the app every half second:

  ```bash
  while true; do curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED; sleep 0.5; done
  ```

- In `environments/dev/values.yaml`, set `tag: task5` and `readinessPath: /ready`. Commit and push.
- Argo CD checks Git about every 3 minutes. To not wait, ask it to refresh now:

```bash
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl get pods -n webapp-stack -l app=webapp-api -w     # one new Pod at a time; Ctrl+C
```

- Expected in the loop terminal: `"version":"task3"` lines, a few mixed lines, then only `"version":"task5"`, and **no `FAILED` line**.
- 💡 A new Pod gets traffic only after `/ready` answers, and an old Pod stops only after a new one is ready. That is the whole zero-downtime release.

#### Detailed steps:

Start the continuous request loop in a separate terminal:
```bash
while true; do curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED; sleep 0.5; done
```

Update `environments/dev/values.yaml` to `tag: task5` and `readinessPath: /ready`, commit, push, and trigger an immediate refresh in Argo CD:

```bash
git add environments/dev/values.yaml
git commit -m "Release webapp-api:task5 with /ready probe"
git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl get pods -n webapp-stack -l app=webapp-api -w
```

![](./images/10.Release-`task5`-through-Git-with-zero-downtime.png)

### 11. Self-heal: a manual change is reverted

```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w          # 5, then back to 2 within seconds; Ctrl+C
```

- 💡 With `selfHeal: true`, `kubectl edit` and `kubectl scale` are not fixes any more: change Git instead.

#### Detailed steps :

Scale `webapp-api` manually to `5` replicas and watch Argo CD restore `2`:

```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w
```
Verification: Replicas briefly rise to `5` and return to `2/2` automatically.

![](./images/11.Self-heal:a-manual-change-is-reverted.png)

### 12. Roll back with `git revert`

```bash
git revert --no-edit HEAD && git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
curl -s http://localhost:8080/api/info          # "version": "task3" again
git log --oneline                               # the release and its rollback are both commits
```
![](./images/12.Roll-back-with-`git-revert`.png)

- Release `task5` again (revert the revert, or edit the file and push): the rest of the task runs on `task5`.

Re-apply `task5` (`git revert --no-edit HEAD && git push` or edit `environments/dev/values.yaml` back to `task5` and `/ready`, push, and refresh `webapp`) so the cluster stays on `task5`.

```bash
git revert --no-edit HEAD && git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
curl -s http://localhost:8080/api/info          # "version": "task5" again
git log --oneline                               # the release and its rollback are both commits
```
![](./images/12.1.Roll-back-with-`git-revert`.png)

### 13. Drain a node without downtime (as admin)

- Find a node that runs a `webapp-api` Pod and is **not** `minikube-m02` (the MySQL data is pinned there):

```bash
kubectl get pods -n webapp-stack -o wide
kubectl get pdb webapp-api -n webapp-stack                # ALLOWED DISRUPTIONS 1
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n webapp-stack -l app=webapp-api -o wide # both Pods on other nodes
kubectl uncordon <node>
```

- Keep the loop from Step 10 running during the drain. If the Ingress Controller Pod was on that node, restart the `port-forward` after it moves.
- 💡 `cordon` stops new Pods, `drain` evicts the Pods (respecting the PDB), `uncordon` puts the node back in service. Pods do not move back by themselves.

- Verification: `webapp-api` Pods reschedule onto remaining nodes without `FAILED` lines in the loop, and `kubectl get nodes` shows all nodes `Ready` and uncordoned.

![](./images/13.Drain-a-node-without-downtime(as-admin).png)


## Verification
Run as admin.

### 1. Argo CD
```bash
kubectl get pods -n argocd
```
Expected result : `all` Running

![](./images/verificaion/1.Argo-CD.png)

### 2. Application

```bash
kubectl get application webapp -n argocd
```
Expected result : `Synced`, `Healthy`
![](./images/verificaion/2.Application.png)


### 3. No Helm release

```bash
helm list -n webapp-stack
```
Expected result : empty (Argo CD owns the objects)

![](./images/verificaion/3.No-Helm-release.png)


### 4. App probes

```bash
kubectl get deploy webapp-api -n webapp-stack -o jsonpath='{.spec.template.spec.containers[0].readinessProbe.httpGet.path} {.spec.template.spec.containers[0].livenessProbe.httpGet.path}'
```
Expected result : `/ready` `/health`

![](./images/verificaion/4.App-probes.png)

### 5. MySQL probes

```bash
kubectl describe deploy mysql-read -n webapp-stack | grep -E "Liveness|Readiness|Startup"
```
Expected result: three probes, `exec`

![](./images/verificaion/5.MySQL-probes.png)


### 6. Rollout settings

```bash
kubectl get deploy webapp-api -n webapp-stack -o jsonpath='{.spec.strategy.rollingUpdate}'
```

Expected result: `maxSurge` `1`, `maxUnavailable` `0`

![](./images/verificaion/6.Rollout-settings.png)

### 7. preStop

```bash
kubectl get deploy webapp-api -n webapp-stack -o jsonpath='{.spec.template.spec.containers[0].lifecycle.preStop.exec.command}'
```
Expected result: `["sleep","5"]`

![](./images/verificaion/7.preStop.png)

### 8. Ready endpoint

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8000/ready').read())"
```
Expected result : `{"status":"ready"}`

![](./images/verificaion/8.Ready-endpoint.png)

### 9. Version

```bash
curl http://localhost:8080/api/info
```
Expected result: `"version": "task5"`

![](./images/verificaion/9.Version.png)


### 10. Zero downtime
the loop of Step 10 during the release
```bash
while true; do curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED; sleep 0.5; done
```

Expected result : `no FAILED` line

![](./images/verificaion/10.Zero-downtime.png)


### 11. Self-heal
```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5 
# wait 10 s
kubectl get deploy webapp-api -n webapp-stack
```
Expected result : back to `2/2`

![](./images/verificaion/11.Self-heal.png)

### 12. Rollback in Git

```bash
git log --oneline
```
Expected result : the release commit and its `Revert` `"..."` commit

![](./images/verificaion/12.Rollback-in-Git.png)

### 13. PDB

```bash
kubectl get pdb webapp-api -n webapp-stack
```
Expected result : `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1`

![](./images/verificaion/13.PDB.png)


### 14. Drain

```bash
kubectl get nodes # after Step 13
```
Expected result : all `Ready`, none `SchedulingDisabled`

![](./images/verificaion/14.Drain.png)

### 15. Data kept

```bash
curl http://localhost:8080/api/messages
```
Expected result : your messages from Task 3 are still there

![](./images/verificaion/15.Data-kept.png)


---

##  Clean Up (optional)

Keep the cluster and the GitOps repository for Session 6.

```bash
kubectl delete application webapp -n argocd     # the app objects stay; delete them with the namespace if needed
helm uninstall argocd -n argocd
```

---