# Despliegue progresivo con Argo Rollouts

Esta demo usa dos recursos `Rollout`, sin `Deployment` para la aplicación:

| Rollout | Estrategia | Acceso de usuarios | Aprobación |
| --- | --- | --- | --- |
| `checkout-canary` | 20, 40, 60, 80 y 100 % | Service `checkout` | Pausas de 10 minutos; aprobación obligatoria antes de 100 % |
| `checkout-bluegreen` | Blue Green | Service `checkout-bg-active`; pruebas por `checkout-bg-preview` | `autoPromotionEnabled: false` |

v1 usa `nginx:1.25-alpine` y v2 usa `nginx:1.27-alpine`. Los Services `checkout-stable` y `checkout-canary` permiten inspeccionar cada ReplicaSet por separado. Sin Ingress o service mesh, el Service `checkout` reparte solicitudes entre pods listos: los pesos son aproximados y pueden variar durante la transición. Cinco réplicas permiten observar tramos de un pod (20 %) cuando el paso está estable.

## Preparación

Requiere Kubernetes, `kubectl` y acceso a las imágenes de nginx. Instalar Argo Rollouts v1.10.2 si todavía no está instalado:

```powershell
kubectl create namespace argo-rollouts
kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/install.yaml
kubectl rollout status deployment/argo-rollouts -n argo-rollouts
```

En Windows, descargar el [plugin oficial v1.10.2](https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/kubectl-argo-rollouts-windows-amd64) como `kubectl-argo-rollouts.exe` en esta carpeta. Su SHA-256 es `d41f9e4823f32e9270f4b9257d61f2ccb96e4097f2b4f8bc4ff39f01f1d4a90f`.

```powershell
kubectl apply -k .
kubectl get rollouts,pods,svc -n progressive-delivery
```

Esperar a que v1 tenga 5 pods Canary y 3 Blue Green listos antes de actualizar.

## Canary: actualizar, validar y promover

```powershell
.\kubectl-argo-rollouts.exe set image checkout-canary checkout=nginx:1.27-alpine -n progressive-delivery
.\kubectl-argo-rollouts.exe get rollout checkout-canary -n progressive-delivery
kubectl get pods -n progressive-delivery -l app=checkout-canary
```

El primer paso debe mostrar `SetWeight: 20`, `ActualWeight: 20`, `Paused`, un pod v2 y cuatro v1. Hay 10 minutos para revisar salud, registros y solicitudes. Para adelantar una pausa tras validar manualmente:

```powershell
.\kubectl-argo-rollouts.exe promote checkout-canary -n progressive-delivery
```

Repetir la inspección en 40, 60 y 80 %. Tras la pausa de 80 %, una pausa indefinida exige promoción manual antes del paso a 100 %. `promote --full` omite las etapas restantes y no se usa en esta demo.

## Simular un problema y ejecutar rollback Canary

Durante una actualización Canary, `failure-patch.json` cambia la ruta de readiness de v2 a `/fallo-simulado`, que nginx responde con HTTP 404:

```powershell
kubectl patch rollout checkout-canary -n progressive-delivery --type=json --patch-file failure-patch.json
kubectl get pods -n progressive-delivery -l app=checkout-canary
kubectl describe pod NOMBRE_DEL_POD_V2 -n progressive-delivery
.\kubectl-argo-rollouts.exe abort checkout-canary -n progressive-delivery
.\kubectl-argo-rollouts.exe undo checkout-canary --to-revision=1 -n progressive-delivery
.\kubectl-argo-rollouts.exe get rollout checkout-canary -n progressive-delivery
```

El evento `Readiness probe failed: HTTP probe failed with statuscode: 404` confirma el fallo. `abort` devuelve el tráfico a la versión estable, y `undo --to-revision=1` restaura también la especificación deseada, incluida la ruta `/`. El número de revisión 1 corresponde a una instalación nueva de esta demo; en otro clúster consultar `get rollout` y elegir la revisión v1 real.

## Blue Green: preview, promoción y rollback

```powershell
.\kubectl-argo-rollouts.exe set image checkout-bluegreen checkout=nginx:1.27-alpine -n progressive-delivery
.\kubectl-argo-rollouts.exe get rollout checkout-bluegreen -n progressive-delivery
kubectl get svc checkout-bg-active checkout-bg-preview -n progressive-delivery -o yaml
kubectl port-forward svc/checkout-bg-preview 8081:80 -n progressive-delivery
```

En otra terminal, `Invoke-WebRequest http://localhost:8081/` permite validar preview. Mientras el Rollout indique `BlueGreenPause`, el Service activo sigue en v1. Para activar v2:

```powershell
.\kubectl-argo-rollouts.exe promote checkout-bluegreen -n progressive-delivery
.\kubectl-argo-rollouts.exe get rollout checkout-bluegreen -n progressive-delivery
```

Para volver de v2 a v1 después de promover, `undo` crea preview de v1. Como la promoción automática está desactivada, se debe aprobar también ese cambio:

```powershell
.\kubectl-argo-rollouts.exe undo checkout-bluegreen --to-revision=1 -n progressive-delivery
.\kubectl-argo-rollouts.exe get rollout checkout-bluegreen -n progressive-delivery
.\kubectl-argo-rollouts.exe promote checkout-bluegreen -n progressive-delivery
.\kubectl-argo-rollouts.exe get rollout checkout-bluegreen -n progressive-delivery
```

Si el problema se detecta **antes** de promover Blue Green, ejecutar `abort` y luego restaurar la imagen v1 con `undo --to-revision=1`.

## Resultado observado en el clúster local

El 4 de diciembre de 2026, en `docker-desktop` con Kubernetes v1.36.1 y Argo Rollouts v1.10.2: v1 inició con 5/5 pods Canary y 3/3 Blue Green listos; Canary v2 se pausó en 20 % con peso real 20 % y avanzó mediante `promote`; Blue Green v2 quedó en preview y pasó a activo mediante `promote`. La revisión Canary con `/fallo-simulado` quedó en `0/1 Ready` con eventos HTTP 404. Se ejecutaron `abort` y `undo --to-revision=1` para Canary, y `undo --to-revision=1` seguido de `promote` para Blue Green.
