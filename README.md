# Trabajo Práctico: Fork-Join - Técnicas de Programación Concurrente 

## Introducción

El objetivo de este trabajo práctico consiste en aplicar el modelo de Fork-Join utilizando la librería Rayon en Rust. Se busca procesar un archivo de gran tamaño para evaluar el impacto de la paralelización en el rendimiento y el uso de recursos del sistema.

## Dataset

Para el desarrollo se utilizó un dataset de Kaggle correspondiente al videojuego FIFA 23:
- Archivo: male_players_23.csv 
- Tamaño: 5.64 GB 
- Contenido: Cartas de jugadores masculinos con atributos como ID, nombre, equipo, posición, valoración (overall), altura y peso.

Descarga mediante (5,6 GB):
[Kaggle](https://www.kaggle.com/datasets/stefanoleone992/fifa-23-complete-player-dataset?select=male_players.csv).

## Implementación y Tecnologías

- Lenguaje: Rust
- Crates utilizados:
  - Rayon: Para la implementación del modelo Fork-Join
  - csv: Para el parseo eficiente de las columnas del dataset
  - json / serde_json: Para estructurar la salida de datos
  - sysinfo: Para la medición del uso de memoria RAM
- Pre-procesamiento: El dataset original se dividió en 4 partes para permitir un procesamiento paralelo más eficiente

## Consultas Realizadas

El programa procesa el archivo para obtener los siguientes resultados:
- *Top 10 nacionalidades con más jugadores:* Incluye porcentaje sobre el total y promedio de overall
- *Top 10 mejores jugadores:* Ordenados por la suma de todos sus atributos. Incluye equipo, posición, país, promedio de atributos e Índice de Masa Corporal (IMC)

## Análisis de Performance

Se realizaron 100 ejecuciones promedio para comparar el rendimiento según la cantidad de hilos utilizados:

| Threads | Tiempo (s) | Memoria (GB) |
| :--- | :--- | :--- |
| 4 | 7.04 | 9.92 |
| 2 | 14.74 | 10.14 |
| 1 | 22.75 | 10.88 |

## Conclusiones y Mejoras Futuras

La paralelización mediante Fork-Join mejora notablemente los tiempos de procesamiento en grandes volúmenes de datos, aunque presenta un trade-off en el consumo de memoria.

Como mejoras, se plantea explorar estructuras de datos más eficientes para la etapa de reduce y algoritmos de procesamiento de líneas más óptimos.
