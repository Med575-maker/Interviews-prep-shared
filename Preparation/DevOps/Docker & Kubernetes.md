---
type: study-note
tags: [docker, kubernetes, containers, devops]
---
# 🐳 Docker & ☸️ Kubernetes

## Docker
Docker packages application/dependencies into an image. Container is an instance. Containers share host kernel; VMs run guest OSs.

~~~dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/app.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
~~~

~~~bash
docker build -t orders:1.0 .
docker run --rm -p 8080:8080 orders:1.0
docker ps
docker logs <container>
docker exec -it <container> sh
~~~

Volumes persist data; networks connect containers; -p publishes ports. EXPOSE documents a port but does not publish it. Compose describes multi-container local environments. depends_on does not guarantee readiness.

Security: run non-root, use minimal trusted base, pin/scan images, don't bake secrets into layers, use .dockerignore.

## Kubernetes
Kubernetes orchestrates containers across a cluster.

~~~mermaid
flowchart TB
 CP[Control plane] --> API[API server]
 CP --> ETCD[(etcd)]
 CP --> SCH[Scheduler]
 CP --> CTRL[Controllers]
 CP --> N1[Worker node]
 N1 --> P1[Pod]
~~~

API server exposes cluster API. etcd stores cluster state. Scheduler assigns pods. Controllers reconcile desired state. Kubelet manages pods on nodes.

| Object | Purpose |
|---|---|
| Pod | Smallest deployable unit |
| Deployment | Manages stateless replicas/rollouts |
| ReplicaSet | Maintains pod count |
| Service | Stable network endpoint |
| ConfigMap | Non-secret config |
| Secret | Sensitive config object; protect with RBAC/encryption |
| Ingress | HTTP routing via controller |
| StatefulSet | Stable identity/storage |
| DaemonSet | Pod on selected nodes |
| Job/CronJob | Run-to-completion/scheduled work |

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      containers:
      - name: api
        image: example/orders:1.0
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
        resources:
          requests:
            cpu: "250m"
            memory: "256Mi"
          limits:
            memory: "512Mi"
~~~

Readiness controls traffic eligibility. Liveness restarts stuck containers. Startup probe gives slow apps time to initialize. Avoid making liveness depend on every downstream service or outages can cause restart storms.

~~~bash
kubectl get pods -A
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl get deployments,services,ingress
kubectl apply -f app.yaml
kubectl rollout status deployment/orders
kubectl rollout undo deployment/orders
~~~

Troubleshooting: CrashLoopBackOff → inspect logs/events; Pending → scheduling/resources; ImagePullBackOff → image/credentials; Running but unavailable → readiness, Service selector, port and app logs.

## Interview comparisons
Deployment vs StatefulSet: stateless rollout vs stable identity/storage. Service vs Ingress: stable endpoint vs HTTP entry routing. ConfigMap vs Secret: non-secret vs sensitive config (Secret needs cluster protections). Readiness vs liveness: traffic eligibility vs restart decision.
