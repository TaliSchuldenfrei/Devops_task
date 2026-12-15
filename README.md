# Hello World – CI/CD & GitOps Pipeline

A complete DevOps pipeline that builds, scans, packages and deploys a containerized Flask application to Kubernetes, using Jenkins for CI and Argo CD for GitOps-based CD across three environments (dev, stage, prod).

---

## Table of contents
1. [Project overview](#project-overview)
2. [Repository structure](#repository-structure)
3. [Prerequisites](#prerequisites)
4. [Deployment instructions](#deployment-instructions)
5. [Environments and promotion](#environments-and-promotion)
6. [Screenshots](#screenshots)
7. [Troubleshooting](#troubleshooting)

---

## Project overview

The application is a Python Flask web app served by Gunicorn on port 8000. It shows a styled **Hello World App** card with a name field and a "Say hello" button. After a name is entered, the card flips and greets the user with **Hello {name}!**. The page also shows which Kubernetes pod served the request, so you can see the replicas of each environment at work.

### Pipeline flow

```mermaid
flowchart LR
    A[Developer<br/>git push] --> B[GitHub]
    B --> C[Jenkins CI]
    C -->|Docker Build, Tag,<br/>Trivy Scan, Push| D[Docker Hub]
    C -->|Update dev tag in Git| B
    B --> E[Argo CD]
    D -->|pull image| F[Kubernetes k3s]
    E -->|sync| F
    F --> G[dev / stage / prod]
```

**CI – Jenkins** (defined in `Jenkinsfile`):

| Stage | What it does |
|---|---|
| Clone | Checks out the repository from GitHub |
| Docker Build | Builds the image `talischuldenfrei/hello-world:v<BUILD_NUMBER>` |
| Tag | Tags the same image also as `latest` |
| Trivy Scan | Scans the image for HIGH and CRITICAL vulnerabilities |
| Push to Docker Hub | Pushes both tags to Docker Hub |
| Update Dev Environment | Writes the new tag into `environments/dev/values.yaml` and pushes it to GitHub |

**CD – Argo CD (GitOps)**: Argo CD watches this repository. Each environment is an Argo CD Application that deploys the same Helm chart with its own values file. Git is the single source of truth: any manual change in the cluster is reverted (Self Heal), and any change in Git is applied automatically.

**Separation of concerns**: Jenkins never connects to the cluster. It only produces images and updates Git. Argo CD is the only component that deploys to Kubernetes.

---

## Repository structure

```
.
├── app/
│   ├── app.py                  # Flask application
│   ├── requirements.txt        # flask, gunicorn
│   └── templates/
│       └── index.html          # Page design (HTML and CSS)
├── Dockerfile                  # Image build (python:3.10-alpine + gunicorn)
├── Jenkinsfile                 # CI pipeline
├── k8s/
│   ├── deployment.yaml         # Plain Kubernetes Deployment (2 replicas)
│   └── service.yaml            # NodePort Service (30080)
├── helm/
│   └── hello-world/            # Helm chart
│       ├── Chart.yaml
│       ├── values.yaml         # Default values
│       └── templates/
├── environments/
│   ├── dev/                    # values.yaml + Argo CD application.yaml
│   ├── stage/
│   └── prod/
└── README.md
```

---

## Prerequisites

The project was built on an Ubuntu VM. Install the following:

| Tool | Purpose |
|---|---|
| Docker | Build and run images; also used by Jenkins |
| Jenkins | CI server (runs as a Docker container) |
| k3s | Lightweight Kubernetes cluster |
| git | Source control |
| Trivy | Image vulnerability scanner (runs as a container) |
| Helm | Kubernetes package manager |
| Argo CD | GitOps continuous delivery |

### Docker
```bash
sudo apt update && sudo apt install -y docker.io
sudo usermod -aG docker $USER      # log out and in again
docker version
```

### Jenkins (container)
```bash
docker run -d --name jenkins-docker --privileged \
  -p 8081:8080 -p 50000:50000 \
  -v jenkins_docker_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```
- UI: `http://<VM-IP>:8081`
- Initial admin password: `docker exec jenkins-docker cat /var/jenkins_home/secrets/initialAdminPassword`
- The mounted `docker.sock` lets Jenkins run Docker commands on the host. Verify that the Docker CLI works inside the container: `docker exec jenkins-docker docker version`

### k3s
```bash
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
kubectl get nodes
```

### git
```bash
sudo apt install -y git
git config --global user.name "<github-user>"
git config --global user.email "<id>+<github-user>@users.noreply.github.com"
git config --global credential.helper store
```

### Trivy (container)
No installation is needed. The pipeline runs Trivy as a container:
```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image <image>
```

### Helm
```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh
helm version
```

### Argo CD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"NodePort"}}'
kubectl get svc argocd-server -n argocd          # note the NodePort of 443
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d && echo
```
- UI: `https://<VM-IP>:<NodePort>`, user `admin`

---

## Deployment instructions

### 1. Clone the repository
```bash
git clone https://github.com/TaliSchuldenfrei/Devops_task.git
cd Devops_task
```

### 2. Configure Jenkins

**Credentials** (Manage Jenkins → Credentials → global → Add Credentials → Username with password):

| ID | Username | Password |
|---|---|---|
| `dockerhub-creds` | Docker Hub user | Docker Hub access token (Read & Write) |
| `github-creds` | GitHub user | GitHub personal access token (`repo` scope) |

**Pipeline job** (New Item → Pipeline):
- Definition: `Pipeline script from SCM`
- SCM: `Git`, Repository URL: `https://github.com/TaliSchuldenfrei/Devops_task.git`
- Branch: `*/main`
- Script Path: `Jenkinsfile`

Run **Build Now**. A successful build pushes `talischuldenfrei/hello-world:v<N>` and `:latest` to Docker Hub, and updates the dev tag in Git.

### 3. Deploy to Kubernetes

There are three ways to deploy. Use only one at a time, because they share names and ports.

**Option A – Argo CD, all environments (recommended)**
```bash
kubectl apply -f environments/dev/application.yaml \
              -f environments/stage/application.yaml \
              -f environments/prod/application.yaml
kubectl get applications -n argocd
```
Argo CD creates the namespaces and keeps each environment in sync with Git.

**Option B – Helm, single release**
```bash
helm install hello-world ./helm/hello-world
helm list
```

**Option C – Plain manifests**
```bash
kubectl apply -f k8s/
```

### 4. Verify
```bash
kubectl get deployment -A | grep hello-world
kubectl get svc -A | grep hello-world
```

| Deployment | URL |
|---|---|
| Option A – dev | `http://<VM-IP>:30091` |
| Option A – stage | `http://<VM-IP>:30092` |
| Option A – prod | `http://<VM-IP>:30093` |
| Options B and C | `http://<VM-IP>:30080` |

---

## Environments and promotion

All environments use the same Helm chart (`helm/hello-world`). Each `environments/<env>/values.yaml` overrides only what differs; everything else comes from the chart's default `values.yaml`.

| Environment | Namespace | Replicas | Image tag | NodePort | Updated by |
|---|---|---|---|---|---|
| dev   | `dev`   | 2 | `v7` (latest build) | 30091 | Jenkins, automatically after each build |
| stage | `stage` | 3 | `v6` | 30092 | Manual commit |
| prod  | `prod`  | 4 | `v5` | 30093 | Manual commit |

dev and stage run the new design (`v6` and `v7` are the same image), while prod still runs the previous design (`v5`).

**Promoting a version** (for example `v7` to stage):
```bash
git pull
sed -i 's/tag: .*/tag: "v7"/' environments/stage/values.yaml
git commit -am "Promote v7 to stage"
git push
```
Argo CD detects the change and updates only the stage environment. The same is done for prod after stage is verified. Every promotion is a Git commit, so it is traceable and can be reverted with `git revert`.

---

## Screenshots

### Successful Jenkins pipeline
![Jenkins pipeline](docs/images/jenkins-pipeline.png)

### Docker Hub tags
![Docker Hub tags](docs/images/dockerhub-tags.png)

### Argo CD – three environments
![Argo CD applications](docs/images/argocd-apps.png)

### Argo CD – application tree
![Argo CD tree](docs/images/argocd-tree.png)

### Application in the browser
![Hello World App](docs/images/app-browser.png)

### Greeting after entering a name
![Hello name](docs/images/app-greeting.png)

### Design mockup
The page design was created with Claude Design and Canva, based on a brand book, and then implemented in `app/templates/index.html`.

![Design mockup](docs/images/design-mockup.png)

---

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| `Repository not found` on `git push` | Wrong remote URL, or a token from another GitHub account | `git remote set-url origin <URL>`; check `~/.git-credentials` |
| `GH007: Your push would publish a private email address` | Commit signed with a private email | Set the GitHub noreply email, then `git commit --amend --reset-author --no-edit` |
| `rejected (fetch first)` on `git push` | The remote has commits you don't have (for example, Jenkins updated the dev tag) | `git pull` before pushing |
| `personal access token is expired` in Docker Build | Old Docker Hub login stored inside the Jenkins container | `docker exec jenkins-docker docker logout` |
| Jenkins shows "Unlock Jenkins" with an unknown password path | Another Jenkins (installed with snap) is using port 8080 | `sudo snap stop --disable jenkins`; the container Jenkins runs on port 8081 |
| Service gets a random port instead of 30080 | Wrong key name `nodeport` in values.yaml | YAML is case-sensitive: use `nodePort` |
| `provided port is already allocated` / Argo CD OutOfSync | Two Services request the same NodePort | Each environment uses its own NodePort; make sure the Application loads its `valueFiles` |
| All environments run 3 replicas | The Application was created without `valueFiles`, so only the chart defaults were used | Add `helm.valueFiles` to the Application (see `environments/<env>/application.yaml`) |
| Resources remain after deleting an Application | `kubectl delete application` removes only the Argo CD definition | Delete from the UI with Foreground propagation, or delete the resources manually |
| `kubectl scale` change disappears after a few seconds | Argo CD Self Heal restores the state defined in Git | Change `replicaCount` in Git instead |
| `ImagePullBackOff` | The image tag in values.yaml does not exist in Docker Hub | Check the tag in Docker Hub and fix values.yaml |
| Pods stay `Terminating` for 30s and end with `Error` | The Flask development server ignores SIGTERM | Since `v5` the image runs Gunicorn, which shuts down gracefully |
| `Kubernetes cluster unreachable` (Helm) | Helm cannot find the k3s kubeconfig | Copy `/etc/rancher/k3s/k3s.yaml` to `~/.kube/config` |
| `TemplateNotFound: index.html` | Flask looks for HTML pages only in a `templates/` folder next to `app.py` | Keep the page at `app/templates/index.html` |
| Folder names with spaces (`app / templates /`) after renaming on GitHub | Spaces were typed around `/` in the GitHub file name field | `git mv "app / templates /index.html" app/templates/index.html` |
| A build does not create a new image tag | The old Jenkins job (`Devops_task`) was run | Use the `devops_task_final` job |

---

> **Note:** This project was built and tested by me. Documentation was written with the help of an AI assistant.
