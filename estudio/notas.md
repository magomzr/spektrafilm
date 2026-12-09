# Cuaderno de estudio: spektrafilm

Guía para estudiar el repositorio con calma desde la perspectiva de fotografía y revelado. La idea es seguir una imagen por el modelo, entender qué datos representa cada perfil y distinguir las mediciones de las aproximaciones.

## Cómo usar estas notas

Avanza por etapas, no hace falta leer todos los módulos de una vez. Para cada
sesión, anota:

- qué archivo y concepto estudiaste;
- qué esperabas que hiciera el modelo;
- qué encontraste en el código o en los datos;
- qué parámetro cambiaste y qué observaste en la imagen;
- qué pregunta queda pendiente.

La sección [Registro de estudio](#registro-de-estudio) sirve para llevar ese
seguimiento.

## 1. Orientación: qué es este proyecto

El [README principal](../README.md) presenta spektrafilm como una simulación
espectral de fotografía analógica. No es únicamente una colección de presets:
intenta modelar cómo la luz expone una emulsión, cómo se forman densidades al
revelarla, cómo se imprime el negativo sobre papel y cómo se escanea el
resultado.

El repositorio se divide en tres capas:

| Capa                      | Responsabilidad                                           | Punto de entrada                                                      |
| ------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------- |
| `spektrafilm`             | Modelo físico y pipeline de simulación                    | [runtime](../src/spektrafilm/README.md)                               |
| `spektrafilm_gui`         | Interfaz, carga de imágenes, controles y previsualización | [README de la GUI](../src/spektrafilm_gui/README.md)                  |
| `spektrafilm_lut_creator` | Horneado, exportación y QA de LUT                         | [README del creador de LUT](../src/spektrafilm_lut_creator/README.md) |

Regla para orientarse: si cambia **qué hace la simulación**, busca primero en
el runtime; si cambia **cómo se usa**, busca en la GUI; si cambia **cómo se
exporta para otro programa**, busca en el creador de LUT.

## 2. Mapa de la imagen a través del sistema

El recorrido está coordinado por [pipeline.py](../src/spektrafilm/runtime/pipeline.py).
En la práctica, el sistema conecta estas etapas:

```text
imagen RGB lineal
    ↓
preparación (exposición automática, recorte / escala)
    ↓
exposición del negativo → exposición logarítmica por canal
    ↓
revelado del negativo → densidad CMY
    ↓
ampliadora: luz filtrada a través del negativo
    ↓
exposición y revelado del papel → densidad CMY del papel
    ↓
escaneo: densidad + iluminante → XYZ → RGB de salida
```

### Dónde estudiar cada etapa

1. [filming.py](../src/spektrafilm/runtime/stages/filming.py): convierte la
   entrada RGB en exposiciones para el film usando sensibilidad espectral.
   También aplica opciones como exposición, filtros, blur y halation.
2. [develop.py](../src/spektrafilm/model/develop.py): organiza el paso de
   exposición a densidad y coordina curvas, couplers y grano.
3. [printing.py](../src/spektrafilm/runtime/stages/printing.py): calcula la luz
   que atraviesa el negativo, pasa por la ampliadora y expone el papel.
4. [scanning.py](../src/spektrafilm/runtime/stages/scanning.py): ilumina la
   película o el papel, convierte la luz resultante a XYZ y luego a RGB.
5. [pipeline.py](../src/spektrafilm/runtime/pipeline.py): declara el orden y
   conecta las etapas mediante puntos de entrada y salida (_taps_).

La figura de [gestión de color y proceso fotográfico](../img/readme/pipeline_color_digital_management.png)
ayuda a visualizar el recorrido.

### Contrato de color importante

El runtime espera luz RGB **lineal** en unas primarias identificadas y devuelve
RGB lineal en las primarias de salida. No hay que confundir esto con valores
RGB ya codificados para una pantalla. La GUI y el creador de LUT resuelven
parte de esas conversiones en sus propios límites.

Para empezar, la carga RAW de la GUI es una vía; otra es preparar una imagen
lineal con una herramienta externa. El README recomienda conservar la imagen
scene-referred y evitar mapeos tonales como `filmic` o `sigmoid` al exportar.

## 3. Conceptos fotográficos que conviene separar

- **Exposición (`log_exposure`)**: cantidad de luz que recibe una capa,
  representada en escala logarítmica en varios puntos del modelo.
- **Densidad**: cuánto atenúa un material la luz. No es un valor RGB ni
  simplemente el brillo final. El código combina densidades de canal para
  calcular una densidad espectral.
- **Curva característica**: relación entre exposición y densidad; controla la
  respuesta tonal de cada canal.
- **Sensibilidad espectral**: respuesta de cada capa según la longitud de onda.
  Es parte de lo que permite que la película responda de forma distinta al
  espectro que una conversión RGB genérica.
- **Couplers**: química de color que interactúa con la formación de densidad.
  El modelo DIR inhibe localmente o entre capas y puede afectar saturación,
  contraste y estructura espacial.
- **Grano**: variación estocástica en densidad, no una textura que se pega al
  RGB terminado.
- **Halation y difusión**: luz que se dispersa o vuelve a reflejarse alrededor
  de zonas brillantes; se modela antes de completar el revelado del negativo.
- **Ampliadora**: su iluminante y sus filtros CMY afectan a cómo se expone el
  papel. El preflash del papel también es un control del sistema.
- **Escaneo**: el iluminante de visualización y la conversión de color influyen
  en cómo se observa la densidad de la película o del papel.

Archivos para profundizar en estos modelos:

- [density_curves.py](../src/spektrafilm/model/density_curves.py)
- [couplers.py](../src/spektrafilm/model/couplers.py)
- [grain.py](../src/spektrafilm/model/grain.py)
- [diffusion.py](../src/spektrafilm/model/diffusion.py)

## 4. Perfiles: cómo leer los datos de un stock

Los perfiles JSON están en [src/spektrafilm/data/profiles](../src/spektrafilm/data/profiles).
Como primer caso, usa [kodak_portra_400.json](../src/spektrafilm/data/profiles/kodak_portra_400.json)
y compáralo con [profiles/io.py](../src/spektrafilm/profiles/io.py), que define
la estructura, carga y validación de los perfiles.

Un perfil tiene tres bloques principales:

### `metadata`: procedencia y condiciones de uso

Contiene información como versión, autoría, cita, licencia y fuentes. Antes de
interpretar o reutilizar datos, revisa `datasource`, `citation` y `license`.

### `info`: qué material describe

Campos útiles para leer:

- `stock`, `name`: identificador y nombre del material;
- `type`: negativo o positivo;
- `support`: film o papel;
- `stage`: filmación o impresión;
- `use`, `antihalation`: etiquetas que describen el uso y la capa
  antihalation;
- `target_print`: papel asociado sugerido;
- `reference_illuminant`, `viewing_illuminant`: iluminantes de referencia y
  observación.

Por ejemplo, el perfil de Portra 400 se identifica como negativo de filmación,
para fotografía fija, con un papel objetivo indicado en sus metadatos. No
asumas que todos los perfiles usan exactamente la misma combinación.

### `data`: curvas y espectros usados por el modelo

Al inspeccionar un JSON, busca estos arrays:

| Campo                      | Qué representa en el flujo                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `wavelengths`              | Longitudes de onda del muestreo espectral; los valores del perfil se expresan en nm.                        |
| `log_sensitivity`          | Sensibilidad espectral por canal. En el código se convierte desde logaritmo antes de combinarla con la luz. |
| `log_exposure`             | Eje de exposición de las curvas características.                                                            |
| `density_curves`           | Densidad por canal a lo largo de ese eje de exposición.                                                     |
| `channel_density`          | Contribución espectral de los canales de densidad; se combina para obtener densidad espectral.              |
| `base_density`             | Densidad base que se suma a la contribución de los canales.                                                 |
| `midscale_neutral_density` | Dato de densidad asociado al gris medio neutro.                                                             |
| `density_curves_layers`    | Curvas por capa que pueden intervenir en el modelo de grano por subcapas.                                   |
| `density_curves_model`     | Modelo paramétrico de curvas, usado, entre otras cosas, para operaciones de curvas del papel.               |

La conversión de densidades CMY a densidad espectral se puede seguir en
[develop.py](../src/spektrafilm/model/develop.py). La estructura de los arrays
y las reglas de validación están en [profiles/io.py](../src/spektrafilm/profiles/io.py).

**Preguntas para cada perfil**

1. ¿Es negativo, positivo o papel? ¿En qué etapa del pipeline se usa?
2. ¿Qué iluminante de referencia y de visualización declara?
3. ¿Qué rango y separación tienen sus longitudes de onda?
4. ¿Cómo cambian sus curvas de densidad a medida que aumenta la exposición?
5. ¿Qué parte del perfil proviene de una ficha técnica o publicación y qué
   parte podría ser genérica o modelada?
6. ¿Qué papel objetivo o combinación de ampliadora tiene sentido probar?

El README advierte que algunos datos CMY son genéricos cuando no están
publicados. Por eso conviene tratar un perfil como **datos procesados para un
modelo**, no como una transcripción infalible de toda la química del stock.

## 5. Ruta de estudio por sesiones

### Sesión 1 — Vista general

- Leer la introducción y la sección de pipeline del [README principal](../README.md).
- Revisar la figura del proceso y las gráficas de Portra.
- Anotar qué partes del proceso son físicas y cuáles son presentación o entrada
  de datos.

### Sesión 2 — Ejecutar y observar

- Leer [examples/run_simulation.py](../examples/run_simulation.py).
- Seguir [process.py](../src/spektrafilm/runtime/process.py) para ver
  `init_params`, `simulate` y la clase `Simulator`.
- Probar una sola imagen y una sola combinación de perfiles.
- El ejemplo incluye una ruta local del autor: reemplázala por tu fotografía o
  por [la imagen de prueba](../img/test/portrait_leaves_32bit_linear_prophoto_rgb.tif).

Ejemplo mínimo con la API que exporta el paquete actualmente:

```python
from spektrafilm import init_params, simulate

params = init_params(
    film_profile="kodak_portra_400",
    print_profile="kodak_portra_endura",
)
result = simulate(image, params)
```

Nota: el ejemplo breve del README principal menciona `create_params`, pero el
paquete exporta `init_params`. Para evitar confusiones, consulta el ejemplo y
el código de [process.py](../src/spektrafilm/runtime/process.py).

### Sesión 3 — Seguir el pipeline

- Leer [pipeline.py](../src/spektrafilm/runtime/pipeline.py).
- Seguir una etapa a la vez: [filming.py](../src/spektrafilm/runtime/stages/filming.py),
  [develop.py](../src/spektrafilm/model/develop.py),
  [printing.py](../src/spektrafilm/runtime/stages/printing.py) y
  [scanning.py](../src/spektrafilm/runtime/stages/scanning.py).
- Dibujar el flujo con tus propias palabras e indicar en qué punto aparecen
  exposición, densidad y RGB final.

### Sesión 4 — Leer perfiles

- Abrir [kodak_portra_400.json](../src/spektrafilm/data/profiles/kodak_portra_400.json).
- Identificar metadatos, sensibilidad, curvas de densidad y absorciones.
- Repetir con [kodak_portra_endura.json](../src/spektrafilm/data/profiles/kodak_portra_endura.json)
  y comparar qué campos tienen sentido para negativo y para papel.
- Consultar [profiles/io.py](../src/spektrafilm/profiles/io.py) para entender
  cómo se carga y valida cada perfil.

### Sesión 5 — Efectos y química

- Estudiar [couplers.py](../src/spektrafilm/model/couplers.py) y
  [test_couplers.py](../tests/test_couplers.py).
- Estudiar [grain.py](../src/spektrafilm/model/grain.py) y
  [test_grain.py](../tests/test_grain.py).
- Revisar [diffusion.py](../src/spektrafilm/model/diffusion.py) y ubicar
  dónde se invoca desde las etapas.
- Cambiar un parámetro por vez y guardar una comparación antes/después.

### Sesión 6 — Interfaz, color y exportación

- Leer el [README de la GUI](../src/spektrafilm_gui/README.md) para conectar
  parámetros del runtime con controles y previsualizaciones.
- Consultar el [README del creador de LUT](../src/spektrafilm_lut_creator/README.md)
  para entender cómo se adapta la simulación a herramientas externas.
- Leer el [README de QA de LUT](../src/spektrafilm_lut_creator/qa/README.md)
  si quieres saber qué se mide al validar una LUT.
- El [README de perfiles ICC](../src/spektrafilm/data/icc/README.md) explica
  cómo se asocian perfiles ICC a imágenes exportadas.

## 6. Prácticas pequeñas

Haz las pruebas con una copia de la imagen y conserva los mismos perfiles,
tamaño y ajustes salvo el parámetro que estés investigando.

1. **Exposición del negativo:** modifica `exposure_compensation_ev`. Observa
   cómo cambia la exposición antes de la curva de densidad y anota qué ocurre
   en sombras, medios tonos y altas luces.
2. **Balance de ampliadora:** prueba `y_filter_shift` y `m_filter_shift`.
   Relaciona el cambio con los filtros de la ampliadora, no con un ajuste
   genérico de balance de blancos.
3. **Preflash:** modifica `preflash_exposure` del ampliador y observa la
   respuesta del papel en las zonas oscuras.
4. **Grano:** compara el resultado con grano activado/desactivado y cambia el
   tamaño de partícula. Mira también el detalle ampliado; el README muestra
   una [visualización de grano](../img/readme/gui_grain_magnified.png).
5. **Negativo escaneado frente a copia:** usa `scan_film` para comparar el
   negativo escaneado con el recorrido completo por papel y escáner.
6. **Perfil:** cambia solo el perfil de film o de papel y anota qué diferencia
   proviene de los datos del perfil y cuál de parámetros generales.

Para orientarte en pruebas automatizadas:

- [test_filming_stage.py](../tests/test_filming_stage.py): etapa de filmación;
- [test_couplers.py](../tests/test_couplers.py): couplers;
- [test_grain.py](../tests/test_grain.py): grano;
- [test_profiles.py](../tests/test_profiles.py): perfiles;
- [test_pipeline_smoke.py](../tests/test_pipeline_smoke.py): ejecución general;
- [test_regression_baselines.py](../tests/test_regression_baselines.py):
  compara resultados con referencias guardadas.

Las pruebas son una forma de ver qué comportamiento espera preservar el
proyecto, no una garantía de que cada decisión del modelo represente toda la
complejidad de un proceso químico real.

## 7. Glosario personal

| Término                       | Mi explicación / duda |
| ----------------------------- | --------------------- |
| RGB lineal                    |                       |
| Primarias de color            |                       |
| Sensibilidad espectral        |                       |
| Exposición logarítmica        |                       |
| Densidad óptica               |                       |
| Curva característica          |                       |
| Densidad base                 |                       |
| Coupler / DIR                 |                       |
| Halation                      |                       |
| Preflash                      |                       |
| Iluminante de ampliadora      |                       |
| Iluminante de escaneo         |                       |
| CCTF / curva de transferencia |                       |

## 8. Licencias y atribución

Antes de reutilizar código o datos, revisa [LICENSE](../LICENSE),
[SPEKTRAFILM_LICENSE.txt](../SPEKTRAFILM_LICENSE.txt) y
[CITATION.cff](../CITATION.cff). El README distingue la licencia del código,
los perfiles JSON y las LUT; no asumas que todos los recursos tienen las
mismas condiciones.

## Registro de estudio

### Sesión 1

- **Fecha:**
- **Archivos leídos:**
- **Qué entendí:**
- **Qué probé:**
- **Qué observé:**
- **Preguntas pendientes:**

### Sesión 2

- **Fecha:**
- **Archivos leídos:**
- **Qué entendí:**
- **Qué probé:**
- **Qué observé:**
- **Preguntas pendientes:**

### Sesión 3

- **Fecha:**
- **Archivos leídos:**
- **Qué entendí:**
- **Qué probé:**
- **Qué observé:**
- **Preguntas pendientes:**

## Progreso

- [ ] Leer el README principal y mirar las figuras.
- [ ] Ejecutar una simulación con una imagen propia o de prueba.
- [ ] Dibujar el pipeline con mis palabras.
- [ ] Leer un perfil de film y uno de papel.
- [ ] Relacionar curvas de exposición-densidad con el resultado visual.
- [ ] Probar couplers, grano y halation por separado.
- [ ] Entender qué hace el escaneo y la gestión de color.
- [ ] Revisar pruebas y licencias antes de reutilizar recursos.
