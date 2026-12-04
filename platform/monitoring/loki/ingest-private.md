# Ingesta HTTPS privada de Loki

Argo CD toma estos manifiestos del mismo Kustomize que Loki. La ruta se mantiene cerrada con una clase de Ingress pendiente, cero réplicas del proxy y una NetworkPolicy sin orígenes permitidos.

## Activación por Git

1. Registrar `loki-ingest.int.sanvicr.com` como un registro A interno con destino `172.20.50.101`. Confirmar que `172.20.50.101:443` es el frontend privado de la IngressClass elegida, accesible desde deimos y sin publicación hacia Internet. Si se aprovisiona mediante el MetalLB de este repo, la IP requiere un pool compatible en ese segmento.
2. Confirmar que el controlador conserva el Host original, descarta el `X-Forwarded-Proto` que envía el cliente y lo genera a partir de la conexión TLS confiable. El frontend debe rechazar HTTP o redirigirlo sin reenviarlo al proxy. Restringir TCP/443 al origen de deimos en el salto que vea su IP de forma fiable.
3. Aprovisionar fuera de Git `monitoring/loki-ingest-tls` con certificado válido para `loki-ingest.int.sanvicr.com` y su cadena. Crear `monitoring/loki-ingest-auth` con clave `htpasswd` y una sola identidad `deimos-loki-writer`. Guardar la contraseña del colector fuera de Git.
4. Sustituir `ingress: []` por una regla TCP 8080 con `namespaceSelector` y `podSelector` en el mismo elemento `from`, limitada a los pods del controlador privado. Verificar la política efectiva con la CNI, en especial si el controlador usa red de host o SNAT. Asignar la clase verificada y cambiar las réplicas del proxy a una en el mismo cambio Git.
5. Validar `nginx -t`, POST sin credenciales o con credenciales inválidas (401), POST válido con un evento (204), método distinto en push (405) y ausencia de rutas de consulta, métricas y administración (404 o rechazo del frontend). Confirmar desde fuera que el frontend no es accesible desde Internet.

## Colector externo

Escribir con HTTP Basic a `https://loki-ingest.int.sanvicr.com/loki/api/v1/push` con la identidad `deimos-loki-writer`. El colector necesita DNS interno, conectividad TCP/443 y confiar en la CA que emitió el certificado. Mantener habilitada la validación de hostname y certificado.
