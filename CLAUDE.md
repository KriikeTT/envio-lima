# Formulario de envío Lima – Luxury Skincar's

Link: https://lima.luxuryskincars.com · Repositorio: KriikeTT/envio-lima · Carpeta: `C:\Luxury Skincars Claude\envio-lima`

## Qué hace

Formulario para clientes de Lima Metropolitana y Callao: DNI (nombre automático) o carnet de extranjería, celular, boleta o factura
(RUC validado en SUNAT y placa), método de pago (Yape o tarjeta con aviso de 5% adicional), distrito, dirección, referencia y el botón
"Usar mi ubicación actual". Los datos llegan por WhatsApp con links de Google Maps y Waze. No usa Shalom.

## Cómo está armado

- Todo está en `index.html`, que se edita directamente. No hay script de construcción.
- Los distritos están escritos en el mismo archivo. Si el cliente no comparte su ubicación, la referencia es obligatoria.
- Consulta DNI y RUC en el Cloudflare Worker `dni-luxury` (código en `..\shalom-form\dni-proxy-worker.js`, repositorio envio-shalom).
- La lógica de DNI, RUC, boleta/factura y método de pago es la misma del formulario Shalom (`..\shalom-form\plantilla.html`): un cambio se repite en los dos.

## Cómo se despliega

- GitHub Pages, rama `main`: con `git push` queda publicado en 1 o 2 minutos. Cloudflare solo tiene el DNS (CNAME `lima`, "solo DNS"). No borrar `CNAME` ni `.nojekyll`.
- El Worker se actualiza aparte, en el panel de Cloudflare. `https://lima.luxuryskincars.com` debe seguir en su variable `ORIGENES`.

## Pendiente

- Nada pendiente.

## Regla para Claude (siempre)

1. Antes de empezar: `git pull --rebase` (se trabaja desde dos equipos, la PC y la laptop).
2. Después de cada cambio: agrega una línea arriba del todo en "Historial de cambios" (`- DD/MM/AAAA — qué cambió`), actualiza "Pendiente" si corresponde y sube todo a GitHub en el mismo commit.
3. Este repositorio es PÚBLICO y este archivo se puede leer en internet: nunca escribas aquí claves, PIN, tokens, tarifas de pago, costos ni datos de clientes.
4. Responde en español.

## Historial de cambios

<!-- historial: lo más nuevo arriba -->
- 19/12/2026 — Se crea este CLAUDE.md con el contexto del proyecto para trabajar también desde la laptop
- 07/12/2026 — Método de pago: Yape o tarjeta de crédito (aviso informativo de 5% adicional, también en el WhatsApp)
- 28/11/2026 — DNI o carnet de extranjería (C.E. con nombre manual), también en la boleta
- 26/11/2026 — Link de Waze en el mensaje y repartidor en vez de moto
- 26/11/2026 — Publicar sin Jekyll
- 26/11/2026 — Formulario de envío Lima con botón Usar mi ubicación
