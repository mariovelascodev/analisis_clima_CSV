# Análisis del Clima con Ficheros CSV

Visualización de datos climáticos (temperaturas máximas/minimas) de estaciones meteorológicas usando matplotlib.

## Créditos

Este proyecto está basado en el proyecto **Análisis del clima con Ficheros CSV** del libro 
[*Curso Intensivo De Python*](https://ehmatthes.github.io/pcc/) de **Eric Matthes**.

## Requisitos

- Python 3.12 (ver `.python-version`)
- Dependencias gestionadas con [`uv`](https://github.com/astral-sh/uv)

## Instalación

`uv sync`

## Uso

#### Para ver las temperaturas máximas (Sitka)
`uv run python sitka_highs.py` 

#### Para ver las temperaturas máximas y mínimas (Sitka)
`uv run python sitka_highs_lows.py` 

#### Para ver las temperaturas máximas y mínimas (Death Valley)
`uv run python death_valley_highs_lows.py` 