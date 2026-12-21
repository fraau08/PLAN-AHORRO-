# Plan de ahorro 2027

App para controlar ingresos, gastos y ahorro de 2027 con tres cuentas:

- **BBVA**: cuenta de ingresos (Visual Arts 1.370 € + APT Solar 200 €).
- **ING**: cuenta de gastos (fijos y gastos variables).
- **MyInvestor**: ahorro e inversión.

## Reparto mensual (1.570 €)

| Destino | € | % | Cuenta |
|---|---|---|---|
| Ahorro e inversión | 950 € | 60,5 % | MyInvestor |
| Ocio y caprichos | 250 € | 15,9 % | ING |
| Gastos fijos (Unity, Claude, DAZN, Spotify) | 154 € | 9,8 % | ING |
| Gasolina | 150 € | 9,6 % | ING |
| Imprevistos | 66 € | 4,2 % | ING |

## Cada día 3

1. Comprobar que han entrado los ingresos en BBVA.
2. BBVA → ING: 620 €.
3. BBVA → MyInvestor: 950 € (primero hasta llenar un colchón de 2.000 €, después a inversión).
4. ING → MyInvestor: lo que sobró de los gastos variables del mes anterior.

## La app

`index.html` es la app completa (un solo archivo). Pestañas: Inicio, Día 3, Ahorro y Plan.

Guarda los datos en la base de datos de su artefacto en claude.ai, así que **solo guarda datos cuando se abre desde claude.ai**:
https://claude.ai/artifact/BeBZrFFhtJVmnq9eNJhMVM

### Apuntar gastos con Apple Pay

Atajos → Automatización → Transacción (tarjeta de ING, ejecutar inmediatamente):

1. Texto: `Importe;Comercio`
2. Copiar al portapapeles
3. Abrir URL: `https://claude.ai/artifact/BeBZrFFhtJVmnq9eNJhMVM?g=Importe&c=Comercio`
