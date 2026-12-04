# Reversión del piloto de Loki

El chart Loki 12.0.0 fija una réplica para el modo monolítico con filesystem, incluso con `singleBinary.replicas: 0`. El estado detenido se obtiene cambiando únicamente `spec.replicas` de `monitoring/StatefulSet/loki` en el manifiesto final.

## Validación local

Desde la raíz del repositorio, en un directorio temporal de trabajo para las salidas, renderizar el StatefulSet con los valores fijados en Git y generar ambos estados con `kubectl patch --local`.

```sh
helm template loki loki --repo https://grafana-community.github.io/helm-charts \
  --version 12.0.0 --namespace monitoring -f platform/monitoring/loki/values.yaml \
  --show-only templates/monolithic/statefulset.yaml > normal.yaml
kubectl patch --local -f normal.yaml --type=json -p '[]' -o json > normal.json
kubectl patch --local -f normal.yaml --type=json \
  --patch-file platform/monitoring/loki/stop.json -o json > stopped.json
diff -u normal.json stopped.json
```

La única diferencia esperada es `spec.replicas: 1` a `0`. Ambos estados conservan la plantilla `storage` de 10 GiB, que corresponde al claim `storage-loki-0` del ordinal 0, y las políticas `whenScaled: Retain` y `whenDeleted: Retain`.

## Pausa después de la aprobación

1. Quitar temporalmente `spec.syncPolicy.automated` de la Application hija `loki` en Git. Esperar a que Argo CD aplique el cambio y confirmar que el auto-sync está deshabilitado y que no hay sync en curso. Mantener la Application en Git durante la pausa. Un sync restauraría el estado normal. El padre tiene auto-prune y quitar la Application de Git podría provocar su borrado.
2. Registrar el UID del StatefulSet, el UID y PV de `storage-loki-0`, y confirmar que el PVC está `Bound` y ambas políticas son `Retain`.
3. Detener el Deployment `loki-argocd-collector` y aplicar el parche JSON `stop.json` al StatefulSet existente. Verificar que `loki-0` se detiene y que ambos UID y el PV se conservan, con el PVC aún `Bound`.
4. Para reanudar, restaurar `spec.syncPolicy.automated: {}` en Git. Confirmar que Argo CD reconcilia el estado normal y que el pod vuelve con el mismo PVC. Si Argo CD ya sincronizó esa revisión y no vuelve a intentarlo, ejecutar un sync manual aprobado.
