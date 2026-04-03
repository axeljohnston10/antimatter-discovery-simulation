# antimatter-discovery-simulation
Simulación estadística de creación de pares y análisis de significancia 5-Sigma

# ⚛️ Simulación de Detección de Antimateria y Análisis 5-Sigma

Este proyecto combina **Física Moderna**, **Simulación Monte Carlo** y **Análisis de Datos** para modelar la creación de pares electrón-positrón ($e^-e^+$) en un colisionador de partículas.

## 🚀 Contexto Físico
Basado en la relación energía-momento de Einstein:
$$E^2 = p^2c^2 + m^2c^4$$
El modelo identifica el umbral de energía de **1.022 MeV** necesario para la producción de antimateria, simulando la interacción fotón-materia.

## 🛠️ Herramientas Utilizadas
* **Python:** Generación de datos estocásticos (NumPy) y optimización no lineal (SciPy `curve_fit`).
* **Pandas:** Procesamiento y estructuración de datasets para BI.
* **Tableau:** Dashboard interactivo para análisis de significancia estadística.

## 📈 Resultados Clave
1. **Extracción de Señal:** Separación exitosa de la señal gaussiana frente al ruido de fondo exponencial.
2. **Cálculo de Sección Eficaz ($\sigma$):** Medición de la probabilidad de interacción a partir de los datos ajustados.
3. **Umbral de Descubrimiento:** Visualización del tiempo necesario para alcanzar el estándar científico de **5-Sigma** según la potencia del haz.
