# Tarea 2 — Ruteo Resiliente de Drones BVLOS (Gran Valparaíso)

Pipeline completo de extracción de datos reales, carga a una base de datos geoespacial y visualización web para la planificación de rutas de drones BVLOS que evalúan daños tras una emergencia (sismo) en el Gran Valparaíso, siguiendo la red vial real.

Este documento está organizado según los puntos de la rúbrica de la Tarea 2, para que cada criterio sea fácil de ubicar y verificar.

## Índice

- [0. Diagrama y esquema de la base de datos](#0-diagrama-y-esquema-de-la-base-de-datos)
- [1. Infraestructura (grafo vial)](#1-infraestructura-grafo-vial)
- [2. Metadata](#2-metadata)
  - [2.1 Justificación técnica del tendido eléctrico (altitud operativa y restricciones)](#21-justificación-técnica-del-tendido-eléctrico-altitud-operativa-y-restricciones)
- [3. Amenazas](#3-amenazas)
- [4. Documentación de cada JSON](#4-documentación-de-cada-json)
- [5. Modelamiento de amenazas y asignación de pesos](#5-modelamiento-de-amenazas-y-asignación-de-pesos)
- [6. Restricciones del usuario](#6-restricciones-del-usuario)
- [6-cargadores. Carga de cada JSON a la BD](#carga-de-cada-json-a-la-bd)
- [7. Sitio web (Leaflet)](#7-sitio-web-leaflet)
- [7.1 / 7.2. Algoritmo de ruteo resiliente](#71--72-algoritmo-de-ruteo-resiliente)
- [8. Ruta de ejemplo (peor caso, pgr_dijkstra puro)](#8-ruta-de-ejemplo-peor-caso-pgr_dijkstra-puro)
- [9. k=2 rutas Dijkstra y k=2 rutas resilientes](#9-k2-rutas-dijkstra-y-k2-rutas-resilientes)
- [10. Métrica de resiliencia](#10-métrica-de-resiliencia)
- [11. Plataforma: dupla origen/destino y diferencial de resiliencia](#11-plataforma-dupla-origendestino-y-diferencial-de-resiliencia)
- [Cómo compilar y ejecutar](#cómo-compilar-y-ejecutar)
- [Estructura de carpetas](#estructura-de-carpetas)

---

## 0. Diagrama y esquema de la base de datos

- **Diagrama**: [`db/diagrama_bd.png`](db/diagrama_bd.png), generado con [`db/generar_diagrama_bd.py`](db/generar_diagrama_bd.py) (`python3 db/generar_diagrama_bd.py`).
- **Esquema SQL**: [`db/schema.sql`](db/schema.sql) — crea las 12 tablas desde cero (se ejecuta automáticamente al iniciar el contenedor `db`, vía `docker-entrypoint-initdb.d`).

**Modelo**: PostgreSQL 17 + PostGIS 3.5 + pgRouting 3.7, usando la imagen oficial `pgrouting/pgrouting:latest` (ver justificación de esta elección de imagen en `codigo/RESULTADOS.md` — el enfoque original de instalar `postgresql-16-pgrouting` vía `apt` falló porque el repositorio pgdg para Debian bullseye está archivado).

**Grupos de tablas**:

| Grupo | Tablas | Rol |
|---|---|---|
| **Infraestructura** | `infraestructura_nodos`, `infraestructura_aristas` | El grafo vial real (OSM/Geofabrik) sobre el que corre `pgr_dijkstra`. `length_m` es el costo base (Fase 2). |
| **Nodos especiales** | `nodo_carabineros` | Origen del dron (comisarías) y puntos de carga, vinculados al nodo vial más cercano por KNN (`<->`). |
| **Metadata** | `metadata_viento`, `metadata_tendido_electrico`, `metadata_relieve`, `metadata_poblacion`, `metadata_permisos_edificacion` | Capas que condicionan el costo de ruteo o informan restricciones del usuario (no son peligros en sí mismas). |
| **Amenazas** | `amenaza_firms`, `amenaza_conaf_ignicion`, `amenaza_conaf_areas_protegidas`, `amenaza_sismos` | Peligros reales: incendios activos, riesgo de ignición, áreas protegidas y sismicidad (esta última también define el **destino** de la misión). |

Además de las columnas fijas del esquema, `sitio_web/generar_rutas_comparativas.py` agrega en tiempo de ejecución 3 columnas derivadas a `infraestructura_aristas` (no están en `schema.sql` porque dependen de joins espaciales con las demás tablas, que deben estar ya cargadas): `cost_resiliente`, `factor_antiguedad_zona` y `viento_racha_kmh`. Se explican en las secciones 5 y 6.

`schema.sql` también define 3 funciones SQL reutilizables que determinan qué sismos son destinos válidos de ruteo, combinando magnitud del sismo y viento real de la zona: `radio_relevancia_sismo_km`, `radio_operacional_viento_km` y `distancia_max_valida_sismo_km` (ver sección "Qué sismos son destinos válidos" más abajo).

---

## 1. Infraestructura (grafo vial)

Carpeta [`infraestructura/`](infraestructura/):

- [`extraer_infraestructura.py`](infraestructura/extraer_infraestructura.py): transforma el grafo vial de OSM/Geofabrik (ya extraído y verificado en Tarea 1, copia local en `infraestructura/datos_tarea1/`) a `nodos.json` (52.856 nodos) y `aristas.json` (126.480 aristas).
- [`extraer_carabineros.py`](infraestructura/extraer_carabineros.py): obtiene los cuarteles de Carabineros de las 5 comunas (ArcGIS FeatureServer de Carabineros de Chile) → `carabineros.json` (29 cuarteles, 9 de ellos comisarías que sirven de origen/carga del dron).

Documentación de estructura: [`nodos.schema.md`](infraestructura/nodos.schema.md), [`aristas.schema.md`](infraestructura/aristas.schema.md), [`carabineros.schema.md`](infraestructura/carabineros.schema.md).

---

## 2. Metadata

Carpeta [`metadata/`](metadata/) — 5 fuentes, cada una con su extractor independiente:

| Script | JSON | Fuente | Qué aporta |
|---|---|---|---|
| `extraer_viento.py` | `viento.json` | Open-Meteo (6 puntos: Plan/costa y Cerros/Placilla de Valparaíso, Viña del Mar, Concón, Quilpué, Villa Alemana) | Viento y rachas — base de la **restricción** de usuario (punto 6) |
| `extraer_tendido_electrico.py` | `tendido_electrico.json` | OSM/Overpass (`power=line`/`minor_line`) | Riesgo de colisión físico y directo para vuelo bajo |
| `extraer_relieve.py` | `relieve.json` | Open Topo Data (SRTM 90m) | Pendiente del terreno por arista |
| `extraer_poblacion.py` | `poblacion.json` | INE Censo 2017 (Observatorio de Ciudades UC) | Densidad poblacional por manzana |
| `extraer_permisos_edificacion.py` | `permisos_edificacion.json` | Observatorio de Ciudades UC (permisos 2010-2018) | Proxy de antigüedad de la edificación por zona |

Todas las fuentes fueron verificadas primero en Tarea 1 (ver `codigo/RESULTADOS.md`).

### 2.1 Justificación técnica del tendido eléctrico (altitud operativa y restricciones)

En la planificación de trayectorias para drones BVLOS en escenarios post-emergencia surge con frecuencia la duda de si la metadata de tendido eléctrico es indispensable, bajo la presunción intuitiva de que *"bastaría con elevar la altitud de crucero del UAV para sobrevolar cualquier cable"*. La literatura científica especializada y el marco normativo aeronáutico demuestran que esta concepción es una **falacia operativa**: el dron no es un mero transportador en espacio aéreo libre, sino una plataforma sensorial confinada en una estrecha ventana vertical (*vertical confinement*) por factores normativos, fotogramétricos, electromagnéticos y cinemáticos:

1. **Techo normativo legal inflexible (DGAC Chile — DAN 151):**  
   La Dirección General de Aeronáutica Civil (DGAC), a través de la **Norma Aeronáutica DAN 151** (*"Operaciones de Aeronaves Pilotadas a Distancia en Asuntos de Interés Público y Recreativo"*, Edición 2024; ref. oficial: [DGAC DAN 151](https://www.dgac.gob.cl/wp-content/uploads/2024/05/DAN-151-ED3-27MAY2024.pdf)), establece en su Sección 151.103 un techo máximo operacional de **120 metros (400 pies) sobre el nivel del terreno (AGL)** en espacio aéreo no segregado. Este límite tiene como objetivo fundacional evitar invasiones en el espacio aéreo de la aviación tripulada de emergencia (helicópteros de rescate y aeronaves de combate de incendios de CONAF/SENAPRED) que opera a baja cota durante catástrofes. Superar esta barrera legal durante una emergencia no es viable ni autorizado.

2. **Compromiso fotogramétrico y resolución métrica en superficie (GSD):**  
   El dron vuela con el propósito específico de evaluar daños estructurales y transitabilidad vial post-desastre. La métrica que gobierna la captura óptica es la distancia de muestreo del terreno (*Ground Sampling Distance*, GSD), la cual escala linealmente con la altura de vuelo ($AGL$):
   * Como demuestran las evaluaciones sistemáticas de **[Paper 3: MDPI IJGI 2024]** (*"Evaluating UAV Flight Parameters for High-Accuracy in Road and Infrastructure Inspection"*, [https://www.mdpi.com/2220-9964/14/9/357](https://www.mdpi.com/2220-9964/14/9/357)), para identificar fisuras en calzadas, deformaciones de pavimentos y escombros se requiere un GSD estricto de **0.8 a 1.6 cm/px**, lo que exige altitudes de vuelo contenidas entre **30 y 60 metros AGL**. Si el dron asciende a cotas de 90 a 120 metros para eludir obstáculos, el GSD resultante escala a más de 3.0 cm/px, suavizando morfológicamente las grietas y volviendo inútil el diagnóstico post-sismo.
   * En operaciones nocturnas o bajo visibilidad degradada (humo o polvo en suspensión) donde se emplean cámaras térmicas infrarrojas radiométricas (LWIR) de matriz reducida (típicamente 640×512 píxeles), el Criterio de Johnson para detección humana modelado por **[Paper 5: MDPI Remote Sensing 2022]** (*"Automated Victim Detection from UAV Thermal Infrared Imagery for Search and Rescue"*, [https://www.mdpi.com/2072-4292/18/14/2279](https://www.mdpi.com/2072-4292/18/14/2279)) dictamina que un cuerpo humano debe abarcar un umbral mínimo de líneas térmicas en el sensor. Superar los **65 metros AGL** diluye la signatura térmica en escasos píxeles que se confunden con el ruido radiométrico del suelo, confinando las misiones térmicas al rango de **30 a 65 metros AGL**.

3. **Conflicto geométrico con la infraestructura de transmisión y orografía local:**  
   Las torres de transporte de alta tensión (110 kV a 500 kV) tienen alturas estructurales de **35 a más de 80 metros AGL**. En su ápice discurren los cables de guarda (*shield wires*), cables tensores de sección delgada (<12 mm) para blindaje atmosférico. En la orografía accidentada del Gran Valparaíso (donde las torres se emplazan en crestas de cerros y los conductores cruzan quebradas y valles), la catenaria hiperbólica del tendido queda suspendida a cotas de **60 a 85 metros** sobre el fondo de las hondonadas.  
   Dado que el rango operativo idóneo para la misión sensorial es de **30 a 65 metros AGL** (punto dulce: **40 a 50 metros AGL**), la aeronave **comparte obligatoriamente la misma franja vertical que los conductores y cables tensores**, quedando un margen vertical remanente contra el techo legal de apenas 35 metros.

4. **Interferencia electromagnética (EMI) sobre magnetómetros y navegación RTK:**  
   La amenaza no es solo el impacto cinético, sino la radiación cuasi-estacionaria. El estudio riguroso de **[Paper 2: Drones / MDPI 2024]** (*"Electric and Magnetic Fields Analysis of the Safety Distance for UAV Inspection around Extra-High Voltage Transmission Lines"*, [https://www.mdpi.com/2504-446X/8/2/47](https://www.mdpi.com/2504-446X/8/2/47)) cuantifica que corrientes de línea de cientos de amperios producen densidades de flujo magnético de **50 a más de 200 $\mu$T** en las inmediaciones del conductor. Dado que el compás digital a bordo mide el débil campo terrestre (30–50 $\mu$T), la proximidad a la línea satura el magnetómetro e inyecta lecturas erráticas en el filtro de Kalman (EKF). Esto desencadena el fenómeno de *toilet-bowling* (deriva angular descontrolada en remolino) y degradación de la solución cinemática RTK, obligando a establecer radios de exclusión tridimensional ($d_{safe}$) de **10 a 30 metros** en torno a las fases.

5. **Inviabilidad de los sistemas de percepción reactiva a bordo (*Sense and Avoid*):**  
   Confiar en que el dron detectará cables en vuelo en tiempo real mediante sensores a bordo es inviable físicamente. Conforme analiza **[Paper 6: RMIT University]** (*"LIDAR Obstacle Warning and Avoidance System for Unmanned Aerial Vehicles"*, [https://www.researchgate.net/publication/303693075_LIDAR_obstacle_warning_and_avoidance_system_for_unmanned_aerial_vehicle_sense-and-avoid](https://www.researchgate.net/publication/303693075_LIDAR_obstacle_warning_and_avoidance_system_for_unmanned_aerial_vehicle_sense-and-avoid)), a velocidades crucero de 8 a 15 m/s (con distancias de frenado cinético seguro superiores a 30 metros), un cable de 10 a 20 mm proyecta una huella visual subpíxel (<0.5 px) y el haz de un LiDAR ligero presenta una divergencia angular que provoca que la mayoría de los pulsos pasen de largo o no reúnan la densidad de retornos requerida para que los algoritmos de agrupamiento reconozcan el obstáculo, agravado en escenarios post-catástrofe por polvo, humo y cables cortados a media cota. Por ello, la evasión **debe ser planificada de forma proactiva en el grafo antes del despegue**.

6. **Formulación algorítmica de la función de costo en el ruteo resiliente:**  
   Como fundamenta **[Paper 1: MDPI Applied Sciences 2024]** (*"Three-Dimensional Path Planning for Post-Disaster Rescue UAV"*, [https://www.mdpi.com/2076-3417/14/11/4461](https://www.mdpi.com/2076-3417/14/11/4461)), la optimización de trayectorias multiobjetivo en espacios tridimensionales penaliza cuadráticamente el incremento de altitud ($J_{sensor}$) por degradación sensorial del objetivo, impidiendo que la altura sea una variable de escape libre. En nuestro proyecto, esto justifica matemáticamente que el algoritmo de ruteo (`sitio_web/generar_rutas_comparativas.py` y `sitio_web/servidor.py`) asigne una **penalización en `cost_resiliente` ($\times 1.2$, valor calibrado, ver sección 12)** a las aristas viales que intersectan o colindan con el tendido eléctrico (`metadata_tendido_electrico`), forzando al dron a maniobrar en el plano horizontal y seleccionar corredores viales despejados de cables de alta tensión.

---

## 3. Amenazas

Carpeta [`amenazas/`](amenazas/) — 3 fuentes, 4 JSON (CONAF expone dos capas):

| Script | JSON | Fuente | Qué aporta |
|---|---|---|---|
| `extraer_firms.py` | `firms.json` | NASA FIRMS | Focos de incendio activo (peligro físico inmediato) |
| `extraer_conaf.py` | `conaf_ignicion.json`, `conaf_areas_protegidas.json` | CONAF (ArcGIS FeatureServer) | Probabilidad de ignición a 5 días y áreas SNASPE (exclusión) |
| `extraer_sismos.py` | `sismos.json` | USGS FDSN Event API | Sismicidad — define el **destino** de la misión (evaluar daños) |

---

## 4. Documentación de cada JSON

Cada archivo `*.json` generado tiene un `*.schema.md` junto a él (mismo directorio) que explica su origen, cada campo, un ejemplo real y, cuando corresponde, cómo se usa en el ruteo:

`infraestructura/nodos.schema.md`, `infraestructura/aristas.schema.md`, `infraestructura/carabineros.schema.md`, `metadata/viento.schema.md`, `metadata/tendido_electrico.schema.md`, `metadata/relieve.schema.md`, `metadata/poblacion.schema.md`, `metadata/permisos_edificacion.schema.md`, `amenazas/firms.schema.md`, `amenazas/conaf.schema.md`, `amenazas/sismos.schema.md`.

---

## 5. Modelamiento de amenazas y asignación de pesos

### 5.1 Cómo se modela cada amenaza/metadata

Todo el modelamiento vive en [`sitio_web/generar_rutas_comparativas.py`](sitio_web/generar_rutas_comparativas.py) (catálogo precalculado) y se replica en [`sitio_web/servidor.py`](sitio_web/servidor.py) (backend dinámico), sobre la columna `cost_resiliente` de `infraestructura_aristas` (inicializada en `cost_resiliente = length_m`):

| Fuente | Operador espacial | Mecanismo |
|---|---|---|
| Tendido eléctrico | `ST_DWithin(arista, linea, 0.0002°)` (~22m) | **Penalización** ×1.2 (calibrado) — riesgo de colisión, no excluye porque el dron puede pasar cerca con precaución |
| CONAF ignición | `ST_Intersects(arista, polígono)` | **Penalización** ×1.1 (calibrado) — riesgo de incendio activo en 5 días, gradual según el polígono que cruce |
| CONAF áreas protegidas | `ST_Intersects(arista, polígono)` | **Exclusión efectiva** ×1000 — vuelo prohibido/no deseable en SNASPE |
| FIRMS (incendio activo) | `ST_DWithin(arista, foco, 0.005°)` (~500m) | **Exclusión efectiva** ×1000 — peligro físico inmediato, se evita por completo |
| Permisos de edificación (antigüedad) | `ST_Intersects(arista, manzana)` | **Penalización condicional** ×(1 + 0.3·índice), **solo si el destino es un sismo** (ver más abajo) |
| Sismos (USGS) | nodo vial más cercano al epicentro, con umbral combinado magnitud + viento (ver abajo) | Define el **destino** de la ruta, no penaliza aristas directamente |

Esta distinción (excluir vs. penalizar vs. priorizar) sigue la taxonomía de `codigo/RESULTADOS.md`: un incendio activo o una zona protegida son peligros de los que hay que alejarse (exclusión), mientras que el tendido eléctrico o una ignición pronosticada son riesgos que se pueden asumir con precaución (penalización leve). La sismicidad es distinta de ambas: define el **objetivo** de la misión (ir a evaluar daños), así que nunca se "evita" — en cambio, condiciona un riesgo secundario (ver abajo).

**Caso especial — por qué los sismos no penalizan, sino que condicionan**: la edificación antigua (proxy via permisos de edificación 2010-2018, `metadata_poblacion.indice_antiguedad`) representa riesgo de escombros/obstrucción de calle, que solo es relevante si la misión es justamente evaluar daños post-sismo. Por eso el costo `cost_resiliente * (1 + 0.3 * factor_antiguedad_zona)` solo se activa cuando `destino.tipo == "sismo"` — para un destino de tipo incendio, no se aplica en absoluto. El peso `0.3` se mantuvo tras la calibración (sección 12): variarlo entre 0.1 y 1.0 cambió la resiliencia en solo 0.03 puntos, es decir, el resultado es insensible a él.

**Qué sismos son destinos válidos**: se excluyen de antemano los sismos cuyo epicentro está demasiado lejos del nodo vial más cercano — un dron BVLOS evalúa daños siguiendo calles, no sobrevolando el océano. En vez de un número fijo, el umbral combina dos criterios reales (funciones SQL en `db/schema.sql`):

1. **`radio_relevancia_sismo_km(magnitud)`** — Wells & Coppersmith (1994), *"New Empirical Relationships among Magnitude, Rupture Length, Rupture Width, Rupture Area, and Surface Displacement"*, BSSA 84(4):974-1002. Longitud de ruptura subsuperficial `RLD(M) = 10^(-2.44 + 0.59·M)` km; se usa `3×RLD` como radio de la zona de impacto esperada (multiplicador propio), con piso de 2km para sismos pequeños.
2. **`radio_operacional_viento_km(racha_zona, umbral_usuario)`** — restricción física real, no arbitraria: el dron de referencia del proyecto es el **DJI Matrice 300 RTK** (plataforma enterprise/BVLOS usada en inspección y respuesta a desastres; ficha técnica en `enterprise.dji.com/matrice-300`). El radio base (15km) es su alcance máximo de transmisión OcuSync Enterprise (FCC/NCC); el umbral de viento por defecto (43.2 km/h = 12 m/s) es su resistencia al viento para despegue/aterrizaje, y el límite absoluto que acota cualquier valor que el operador ingrese (54 km/h = 15 m/s) es su resistencia al viento en vuelo. El radio operacional se reduce proporcionalmente cuando la racha de viento **promedio** de la zona del epicentro (`metadata_viento.racha_media_kmh`) supera el umbral — mecanismo de derateo conceptualmente respaldado por Thibbotuwawa et al. 2020, *"UAV Mission Planning Resistant to Weather Uncertainty"*, Sensors 20(3):598. Se usa la racha promedio del pronóstico y no la racha máxima porque esta última, en los datos reales del área, supera el techo físico del dron en las 6 estaciones sin excepción — convertiría la restricción en un filtro uniforme sin poder discriminar entre zonas.

**`distancia_max_valida_sismo_km`** = el **mínimo** de ambos: un sismo grande en una zona muy ventosa sigue sin ser alcanzable — el viento no desaparece porque el sismo sea importante. Ejemplo real: el M6.0 "33 km NW of Valparaíso" queda excluido (está a 32.8km de la red y la racha promedio de esa zona, 35.8 km/h, limita el radio operacional a 18.1km, aunque su magnitud por sí sola permitiría hasta 37.8km), mientras que el M5.9 "13 km NNW de Viña del Mar" (a solo 5.5km de la red) sí es válido. De los 106 sismos reales, 26 cumplen el umbral combinado.

### 5.2 Asignación de pesos

Todos los pesos son multiplicadores sobre `length_m` (o sobre el costo ya penalizado por un paso anterior — los multiplicadores se componen):

```
cost_resiliente = length_m
                × 1.2   si cruza/corre paralelo a tendido eléctrico
                × 1.1   si está dentro de un polígono CONAF de ignición
                × 1000  si está dentro de un área protegida CONAF
                × 1000  si está a <500m de un foco FIRMS activo
                × (1 + 0.3 × factor_antiguedad_zona)   SOLO si el destino es un sismo
```

Los multiplicadores ×1000 son, en la práctica, una **exclusión**: `pgr_dijkstra` evitará esas aristas salvo que sean la única forma físicamente posible de llegar al destino. Los multiplicadores ×1.1/×1.2 son **penalizaciones graduales**: el algoritmo puede optar por cruzarlas si la alternativa es mucho más larga.

---

## 6. Restricciones del usuario

### 6.1 Metadata → restricción del usuario

A diferencia de los pesos fijos de la sección 5 (que modelan el riesgo físico de una amenaza), el **viento** se convirtió en una restricción **configurable por el operador**, simulando una preferencia de seguridad real: "no quiero que el dron cruce zonas donde la racha pronosticada supere X km/h".

Mecanismo: cada arista tiene precalculada la racha **promedio** del pronóstico (`viento_racha_kmh`; fuente: `metadata_viento.racha_media_kmh`), **interpolada** entre las 6 estaciones Open-Meteo por ponderación inversa a la distancia al cuadrado (IDW, Shepard 1968; función SQL `viento_racha_interpolada_kmh` en `db/schema.sql`) y evaluada en el punto medio de la arista. Se interpola en vez de usar la estación más cercana porque con solo 6 estaciones el viento sería constante por zona y cambiaría de golpe en los bordes, haciendo que el slider solo tuviera efecto al cruzar el valor de una estación. Es una **estimación** a partir de 6 puntos, no una medición en cada calle. El mismo valor interpolado se usa en el umbral de validez de sismos. En el momento de calcular la ruta resiliente, se agrega:

```sql
CASE WHEN viento_racha_kmh > {umbral_usuario} THEN (costo) * 1000.0 ELSE (costo) END
```

El umbral se recibe como parámetro `viento_max` en `GET /api/calcular_ruta` (ver `sitio_web/servidor.py`, función `cost_resiliente_sql`), y en el sitio se controla con el slider "Viento máx. permitido" — al soltarlo, se recalcula la ruta en vivo.

**Por qué racha promedio y no racha máxima**: se evaluó usar `racha_max_kmh` (el pico más alto pronosticado en toda la ventana horaria de ~7 días que entrega Open-Meteo), pero en los datos reales del Gran Valparaíso esa racha máxima supera los 54 km/h en las 6 estaciones sin excepción — por sobre el techo físico absoluto del dron. Si se usara ese valor, el multiplicador x1000 se aplicaría por igual al 100% de las aristas del grafo, lo que anula la restricción como factor de decisión (un multiplicador uniforme no cambia cuál es el camino más corto relativo). `racha_media_kmh` sí varía de forma real entre zonas (17.7–35.8 km/h) y queda mayormente bajo el umbral por defecto, por lo que es la variable con la que la restricción de viento efectivamente discrimina entre rutas. `racha_max_kmh` se conserva en `metadata_viento` como dato informativo de peor caso, pero no participa en ningún costo.

**Importante**: esto nunca excluye literalmente una arista (el costo sigue siendo finito), por lo que siempre existe una ruta aunque toda la región esté ventosa — el sistema no se "rompe" ante condiciones extremas, sino que refleja honestamente que, bajo esas condiciones, ninguna zona es preferible a otra.

### 6.2 Restricción por defecto

Si el usuario no especifica un umbral (parámetro `viento_max` ausente), se usa **43.2 km/h (12 m/s)** — la resistencia al viento para despegue/aterrizaje del **DJI Matrice 300 RTK** según su ficha técnica oficial (`enterprise.dji.com/matrice-300`), el dron de referencia del proyecto. Se eligió ese límite (y no el de 15 m/s / 54 km/h en vuelo) como default porque es el más restrictivo: si el dron no puede despegar/aterrizar con seguridad, la misión no es viable aunque pudiera volar. Ese mismo límite en vuelo (54 km/h) acota el máximo valor que el operador puede pedir — no tiene sentido una restricción menos estricta que lo que el dron físicamente resiste. Constante `VIENTO_MAX_DEFAULT_KMH` en `sitio_web/servidor.py` y `sitio_web/generar_rutas_comparativas.py` (el catálogo precalculado siempre usa este valor).

---

## Carga de cada JSON a la BD

Cada extractor tiene un script `cargar_*.py` hermano en la misma carpeta:

| Extractor | Cargador | Tabla(s) destino |
|---|---|---|
| `extraer_infraestructura.py` | `cargar_infraestructura.py` | `infraestructura_nodos`, `infraestructura_aristas` |
| `extraer_carabineros.py` | `cargar_carabineros.py` | `nodo_carabineros` (vincula `nodo_vial_id` por KNN) |
| `extraer_viento.py` | `cargar_viento.py` | `metadata_viento` |
| `extraer_tendido_electrico.py` | `cargar_tendido_electrico.py` | `metadata_tendido_electrico` |
| `extraer_relieve.py` | `cargar_relieve.py` | `metadata_relieve` |
| `extraer_poblacion.py` | `cargar_poblacion.py` | `metadata_poblacion` |
| `extraer_permisos_edificacion.py` | `cargar_permisos_edificacion.py` | `metadata_permisos_edificacion` + calcula `indice_antiguedad` en `metadata_poblacion` (requiere que `cargar_poblacion.py` ya haya corrido) |
| `extraer_firms.py` | `cargar_firms.py` | `amenaza_firms` |
| `extraer_conaf.py` | `cargar_conaf.py` | `amenaza_conaf_ignicion`, `amenaza_conaf_areas_protegidas` |
| `extraer_sismos.py` | `cargar_sismos.py` | `amenaza_sismos` |

---

## 7. Sitio web (Leaflet)

Carpeta [`sitio_web/`](sitio_web/):

- [`index.html`](sitio_web/index.html) + [`app.js`](sitio_web/app.js): visor Leaflet con capas toggleables de infraestructura (cuarteles), metadata (viento, tendido eléctrico) y amenazas (sismos, CONAF ignición, áreas protegidas, FIRMS), selectores de origen/destino, slider de restricción de viento y tabla comparativa de métricas.
- [`servidor.py`](sitio_web/servidor.py): backend Python (`ThreadingHTTPServer` + pool de conexiones PostgreSQL) que sirve el sitio estático **y** una API dinámica (`/api/origenes`, `/api/sismos`, `/api/calcular_ruta`) que ejecuta `pgr_dijkstra` en vivo para cualquier par origen/destino y cualquier umbral de viento.
- [`exportar_capas_web.py`](sitio_web/exportar_capas_web.py): exporta cada tabla de la BD a `sitio_web/data/*.geojson` para las capas estáticas del mapa (punto 7).
- [`generar_rutas_comparativas.py`](sitio_web/generar_rutas_comparativas.py): calcula y cachea un catálogo de 144 pares (12 orígenes × 12 destinos) como respaldo si la API dinámica no estuviera disponible.
- [`generar_ruta_ejemplo.py`](sitio_web/generar_ruta_ejemplo.py): genera la ruta de ejemplo del punto 8.

---

## 7.1 / 7.2 Algoritmo de ruteo resiliente

**Algoritmo base**: `pgr_dijkstra` de pgRouting (implementación de Dijkstra, E.W. (1959). *"A note on two problems in connexion with graphs"*. Numerische Mathematik. 1: 269–271).

**Generación de k=2 rutas (para los puntos 8 y 9)**: en vez de usar `pgr_ksp` (algoritmo de Yen) de pgRouting, se implementó una heurística de **penalización iterativa de aristas**, inspirada en el objetivo de Suurballe (J.W. Suurballe (1974). *"Disjoint paths in a network"*. Networks. 4(2): 125–145) de encontrar un par de rutas de bajo costo y máxima disyunción, pero con una implementación mucho más simple sobre `pgr_dijkstra`:

1. Se calcula la ruta 1 con `pgr_dijkstra` sobre el costo base (`length_m` para Dijkstra puro, `cost_resiliente` — con las restricciones de la sección 6 — para la ruta resiliente).
2. Se penalizan ×1000 todas las aristas usadas por la ruta 1.
3. Se vuelve a correr `pgr_dijkstra` con ese costo modificado → ruta 2, que el algoritmo construye evitando casi por completo las aristas de la ruta 1 (solo las reutiliza si es la única forma físicamente posible de llegar al destino).

Esto **no** es Suurballe exacto (que usa una transformación de costos reducidos en dos pasadas y garantiza optimalidad formal del par), sino una aproximación heurística que captura el mismo objetivo — dos rutas razonablemente cortas y lo más disjuntas posible — con una sola función de pgRouting (`pgr_dijkstra`) invocada dos veces. Se eligió esta heurística sobre `pgr_ksp` porque el objetivo del proyecto no es solo "las k rutas más cortas" (que con Yen suelen compartir la mayoría de sus aristas en una red con pocas alternativas, como ocurre en varios tramos de los cerros de Valparaíso), sino rutas **diversificadas** que sirvan como respaldo ante el corte de una de ellas — que es precisamente lo que mide la métrica de resiliencia (sección 10).

La ruta "resiliente" (punto 9) usa exactamente el mismo mecanismo de dos pasadas, pero sobre `cost_resiliente` en vez de `length_m` — por eso ambas rutas (Dijkstra y resiliente) son directamente comparables en la sección 10/11.

---

## 8. Ruta de ejemplo (peor caso, pgr_dijkstra puro)

[`sitio_web/generar_ruta_ejemplo.py`](sitio_web/generar_ruta_ejemplo.py) calcula, con `pgr_dijkstra` y **únicamente `length_m` como costo** (sin metadata ni amenazas — eso es Fase 3), una ruta desde la 8va Comisaría de Valparaíso (Florida) hasta el nodo vial más cercano al epicentro de un sismo real (M4.6, 5km N de Viña del Mar). Resultado: ~97 tramos, ~13.8 km. Exporta `ruta_ejemplo.geojson` con metadata explicando el origen, destino y que es el "peor caso" de la Fase 2.

---

## 9. k=2 rutas Dijkstra y k=2 rutas resilientes

Implementado en `sitio_web/generar_rutas_comparativas.py` (catálogo) y `sitio_web/servidor.py` (API dinámica), usando el mecanismo de penalización iterativa descrito en la sección 7.2:

- **Dijkstra k=2** (punto 8 de la rúbrica de puntaje): `dijkstra_1` y `dijkstra_2`, ambas usando `length_m AS cost` en `pgr_dijkstra` — basadas únicamente en distancia, sin metadata ni restricciones.
- **Resiliente k=2** (punto 9): `resiliente_1` y `resiliente_2`, usando el costo descrito en las secciones 5 y 6 (amenazas + restricción de viento + antigüedad condicional si el destino es un sismo).

---

## 10. Métrica de resiliencia

Función `calcular_metricas()` en `sitio_web/servidor.py` (y su equivalente en `generar_rutas_comparativas.py`), aplicada por separado al par Dijkstra y al par Resiliente:

```
disyuncion   = 1 - |aristas(ruta1) ∩ aristas(ruta2)| / |aristas(ruta1) ∪ aristas(ruta2)|
gravedad(e)  = min(1, ln(costo_real(e) / costo_base(e)) / ln(1000))      # 0 = sin penalización, 1 = ×1000
exposición   = Σ largo(e) · gravedad(e)  /  Σ largo(e)                    # e ∈ ruta1 ∪ ruta2
seguridad    = 1 - exposición
resiliencia  = disyuncion × seguridad × 100
```

`costo_real` es **exactamente** la función de costo que usa el ruteo resiliente (amenazas + restricción de viento + antigüedad si el destino es un sismo) y `costo_base` es solo la distancia (con el sesgo de antigüedad cuando aplica). La gravedad usa escala logarítmica porque las penalizaciones son multiplicativas: ×1000 (área protegida, foco FIRMS, viento sobre el umbral) cuenta como gravedad máxima (1.0), ×1.2 (tendido) ≈ 0.03 y ×1.1 (ignición CONAF) ≈ 0.01. "Aristas en riesgo" cuenta las aristas del par con cualquier penalización física o viento sobre el umbral.

**Justificación**: una dupla de rutas es más resiliente cuanto (a) más independientes son entre sí (si una se corta por una amenaza imprevista, la otra sigue siendo viable — *disyunción*), y (b) menos distancia recorren por zonas penalizadas, ponderada por la gravedad de la penalización (*seguridad*). Se versionó respecto a una primera métrica que solo contaba aristas penalizadas (todas por igual): esa métrica no medía lo que el ruteo optimiza y podía dar diferenciales negativos grandes (hasta −6) aunque la ruta resiliente evitara las zonas más graves. Con la métrica actual el diferencial refleja la exposición real al riesgo; los pocos pares con diferencial levemente negativo (≤ 1 punto) se deben a la disyunción del par (el bypass de la ruta 2 no es óptimo), no a mayor riesgo. Se calcula tanto para el par Dijkstra como para el Resiliente (sección 11.2).

---

## 11. Plataforma: dupla origen/destino y diferencial de resiliencia

### 11.1

El sitio (`sitio_web/index.html` + `app.js` + `servidor.py`) permite elegir cualquier cuartel de Carabineros como origen y cualquier sismo válido (según el umbral combinado magnitud+viento, sección 5) como destino — por selector desplegable o haciendo clic directo en el mapa — además de ajustar la restricción de viento (sección 6), acotada entre 15 y 54 km/h (el límite físico en vuelo del DJI Matrice 300 RTK). Si no se ajusta, se usa el default de 43.2 km/h. El resultado se calcula en vivo contra PostgreSQL/pgRouting (`GET /api/calcular_ruta`) y se dibuja sobre el mapa: 2 rutas Dijkstra (rojo/naranjo) y 2 rutas resilientes (azul/verde).

### 11.2

La tabla de métricas del panel lateral muestra, lado a lado, Dijkstra vs. Resiliente para: distancia promedio, disyunción de caminos, aristas en riesgo y resiliencia global — y un badge destacado con el **diferencial de resiliencia** (`resiliencia_resiliente − resiliencia_dijkstra`), que cuantifica cuánto mejora (o no) la estrategia resiliente frente al Dijkstra puro para ese par específico.

---

## 12. Despliegue de flota ante un sismo

Cuando el objetivo es un sismo, además de la ruta punto a punto, el botón *Desplegar todos los drones* (`/api/despliegue_sismo`, independiente de la ruta origen/destino y sin punto de partida; sismos en `/api/despliegue_sismos`; lógica en `sitio_web/despliegue.py`) lanza todos los drones de todos los cuarteles a la vez para cubrir la mayor parte posible de la zona afectada, priorizando según los datos de la plataforma.

- **Zona:** manzanas censales pobladas (`metadata_poblacion`) a ≤ radio del epicentro. Radio según magnitud: M<4 → 5 km, <5 → 10 km, <6 → 20 km, ≥6 → 50 km (supuesto).
- **Prioridad por manzana:** `total_pers × (1 + indice_antiguedad) / (1 + dist_epicentro / radio)`.
- **Flota:** los cuarteles que ofrece `/api/origenes` × `drones_por_cuartel`. Cada dron tiene una autonomía (default 30 km, con 10 % de reserva) y puede terminar en cualquier punto de carga.
- **Asignación (greedy):** en cada ronda, cada dron elige la manzana pendiente con mayor `prioridad / costo resiliente` que aún le permita volver a cargar. Las rutas usan el mismo `cost_resiliente_sql` (viento, tendido, SNASPE, antigüedad). Toda manzana a ≤ `alcance_camara_m` (150 m) de un tramo recorrido se considera cubierta, lo que reparte a los drones. Para acotar la matriz de costos solo las 120 manzanas de mayor prioridad son candidatas; la cobertura se mide sobre toda la zona.
- **Métricas:** % de población y de prioridad cubiertas, % de edificación antigua cubierta, km totales y minutos hasta inspeccionar la manzana más prioritaria (a `velocidad_kmh` = 40, supuesto).
- Los supuestos (radio, autonomía, cámara, velocidad) no provienen de ninguna fuente de datos. `python3 sitio_web/test_despliegue.py` prueba la lógica de asignación sin BD.

## Cómo compilar y ejecutar

**Requisitos**: Docker + Docker Compose. No se requiere Python, PostgreSQL ni ninguna otra dependencia instalada en el host — todo corre en contenedores.

### Opción 1 — automatizado (punto 9 de la rúbrica)

Desde la raíz del repositorio:

```bash
python3 main.py
```

Esto ejecuta [`main.py`](../main.py) (raíz del repo), que delega en [`tarea2/main.py`](main.py), el cual:

1. Levanta `docker compose up -d --build db sitio_web` (construye las imágenes de PostgreSQL+PostGIS+pgRouting y del sitio web, espera a que la BD esté *healthy*).
2. Ejecuta `docker compose run --rm etl python3 main.py --sin-docker`, que dentro del contenedor `etl`:
   - Corre los 10 extractores (`infraestructura/`, `metadata/`, `amenazas/`) → `*.json`.
   - Corre los 10 cargadores → tablas de PostgreSQL.
   - Corre los 3 scripts de `sitio_web/` que calculan rutas y exportan capas.
3. Al terminar, el sitio queda disponible en **http://localhost:8080**.

Una corrida completa desde cero (sin caché) toma entre 5 y 10 minutos, dependiendo de la latencia de las APIs externas (Overpass y Open Topo Data son las más variables).

### Opción 2 — manual / depuración

```bash
cd tarea2
docker compose up -d --build db sitio_web   # levanta BD + sitio
docker compose run --rm etl python3 main.py --sin-docker   # corre el pipeline ETL dentro del contenedor
```

Para reiniciar todo desde cero (borra los datos de la BD):

```bash
docker compose down -v
```

Para correr un solo script dentro del contenedor (por ejemplo, para depurar un extractor):

```bash
docker compose run --rm -w /app/metadata etl python3 extraer_viento.py
```

### Variables de entorno relevantes

- `FIRMS_MAP_KEY`: API key de NASA FIRMS (ya provista en `docker-compose.yml` para que el pipeline funcione out-of-the-box; si no está disponible, `extraer_firms.py` cae a un CSV cacheado de Tarea 1 y luego a un punto de ejemplo).
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`: configuración de conexión a PostgreSQL (ya seteadas para el entorno Docker).

---

## Estructura de carpetas

```
tarea2/
├── main.py                        # Punto 9: orquestador del pipeline completo
├── docker-compose.yml             # Servicios: db, etl, sitio_web
├── etl.Dockerfile                 # Imagen compartida por etl y sitio_web
├── db/
│   ├── Dockerfile                 # FROM pgrouting/pgrouting:latest
│   ├── schema.sql                 # Punto 0: esquema completo
│   ├── init_extensions.sql
│   ├── generar_diagrama_bd.py     # Genera diagrama_bd.png
│   └── diagrama_bd.png            # Punto 0: diagrama visual
├── infraestructura/                # Punto 1
│   ├── extraer_infraestructura.py / cargar_infraestructura.py
│   ├── extraer_carabineros.py / cargar_carabineros.py
│   └── *.schema.md, *.json
├── metadata/                       # Punto 2
│   ├── extraer_{viento,tendido_electrico,relieve,poblacion,permisos_edificacion}.py
│   ├── cargar_{...}.py
│   └── *.schema.md, *.json
├── amenazas/                       # Punto 3
│   ├── extraer_{firms,conaf,sismos}.py
│   ├── cargar_{firms,conaf,sismos}.py
│   └── *.schema.md, *.json
└── sitio_web/                      # Puntos 7, 8, 9, 10, 11
    ├── index.html / app.js / servidor.py
    ├── generar_rutas_comparativas.py
    ├── generar_ruta_ejemplo.py
    ├── exportar_capas_web.py
    └── data/ (GeoJSON exportados)
```

Ver también [`../codigo/RESULTADOS.md`](../codigo/RESULTADOS.md) para el detalle de verificación de cada fuente de datos (Tarea 1) y las decisiones de diseño que anteceden a esta Tarea 2.


## 12. Tarea 3 — Optimización, probabilidades de fallo, simulación y calibración

### 12.1 Probabilidad de fallo (`sitio_web/generar_probabilidad_fallo.py`)
Genera `sitio_web/data/probabilidad_fallo.json` con P(fallo) por **arista** y por **nodo** para cada amenaza (se ejecuta dentro de `python3 main.py`). Probabilidad combinada de una arista: `P = 1 - Π(1 - P_i)`; la de un nodo es el máximo de sus aristas incidentes (una intersección queda inutilizable si cualquier tramo que llega a ella está bloqueado).

| Amenaza | Modelo de P(fallo) | Justificación |
|---|---|---|
| Tendido eléctrico | 0.35 (buffer 20 m) | riesgo de colisión / interferencia electromagnética a baja altura (README 2.1) |
| Ignición CONAF | decil/100 | la propia capa CONAF codifica la probabilidad de ignición |
| Áreas protegidas SNASPE | 0.95 | restricción legal, vuelo prohibido salvo autorización |
| Focos FIRMS | 0.80 (buffer 500 m) | foco activo detectado por satélite implica humo/calor |
| Viento | lineal sobre el umbral del DJI M300 (43.2 km/h) | operación imposible sobre el umbral |
| Sismo + edificación antigua | vulnerabilidad = índice de antigüedad × f(MMI del sismo) | un sismo débil o profundo no daña edificios; f sube de 0 (MMI ≤ V) a 1 (MMI ≥ IX) con una atenuación simplificada `MMI = 0.9 + 1.5·M − 3.5·log10(R)` (coeficientes de orden de magnitud, no de una GMPE publicada) |

### 12.2 Técnicas de ruteo
1. `pgr_dijkstra` con costo = metros.
2. **Programación Lineal resuelta con Simplex** (PuLP + CBC): variables `x_e ∈ [0,1]`, minimizar `Σ c_e·x_e` sujeto a conservación de flujo en cada nodo y a `Σ P_e·x_e ≤ riesgo de la ruta resiliente de referencia`. La matriz de incidencia nodo-arco es totalmente unimodular, por lo que el vértice óptimo del Simplex ya es entero. Se usa CBC (código abierto) en lugar de CPLEX/Gurobi por: (a) es lo mismo: CBC, CPLEX y Gurobi ejecutan el método Simplex sobre el mismo modelo y un LP tiene un único valor óptimo, por lo que los tres entregan la misma solución; difieren en velocidad, ya que los comerciales son más rápidos en modelos muy grandes (PuLP desacopla modelo y solver, cambiar es una línea); (b) las licencias gratuitas de CPLEX (1000 variables/restricciones) y Gurobi (2000) no alcanzan para este LP (~21.000 variables, ~9.000 restricciones) y las completas son académicas, atadas a la red de la universidad y no distribuibles en el repositorio; (c) CBC permite que cualquiera replique el proyecto en Docker sin licencia.
3. `pgr_dijkstra` con `cost_resiliente` (multi-amenaza + restricción de viento).
4. **Ant Colony Optimization** (30 hormigas, 40 iteraciones, α=1, β=3, ρ=0.3), con arranque en caliente desde un camino greedy.

LP y ACO trabajan sobre un corredor alrededor de las rutas Dijkstra y resiliente (máx. 30.000 aristas) porque el grafo completo (126.480 aristas) es inviable para ellos.

### 12.3 Simulación de fallas aleatorias
Botón "Sortear fallas": por cada amenaza se sortea un número en [0,100] y falla si es menor que P×100. Las amenazas espaciales (zona de ignición, área protegida, foco, línea de tendido, manzana) se sortean **una vez por evento** y valen para todas las aristas y rutas (un escenario coherente). La tabla muestra la supervivencia en 100 escenarios.

### 12.4 Calibración de pesos
Se probaron combinaciones de pesos y se adoptó el óptimo:
- Barrido 1 (125 combinaciones, objetivo: métrica R): óptimo tendido 1.2, ignición 1.1, antigüedad 0.3.
- Barrido 2 (25 combinaciones, objetivo: supervivencia analítica sobre 48 pares, con distancia extra ≤ 15 %; `sitio_web/calibrar_pesos.py`): Dijkstra 21,0 % de supervivencia promedio; con tendido 1.2 / ignición 1.1 se alcanza 32,3 % con +4,7 % de distancia. Subir el peso del tendido a ×20 solo suma 0,7 puntos con +14,8 % de distancia, y ×100 supera el tope de distancia. Se mantuvieron **1.2 / 1.1 / 0.3**.

### 12.5 Métrica de resiliencia por técnica
La resiliencia de cada ruta es su **supervivencia exacta**: `Π (1 − P_evento)` sobre los eventos distintos que cruza (las amenazas espaciales cuentan una vez por zona). Se usa la misma fórmula para las cuatro técnicas, de modo que son comparables, y la simulación Monte Carlo la valida. La métrica anterior (disyunción × seguridad, sección 11) mide la independencia de una dupla de rutas y depende de la referencia de cada técnica, por lo que no permite comparar técnicas entre sí; se conserva en la API como `resiliencia_disyuncion`.

### 12.6 Distribuciones de probabilidad
- **Sorteo:** `r ~ Uniforme(0,100)`; la amenaza ocurre si `r < 100·P`, es decir una Bernoulli de parámetro P. Se usa la uniforme porque convierte una probabilidad directamente en un umbral comparable (lo que pide la rúbrica). No se usa una normal: concentraría los valores en torno a un promedio y distorsionaría la probabilidad de falla; con la uniforme `Pr(r < 100·P) = P` exactamente.
- **Evento por zona:** una zona de ignición, área protegida, foco o línea de tendido es un solo evento con un solo sorteo; sus aristas fallan juntas. Viento y sismo por edificación se sortean por arista/manzana.
- **Supervivencia exacta:** con eventos independientes, `S = Π(1 − P_i)` (cero fallas en una Poisson-binomial).
- **Monte Carlo:** el número de supervivientes en N=100 escenarios es Binomial(N, S); error estándar `√(S(1−S)/N)`, hasta ±5 puntos. Por eso la supervivencia simulada fluctúa y la resiliencia mostrada usa el valor exacto.
- **Limitaciones:** se asume independencia entre eventos distintos (incendio y viento en realidad se correlacionan); las P son de criterio experto, no frecuencias observadas; los coeficientes sísmicos son de orden de magnitud.
