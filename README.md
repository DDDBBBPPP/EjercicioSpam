# Detección de SMS de spam con Machine Learning

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DDDBBBPPP/EjercicioSpam/blob/main/Deteccion_Spam.ipynb)

Proyecto del **Máster de FP en Inteligencia Artificial y Big Data**.

**Autores:** Lorena Herranz Pascual y David Bellón Payer

Clasificador que, a partir del texto de un SMS, predice si es un **mensaje normal** o **spam** (publicidad no deseada o *smishing*, SMS fraudulentos que intentan robar datos o dinero). El modelo final, un **LinearSVC**, acierta el **98,5 %** de los mensajes de prueba y solo marca como spam **1 mensaje normal de 967**.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Deteccion_Spam.ipynb` | Cuaderno con el proyecto completo, comentado y con las observaciones de cada paso. |
| `Dataset_5971.csv` | Dataset original: 5.971 SMS en inglés etiquetados. |

### Estructura del cuaderno

1. Obtención de datos
2. Descripción de los datos
3. Exploración y visualización
4. Exposición del objetivo y métricas
5. Preparación de los datos (limpieza, *stopwords*, *stemming*, vectorización)
6. Entrenamiento y comparación de modelos
7. Evaluación final con los datos de prueba
8. Predicción de mensajes nuevos
9. Conclusiones
10. Fuentes

---

## Dataset

*SMS Phishing Dataset for Machine Learning and Pattern Recognition*, publicado en Mendeley Data (2022). Los autores recopilaron capturas de SMS publicadas en Internet, las pasaron a texto y etiquetaron cada mensaje.

| Columna | Contenido |
|---|---|
| `LABEL` | `ham` (normal), `spam` (publicidad) o `smishing` (fraude). Es el valor a predecir. |
| `TEXT` | Texto original del mensaje, sin procesar. **Única columna que usa el modelo.** |
| `URL`, `EMAIL`, `PHONE` | Indican si el mensaje contiene enlace, correo o teléfono. Solo se usan para comprobar nuestras expresiones regulares. |

Elegimos este dataset porque trae el **texto sin procesar**, lo que nos permite hacer todo el tratamiento del lenguaje, y porque incluye mensajes de *smishing*, que no aparecen en el clásico *SMS Spam Collection* de UCI.

---

## Calidad de los datos

El dataset tenía errores que corregimos antes de entrenar:

- **Etiquetas duplicadas por mayúsculas:** `spam`/`Spam` y `smishing`/`Smishing` aparecían como clases distintas. Se unificaron.
- **Duplicados ocultos:** muchos mensajes empezaban con un tabulador o un espacio invisible. A simple vista había 22 duplicados; al quitar esos espacios aparecieron **140**. Se eliminaron para que ningún mensaje estuviera a la vez en entrenamiento y en prueba.
- **Etiquetas contradictorias:** 34 textos repetidos estaban etiquetados como `spam` en una copia y como `smishing` en otra. Como juntamos las dos clases, no afecta al modelo.
- **Columnas `URL` y `PHONE` incompletas:** nuestras expresiones regulares detectaron 52 enlaces y 74 teléfonos que los autores no habían marcado.

Tras la limpieza quedan **5.831 mensajes**: 4.834 normales y 997 spam (17,1 %).

---

## Hallazgos de la exploración

| Rasgo | Mensajes normales | Spam |
|---|---|---|
| Longitud media | 71 caracteres | 137 caracteres |
| Contienen un teléfono o código corto | 0,2 % | 79,4 % |
| Contienen un símbolo de dinero (`£`, `$`, `€`) | 0,4 % | 26,5 % |
| Contienen un enlace | 0,3 % | 21,8 % |

- De los mensajes de **121 a 160 caracteres**, más de la mitad (54,4 %) son spam: los *spammers* aprovechan casi todo el límite de un SMS.
- El **teléfono** es el rasgo que más separa las dos clases (correlación de 0,87 con el target).
- Las palabras más frecuentes de ambas clases son *stopwords* (`i`, `you`, `to`, `the`...), lo que justifica eliminarlas.

---

## Decisiones de la preparación

- **Teléfonos, enlaces, correos y símbolos de dinero se sustituyen por una palabra fija** (`numtelefono`, `enlaceurl`, `direccionemail`, `simbolodinero`) en lugar de borrarse. Cada teléfono es distinto y por separado no aporta nada, pero su **presencia** es una de las mejores pistas de spam. Es una versión sencilla, basada en reglas, del reconocimiento de entidades nombradas (NER).
- **Stopwords y stemming con NLTK** (`SnowballStemmer`). Elegimos *stemming* en lugar de lematización porque es más rápido y, para detectar spam, basta con que todas las formas de una palabra se agrupen (`calling`, `called`, `calls` → `call`).
- **Bolsa de palabras con `CountVectorizer`**: vocabulario de 5.902 palabras.
- **Vectorizador y modelo dentro de un `Pipeline`**: el vocabulario se crea solo con los datos de entrenamiento de cada vuelta de la validación cruzada, sin fugas de información del test.
- **División 80/20 estratificada** (4.664 / 1.167 mensajes), con el mismo porcentaje de spam en las dos partes.

---

## Comparación de modelos

Validación cruzada de 5 particiones sobre los datos de entrenamiento.

### Métricas utilizadas

Al estar las clases desbalanceadas, la exactitud (porcentaje de aciertos) no basta: un modelo que dijera siempre "no es spam" acertaría el 83 % sin detectar ni un solo spam. Por eso usamos también:

- **Precision:** de los mensajes que el modelo marca como spam, cuántos lo son de verdad. Si es baja, el filtro manda a spam mensajes normales.
- **Recall:** de todos los mensajes de spam que hay, cuántos detecta el modelo. Si es bajo, se cuela spam.
- **F1:** combina la *precision* y el *recall* en un solo número (su media armónica). Solo es alto si **las dos** son altas: un modelo que detecta todo el spam pero también marca muchos mensajes normales tiene un F1 bajo, y al revés. Por eso lo usamos para **elegir el mejor modelo**.

| Modelo | Exactitud | Precision | Recall | F1 |
|---|---|---|---|---|
| **LinearSVC** | **0,986** | 0,987 | 0,934 | **0,959** |
| SGDClassifier | 0,984 | 0,988 | 0,919 | 0,952 |
| Naive Bayes multinomial | 0,980 | 0,930 | 0,956 | 0,942 |
| KNN | 0,925 | 1,000 | 0,562 | 0,717 |

- **LinearSVC** tiene el mejor equilibrio entre no perder mensajes normales y detectar spam.
- **Naive Bayes** detecta más spam, pero a cambio manda más mensajes normales a spam.
- **KNN** no funciona bien con miles de columnas (una por palabra): deja pasar casi la mitad del spam.

---

## Resultados en el test

| Métrica | Valor |
|---|---|
| Exactitud | 98,5 % |
| Precision | 0,995 |
| Recall | 0,920 |
| F1 | 0,956 |

**Matriz de confusión:**

| | Predicho normal | Predicho spam |
|---|---|---|
| **Real normal** | 966 | 1 |
| **Real spam** | 16 | 184 |

- Los resultados son muy parecidos a los de la validación cruzada (F1 de 0,959), así que **no hay sobreajuste**.
- **De los 16 mensajes no deseados que se escapan, 13 son spam de publicidad y solo 3 son *smishing*** (de 108). Los errores que quedan son los menos peligrosos.
- Las palabras con más peso hacia spam son `numtelefono` y `enlaceurl`, lo que confirma la decisión de sustituirlos en lugar de borrarlos.

---

## Limitaciones

- Los mensajes están en inglés y muchos son de Reino Unido y de hace años. Un filtro para SMS actuales en español necesitaría otros datos.
- La expresión regular de teléfonos a veces confunde otras secuencias de números con un teléfono.

---

## Fuentes

- Mishra, Sandhya; Soni, Devpriya (2022), "SMS PHISHING DATASET FOR MACHINE LEARNING AND PATTERN RECOGNITION", Mendeley Data, V1, doi: [10.17632/f45bkkt8pr.1](https://data.mendeley.com/datasets/f45bkkt8pr/1)
- [Documentación de Scikit-Learn](https://scikit-learn.org/stable/)
- [Documentación de NLTK](https://www.nltk.org/)
- [Expresiones regulares en Python](https://docs.python.org/es/3/library/re.html)
