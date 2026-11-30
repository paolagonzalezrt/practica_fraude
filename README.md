# Detección de Fraude con Random Forest en AWS EC2

## Descripción

En esta práctica se implementó un modelo de Machine Learning para clasificar transacciones bancarias entre normales y fraudulentas, utilizando una instancia Ubuntu EC2 de AWS.

Se generó un dataset simulado con 1,000 registros, donde el 10% corresponde a transacciones fraudulentas. Se utilizó Random Forest y GridSearchCV para buscar los mejores hiperparámetros, además de StandardScaler para el escalado de los datos.

## Resultados

**Mejores hiperparámetros:**
- `criterion`: entropy
- `max_depth`: 8
- `n_estimators`: 100

### Matriz de confusión

| | Predicción normal | Predicción fraude |
|---|---:|---:|
| Real: normal | 173 | 6 |
| Real: fraude | 6 | 15 |

### Métricas de evaluación

| Métrica | Normal (0) | Fraude (1) |
|---|---:|---:|
| Precision | 0.97 | 0.71 |
| Recall | 0.97 | 0.71 |
| F1-score | 0.97 | 0.71 |

- Accuracy: **94%**
- ROC-AUC: **0.8319**

### Análisis

El modelo obtuvo una precisión general del 94% y un ROC-AUC de 0.8319, indicando una buena capacidad para diferenciar entre transacciones normales y fraudulentas.

El Recall de la clase Fraude fue de 0.71, identificando 15 de las 21 transacciones fraudulentas del conjunto de prueba. Los 6 casos restantes fueron clasificados como normales, lo que representa una oportunidad de mejora para reducir los falsos negativos.

## Archivos generados

- `practica_fraude_ec2.py`: script de entrenamiento y evaluación.
- `modelo_fraude_opt.pkl`: modelo Random Forest optimizado.
- `scaler_fraude.pkl`: escalador de características entrenado.

## Conclusión

La implementación permitió entrenar, optimizar y evaluar un clasificador Random Forest en AWS EC2. Los resultados muestran una capacidad de clasificación favorable, aunque la detección de fraudes puede mejorarse para reducir los casos no identificados.

La serialización del modelo y del escalador mediante archivos `.pkl` permite conservar los componentes entrenados y reutilizarlos en futuros despliegues, como la integración con AWS S3 o una API, sin necesidad de repetir el entrenamiento.
