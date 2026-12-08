# Evidencia: Laboratorio 2.2, Health Checks y Rolling Updates

| Dato | Valor |
|---|---|
| Servicios | `catalog-service` (1 réplica, imagen `sodasi/catalog-service:1.0.0`) e `inventory-service` (2 réplicas) |
| Imágenes de inventory | `sodasi/inventory-service:1.0.0` y `sodasi/inventory-service:1.1.0` en Docker Hub |
| Clúster | minikube v1.39.0, Kubernetes v1.37.0 (nodo `minikube`) |
| Entorno | Windows 10, PowerShell, Docker Desktop 4.62.0, Maven 3.9.14, Java 25 |
| Puertos | `inventory-service`: 8080. `catalog-service`: 8081 (el de mi proyecto de la Unidad 1) |
| Fecha | 3 de diciembre de 2026 |

---

## 1. Despliegue de ambos servicios

`inventory-service` se creó con el plugin de Quarkus (`rest-jackson`, `smallrye-health`, `smallrye-fault-tolerance`), se implementó `/v1/inventory`, se empaquetó con el Dockerfile del laboratorio y se subió a Docker Hub. Los manifiestos están en `k8s/deployment-service.yaml`. Para `catalog-service` se reutilizaron los YAML ya corregidos del Lab 1.3 (puerto 8081).

```
PS> kubectl get svc
NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
catalog-service     ClusterIP   10.108.71.252   <none>        8080/TCP   38s
inventory-service   ClusterIP   10.97.171.98    <none>        80/TCP     3m23s
kubernetes          ClusterIP   10.96.0.1       <none>        443/TCP    3d1h

PS> kubectl get pods
NAME                                 READY   STATUS    RESTARTS      AGE
catalog-service-57456b977-5rkq4      1/1     Running   0             38s
core-demo-quarkus-fd9879585-4sphm    1/1     Running   2 (40m ago)   3d1h
core-demo-quarkus-fd9879585-bdw98    1/1     Running   2 (40m ago)   3d1h
inventory-service-5f7dd5df9f-7dpvr   1/1     Running   0             3m23s
inventory-service-5f7dd5df9f-d7df7   1/1     Running   0             3m23s
```

Los dos `core-demo-quarkus` son del Lab 2.1 y no afectan este laboratorio.

---

## 2. Health probes

```
PS> kubectl describe pod $POD_NAME | Select-String -Pattern "Liveness|Readiness|Startup"
    Liveness:     http-get http://:8080/health/live delay=10s timeout=2s period=10s #success=1 #failure=3
    Readiness:    http-get http://:8080/health/ready delay=5s timeout=2s period=5s #success=1 #failure=2
    Startup:      http-get http://:8080/health/started delay=5s timeout=2s period=3s #success=1 #failure=20
```

Prueba directa desde dentro del Pod (`kubectl exec $POD_NAME -- curl -s localhost:8080/health/...`):

```
/health/started  -> {"status": "UP", "checks": []}
/health/ready    -> {"status": "UP", "checks": []}
/health/live     -> {"status": "UP", "checks": [{"name": "alive", "status": "UP"}]}
```

| Probe | Endpoint | Si falla |
|---|---|---|
| Startup | `/health/started` | Se reintenta hasta 20 veces (60 s) antes de dar por fallido el arranque |
| Readiness | `/health/ready` | El Pod sale del Service, sin reiniciarse |
| Liveness | `/health/live` | Kubernetes reinicia el contenedor |

En los eventos se ven avisos `Startup probe failed ... connection refused` justo después de crear cada Pod. Es normal: la JVM aún está arrancando y el startup probe espera hasta que responda.

---

## 3. Autorreparación

Con `kubectl get pods -l app=inventory-service --watch` en una segunda terminal, se eliminó el Pod `inventory-service-5f7dd5df9f-7dpvr` con `kubectl delete pod`:

```
inventory-service-5f7dd5df9f-7dpvr   1/1     Running             0   5m58s
inventory-service-5f7dd5df9f-d7df7   1/1     Running             0   5m58s
inventory-service-5f7dd5df9f-7dpvr   1/1     Terminating         0   6m17s
inventory-service-5f7dd5df9f-lj6jp   0/1     Pending             0   0s
inventory-service-5f7dd5df9f-lj6jp   0/1     ContainerCreating   0   0s
inventory-service-5f7dd5df9f-lj6jp   0/1     Running             0   2s
inventory-service-5f7dd5df9f-7dpvr   0/1     Error               0   6m19s
inventory-service-5f7dd5df9f-lj6jp   1/1     Running             0   18s
```

Eventos correspondientes (`kubectl get events --sort-by='.metadata.creationTimestamp'`):

```
26m   Normal   SuccessfulCreate   replicaset/inventory-service-5f7dd5df9f   Created pod: inventory-service-5f7dd5df9f-lj6jp
26m   Normal   Scheduled          pod/inventory-service-5f7dd5df9f-lj6jp    Successfully assigned default/inventory-service-5f7dd5df9f-lj6jp to minikube
26m   Normal   Killing            pod/inventory-service-5f7dd5df9f-7dpvr    Stopping container inventory-service
26m   Normal   Pulling            pod/inventory-service-5f7dd5df9f-lj6jp    Pulling image "sodasi/inventory-service:1.0.0"
26m   Normal   Pulled             pod/inventory-service-5f7dd5df9f-lj6jp    Successfully pulled image "sodasi/inventory-service:1.0.0" in 1.072s
26m   Normal   Created            pod/inventory-service-5f7dd5df9f-lj6jp    Container created
26m   Normal   Started            pod/inventory-service-5f7dd5df9f-lj6jp    Container started
```

El ReplicaSet detectó que faltaba una réplica y creó el reemplazo al instante. El nuevo Pod tardó 18 s en estar `1/1`, y mientras tanto el otro Pod siguió atendiendo. El Pod eliminado terminó en `Error` y no en `Terminating`, porque la JVM sale con código de señal al apagarse.

---

## 4. Rolling Update de 1.0.0 a 1.1.0

Se agregó el campo `version` al `record` de `InventoryResource` (`"v1.1.0"`), se compiló, se construyó y se subió `sodasi/inventory-service:1.1.0`. Con un Pod `load-gen` (busybox) haciendo una petición por segundo a `http://inventory-service/v1/inventory` se ejecutó:

```
kubectl set image deployment/inventory-service inventory-service=sodasi/inventory-service:1.1.0
kubectl rollout status deployment/inventory-service
```

```

```

Secuencia observada con `--watch` (el ReplicaSet nuevo es `64b75c7b9d`):

```
inventory-service-64b75c7b9d-29rzm   0/1   Pending      0   0s
inventory-service-64b75c7b9d-29rzm   1/1   Running      0   22s
inventory-service-5f7dd5df9f-lj6jp   1/1   Terminating  1   21m
inventory-service-64b75c7b9d-876fb   0/1   Pending      0   1s
inventory-service-64b75c7b9d-876fb   1/1   Running      0   14s
inventory-service-5f7dd5df9f-d7df7   1/1   Terminating  1   27m
```

Eventos del cambio:

```
5m56s   Normal   ScalingReplicaSet   deployment/inventory-service              Scaled up replica set inventory-service-64b75c7b9d from 0 to 1
5m33s   Normal   Killing             pod/inventory-service-5f7dd5df9f-lj6jp    Stopping container inventory-service
5m33s   Normal   ScalingReplicaSet   deployment/inventory-service              Scaled down replica set inventory-service-5f7dd5df9f from 2 to 1
5m33s   Normal   ScalingReplicaSet   deployment/inventory-service              Scaled up replica set inventory-service-64b75c7b9d from 1 to 2
5m18s   Normal   ScalingReplicaSet   deployment/inventory-service              Scaled down replica set inventory-service-5f7dd5df9f from 1 to 0
```

Con `maxSurge: 1` y `maxUnavailable: 0`, Kubernetes creó primero un Pod nuevo, esperó a que pasara el readiness probe y solo entonces eliminó uno viejo; nunca hubo 0 Pods listos. Después se repitió con el segundo Pod.

Verificación de versión en los dos Pods:

```
{"service":"inventory-service","status":"UP","timestamp":1796315987334,"version":"v1.1.0"}
{"service":"inventory-service","status":"UP","timestamp":1796315987545,"version":"v1.1.0"}
```

Historial y ReplicaSets:

```
PS> kubectl rollout history deployment/inventory-service
REVISION  CHANGE-CAUSE
1         <none>
2         <none>

PS> kubectl get rs -l app=inventory-service
NAME                           DESIRED   CURRENT   READY   AGE
inventory-service-5f7dd5df9f   0         0         0       29m
inventory-service-64b75c7b9d   2         2         2       2m44s
```

El ReplicaSet de la 1.0.0 queda escalado a 0 y no se borra, lo que permite el rollback.


---

## 5. Rollback

```
PS> kubectl rollout undo deployment/inventory-service
deployment.apps/inventory-service rolled back

PS> kubectl rollout status deployment/inventory-service
Waiting for deployment "inventory-service" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "inventory-service" rollout to finish: 1 old replicas are pending termination...
deployment "inventory-service" successfully rolled out

PS> kubectl rollout history deployment/inventory-service
REVISION  CHANGE-CAUSE
2         <none>
3         <none>
```

Después del rollback los dos Pods (`5f7dd5df9f-gmmgf` y `5f7dd5df9f-qfk9j`) están en `1/1 Running` y responden sin el campo `version`, lo que confirma que volvieron a la 1.0.0:

```
{"service":"inventory-service","status":"UP","timestamp":1796316175552}
{"service":"inventory-service","status":"UP","timestamp":1796316176482}
```

La revisión 1 desaparece del historial porque se reutiliza como la nueva revisión 3.

---

## 6. Explicación técnica

Creé `inventory-service` como un segundo microservicio y lo desplegué junto a `catalog-service`. El Deployment declara 2 réplicas, tres probes (startup, readiness y liveness) y una estrategia `RollingUpdate` con `maxUnavailable: 0`. Al borrar un Pod, el ReplicaSet creó otro al instante y el servicio no dejó de responder. Al cambiar la imagen a 1.1.0, Kubernetes creó un ReplicaSet nuevo y reemplazó los Pods uno por uno, esperando el readiness de cada Pod nuevo. Con `rollout undo` volví a la 1.0.0 sin reconstruir nada, porque el ReplicaSet anterior seguía existiendo.

---

## 7. Diferencias respecto al laboratorio original

| Aspecto | Laboratorio | Este despliegue | Motivo |
|---|---|---|---|
| Comando de creación | `-DprojectGroupId=com.ecom ...` sin comillas | Cada `-D...` entre comillas | PowerShell separa los argumentos que llevan punto |
| Puerto de `catalog-service` | 8080 | 8081 y mi imagen `sodasi/catalog-service:1.0.0` | Mi aplicación de la Unidad 1 escucha en 8081 |
| `kubectl exec -it` | Con `-it` | Sin `-it` | Evita errores de terminal interactiva en PowerShell |
| Generador de tráfico | `kubectl run ... &` | Pod `load-gen` definido en YAML | La sintaxis de Linux no funciona en PowerShell |
| Historial tras el rollback | Revisiones 1, 2 y 3 | Revisiones 2 y 3 | Kubernetes reutiliza la revisión anterior como la nueva |

## 8. Problemas encontrados

1. **Minikube detenido** al retomar el laboratorio: se reinició con `minikube start` y se repitió el arreglo del DNS (`nameserver 8.8.8.8`).
2. **`docker build` fallaba con `unknown instruction: @"`:** el bloque de PowerShell se había pegado dentro del archivo `Dockerfile`. Se recreó ejecutando el bloque en la terminal.
3. **`docker push` con `insufficient_scope`:** faltaba iniciar sesión en Docker Hub; se resolvió con `docker login`.
4. **Disco C: sin espacio** (0.1 GB libres): se movió la ubicación del disco de Docker Desktop a `D:` desde Settings, Resources, Advanced. Tras reiniciar el motor, minikube y los Pods se conservaron.
