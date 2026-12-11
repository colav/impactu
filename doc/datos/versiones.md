# Versiones de los datos

Los datos de ImpactU se actualizan por **cargas**. Cada carga tiene una **fecha de corte** (hasta cuándo llegan los datos de las fuentes) y una **fecha de publicación** (cuándo quedó disponible en el visor). El visor muestra «Datos al <fecha de corte>» en la parte superior de cada tabla, y los archivos CSV llevan esa fecha en el nombre.

## Versión vigente

- Fecha de corte: **2026-11-20**
- Fecha de publicación: **2026-12-11**

### Registros en la versión vigente

| Entidad | Registros |
|---|---|
| Productos | 3.184.119 |
| Personas | 1.713.144 |
| Instituciones y grupos | 58.588 |
| Fuentes | 361.603 |
| Proyectos | 651.168 |
| Patentes | 7.756 |
| Eventos (participaciones) | 306.155 |

## Historial de cargas

| Fecha de corte | Fecha de publicación | Productos | Personas |
|---|---|---|---|
| 2026-11-20 | 2026-12-11 | 3.184.119 | 1.713.144 |
| 2026-11-20 | 2026-12-07 | 3.184.119 | 1.713.144 |

## Cambios entre versiones

Aquí se anotan los cambios que afectan a quien usa los datos (columnas nuevas o retiradas, cambios de significado, nuevas fuentes).

- Versión inicial de la guía de datos.
- Carga del 2026-12-11 (mismo corte, 2026-11-20): «Tipo de producto» pasa a ser una columna propia de Productos (`impactu_type`), con conteos por tipo; el filtro `type` de Productos se retira.
- Topes de descarga: hasta 5.000.000 de filas y 400 MB por archivo; la API parte por años lo que se pasa del tope y ofrece una sola dirección con todos los archivos de una consulta (`/descargas`).
