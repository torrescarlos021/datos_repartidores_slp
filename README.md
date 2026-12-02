# Repartidores y restaurantes de San Luis Potosí

Datos para un proyecto académico sobre las condiciones de trabajo de los repartidores de
plataformas en la Zona Metropolitana de San Luis Potosí (San Luis Potosí, Soledad de Graciano
Sánchez y Villa de Pozos).

| Archivo | Qué contiene | Filas |
|---|---|---|
| `data/restaurantes_zm_slp.csv` | Restaurantes de la ZM con ubicación, giro y tamaño | 1,099 |
| `data/repartidores_enoe.csv` | Repartidores en moto encuestados por la ENOE, 2026 T1–T3 | 3,373 |
| `data/repartidores_resumen.csv` | Indicadores ponderados de los repartidores: ciudad de SLP, estado y país | 23 indicadores |

Los tres archivos están en UTF-8 y separados por comas.

## Fuentes

- **INEGI, Directorio Estadístico Nacional de Unidades Económicas (DENUE)**, edición 11/2026,
  San Luis Potosí. Establecimientos de preparación de alimentos (SCIAN 7225).
- **INEGI, Encuesta Nacional de Ocupación y Empleo (ENOE)**, microdatos de los trimestres 1, 2 y 3
  de 2026.

Uso de los datos conforme a los Términos de Libre Uso de la Información del INEGI: citar la fuente.

## `restaurantes_zm_slp.csv`

| Columna | Descripción | Origen |
|---|---|---|
| `id` | Identificador del establecimiento en el DENUE | DENUE |
| `nombre` | Nombre del establecimiento | DENUE |
| `actividad` | Clase de actividad SCIAN | DENUE |
| `personal` | Rango de personal ocupado | DENUE |
| `municipio`, `colonia` | Ubicación administrativa | DENUE |
| `lat`, `lon` | Coordenadas | DENUE |
| `tipo` | Grupo de cocina derivado de `actividad` (comida rápida, tacos y tortas, etc.) | Derivado |
| `zona` | Celda de ~1 km × 1 km calculada con `lat`/`lon` | Derivado |
| `capacidad` | Pedidos que la cocina puede preparar a la vez, estimados según `personal` | **Supuesto** |
| `prep_base_min` | Tiempo base de preparación en minutos según `tipo` | **Supuesto** |
| `en_app` | Marcado como activo en la app de reparto | **Simulado** |

**Importante:** la ZM tiene 8,526 restaurantes en el DENUE. Este archivo contiene los 1,099 que un
sorteo marcó como "en la app", con mayor probabilidad para comida rápida, autoservicio y
negocios grandes. **No es la lista real de restaurantes en Uber Eats.** Las columnas del DENUE
son reales; `capacidad`, `prep_base_min` y `en_app` son supuestos de modelación.

## `repartidores_enoe.csv`

Un registro por persona y trimestre. **Repartidor** = ocupación SINCO 8344 (conductores de
motocicleta), sin transporte de pasajeros (SCIAN 4850, mototaxis).

| Columna | Descripción |
|---|---|
| `trimestre` | 2026T1, 2026T2 o 2026T3 |
| `ambito` | Ciudad de SLP, Resto de SLP o Resto del país |
| `entidad` | Clave INEGI del estado (24 = San Luis Potosí) |
| `industria` | Mensajería y paquetería, restaurantes u otra |
| `sexo`, `edad`, `anios_escolaridad` | Datos sociodemográficos |
| `horas_semana` | Horas trabajadas la semana anterior |
| `dias_semana` | Días trabajados la semana anterior |
| `horas_lun` … `horas_dom` | Horas trabajadas cada día de la semana |
| `ingreso_mensual`, `ingreso_hora` | Ingreso por trabajo en MXN (0 = no reportado o sin ingreso) |
| `seguridad_social` | Con acceso / sin acceso |
| `posicion` | Subordinado, cuenta propia, empleador o sin pago |
| `informal` | Empleo informal (True/False) |
| `factor` | Factor de expansión trimestral de la ENOE |

Para estimar totales o porcentajes hay que ponderar con `factor`. Para totales, dividir entre el
número de trimestres.

## `repartidores_resumen.csv`

Indicadores ya ponderados en tres columnas: Ciudad de SLP, Estado de SLP y Nacional. Incluyen
número estimado de repartidores, % hombres, edad mediana, horas por semana, % con más de 48 h,
ingreso mensual y por hora medianos, % sin seguridad social, % informal, % por cuenta propia y
horas promedio por día de la semana.

## Limitaciones

- **Muestra chica en SLP:** la ciudad tiene 54 registros en tres trimestres y algunas personas
  aparecen en más de uno, porque la ENOE repite viviendas. Las cifras de SLP son aproximadas;
  las nacionales son más estables.
- En la ciudad de SLP, 52 % de los registros no reporta ingreso.
- La ENOE no pregunta si la persona trabaja para una app. El grupo incluye también repartidores
  de farmacias, mensajerías y restaurantes con reparto propio.
- El código SINCO 8344 se identificó a partir de los propios datos (es la ocupación principal en
  mensajería y paquetería). Conviene confirmarlo en el catálogo SINCO 2019 de INEGI.
