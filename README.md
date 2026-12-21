# Aristóteles · Womanly

Tablero de gerente de ventas (Aristóteles v4) de **Womanly**: leads, tiempos de respuesta, seguimiento, citas agendadas, citas logradas (la paciente asistió) y tasa de asistencia, sobre su Kommo. Lo hizo Digital Crew.

## Cómo funciona
- `index.html` es una página estática; la sirve nginx (`Dockerfile`).
- **La página no trae datos ni la clave.** Al dar «Generar reporte» pide los datos al webhook del n8n de la agencia, **`GERENTE-VENTAS-WOMANLY-V4`** (flujo «aristoteles v4 - womanly»), que los lee de Kommo en ese momento.
- **Clave:**
  - El webhook solo responde si cada consulta trae la clave del tablero en el encabezado `x-aristoteles-clave`.
  - La página la toma del **fragmento del enlace**: `https://<sitio>/#k=<clave>`. El navegador nunca manda el fragmento al servidor del sitio.
  - La página la guarda en esa pestaña y la borra de la barra de direcciones.
  - Sin el enlace completo, el tablero no carga nada.
  - La clave no está en este repo; el enlace completo lo entrega Digital Crew por privado.
- **Privacidad:** el flujo devuelve solo iniciales de las pacientes; nunca teléfonos, correos ni datos de salud. Tampoco muestra montos.

## Archivos
| Archivo | Qué es |
|---|---|
| `index.html` | La página (generada; **no se edita a mano**) |
| `Dockerfile` | nginx estático para EasyPanel |
| `flujo-n8n-aristoteles-womanly.json` | Respaldo del flujo n8n, **sin token de Kommo y sin clave** (van como `TOKEN_DE_KOMMO` y `CLAVE_DEL_TABLERO`) |

## Cambios
**No se edita `index.html` a mano.** Se cambia la config o los generadores en el build local de Digital Crew (`womanly-v4-build`: `womanly.config.js`, `html_womanly.js` y parches), se regenera la página y se sube aquí. El flujo se actualiza desde ese mismo build.
