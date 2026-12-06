# Deploying Loki, Grafana, and Alloy on K3d with GitHub Codespaces

This guide provides step-by-step documentation for deploying a complete logging and observability stack—consisting of **Grafana Loki**, **Grafana**, and **Grafana Alloy**—onto a local **K3d** Kubernetes cluster running inside a **GitHub Codespace**.

---

## Prerequisites

- A GitHub account with access to **GitHub Codespaces**.
- A repository containing your Helm configuration files (`loki-values.yaml`, `grafana-values.yaml`, and `alloy-values.yaml`).

---

## Step 1: Repository Setup & Codespace Initialization

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/04384ca5-7b6a-4202-9478-ef688604a480" />

1. **Create a GitHub Repository**:
   - Create a new public repository named `Loki-Grafana-K3d` (e.g., under `saichander2311/Loki-Grafana-K3d`).
   - Add your Helm values files:
     - `loki-values.yaml`
     - `grafana-values.yaml`
     - `alloy-values.yaml`
2. **Launch GitHub Codespaces**:

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/68120e46-2386-4000-a282-bfe53f39e201" />

   - Navigate to the **Code** dropdown menu on your repository page, switch to the **Codespaces** tab, and launch a new Codespace instance.
   - Wait for the browser-based VS Code environment and terminal to initialize at `/workspaces/Loki-Grafana-K3d`.

<img width="940" height="442" alt="image" src="https://github.com/user-attachments/assets/83b52eff-38bc-48fd-9314-85b1c1faa47c" />

---

## Step 2: Install K3d and Create a Kubernetes Cluster

Install the `k3d` CLI tool and spin up a single-server Kubernetes cluster with Traefik disabled to avoid port conflicts.

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version
k3d cluster create ai-devops-lab --servers 1 --agents 0 --k3s-arg "--disable=traefik@server:0"
```

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/a1f5a4fb-e668-4b2d-8d3b-e3f3fca16bb1" />


Verify that the cluster node is up and in a `Ready` state:

```bash
kubectl get nodes -o wide
```

---

## Step 3: Create the Monitoring Namespace

Create a dedicated `monitoring` namespace for all observability components:

```bash
kubectl get ns
kubectl create namespace monitoring
kubectl get ns
```

<img width="940" height="293" alt="image" src="https://github.com/user-attachments/assets/6243608a-7c4c-4d00-a32a-95ce444549d2" />

---

## Step 4: Add and Update the Grafana Helm Repository

Add the official Grafana Helm chart repository and fetch the latest chart definitions:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm repo list
```
<img width="940" height="176" alt="image" src="https://github.com/user-attachments/assets/18f08a5a-923a-4036-889c-2676ab5baa1a" />

---

## Step 5: Deploy Grafana Loki

Configure `loki-values.yaml` as a single-binary deployment (`read`, `write`, and `backend` replicas set to `0`, using an `emptyDir` volume for `loki-data`, with `gateway`, `lokiCanary`, `test`, `chunksCache`, and `resultsCache` enabled).

Install Loki into the `monitoring` namespace:

```bash
helm upgrade --install loki grafana/loki --namespace monitoring --values loki-values.yaml
```

<img width="940" height="508" alt="image" src="https://github.com/user-attachments/assets/8fa31538-b2da-44c1-a289-06512ba0e133" />

Verify that all Loki pods (`loki-0`, `loki-canary`, `loki-chunks-cache-0`, `loki-gateway`, `loki-results-cache-0`) are `Running` and services are created:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```
<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/13f1e716-21ef-4f0b-80c2-5fda7791ecf6" />

---

## Step 6: Deploy Grafana

Install Grafana using your custom `grafana-values.yaml` (which pre-configures data sources including Loki, Prometheus, and Tempo):

```bash
helm upgrade --install grafana grafana/grafana --namespace monitoring --values grafana-values.yaml
```
<img width="940" height="439" alt="image" src="https://github.com/user-attachments/assets/17de284e-0f02-4916-a72a-1f3d973ca745" />

*(Optional)* Retrieve the default `admin` password if not overridden in `grafana-values.yaml`:

```bash
kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

Verify the Grafana pod and ClusterIP service (`port 80`) are active:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```
<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/cb8833aa-17ba-430c-9c30-bb2aff6f8efe" />

---

## Step 7: Deploy Grafana Alloy for Log Collection

Install Grafana Alloy as a DaemonSet to collect and ship cluster logs to Loki:

```bash
helm upgrade --install alloy grafana/alloy --namespace monitoring --values alloy-values.yaml
```
<img width="940" height="375" alt="image" src="https://github.com/user-attachments/assets/d0802cab-9749-4950-8067-79ea0d50dd07" />

Verify that the Alloy pod and DaemonSet are running:

```bash
kubectl get pods -n monitoring
kubectl get daemonsets -n monitoring
```

---

## Step 8: Scale Deployments

Scale the Grafana deployment to 2 replicas for availability and ensure the Loki StatefulSet is running 1 replica:

```bash
kubectl scale deployment grafana -n monitoring --replicas=2
kubectl scale statefulset loki -n monitoring --replicas=1
```
<img width="940" height="75" alt="image" src="https://github.com/user-attachments/assets/30951e2f-eb80-4f23-a5e6-af46f73d8789" />

---

## Step 9: Access Grafana via Port Forwarding

Forward port `3000` on all interfaces (`0.0.0.0`) to port `80` of the Grafana service:

```bash
kubectl port-forward --address 0.0.0.0 -n monitoring svc/grafana 3000:80
```
<img width="940" height="135" alt="image" src="https://github.com/user-attachments/assets/17a0cf28-f769-4a58-a212-9899ec351ac2" />

1. Open the forwarded port URL provided by GitHub Codespaces (e.g., `https://<codespace-name>-3000.app.github.dev`).
2. Log in using your credentials (e.g., username: `admin`, password: `admin123`).
<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/f757ae52-ec64-4817-b53b-d3cf4a0260ed" />
<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/2d04bdde-002a-463c-ae41-a7b5060f3b5b" />

---

## Step 10: Verify Data Sources and Query Logs in Loki

1. **Check Data Sources**:
   - Navigate to **Connections > Data sources** in the Grafana sidebar.
   - Confirm that **Loki** (`http://loki.monitoring.svc.cluster.local:3100`), **Prometheus**, and **Tempo** are listed.
<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/ca184424-7f8f-409f-b38a-24659c33a034" />

2. **Explore Logs**:
   - Navigate to **Explore** in the sidebar and select **Loki** as the data source.
   - Run LogQL queries to inspect live logs from the cluster:
     - Query all logs in the monitoring namespace:
       ```logql
       {namespace="monitoring"}
       ```
<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/bdd40d55-adc1-4661-8fc1-b78f4a277320" />

     - Filter specifically for the Loki container logs:
       ```logql
       {namespace="monitoring",container="loki"}
       ```
<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/a3064221-b493-4375-b77e-5f9532bef44c" />
