# Análisis de sentimiento de reseñas de hoteles (TripAdvisor)

Proyecto del curso Data Science de Coderhouse. Clasifica reseñas de hoteles de TripAdvisor como positivas o negativas a partir del texto, combinando técnicas de NLP y una red neuronal.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seba88arg/ProyectoDSIII/blob/main/analisis_sentimiento_tripadvisor.ipynb)

## Qué hace

1. **Preprocesamiento:** limpieza del texto con expresiones regulares y remoción de stopwords.
2. **Análisis de sentimiento** con TextBlob.
3. **Reconocimiento de entidades (NER)** con spaCy, para ver qué ciudades y lugares se asocian a opiniones positivas o negativas.
4. **Clasificación**: una regresión logística como modelo base y dos redes neuronales en PyTorch, con y sin rebalanceo de clases.

## Resultado

Solo el 18 % de las reseñas son negativas. La primera red llegaba a 82 % de accuracy porque respondía siempre "positiva" y no detectaba ninguna negativa. Rebalanceando las clases en el entrenamiento, la red llega a **92 % de accuracy** y detecta el **94 % de las reseñas negativas**. La mejora viene del rebalanceo: una red de una sola capa, rebalanceada, rinde casi lo mismo que la de cuatro.

El modelo base, una regresión logística sobre TF-IDF, logra **94,6 % de accuracy** y es el más equilibrado. Para este problema, un modelo lineal alcanza y sobra.

## Cómo correrlo

```bash
pip install pandas numpy scikit-learn matplotlib seaborn wordcloud textblob spacy torch
python -m spacy download en_core_web_sm
jupyter notebook analisis_sentimiento_tripadvisor.ipynb
```

El notebook lee el CSV del repositorio y fija una semilla, así que los resultados se repiten. Corre de punta a punta en unos 5 minutos en una computadora común, sin GPU.

## Archivos

| Archivo | Contenido |
| --- | --- |
| `analisis_sentimiento_tripadvisor.ipynb` | El análisis completo |
| `tripadvisor_hotel_reviews.csv` | Dataset de reseñas (Kaggle) |

**Stack:** Python · pandas · TextBlob · spaCy · PyTorch · scikit-learn · Seaborn
