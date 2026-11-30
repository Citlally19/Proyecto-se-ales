# El Detective de Señales

Proyecto de clasificación de señales digitales mediante una red neuronal convolucional (CNN 1D), desarrollado en Python utilizando Google Colab.

## Objetivo del proyecto

Desarrollar un modelo de Inteligencia Artificial capaz de identificar diferentes tipos de modulación digital y evaluar su funcionamiento ante distintos niveles de ruido.

## Fase 1: Generación y preparación de datos

- Generación de 4000 señales digitales.
- Modulación ASK, FSK, PSK y 16-QAM.
- Incorporación de ruido gaussiano (AWGN).
- Preparación del conjunto de datos.
- 3200 señales para entrenamiento (80 %).
- 800 señales para prueba (20 %).

## Fase 2: Diseño y entrenamiento

- Construcción de una red neuronal CNN 1D.
- Preparación de los datos de entrada.
- Entrenamiento durante 10 épocas.
- Clasificación de cuatro tipos de modulación.
- Evaluación del rendimiento.
- Almacenamiento del modelo entrenado.

## Fase 3: Evaluación y robustez

En esta fase se analiza el comportamiento del modelo mediante una matriz de confusión, pruebas de estrés, pruebas de ruido extremo y análisis de errores.

### Resultados generales

| Indicador | Resultado |
|---|---:|
| Señales evaluadas | 800 |
| Clasificaciones correctas | 798 |
| Clasificaciones incorrectas | 2 |
| Precisión general | 99.75 % |
| Porcentaje de error | 0.25 % |

### Matriz de confusión

![Matriz de confusión](Matriz_de_Confusion_Final.png)

Las modulaciones ASK, FSK y QAM fueron reconocidas correctamente en todas sus muestras. Únicamente dos señales PSK fueron clasificadas como ASK.

### Pruebas de resistencia al ruido

Se evaluó el rendimiento del modelo con diferentes niveles de relación señal-ruido (SNR).

| SNR (dB) | Precisión |
|---:|---:|
| -30 | 25.25 % |
| -20 | 27.75 % |
| -15 | 36.50 % |
| -10 | 70.25 % |
| -5 | 98.75 % |
| 0 | 99.62 % |
| 5 | 99.62 % |
| 10 | 99.62 % |
| 15 | 99.62 % |
| 20 | 99.62 % |

### Gráfica de rendimiento

![Rendimiento del modelo](Grafica_Rendimiento_Final_SNR.png)

### Análisis de errores

![Análisis de errores](Grafica_Analisis_de_Errores.png)

La modulación PSK presentó un porcentaje de error del 1 %, mientras que ASK, FSK y QAM no presentaron errores en el conjunto original de prueba.

## Tecnologías utilizadas

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow y Keras
- Scikit-learn
- GitHub

## Archivos del proyecto

- Cuadernos Jupyter correspondientes a las tres fases.
- Modelo_Detective_de_Senales.keras
- Dataset_Detective_de_Senales.npz
- Matriz_de_Confusion_Final.png
- Grafica_Rendimiento_SNR.png
- Grafica_Rendimiento_Final_SNR.png
- Grafica_Analisis_de_Errores.png
- Resultados_Prueba_de_Estres.csv
- Resultados_Ruido_Extremo.csv
- Analisis_de_Errores.csv
- requirements.txt

## Descarga del conjunto de datos

El archivo Dataset_Detective_de_Senales.npz se encuentra disponible en la sección Releases, versión v3.0 del repositorio.

[Descargar conjunto de datos](../../releases/tag/v3.0)

## Cómo ejecutar el proyecto

1. Descargar el cuaderno de la fase correspondiente.
2. Abrir el archivo en Google Colab.
3. Descargar y cargar el conjunto de datos cuando sea necesario.
4. Cargar el modelo entrenado para reproducir la evaluación de la Fase 3.
5. Ejecutar las celdas en orden.
6. Consultar las gráficas y los resultados obtenidos.

Para una instalación local, instalar las dependencias con:

    pip install -r requirements.txt

## Conclusión general

El proyecto permitió aplicar conocimientos de procesamiento de señales digitales e Inteligencia Artificial mediante una red neuronal convolucional.

El modelo guardado obtuvo una precisión general del 99.75 % en el conjunto original de prueba y presentó una buena resistencia al ruido dentro de las condiciones evaluadas.

A partir de las pruebas extremas se observó que, a -30 dB, el rendimiento se aproxima al de una clasificación aleatoria.

Los resultados pueden variar debido a la generación aleatoria de señales, el ruido y el entrenamiento del modelo.

## Estado del proyecto

- [x] Fase 1: Generación y preparación de datos.
- [x] Fase 2: Diseño y entrenamiento.
- [x] Fase 3: Evaluación y robustez.

Versión: v3.0
