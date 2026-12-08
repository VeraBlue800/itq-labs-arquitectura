# Evidencia: Laboratorio 2.1, Arquitectura y componentes de Kubernetes

| Dato | Valor |
|---|---|
| Imagen | `sodasi/catalog-service:1.0.0` |
| Clúster | minikube v1.39.0, Kubernetes v1.37.0 (nodo `minikube`) |
| kubectl | v1.34.1 |
| Entorno | Windows 10, PowerShell, Docker Desktop 4.62.0 |


---

## 1. Control Plane

```
PS> kubectl get pods -n kube-system -o wide
NAME                               READY   STATUS    RESTARTS   AGE     IP             NODE       NOMINATED NODE   READINESS GATES
coredns-559f6c778d-v2lp5           1/1     Running   0          14m     10.244.0.2     minikube   <none>           <none>
etcd-minikube                      1/1     Running   0          14m     192.168.49.2   minikube   <none>           <none>
kindnet-bl24v                      1/1     Running   0          8m54s   192.168.49.2   minikube   <none>           <none>
kube-apiserver-minikube            1/1     Running   0          14m     192.168.49.2   minikube   <none>           <none>
kube-controller-manager-minikube   1/1     Running   0          14m     192.168.49.2   minikube   <none>           <none>
kube-proxy-ltl5n                   1/1     Running   0          14m     192.168.49.2   minikube   <none>           <none>
kube-scheduler-minikube            1/1     Running   0          14m     192.168.49.2   minikube   <none>           <none>
storage-provisioner                1/1     Running   0          14m     192.168.49.2   minikube   <none>           <none>
```

```
PS> kubectl get componentstatuses
Warning: v1 ComponentStatus is deprecated in v1.19+
NAME                 STATUS    MESSAGE   ERROR
controller-manager   Healthy   ok
scheduler            Healthy   ok
etcd-0               Healthy   ok
```

| Componente | Función |
|---|---|
| `etcd` | Guarda el estado del clúster |
| `kube-apiserver` | Punto de entrada de las solicitudes (API REST) |
| `kube-scheduler` | Asigna los Pods a nodos |
| `kube-controller-manager` | Reconcilia el estado actual con el deseado |
| `kube-proxy` | Gestiona reglas de red del nodo |
| `coredns` | DNS interno del clúster |
| `kindnet` | Plugin de red (CNI) |

### Problema encontrado: falla de DNS

El nodo quedó en `NotReady`, `kindnet` en `ImagePullBackOff`, y `coredns` y `storage-provisioner` en `Pending`. El evento mostró `lookup registry-1.docker.io on 192.168.65.254:53: server misbehaving`: minikube no resolvía el nombre de Docker Hub.

Solución:

```powershell
minikube ssh -- "echo nameserver 8.8.8.8 | sudo tee /etc/resolv.conf"
kubectl delete pod -n kube-system -l app=kindnet
```

Después, `curl` a Docker Hub respondió `HTTP/2 401` (hay conexión) y el nuevo Pod de `kindnet` quedó en `1/1 Running`.

---

## 2. Ciclo de vida del Deployment

En `demo-deployment.yaml` se usó la imagen `sodasi/catalog-service:1.0.0` y `containerPort: 8081`.

```
PS> kubectl get events --sort-by='.metadata.creationTimestamp' -n default
LAST SEEN   TYPE     REASON              OBJECT                                   MESSAGE
28s         Normal   Scheduled           pod/core-demo-quarkus-fd9879585-bdw98    Successfully assigned default/core-demo-quarkus-fd9879585-bdw98 to minikube
28s         Normal   SuccessfulCreate    replicaset/core-demo-quarkus-fd9879585   Created pod: core-demo-quarkus-fd9879585-bdw98
28s         Normal   SuccessfulCreate    replicaset/core-demo-quarkus-fd9879585   Created pod: core-demo-quarkus-fd9879585-4sphm
28s         Normal   ScalingReplicaSet   deployment/core-demo-quarkus             Scaled up replica set core-demo-quarkus-fd9879585 from 0 to 2
28s         Normal   Scheduled           pod/core-demo-quarkus-fd9879585-4sphm    Successfully assigned default/core-demo-quarkus-fd9879585-4sphm to minikube
27s         Normal   Pulling             pod/core-demo-quarkus-fd9879585-bdw98    Pulling image "sodasi/catalog-service:1.0.0"
27s         Normal   Pulling             pod/core-demo-quarkus-fd9879585-4sphm    Pulling image "sodasi/catalog-service:1.0.0"
1s          Normal   Created             pod/core-demo-quarkus-fd9879585-4sphm    Container created
1s          Normal   Pulled              pod/core-demo-quarkus-fd9879585-4sphm    Successfully pulled image "sodasi/catalog-service:1.0.0" in 26.535s (26.535s including waiting). Image size: 169711636 bytes.
0s          Normal   Started             pod/core-demo-quarkus-fd9879585-bdw98    Container started
0s          Normal   Created             pod/core-demo-quarkus-fd9879585-bdw98    Container created
0s          Normal   Pulled              pod/core-demo-quarkus-fd9879585-bdw98    Successfully pulled image "sodasi/catalog-service:1.0.0" in 534ms (26.978s including waiting). Image size: 169711636 bytes.
0s          Normal   Started             pod/core-demo-quarkus-fd9879585-4sphm    Container started
```

Se omitieron los eventos del nodo. Secuencia lógica: el Deployment escala el ReplicaSet, el ReplicaSet crea los Pods, el Scheduler les asigna nodo y el kubelet descarga la imagen, crea e inicia los contenedores. Los eventos del mismo segundo pueden aparecer en otro orden.

---

## 3. Red plana entre Pods

```
PS> kubectl get pods -l app=core-demo -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName,STATUS:.status.phase
NAME                                IP           NODE       STATUS
core-demo-quarkus-fd9879585-4sphm   10.244.0.4   minikube   Running
core-demo-quarkus-fd9879585-bdw98   10.244.0.3   minikube   Running
```

```
PS> kubectl exec $POD_2_NAME -- curl -s "http://${POD_1_IP}:8081/health"
{
    "status": "UP",
    "checks": [
        {
            "name": "catalog-database-check",
            "status": "UP"
        }
    ]
}
```

El Pod 2 (`10.244.0.3`) accedió al Pod 1 (`10.244.0.4`) directamente por su IP, sin Service ni mapeo de puertos. Ambos Pods están en el mismo nodo, por lo que esta prueba no cubre la comunicación entre nodos.

---

## 4. Jerarquía Deployment, ReplicaSet y Pods

```
PS> kubectl get deployment,replicaset,pods -l app=core-demo -o wide
NAME                                READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS    IMAGES                         SELECTOR
deployment.apps/core-demo-quarkus   2/2     2            2           2m50s   quarkus-app   sodasi/catalog-service:1.0.0   app=core-demo

NAME                                          DESIRED   CURRENT   READY   AGE     CONTAINERS    IMAGES                         SELECTOR
replicaset.apps/core-demo-quarkus-fd9879585   2         2         2       2m50s   quarkus-app   sodasi/catalog-service:1.0.0   app=core-demo,pod-template-hash=fd9879585

NAME                                    READY   STATUS    RESTARTS   AGE     IP           NODE       NOMINATED NODE   READINESS GATES
pod/core-demo-quarkus-fd9879585-4sphm   1/1     Running   0          2m50s   10.244.0.4   minikube   <none>           <none>
pod/core-demo-quarkus-fd9879585-bdw98   1/1     Running   0          2m50s   10.244.0.3   minikube   <none>           <none>
```

`kubectl describe replicaset` muestra `Controlled By: Deployment/core-demo-quarkus`. El Deployment administra el ReplicaSet y este mantiene las 2 réplicas.

---

## 5. Diferencias respecto al laboratorio original

| Aspecto | Laboratorio | Este despliegue | Motivo |
|---|---|---|---|
| Puerto | 8080 | 8081 | La aplicación escucha en 8081 |
| Respuesta de `/health` | `"checks":[]` | Incluye `catalog-database-check` | El proyecto tiene un chequeo de readiness |
| DNS de minikube | Sin cambios | `8.8.8.8` | La resolución de nombres fallaba |
