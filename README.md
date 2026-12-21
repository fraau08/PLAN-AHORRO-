# Plan de ahorro 2027

App para controlar gastos y ahorro con tres cuentas: BBVA (ingresos), ING (gastos) y MyInvestor (ahorro e inversión), con los movimientos de cada día 3.

`index.html` es la app completa, con `manifest.json` e iconos para la pantalla de inicio del iPhone.

- **Desde GitHub Pages**: los datos se guardan en el propio iPhone (Safari). El plan con las cifras se carga desde una copia de seguridad (Plan → Copia de seguridad → Restaurar copia), así que no hay datos personales en este repositorio.
- **Desde claude.ai**: guarda los datos en el artefacto de Claude.

## Apuntar gastos con Apple Pay

Atajos → Automatización → Transacción (solo la tarjeta de gastos, ejecutar inmediatamente):

1. Texto: `Importe;Comercio`
2. Copiar al portapapeles
3. Abrir URL: `https://fraau08.github.io/PLAN-AHORRO-/?g=Importe&c=Comercio`
