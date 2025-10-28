It’s written to explain **what each step does**, **why it’s needed**, and how the user can **observe autoscaling** in OpenShift Sandbox (or Kubernetes in general).

---

## 🚀 Horizontal Pod Autoscaler (HPA) Demo on OpenShift Sandbox

### 📘 Overview

This small demo shows how to deploy a simple **Nginx web server** in an OpenShift Sandbox (or Kubernetes cluster) and enable **Horizontal Pod Autoscaling (HPA)** based on **CPU utilization**.

When CPU usage goes above 50%, the HPA automatically increases the number of Nginx pods.
When the load drops, it automatically scales down to 1 pod.

This demo helps beginners understand how autoscaling works in Kubernetes.

---

## 🧩 Prerequisites

Before starting, make sure you have:

* ✅ Access to **OpenShift Sandbox**
* ✅ **kubectl** CLI installed and configured
* ✅ Permission to create resources (Deployments, Services, HPAs) in your project
  *(You can verify with these commands)*:

  ```bash
  kubectl auth can-i create deployments
  kubectl auth can-i create horizontalpodautoscalers
  ```
* ✅ The **Resource Metrics API** enabled (check with):

  ```bash
  kubectl api-resources | grep horizontalpodautoscaler
  ```

---

## 🗂️ Files in This Demo

| File                    | Purpose                                                   |
| ----------------------- | --------------------------------------------------------- |
| `nginx-deployment.yaml` | Defines Nginx Deployment and CPU resource requests/limits |
| `nginx-service.yaml`    | Exposes Nginx pods as a ClusterIP Service                 |
| `nginx-route.yaml`      | Creates an OpenShift Route to access Nginx externally     |
| `nginx-hpa.yaml`        | Defines HorizontalPodAutoscaler configuration             |
| `fortio-load.yaml`      | (Optional) A load generator pod to simulate traffic       |

---

## ⚙️ Step-by-Step Deployment

### 🥇 1. Create (or switch to) your project

If you already have a project in your OpenShift Sandbox:

```bash
kubectl config set-context --current --namespace=<your-project>
```

Replace `<your-project>` with your project name (e.g. `shantanu-dev`).

---

### 🥈 2. Deploy Nginx

Apply the Nginx Deployment manifest:

```bash
kubectl apply -f nginx-deployment.yaml
```

**Why:**
This creates one Nginx pod with CPU requests and limits defined:

```yaml
resources:
  requests:
    cpu: 100m
  limits:
    cpu: 200m
```

The HPA will use these values to measure CPU percentage utilization.

---

### 🥉 3. Expose Nginx with a Service and Route

```bash
kubectl apply -f nginx-service.yaml
kubectl apply -f nginx-route.yaml
```

**Why:**

* The **Service** allows internal access to Nginx pods within the cluster.
* The **Route** (OpenShift-specific) exposes it publicly so you can access it via a browser or load generator.

Check your route:

```bash
kubectl get route
```

Note the external URL under the `HOST/PORT` column — you can visit it in your browser to confirm Nginx is working.

---

### 🧠 4. Create the Horizontal Pod Autoscaler

```bash
kubectl apply -f nginx-hpa.yaml
```

**Why:**
This tells Kubernetes to maintain the average CPU utilization of Nginx pods near 50%.

Example HPA snippet:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-hpa
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

You can view HPA status:

```bash
kubectl get hpa
```

---

### 🧨 5. Generate Load (Optional)

To observe scaling in action, you can deploy a **Fortio** load generator inside the cluster:

```bash
kubectl apply -f fortio-load.yaml
```

This pod continuously sends HTTP requests to the Nginx service to increase CPU usage.

Monitor your pods:

```bash
kubectl get pods -w
```

Within a few minutes, you’ll see new Nginx pods appear as the load increases.

---

### 💤 6. Stop Load and Observe Scale Down

When you delete the Fortio pod:

```bash
kubectl delete pod -l app=fortio-load
```

The CPU usage will drop below 50%.
After a few minutes, HPA will gradually scale down the Nginx replicas to **1**.

---

### 📊 7. Monitor HPA Activity

You can watch autoscaling in real-time:

```bash
kubectl get hpa -w
```

Output example:

```
NAME        REFERENCE          TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
nginx-hpa   Deployment/nginx   60%/50%   1         5         3          2m
```

* `TARGETS`: Current CPU vs Target (e.g., `60%/50%`)
* `REPLICAS`: Current number of pods
* `MINPODS`, `MAXPODS`: Scaling limits

---

## 🧹 8. Cleanup

When done testing:

```bash
kubectl delete -f fortio-load.yaml
kubectl delete -f nginx-hpa.yaml
kubectl delete -f nginx-route.yaml
kubectl delete -f nginx-service.yaml
kubectl delete -f nginx-deployment.yaml
```

---

## 🧾 Summary

| Step | Component       | Purpose                                      |
| ---- | --------------- | -------------------------------------------- |
| 1    | Project setup   | Defines where resources will be created      |
| 2    | Deployment      | Runs the main application (Nginx)            |
| 3    | Service + Route | Makes the app reachable                      |
| 4    | HPA             | Enables automatic scaling based on CPU       |
| 5    | Load Generator  | Simulates real-world load                    |
| 6    | Scale-down Test | Demonstrates automatic recovery to 1 replica |
| 7    | Monitoring      | Observe scaling behavior                     |
| 8    | Cleanup         | Removes demo resources                       |

---

## 🧠 Key Concepts for Beginners

| Term                                | Meaning                                                                                   |
| ----------------------------------- | ----------------------------------------------------------------------------------------- |
| **HPA (Horizontal Pod Autoscaler)** | A controller that adjusts pod replicas automatically based on metrics (CPU, memory, etc.) |
| **CPU Utilization**                 | Percentage of requested CPU currently used by the container                               |
| **minReplicas / maxReplicas**       | Defines lower and upper limits for scaling                                                |
| **metrics-server**                  | Cluster component that collects resource usage metrics from nodes and pods                |
| **Fortio / Load Generator**         | A tool that generates HTTP requests to simulate real-world traffic                        |

---

## 🏁 Expected Behavior

| Load Condition | CPU     | HPA Action  | Result         |
| -------------- | ------- | ----------- | -------------- |
| Idle           | < 50%   | Scales down | 1 Nginx pod    |
| Moderate load  | ~50–80% | Scales up   | 2–3 Nginx pods |
| Heavy load     | > 80%   | Scales up   | Up to 5 pods   |
| No load        | < 50%   | Scales down | Back to 1 pod  |

---
