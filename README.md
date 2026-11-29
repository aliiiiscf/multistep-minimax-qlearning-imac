# Multi-Step Minimax Q-Learning en Juegos Estocásticos de Dos Jugadores

Repositorio oficial del Proyecto Integrador para la asignatura **Investigación en Matemáticas Aplicadas y Computación (IMAC)** — FES Acatlán, UNAM.

## Descripción
Este proyecto evalúa experimentalmente la velocidad de convergencia hacia el equilibrio de Nash del algoritmo **Multi-Step Minimax Q-Learning** ($n = 3$ y $n = 5$) frente al enfoque clásico de un solo paso ($n = 1$) en un juego estocástico discreto de suma cero ($4 \times 4$, $p_{\text{slip}} = 0.1$) a lo largo de $N = 90$ réplicas independientes.

## Contenido del repositorio
* `simulacion_multistep_minimax_qlearning.ipynb`: Libreta con la implementación del entorno Markoviano, cálculo de solución exacta $V^*(s)$, simulaciones, pruebas estadísticas (Shapiro-Wilk, Mann-Whitney $U$, Kruskal-Wallis) y generación de figuras.
* `resultados_simulacion_mac.csv`: Datos crudos de las $90$ ejecuciones independientes.
* `tabla_resumen_mac.csv`: Métricas descriptivas de convergencia, dispersión y tiempo de CPU.
* `fig1_curvas_convergencia.png` / `fig2_boxplot_episodios.png`: Visualizaciones de resultados en $300\text{ DPI}$.

## Requisitos
* Python 3.11+
* `numpy`, `scipy`, `pandas`, `matplotlib`