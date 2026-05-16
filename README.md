# OTEL Kubernetes Grafana Dashboards

Grafana dashboards equivalent to the kube-prometheus-stack `Kubernetes/*` dashboards, rewritten for OpenTelemetry receivers instead of traditional exporters (kube-state-metrics, node-exporter, cadvisor).

## Dashboards

| Dashboard | File |
|-----------|------|
| Compute Resources / Cluster | `dashboards/compute-cluster.json` |
| Compute Resources / Namespace (Pods) | `dashboards/compute-namespace-pods.json` |
| Compute Resources / Namespace (Workloads) | `dashboards/compute-namespace-workloads.json` |
| Compute Resources / Node (Pods) | `dashboards/compute-node-pods.json` |
| Compute Resources / Pod | `dashboards/compute-pod.json` |
| Compute Resources / Workload | `dashboards/compute-workload.json` |
| Networking / Cluster | `dashboards/networking-cluster.json` |
| Networking / Namespace (Pods) | `dashboards/networking-namespace-pods.json` |
| Networking / Namespace (Workloads) | `dashboards/networking-namespace-workloads.json` |
| Networking / Pod | `dashboards/networking-pod.json` |
| Networking / Workload | `dashboards/networking-workload.json` |
| Persistent Volumes | `dashboards/persistent-volumes.json` |

All dashboards are grouped under the Grafana folder **Kubernetes / OTEL**.

## Requirements

### OTEL Collector receivers

- `kubeletstats` — node/pod/container/volume metrics
- `k8s_cluster` — cluster-level resource metrics (allocatable, requests/limits, workload status)
- `hostmetrics` — host CPU, memory, disk, network
- `prometheus` — scrapes pods with prometheus annotations

### OTEL Collector processors

- `k8sattributes` — enriches pod metrics with workload owner labels (`k8s_deployment_name`, `k8s_statefulset_name`, `k8s_daemonset_name`) by following pod → ReplicaSet → Deployment owner chains. Required for workload-level dashboards.
- `prometheusremotewrite` exporter must have `resource_to_telemetry_conversion: enabled: true` to convert resource attributes to Prometheus labels.

### RBAC

The OTEL collector's ClusterRole needs permissions to follow owner reference chains:

```yaml
- apiGroups: ["apps"]
  resources: ["replicasets", "deployments", "statefulsets", "daemonsets"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["replicationcontrollers"]
  verbs: ["get", "list", "watch"]
```

## Metric mapping

| Purpose | OTEL metric | Source |
|---------|-------------|--------|
| Container CPU usage | `container_cpu_usage` | kubeletstats |
| Container memory | `container_memory_working_set_bytes` | kubeletstats |
| Container CPU request | `k8s_container_cpu_request` | k8s_cluster |
| Container CPU limit | `k8s_container_cpu_limit` | k8s_cluster |
| Container mem request | `k8s_container_memory_request_bytes` | k8s_cluster |
| Container mem limit | `k8s_container_memory_limit_bytes` | k8s_cluster |
| Node allocatable CPU | `k8s_node_allocatable_cpu` | k8s_cluster |
| Node allocatable mem | `k8s_node_allocatable_memory_bytes` | k8s_cluster |
| Pod network I/O | `k8s_pod_network_io_bytes_total` | kubeletstats |
| Volume capacity | `k8s_volume_capacity_bytes` | kubeletstats |
| Volume available | `k8s_volume_available_bytes` | kubeletstats |

## Installation

### Import via Grafana UI

Import each JSON file from `dashboards/` through **Dashboards → Import**.

### Deploy as Kubernetes ConfigMaps

Grafana's sidecar watches ConfigMaps labeled `grafana_dashboard=1`. The `kustomization.yaml` at the repo root generates ConfigMaps directly from the JSON files:

```bash
kubectl apply -k . -n <your-grafana-namespace>
```

Dashboards will appear in Grafana under **Kubernetes / OTEL** within ~30 seconds.
