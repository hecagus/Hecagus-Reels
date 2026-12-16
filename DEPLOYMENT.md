# Requisitos de alojamiento

El repositorio no exige un proveedor de despliegue.
- Directorio publicado: `web`.
- Compilación o validación: `usar el procedimiento del proyecto`.
- No publicar secretos ni archivos internos.

## Cabeceras HTTP requeridas

Ruta: `/(.*)`

- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Frame-Options: DENY`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

El alojamiento elegido debe aplicar y comprobar estas cabeceras antes de publicar. No se crea un despliegue nuevo.
