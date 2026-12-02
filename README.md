# Análisis de clientes ConnectaTel

# 🎯 Objetivo del proyecto

Construir un perfil estadístico de los clientes de ConnectaTel a partir de su información y su uso real de llamadas y mensajes (datos registrados hasta 2024). El análisis busca:

- Identificar qué segmentos de clientes tienen mayor o menor uso.
- Detectar usuarios con valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro.
- Entender cómo varía el uso según la edad y el tipo de plan.
- Proponer ideas para mejorar la oferta de planes y la satisfacción del cliente.

## 📂 Datasets utilizados

| `plans.csv` | Planes actuales: precio mensual, minutos, mensajes y GB incluidos, y costo por extra. Solo tiene 2 filas (Basico y Premium). |
| `users_latam.csv` | 4000 clientes: nombre, edad, ciudad, fecha de registro, plan y fecha de baja (`churn_date`). |
| `usage.csv` | 40,000 registros de uso: tipo (`call` o `text`), fecha, duración de llamadas y longitud de mensajes. |

## 🧭 Etapas del análisis

1. **Carga y exploración inicial:** lectura de los tres datasets, '.head()', '.shape' e '.info()'.
2. **Valores nulos:** conteo y proporción por columna. Los nulos de 'duration' y 'length' dependen de 'type' (la duración aplica a llamadas y la longitud a mensajes), y los de 'churn_date' indican clientes activos, por lo que se conservaron.
3. **Valores centinela:** se reemplazó '-999' en 'age' por la mediana de las edades válidas, y '?' en 'city' por nulo.
4. **Fechas:** conversión a tipo fecha con 'errors=coerce' y corrección de 40 registros con año 2026 (imposible), marcados como nulos.
5. **Perfil de usuario:** agregación de 'usage' por usuario (cantidad de mensajes, llamadas y minutos) y unión con 'users' en la tabla 'user_profile'.
6. **Análisis descriptivo:** resumen estadístico, distribución por plan e histogramas con 'hue='plan'.
7. **Valores atípicos:** boxplots y método IQR. Se mantuvieron los outliers por ser usos intensivos plausibles.
8. **Segmentación:** 'grupo_uso' (Bajo uso, Uso medio, Alto uso) y 'grupo_edad' (Joven, Adulto, Adulto Mayor), con sus gráficas.
9. **Insight ejecutivo:** conclusiones y recomendaciones para el negocio.

## ▶️ Cómo ejecutar el notebook

*Jupyter local*

1. Clona o descarga este repositorio.
2. Instala las dependencias (ver abajo).
3. Coloca los tres CSV en una carpeta y ajusta las rutas de lectura si es necesario.
4. Abre 'S7 Version-Estudiante-Project-ConnectaTel - Aldo Nieves.ipynb' y ejecuta todas las celdas en orden.


## 🔁 Guía breve de reproducción

1. Ejecuta las celdas **de arriba hacia abajo y una sola vez**. Varias celdas dependen de las anteriores 
2. Si reinicias el kernel, vuelve a ejecutar todo desde la primera celda.
3. Verifica que 'user_profile' tenga una fila por usuario y que existan las columnas 'grupo_uso' y 'grupo_edad'.

**Dependencias:** Python 3, `pandas`, `numpy`, `seaborn` y `matplotlib`.

```bash
pip install pandas numpy seaborn matplotlib
```

## 📌 Principales hallazgos

- Problemas de calidad en 'age', 'city' y 'reg_date', corregidos durante la limpieza.
- La mayoría de los usuarios tiene uso medio, y una minoría pequeña tiene uso alto.
- El uso es muy parecido entre los planes Básico y Premium.
- Se recomienda revisar la diferencia real entre planes y evaluar opciones para usuarios de uso alto y bajo.

## 👤 Autor

Aldo Nieves Jiménez — [AldoSnow777](https://github.com/AldoSnow777)
