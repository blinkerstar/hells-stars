# Integración de duraciones para el administrador de Keys

Este paquete contiene únicamente los archivos del panel administrativo y la lógica auxiliar para el Worker. No incluye ni modifica `index.html` ni archivos IPA.

## Archivos del panel

- `admin.html`: interfaz del administrador.
- `admin.js`: comportamiento del panel; envía `durationUnit` y `durationAmount` al endpoint existente `/api/admin/licenses/create`.
- `admin.css`: estilos originales del panel, sin cambios.

Los tres archivos deben publicarse juntos en la misma ubicación del panel administrativo. Si el panel está servido desde GitHub Pages, colócalos en la ruta donde ya vive el administrador, conservando las rutas que use tu sitio.

## Worker de Cloudflare

`worker-duration-patch.js` NO es un Worker completo. Integra su función `durationFromRequest` en el Worker actual y usa el resultado como `expires_at` al crear la licencia. Conserva todo el código existente. Después despliega el Worker.

## Límites admitidos

- Minutos: 1–10.000.
- Horas: 1–1.000.
- Días: 1–1.000.
- Semanas: 1–100, incluyendo medias semanas.
- Meses: 1–100 meses calendario.
- Años: 1–100 años calendario.
- Permanente: `expires_at` debe guardarse como SQL NULL.

Meses y años se calculan en calendario UTC, ajustando al último día del mes cuando el día original no existe en el mes de destino. No se aproximan a 30 días ni 365 días.

Se conserva compatibilidad con peticiones antiguas que envíen `durationSeconds` o `days`.

## Nota de despliegue

El cambio del frontend por sí solo no activa las nuevas duraciones. El Worker debe aceptar `durationUnit` y `durationAmount` y ser desplegado en Cloudflare. Las licencias ya existentes no necesitan modificarse.
