# Set-up_Prometheus_Node_Exporter_On_Kubernates

## Introduction

Prometheus is a popular open-source monitoring system that collects and processes metrics from different sources.
The Node Exporter is a Prometheus exporter specifically designed to collect hardware and OS-level metrics from each Kubernetes node (CPU, memory, disk, and network stats).

Deploying it as a DaemonSet ensures one instance runs on every node in your cluster — automatically scaling with your cluster size.

## Task 1 - Understand How Node Exporter Works
🔹 Key Concepts:

Purpose: Collects metrics from the host node (hardware & OS).

Runs as a container: Each node gets a Node Exporter pod.

Exports metrics on port 9100, which Prometheus scrapes.

🔹 Common Metrics:
Metric	Description
node_cpu_seconds_total	CPU usage by mode (user/system/idle, etc.)
node_memory_MemAvailable_bytes	Available memory
node_filesystem_avail_bytes	Available disk space
node_network_receive_bytes_total	Bytes received via network
node_load1	1-minute load average

## Task 2 - Deploy Node Exporter as a DaemonSet

Create a DaemonSet YAML file named node-exporter-daemonset.yaml.

apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostPID: true
      hostNetwork: true
      containers:
        - name: node-exporter
          image: prom/node-exporter:latest
          args:
            - '--path.rootfs=/host'
          ports:
            - containerPort: 9100
              name: metrics
          volumeMounts:
            - name: root
              mountPath: /host
              readOnly: true
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
          resources:
            limits:
              memory: "100Mi"
              cpu: "100m"
            requests:
              memory: "50Mi"
              cpu: "50m"
      volumes:
        - name: root
          hostPath:
            path: /

- Deploy the DaemonSet:
kubectl create namespace monitoring
kubectl apply -f node-exporter-daemonset.yaml

- Verify:
kubectl get daemonset -n monitoring
kubectl get pods -n monitoring -o wide

## Task 3 - Configure Prometheus to Scrape Node Exporter
Step 1: Expose Node Exporter as a Kubernetes Service

Create a file called node-exporter-service.yaml:
apiVersion: v1
kind: Service
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    app: node-exporter
  ports:
    - name: metrics
      port: 9100
      targetPort: 9100

- Apply it:
kubectl apply -f node-exporter-service.yaml

## step 2: Add Scrape Configuration to Prometheus

In your Prometheus ConfigMap (often named prometheus-config), edit the scrape_configs section:
scrape_configs:
  - job_name: 'node-exporter'
    kubernetes_sd_configs:
      - role: endpoints
    relabel_configs:
      - source_labels: [__meta_kubernetes_service_label_app]
        action: keep
        regex: node-exporter

Apply changes (depending on your Prometheus setup):
kubectl apply -f prometheus-config.yaml
kubectl rollout restart deployment prometheus-server -n monitoring

## Task 4 - Verify Metrics in Prometheus

Port-forward Prometheus UI:

kubectl port-forward svc/prometheus-server -n monitoring 9090:9090

Open http://localhost:9090
Go to Status → Targets

Check if Node Exporter targets are listed and up.

## Task 5 - Explore Node Exporter Metrics
🔹 Common Metrics to Explore:

| Metric                             | Description                  |
| ---------------------------------- | ---------------------------- |
| `node_memory_MemAvailable_bytes`   | Available memory on the node |
| `node_filesystem_avail_bytes`      | Available disk space         |
| `node_network_receive_bytes_total` | Total network bytes received |
| `node_cpu_seconds_total`           | CPU usage in seconds         |

## Example Queries:

| Query                                                               | Description           |
| ------------------------------------------------------------------- | --------------------- |
| `node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100` | % of free memory      |
| `rate(node_network_receive_bytes_total[5m])`                        | Network receive rate  |
| `rate(node_cpu_seconds_total{mode="system"}[5m])`                   | CPU system usage rate |

## Summary
Task	Description	Status
1	Understand Node Exporter	✔️
2	Deploy Node Exporter DaemonSet	✔️
3	Configure Prometheus Scraping	✔️
4	Verify Metrics	✔️
5	Explore Metrics and Alerts	✔️