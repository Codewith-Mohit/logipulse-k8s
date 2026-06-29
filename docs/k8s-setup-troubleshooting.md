# Kubernetes Setup Problems, Fixes, and Learnings

## 1. RabbitMQ service namespace issue

### Problem
The RabbitMQ Service was not aligned with the namespace expected by the application. The StatefulSet was in `logipulse`, but the Service was in a different namespace, causing backend pods to fail resolving `rabbitmq-service` correctly.

### What we did
- Verified the service and pod namespace
- Ensured RabbitMQ-related services and config used the correct namespace

### Result
RabbitMQ connectivity became stable for backend pods.

---

## 2. Ingress routing mismatch

### Problem
The ingress configuration pointed to services and ports that did not match the actual deployments.

### What we did
- Updated ingress paths to route correctly to:
  - frontend UI service
  - catalog service
  - order API service
- Standardized the backend service port to `8080`

### Result
Frontend and API routes became reachable through ingress.

---

## 3. Missing API paths in ingress

### Problem
The ingress initially did not include the API routes required by the frontend:
- `/api/auth`
- `/api/cart`

### What we did
- Added these routes to ingress so frontend requests could reach the backend services.

### Result
Frontend API calls could be routed correctly.

---

## 4. JWT secret environment variable mismatch

### Problem
The Helm chart used `Jwt__Secret`, while the application expected `JWT_SECRET` or `JwtSettings__Key`.

### What we did
- Added the correct environment variables to the chart deployment template.

### Result
Authentication-related configuration started being picked up by the backend apps.

---

## 5. Frontend nginx was not Kubernetes-ready

### Problem
The frontend nginx config used Docker Compose-style upstream hosts such as `order-service` and `catalog-service`, which do not exist in Kubernetes by default.

### What we did
- Updated nginx to use Kubernetes service names:
  - `catalog-service:8080`
  - `order-api:8080`
- Rebuilt and imported the frontend image into k3d

### Result
The frontend container started successfully and served the UI.

---

## 6. Helm release name conflicts

### Problem
Multiple Helm installs used the same fixed resource names, which caused ownership errors during upgrades.

### What we did
- Adjusted the chart so each release uses its own release name for the Deployment and Service.
- Reinstalled the releases cleanly.

### Result
Helm installs/upgrades became stable.

---

## 7. SQL connection issue in backend services

### Problem
The order API failed with SQL connection errors because it was not receiving a valid SQL connection string at runtime.

### What we did
- Verified the pod environment variables
- Added `SQL_CONNECTIONSTRING` via the Helm chart values
- Ensured the connection string pointed to the in-cluster SQL service address

### Result
The backend pods started successfully and stopped failing on SQL connection setup.

---

## Troubleshooting Checklist

When something fails, follow this order:

1. Check pod status
   ```bash
   kubectl get pods -n logipulse
   ```
2. Read logs
   ```bash
   kubectl logs -n logipulse deploy/<deployment-name> --tail=200
   ```
3. Describe the pod or deployment
   ```bash
   kubectl describe pod -n logipulse <pod-name>
   kubectl describe deployment -n logipulse <deployment-name>
   ```
4. Check events
   ```bash
   kubectl get events -n logipulse --sort-by=.metadata.creationTimestamp
   ```
5. Verify services and endpoints
   ```bash
   kubectl get svc -n logipulse
   kubectl get endpoints -n logipulse
   ```
6. Inspect environment variables inside the pod
   ```bash
   kubectl exec -n logipulse deploy/<deployment-name> -- printenv | grep -E 'SQL|RABBITMQ|JWT'
   ```

---

## Useful Bash and Linux Commands for Debugging

### Basic inspection
```bash
echo "hello"
pwd
ls
```

### Search text in files
```bash
grep -R "text" .
grep -n "pattern" file.txt
```

### Show file content
```bash
cat file.txt
sed -n '1,120p' file.txt
```

### Check command output and errors
```bash
helm template ./charts/logipulse-service
helm list -A
kubectl get pods -n logipulse
```

### Debug script or manifest issues
```bash
helm template ./charts/logipulse-service >/tmp/rendered.yaml
cat /tmp/rendered.yaml | head -100
```

### Test connections and networking
```bash
kubectl exec -n logipulse deploy/order-api -- getent hosts rabbitmq-service
kubectl exec -n logipulse deploy/order-api -- getent hosts sqlserver-service
```

### Port-forward for local debugging
```bash
kubectl port-forward -n logipulse svc/logipulse-ui-service 8080:80
kubectl port-forward -n logipulse svc/catalog-service 8081:8080
kubectl port-forward -n logipulse svc/order-api 8082:8080
```

---

## What to Practice Repeatedly

The most important commands to become comfortable with are:
- `kubectl get pods`, `kubectl get svc`, `kubectl get ingress`
- `kubectl logs`
- `kubectl describe`
- `kubectl exec`
- `helm list`, `helm status`, `helm upgrade --install`
- `grep`, `sed`, `cat`, `echo`
- `docker images`, `k3d image import`

These commands will solve most day-to-day Kubernetes debugging problems.
