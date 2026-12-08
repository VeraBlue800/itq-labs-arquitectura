# Evidencia: Laboratorio 2.3, Configuración externa y escalamiento automático

| Dato | Valor |
|---|---|
| Servicio | `inventory-service` (imagen `sodasi/inventory-service:1.0.0`, 2 réplicas iniciales) |
| Objetos nuevos | ConfigMap `inventory-config`, Secret `inventory-secrets`, HPA `inventory-hpa`, Metrics Server |
| Clúster | minikube v1.39.0, Kubernetes v1.37.0 (nodo `minikube`) |
| Entorno | Windows 10, PowerShell, Docker Desktop 4.62.0 |
| Fecha | 6 de diciembre de 2026 |

---

## 1. ConfigMap y Secret

Se creó `k8s/config-secrets.yaml` con el ConfigMap (`APP_ENVIRONMENT`, `INVENTORY_DB_HOST`, `LOG_LEVEL`) y el Secret (`DB_PASSWORD`, `API_KEY_EXTERNAL`). Los valores son de ejemplo.

```
PS> kubectl apply -f k8s\config-secrets.yaml
configmap/inventory-config created
secret/inventory-secrets created

PS> kubectl get configmap,secret
NAME                         DATA   AGE
configmap/inventory-config   3      10s
configmap/kube-root-ca.crt   1      6d5h

NAME                       TYPE     DATA   AGE
secret/inventory-secrets   Opaque   2      10s
```

`kube-root-ca.crt` lo crea Kubernetes automáticamente en cada namespace.

**Base64 no es encriptación.** El valor guardado en el Secret se decodifica con un comando:

```
PS> $B64 = kubectl get secret inventory-secrets -o jsonpath='{.data.DB_PASSWORD}'
PS> $B64
UHJvZFNlY3VyZTIwMjYh
PS> [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($B64))
ProdSecure2026!
```

---

## 2. Inyección de variables en el Deployment

En `k8s/deployment-service.yaml` se agregó la sección `env`: tres variables con `configMapKeyRef` y una con `secretKeyRef`. Como cambió la plantilla del Pod, Kubernetes hizo un rolling update:

```
PS> kubectl rollout status deployment/inventory-service --timeout=180s
Waiting for deployment "inventory-service" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "inventory-service" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "inventory-service" rollout to finish: 1 old replicas are pending termination...
deployment "inventory-service" successfully rolled out

PS> kubectl get pods -l app=inventory-service
NAME                                 READY   STATUS        RESTARTS        AGE
inventory-service-55d6dbd7bc-6llp6   1/1     Running       0               63s
inventory-service-55d6dbd7bc-fm5ws   1/1     Running       0               33s
inventory-service-5f7dd5df9f-qfk9j   1/1     Terminating   1 (9m33s ago)   3d3h
```

Variables dentro del Pod (se omiten las variables del sistema que también coinciden con el filtro):

```
PS> kubectl exec $POD_NAME -- env | Select-String "APP_|LOG_|DB_"
APP_ENVIRONMENT=production-k8s
INVENTORY_DB_HOST=db.acme.local
LOG_LEVEL=INFO
DB_PASSWORD=ProdSecure2026!
```

Solo se inyectan 4 variables: `API_KEY_EXTERNAL` existe en el Secret, pero este Deployment no la usa. La aplicación Quarkus no lee estas variables; el laboratorio demuestra que Kubernetes las entrega al contenedor sin recompilar la imagen.

---

## 3. Metrics Server

```
PS> minikube addons enable metrics-server
PS> kubectl top pods
error: Metrics API not available          (primer intento, el Pod acababa de arrancar)

PS> kubectl top pods
NAME                                 CPU(cores)   MEMORY(bytes)
catalog-service-57456b977-5rkq4      5m           125Mi
core-demo-quarkus-fd9879585-4sphm    1m           67Mi
core-demo-quarkus-fd9879585-bdw98    1m           62Mi
inventory-service-55d6dbd7bc-6llp6   5m           75Mi
inventory-service-55d6dbd7bc-fm5ws   5m           74Mi
```

Antes de activarlo se comprobó que minikube llegaba a `registry.k8s.io` (respuesta `HTTP/2 401`, que indica que hay conexión), porque de ahí se descarga la imagen de Metrics Server.

---

## 4. HPA escalando bajo carga

```
PS> kubectl apply -f k8s\hpa.yaml
horizontalpodautoscaler.autoscaling/inventory-hpa created

PS> kubectl get hpa inventory-hpa --watch
NAME            REFERENCE                      TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
inventory-hpa   Deployment/inventory-service   cpu: 5%/50%   2         6         2          1s
```

El objetivo es 50% del request (100m), con mínimo 2 y máximo 6 réplicas.

### 4.1 Generador de carga

Pod `inventory-load-gen` (busybox:1.37): 20 procesos concurrentes durante 180 segundos contra `http://inventory-service/v1/inventory`.

```
PS> kubectl create -f k8s\load-generator.yaml
pod/inventory-load-gen created
PS> kubectl wait --for=condition=Ready pod/inventory-load-gen --timeout=90s
pod/inventory-load-gen condition met
PS> kubectl logs -f inventory-load-gen
Verificando el endpoint antes de generar carga...
Connecting to inventory-service (10.97.171.98:80)
  HTTP/1.1 200 OK
  content-length: 71
  connection: close
  Content-Type: application/json
...
{"service":"inventory-service","status":"UP","timestamp":1796588169481}
Iniciando 20 procesos durante 180 segundos.
Proceso 2: 1756 peticiones completadas.
Proceso 13: 1740 peticiones completadas.
Proceso 19: 1746 peticiones completadas.
Proceso 15: 1753 peticiones completadas.
Proceso 14: 1711 peticiones completadas.
Proceso 11: 1739 peticiones completadas.
Proceso 12: 1769 peticiones completadas.
Proceso 7: 1745 peticiones completadas.
Proceso 3: 1702 peticiones completadas.
Proceso 20: 1738 peticiones completadas.
Proceso 8: 1751 peticiones completadas.
Proceso 4: 1743 peticiones completadas.
Proceso 5: 1763 peticiones completadas.
Proceso 9: 1714 peticiones completadas.
Proceso 1: 1758 peticiones completadas.
Proceso 18: 1769 peticiones completadas.
Proceso 6: 1734 peticiones completadas.
Proceso 17: 1758 peticiones completadas.
Proceso 16: 1769 peticiones completadas.
Proceso 10: 1731 peticiones completadas.
Carga finalizada sin errores detectados.

PS> kubectl get pod inventory-load-gen
NAME                 READY   STATUS      RESTARTS   AGE
inventory-load-gen   0/1     Completed   0          5m38s
```

La comprobación inicial respondió HTTP 200 con el JSON del servicio, y los 20 procesos completaron entre 1,702 y 1,769 peticiones cada uno (unas 34,900 en total, casi 200 por segundo) sin errores.

### 4.2 Escalamiento observado

```
NAME            REFERENCE                      TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
inventory-hpa   Deployment/inventory-service   cpu: 5%/50%     2         6         2          6m32s
inventory-hpa   Deployment/inventory-service   cpu: 74%/50%    2         6         2          7m37s
inventory-hpa   Deployment/inventory-service   cpu: 74%/50%    2         6         3          7m53s
inventory-hpa   Deployment/inventory-service   cpu: 143%/50%   2         6         3          8m40s
inventory-hpa   Deployment/inventory-service   cpu: 143%/50%   2         6         6          8m56s
inventory-hpa   Deployment/inventory-service   cpu: 66%/50%    2         6         6          9m26s
```

Con la fórmula del HPA, `réplicas deseadas = ceil(réplicas actuales × CPU actual / CPU objetivo)`:

| Momento | CPU / objetivo | Cálculo | Resultado |
|---|---|---|---|
| Sin carga | 5% / 50% | `ceil(2 × 5/50) = 1` | Se mantiene en 2 por `minReplicas` |
| Llega la carga | 74% / 50% | `ceil(2 × 74/50) = 3` | Sube a 3 |
| Sigue subiendo | 143% / 50% | `ceil(3 × 143/50) = 9` | Sube a 6 (límite `maxReplicas`) |
| Con 6 réplicas | 66% / 50% | `ceil(6 × 66/50) = 8` | Se mantiene en 6, ya no puede crecer |

Pods nuevos creándose (todos pasaron a `1/1 Running` en 23 a 34 segundos):

```
inventory-service-55d6dbd7bc-7mcnx   0/1   Pending             0   1s
inventory-service-55d6dbd7bc-6hh2v   0/1   ContainerCreating   0   1s
inventory-service-55d6dbd7bc-zrmf9   0/1   ContainerCreating   0   1s
inventory-service-55d6dbd7bc-6hh2v   1/1   Running             0   23s
inventory-service-55d6dbd7bc-7mcnx   1/1   Running             0   27s
inventory-service-55d6dbd7bc-zrmf9   1/1   Running             0   34s
```

Estado al terminar la carga:

```
PS> kubectl get pods -l app=inventory-service
NAME                                 READY   STATUS    RESTARTS   AGE
inventory-service-55d6dbd7bc-6hh2v   1/1     Running   0          3m39s
inventory-service-55d6dbd7bc-6llp6   1/1     Running   0          23m
inventory-service-55d6dbd7bc-7mcnx   1/1     Running   0          3m39s
inventory-service-55d6dbd7bc-dr6qm   1/1     Running   0          4m42s
inventory-service-55d6dbd7bc-fm5ws   1/1     Running   0          23m
inventory-service-55d6dbd7bc-zrmf9   1/1     Running   0          3m39s
```

```
PS> kubectl describe hpa inventory-hpa
Metrics:                                               ( current / target )
  resource cpu on pods  (as a percentage of request):  3% (3m) / 50%
Min replicas:                                          2
Max replicas:                                          6
Deployment pods:                                       6 current / 6 desired
Conditions:
  Type            Status  Reason               Message
  ----            ------  ------               -------
  AbleToScale     True    ScaleDownStabilized  recent recommendations were higher than current one, applying the highest recent recommendation
  ScalingActive   True    ValidMetricFound     the HPA was able to successfully calculate a replica count from cpu resource utilization (percentage of request)
  ScalingLimited  True    TooManyReplicas      the desired replica count is more than the maximum replica count
Events:
  Normal  SuccessfulRescale  4m44s  horizontal-pod-autoscaler  New size: 3; reason: cpu resource utilization (percentage of request) above target
  Normal  SuccessfulRescale  3m41s  horizontal-pod-autoscaler  New size: 6; reason: cpu resource utilization (percentage of request) above target
```

- `ScalingLimited: TooManyReplicas`: el HPA calculó que necesitaba más de 6 réplicas, pero `maxReplicas: 6` se lo impidió.
- `ScaleDownStabilized`: la CPU ya había bajado a 3%, pero el HPA esperó antes de reducir (ver sección 5).

---

## 5. HPA reduciendo sin carga

```
NAME            REFERENCE                      TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
inventory-hpa   Deployment/inventory-service   cpu: 66%/50%   2         6         6          9m26s
inventory-hpa   Deployment/inventory-service   cpu: 61%/50%   2         6         6          10m
inventory-hpa   Deployment/inventory-service   cpu: 3%/50%    2         6         6          11m
inventory-hpa   Deployment/inventory-service   cpu: 2%/50%    2         6         6          12m
inventory-hpa   Deployment/inventory-service   cpu: 1%/50%    2         6         6          13m
inventory-hpa   Deployment/inventory-service   cpu: 2%/50%    2         6         6          14m
inventory-hpa   Deployment/inventory-service   cpu: 2%/50%    2         6         6          16m
inventory-hpa   Deployment/inventory-service   cpu: 1%/50%    2         6         2          16m
```

La CPU cayó a 3% hacia el minuto 11, pero el HPA mantuvo las 6 réplicas hasta el minuto 16: unos cinco minutos, que es la ventana de estabilización por defecto para reducir. Después volvió a **2 réplicas** de un solo paso. El escalamiento hacia arriba fue rápido (cerca de 2 minutos) y hacia abajo deliberadamente lento, para no reaccionar a picos cortos.

> Pendiente: añadir aquí la captura de `kubectl get pods -l app=inventory-service` con solo 2 Pods en `Running`.

---

## 6. Explicación técnica

Externalicé la configuración con un ConfigMap (datos no sensibles) y un Secret (credenciales), y los inyecté como variables de entorno desde el Deployment. Así la misma imagen puede usarse en dev, staging o prod con distinta configuración y sin recompilar. Comprobé que el Secret solo está codificado en base64 y no cifrado: cualquiera con acceso a él recupera la contraseña, por lo que en producción haría falta cifrado en reposo en etcd y RBAC restrictivo.

Activé Metrics Server y creé un HPA con objetivo de 50% de CPU sobre el request de 100m, con entre 2 y 6 réplicas. Con un Pod generador de 20 procesos concurrentes la CPU subió a 74% y luego a 143%; el HPA pasó de 2 a 3 y a 6 réplicas, limitado por `maxReplicas`. Al terminar la carga, la CPU cayó a ~2% y, tras cinco minutos de estabilización, volvió a 2 réplicas. Los requests de CPU son indispensables: sin ellos el HPA no puede calcular porcentajes y muestra `<unknown>`.

---

## 7. Diferencias respecto al laboratorio original

| Aspecto | Laboratorio | Este despliegue | Motivo |
|---|---|---|---|
| Imagen | `<tu-usuario-dockerhub>/inventory-service:1.0.0` | `sodasi/inventory-service:1.0.0` | Mi usuario de Docker Hub |
| Comandos | Bash (`grep`) | PowerShell (`Select-String`) | Entorno Windows |
| Archivos YAML | Se crean con un editor | Se crearon con here-strings de PowerShell (`@' ... '@`) | Comillas simples para que PowerShell no interprete los `$` |
| Filtro de `env` | `APP_\|LOG_\|DB_` | Mismo filtro | También coincide con variables como `JAVA_APP_JAR` y `CATALOG_SERVICE_*`, que se omiten en la evidencia |
| `TARGETS` del HPA | `2%/50%` | `cpu: 5%/50%` | Formato de la versión de kubectl usada |
| Réplicas máximas | El laboratorio indica que no se garantiza llegar a 6 | Se llegó a 6 con `CONCURRENCY=20` | La carga fue suficiente |

## 8. Notas

- Los Secrets y valores de este laboratorio son de ejemplo. El archivo `k8s/config-secrets.yaml` no debe subirse a un repositorio.
- Antes de activar Metrics Server se comprobó la conexión de minikube a `registry.k8s.io`, porque en el Lab 2.1 había fallado la resolución de DNS (se corrigió con `nameserver 8.8.8.8`, que debe repetirse en cada reinicio de minikube).
