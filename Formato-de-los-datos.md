# Formato de los datos (docs/data/senales_visor.js)

Lo genera automáticamente el proceso EjecutarTN-ITS. No se edita a mano.

Define el objeto `DATOS_VISOR` con:

| Campo | Contenido |
|---|---|
| `fecha` | Fecha del JSON (se muestra en la cabecera y en el nombre del CSV) |
| `total_json` | Total de señales del JSON |
| `sin_coordenadas` | Señales sin coordenadas (se muestra en el resumen) |
| `senales` | Lista de señales |

Cada señal es una lista con los datos en este orden:

| Posición | Dato |
|---|---|
| 0 | Longitud |
| 1 | Latitud |
| 2 | ID |
| 3 | Vía |
| 4 | PK |
| 5 | Código de la señal |
| 6 | Margen |
| 7 | Zona |
| 8 | Característica general |
| 9 | Característica particular |
| 10 | Ámbito |
| 11 | Fuera de España (1 = sí) |

> ⚠️ Este orden debe coincidir con `CAMPOS_VISOR` en EjecutarTN-ITS.
> Si se cambia en un sitio, hay que cambiarlo también en `docs/js/visor.js`.

## Reglas que aplica el visor

- **Velocidad:** se obtiene del código de la señal (`R-301_120` → 120, `R-301_40-cajF` → 40).
- **Señales de bici:** se descartan las que contienen "bici" en el código o en las características. No se pintan ni se cuentan.
- **Fuera de España:** se pintan con borde negro y nunca se agrupan.