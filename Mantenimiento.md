# Mantenimiento

## Cambiar textos
Todos los textos están en `docs/js/GlobalNames.js`.
- Los textos con `{llaves}` llevan un dato que se rellena solo. Se pueden mover o quitar, pero no cambiar su nombre.
- Si falta una clave, en el visor aparece como `[CLAVE]`.

## Cambiar colores o tramos de velocidad
En `docs/js/visor.js`, constante `GRUPOS_VELOCIDAD`. La leyenda se genera sola.
Las velocidades que no estén en ningún tramo se pintan en gris (`COLOR_OTRO`).

| Tramo (km/h) | Color |
|---|---|
| 10–40 | #7b2cbf |
| 50 | #0284c7 |
| 60–70 | #0d9488 |
| 80 | #ca8a04 |
| 90 | #ea580c |
| 100–110 | #dc2626 |
| 120 | #991b1b |

## Orden de carga en index.html
No cambiar el orden de los scripts:
1. Leaflet y MarkerCluster
2. `js/GlobalNames.js`
3. `data/senales_visor.js`
4. `js/visor.js`