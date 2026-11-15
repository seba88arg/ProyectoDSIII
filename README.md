# Análisis de sentimiento de reseñas de hoteles (TripAdvisor)

Proyecto del curso Data Science de Coderhouse. Clasifica reseñas de hoteles de TripAdvisor como positivas o negativas a partir del texto, combinando técnicas de NLP y una red neuronal.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seba88arg/ProyectoDSIII/blob/main/analisis_sentimiento_tripadvisor.ipynb)

## Qué hace

1. **Preprocesamiento:** limpieza del texto con expresiones regulares y remoción de stopwords.
2. **Análisis de sentimiento** con TextBlob.
3. **Reconocimiento de entidades (NER)** con spaCy, para ver qué ciudades y lugares se asocian a opiniones positivas o negativas.
4. **Red neuronal** en PyTorch para clasificar las reseñas.

## Resultado

El primer modelo, con una sola capa oculta, llegaba a 82 % de accuracy pero no detectaba las reseñas negativas. Con dos capas más y el doble de neuronas, el modelo llega a **95 % de accuracy** e identifica las reseñas negativas con **88 % de precisión**, sin sobreajuste.

## Archivos

| Archivo | Contenido |
| --- | --- |
| `analisis_sentimiento_tripadvisor.ipynb` | El análisis completo |
| `tripadvisor_hotel_reviews.csv` | Dataset de reseñas (Kaggle) |

**Stack:** Python · pandas · TextBlob · spaCy · PyTorch · scikit-learn · Seaborn
