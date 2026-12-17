# Implementación de un agente Actor-Critic para la optimización del riego en el cultivo de papa en la región Ayacucho 2026

Trabajo final — Inteligencia Artificial I (IS-484), UNSCH. Grupo 14, algoritmo N.° 43: Actor-Critic.
Docente: Ing. Eloy Vila Huaman. Tipo de aprendizaje: **por refuerzo**.

## Contenido

| Archivo / carpeta | Qué es |
|---|---|
| `Informe_Final_Grupo14_ActorCritic.docx` / `.pdf` | Informe final (APA 7) |
| `Tratamiento_Datos_ActorCritic_Riego_Papa.ipynb` | Cuaderno 1: limpieza de datos, ET0, Kc y campañas de 150 días |
| `ActorCritic_Riego_Papa_Entrenamiento.ipynb` | Cuaderno 2: entorno de riego, agente A2C, entrenamiento y evaluación |
| `datos/crudos/` | 9 archivos diarios del SENAMHI (año, mes, día, lluvia mm, tmax °C, tmin °C; -99.9 = sin dato) |
| `datos/procesados/` | Campañas listas para el agente y parámetros de estandarización |
| `resultados/` | Modelo entrenado, tablas y figuras |

## Cómo ejecutarlo (Google Colab)

1. Abrir el cuaderno 1 en Colab, ejecutar todo y subir los 9 `.txt` de `datos/crudos/`. Descarga `campanas_papa.csv`.
2. Abrir el cuaderno 2, ejecutar todo y subir `campanas_papa.csv`. Al final descarga `resultados.zip`.

## Integrantes

- AYALA ARANGO, Alvaro Ademi
- DEL CASTILLO CORDERO, Andre Yesuá
- HUARCAYA PALOMINO, Carlos Edilson
- LLALLAHUI BELLIDO, Paul Modesto
- TACO ORTIZ, Josue
- ZAMORA NAVARRO, Dalshin Moysef
