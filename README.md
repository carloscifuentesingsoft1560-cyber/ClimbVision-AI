# ClimbVision-AI

ClimbVision-AI es un proyecto experimental de visión por computador aplicado al análisis del movimiento en escalada deportiva.

El sistema procesa videos de escaladores mediante modelos de estimación de pose y seguimiento de personas para identificar al atleta principal, extraer puntos corporales relevantes y generar información visual y cuantitativa sobre su movimiento.

## Objetivo

El objetivo de ClimbVision-AI es desarrollar una herramienta experimental capaz de analizar videos de escalada y obtener información sobre:

- Seguimiento del atleta durante el video.
- Estimación de pose corporal.
- Posición de cabeza, manos, pies y centro corporal.
- Trayectorias de movimiento.
- Mapas de calor temporales.
- Velocidad aproximada del centro corporal.
- Identificación de periodos de movimiento y pausa.
- Análisis aproximado de la interacción con presas en escalada indoor.
- Exportación de resultados para análisis posterior.

## Tecnologías principales

El proyecto utiliza principalmente:

- Python
- Ultralytics YOLO Pose
- ByteTrack
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Estructura del proyecto

```text
ClimbVision-AI/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── 01_analisis_escalada_fase_1.ipynb
│   ├── 02_vision_escalada_yolo.ipynb
│   └── 03_analisis_escalada_fase_3.ipynb
│
├── docs/
├── images/
│   ├── pose_tracking.jpg
│   ├── temporal_heatmap.jpg
│   ├── movement_analysis.jpg
│   └── hold_analysis_experimental.jpg
│
└── outputs/
```

## Metodología y fases del proyecto

ClimbVision-AI se desarrolló progresivamente en tres fases.

Cada etapa incorpora nuevas capacidades de análisis sobre el video, avanzando desde la estimación inicial del movimiento corporal hasta el análisis experimental de la interacción del escalador con las presas.

### Fase 1 — Análisis inicial del escalador

La primera fase establece la base del sistema de visión por computador.

Su objetivo es procesar un video de escalada y obtener una primera representación del movimiento corporal del atleta mediante estimación de pose.

A partir de los puntos corporales detectados se construyen visualizaciones que permiten observar el desplazamiento del escalador durante la ejecución.

Notebook:

`notebooks/01_analisis_escalada_fase_1.ipynb`

Esta fase sirve como punto de partida para las etapas posteriores del proyecto.

### Fase 2 — Seguimiento y análisis temporal del movimiento

La segunda fase amplía el procesamiento para trabajar con situaciones más cercanas a videos deportivos reales, donde el atleta puede desplazarse ampliamente dentro de la imagen.

El sistema incorpora estimación de pose mediante YOLO y seguimiento persistente para mantener la identificación del atleta durante el video.

A partir de la pose estimada se analizan puntos corporales como:

- Cabeza.
- Mano izquierda.
- Mano derecha.
- Pie izquierdo.
- Pie derecho.
- Centro corporal.

También se incorporan:

- Seguimiento de trayectorias.
- Suavizado temporal de puntos corporales.
- Heatmaps temporales.
- Cálculo aproximado de velocidad.
- Clasificación entre movimiento y pausa.
- Conteo de pausas.
- Exportación de trayectorias y métricas.
- Generación de video con información visual superpuesta.

Notebook:

`notebooks/02_vision_escalada_yolo.ipynb`

### Fase 3 — Análisis experimental de interacción con presas

La tercera fase extiende el análisis corporal hacia la interacción del escalador con la pared.

Además del seguimiento del atleta, se incorpora una aproximación experimental para detectar presas visibles y analizar la proximidad de manos y pies respecto a ellas.

Esta etapa permite experimentar con:

- Detección aproximada de presas.
- Identificación de la presa más cercana a cada extremidad.
- Estimación de posibles contactos.
- Análisis de permanencia sobre una presa.
- Conteo de contactos.
- Tiempo aproximado de utilización.
- Exportación de información de presas y contactos.

Notebook:

`notebooks/03_analisis_escalada_fase_3.ipynb`

> **Nota:** la detección de presas y contactos constituye una aproximación experimental basada en visión por computador. No representa una medición biomecánica instrumentada.

## Pipeline de procesamiento

El flujo general de ClimbVision-AI parte de un video de escalada y avanza desde la detección del atleta hasta la generación de métricas y visualizaciones.

```text
Video de escalada
        │
        ▼
Estimación de pose con YOLO
        │
        ▼
Seguimiento e identificación del atleta
        │
        ▼
Extracción de keypoints corporales
        │
        ▼
Suavizado temporal
        │
        ├───────────────┐
        ▼               ▼
   Trayectorias      Heatmaps
        │               │
        └───────┬───────┘
                ▼
      Análisis de velocidad
                │
                ▼
      Movimiento y pausas
                │
                ▼
   Análisis experimental
      de presas/contactos
                │
                ▼
      Generación de resultados
                │
        ┌───────┼────────┐
        ▼       ▼        ▼
      Video    CSV     Métricas
```

### 1. Entrada de video

El sistema recibe como entrada un video correspondiente a una sesión o intento de escalada.

Los notebooks fueron desarrollados principalmente para ejecutarse en Google Colab, donde el usuario puede cargar el video que desea analizar.

### 2. Estimación de pose

YOLO Pose se utiliza para detectar al atleta y estimar puntos corporales visibles en cada fotograma.

A partir de estos keypoints se obtiene información de regiones relevantes para el análisis, especialmente cabeza, manos, pies y centro corporal.

### 3. Seguimiento del atleta

El seguimiento permite conservar la identidad del escalador durante la secuencia y reducir la interferencia causada por otras personas que puedan aparecer en el video.

El sistema selecciona un atleta principal y procura mantener su identificación durante el procesamiento.

### 4. Suavizado temporal

Las coordenadas detectadas pueden presentar pequeñas variaciones entre fotogramas.

Por esta razón, se aplica suavizado temporal a diferentes puntos corporales con el objetivo de producir trayectorias visualmente más estables.

### 5. Heatmaps y trayectorias

El historial reciente de diferentes puntos corporales se utiliza para construir mapas de calor temporales.

Paralelamente, el sistema almacena posiciones detectadas para representar trayectorias y conservar información temporal sobre el movimiento.

### 6. Velocidad y detección de pausas

A partir del desplazamiento del centro corporal entre fotogramas se calcula una velocidad aproximada expresada en píxeles por segundo.

Esta información permite realizar una clasificación experimental entre movimiento y pausa utilizando umbrales configurables.

### 7. Análisis experimental de presas

En la tercera fase se incorpora un procedimiento para detectar aproximadamente las presas visibles en la pared y relacionarlas espacialmente con manos y pies.

La proximidad y estabilidad temporal de las extremidades permiten estimar posibles contactos.

### 8. Generación de resultados

Dependiendo de la fase ejecutada, ClimbVision-AI puede generar:

- Video procesado con información visual superpuesta.
- Trayectorias corporales.
- Heatmaps temporales.
- Registros de movimiento y pausas.
- Información aproximada de contactos con presas.
- Métricas generales.
- Archivos CSV para análisis posterior.

## Instalación y ejecución

ClimbVision-AI fue desarrollado principalmente para trabajar con notebooks de Python en Google Colab.

Esto permite ejecutar el proyecto sin necesidad de configurar inicialmente un entorno completo de visión por computador en el equipo local.

### Requisitos

Las principales tecnologías necesarias son:

- Python 3
- Ultralytics
- OpenCV
- NumPy
- Pandas
- Matplotlib

Las dependencias principales se encuentran especificadas en:

`requirements.txt`

### Instalación de dependencias

En un entorno Python compatible:

```bash
pip install -r requirements.txt
```

### Ejecución mediante Google Colab

1. Abrir Google Colab.
2. Seleccionar **Archivo → Subir cuaderno**.
3. Cargar uno de los notebooks disponibles en `notebooks/`.
4. Ejecutar las celdas en el orden establecido.
5. Instalar las dependencias solicitadas por el notebook.
6. Cargar el video de escalada.
7. Configurar los parámetros del análisis.
8. Ejecutar el procesamiento.
9. Visualizar los resultados.
10. Exportar los archivos generados.

### Notebooks disponibles

#### Fase 1

`notebooks/01_analisis_escalada_fase_1.ipynb`

Primera aproximación al análisis del movimiento y estimación de pose.

#### Fase 2

`notebooks/02_vision_escalada_yolo.ipynb`

Seguimiento del atleta, análisis temporal, trayectorias, heatmaps, velocidad y detección de pausas.

#### Fase 3

`notebooks/03_analisis_escalada_fase_3.ipynb`

Extensión experimental orientada al análisis de presas y posibles contactos.

### Parámetros configurables

El comportamiento del análisis puede ajustarse mediante diferentes parámetros, entre ellos:

- Confianza mínima de detección.
- Umbral IoU.
- Resolución utilizada por el modelo.
- Duración temporal de los heatmaps.
- Nivel de suavizado.
- Umbral de velocidad para identificar pausas.
- Duración mínima para considerar una pausa.
- Parámetros utilizados en la detección aproximada de presas.

Estos valores pueden necesitar ajustes dependiendo de:

- Resolución del video.
- Distancia de la cámara.
- Movimiento de cámara.
- Iluminación.
- Tamaño del atleta en la imagen.
- Oclusiones.
- Características de la pared.

## Resultados visuales

Los siguientes ejemplos corresponden a resultados reales obtenidos durante el desarrollo de ClimbVision-AI.

### Seguimiento y estimación de pose

El sistema identifica al atleta principal y utiliza estimación de pose para localizar puntos corporales relevantes durante el movimiento.

![Seguimiento del atleta y estimación de pose](images/pose_tracking.jpg)

La representación de los keypoints constituye la base para los análisis posteriores de trayectoria y comportamiento temporal.

### Heatmap temporal de movimiento

A partir del historial reciente de los puntos corporales se generan mapas de calor que permiten visualizar las regiones donde se concentra la actividad del escalador.

![Heatmap temporal del movimiento](images/temporal_heatmap.jpg)

El heatmap se actualiza durante el procesamiento y proporciona una representación visual de la distribución temporal del movimiento.

### Análisis de movimiento

La segunda fase incorpora información temporal adicional para estudiar el comportamiento del atleta durante la ejecución.

![Análisis de movimiento del escalador](images/movement_analysis.jpg)

Además de la estimación de pose, el sistema puede mostrar información como velocidad aproximada del centro corporal, estado de movimiento y pausas detectadas.

Estas métricas se calculan sobre coordenadas de imagen y deben interpretarse como indicadores experimentales del movimiento.

### Análisis experimental de presas

La tercera fase explora la relación espacial entre las extremidades del escalador y las presas detectadas en la pared.

![Análisis experimental de presas](images/hold_analysis_experimental.jpg)

Esta funcionalidad continúa en desarrollo experimental.

La detección de presas y asociación de manos y pies puede producir falsos positivos o asociaciones incorrectas, especialmente ante cambios de iluminación, perspectiva, oclusiones o elementos visuales similares a las presas.

El objetivo de esta fase es establecer una base para desarrollar posteriormente métodos más robustos de identificación de presas y análisis de contactos.

## Resultados generados

ClimbVision-AI transforma un video de escalada en diferentes representaciones visuales y datos estructurados que permiten estudiar el comportamiento del atleta durante su ejecución.

Dependiendo de la fase utilizada, el sistema puede generar:

### Video procesado

El video de salida puede incorporar:

- Detección y seguimiento del atleta.
- Representación de la pose corporal.
- Identificación visual de cabeza, manos, pies y centro corporal.
- Trayectorias.
- Heatmaps.
- Velocidad aproximada.
- Estado de movimiento o pausa.
- Número de pausas detectadas.
- Información asociada al análisis experimental de presas.

### Trayectorias

Durante el procesamiento se almacenan coordenadas de diferentes puntos corporales a lo largo del tiempo.

Estos datos permiten analizar posteriormente el desplazamiento del atleta y pueden utilizarse para construir nuevas métricas o visualizaciones.

### Análisis temporal del movimiento

El desplazamiento del centro corporal permite obtener una estimación de velocidad expresada en píxeles por segundo.

A partir de esta información se realiza una clasificación experimental entre:

- `MOVIMIENTO`
- `PAUSA`
- `SIN DETECCION`

### Heatmaps

El sistema puede construir mapas temporales para diferentes regiones corporales, entre ellas:

- Cabeza.
- Manos.
- Pies.
- Centro corporal.

### Análisis experimental de presas

La tercera fase busca:

- Detectar aproximadamente las presas visibles.
- Localizar presas cercanas a manos y pies.
- Estimar posibles contactos.
- Registrar la duración aproximada de los contactos.
- Contar interacciones con las presas.

### Exportación de datos

El proyecto puede generar archivos CSV con información relacionada con:

- Coordenadas corporales.
- Trayectoria del atleta.
- Velocidad aproximada.
- Estado de movimiento.
- Pausas detectadas.
- Contactos estimados.
- Información de presas.
- Métricas generales.

Estos archivos pueden utilizarse posteriormente con Pandas u otras herramientas de análisis de datos.

## Limitaciones actuales

ClimbVision-AI es un proyecto experimental de visión por computador.

Los resultados dependen de las condiciones del video y de la calidad de las detecciones realizadas por los modelos utilizados.

Entre las principales limitaciones se encuentran:

- Las métricas espaciales se calculan principalmente en coordenadas de imagen.
- La velocidad en píxeles por segundo no equivale directamente a una velocidad física en metros por segundo.
- Las oclusiones pueden provocar pérdida temporal de keypoints.
- La precisión puede disminuir cuando el atleta aparece muy pequeño o alejado.
- Los movimientos de cámara pueden afectar las trayectorias y heatmaps.
- La iluminación y el contraste pueden afectar la detección aproximada de presas.
- La identificación de contactos constituye una estimación computacional.
- Los umbrales pueden necesitar ajustes dependiendo del video.
- La detección experimental de presas todavía puede generar falsos positivos.

Por estas razones, las métricas generadas deben interpretarse como herramientas de análisis experimental y no como mediciones biomecánicas clínicamente validadas.

## Trabajo futuro

ClimbVision-AI puede evolucionar hacia un sistema más completo de análisis técnico del movimiento aplicado a la escalada.

Entre las líneas de desarrollo propuestas se encuentran:

- Mejorar el seguimiento ante movimientos rápidos de cámara.
- Aumentar la robustez cuando el escalador aparece a mayor distancia.
- Mejorar la detección y clasificación de presas.
- Implementar calibración espacial para convertir píxeles en unidades físicas.
- Calcular ángulos articulares.
- Analizar velocidad y desplazamiento por extremidad.
- Estudiar tiempos de contacto individuales de manos y pies.
- Detectar automáticamente fases de una secuencia de escalada.
- Incorporar métricas relacionadas con fluidez y eficiencia del movimiento.
- Comparar diferentes intentos sobre una misma ruta.
- Desarrollar dashboards para análisis de resultados.
- Separar progresivamente el código reutilizable de los notebooks en módulos Python.
- Evaluar modelos adicionales de estimación de pose y seguimiento.

A largo plazo, el proyecto busca explorar cómo la visión por computador puede utilizarse como herramienta de apoyo para comprender patrones de movimiento y generar información útil para el análisis del rendimiento en escalada deportiva.

## Estado del proyecto

ClimbVision-AI se encuentra actualmente en desarrollo experimental.

Las tres fases representan una evolución progresiva del sistema:

- **Fase 1:** exploración inicial del análisis mediante estimación de pose.
- **Fase 2:** seguimiento, análisis temporal, trayectorias, heatmaps, velocidad y pausas.
- **Fase 3:** análisis experimental de presas y contactos.

El proyecto continuará evolucionando mediante mejoras en la arquitectura, validación con diferentes tipos de videos y desarrollo de nuevas métricas.

## Autor

**Carlos Cifuentes**

Proyecto desarrollado como parte de un proceso de exploración y aplicación de visión por computador, inteligencia artificial y análisis de movimiento en escalada deportiva.

## Licencia

La licencia del proyecto se definirá antes de su publicación definitiva.

## Aviso

ClimbVision-AI es un proyecto experimental y educativo.

Los resultados obtenidos mediante estimación de pose, velocidad, pausas, trayectorias y contactos con presas dependen de las condiciones del video, la configuración utilizada y el desempeño de los modelos de visión por computador.

El sistema no debe considerarse una herramienta médica ni sustituye sistemas instrumentados de análisis biomecánico.