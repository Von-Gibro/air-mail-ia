# Actualizaciones de VonGibro Mail

Esta carpeta publica el manifiesto firmado del canal estable de AirMail.

## Archivos

- `stable.json`: manifiesto de la versión estable más reciente. Se publica únicamente cuando existe un ZIP real, firmado y notarizado, en GitHub Releases.

## Seguridad

AirMail sólo acepta manifiestos por HTTPS firmados con Ed25519. Antes de descargar verifica versión, sistema mínimo, tamaño y SHA-256. La clave privada de publicación permanece fuera de GitHub y del repositorio del producto.

## Publicación

1. Crear una GitHub Release versionada, por ejemplo `v1.0.0`.
2. Adjuntar `AirMail-1.0.0.zip`, firmado y notarizado.
3. Generar `stable.json` con el script oficial de AirMail y la clave privada offline.
4. Verificar el manifiesto y la descarga en una cuenta piloto.
5. Incorporar el manifiesto a esta carpeta sólo después de publicar la Release.

No se deben subir contraseñas, tokens, certificados, perfiles de notarización ni claves privadas.
