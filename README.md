⚙️ Arquitectura del Proyecto
 # SaludDigital_2026

## Descripción
Proyecto de análisis de datos para el Centro Médico Bienestar 2026, utilizando Python y MongoDB para generar, limpiar, almacenar y visualizar información de pacientes.

## Objetivo
Desarrollar un proceso de Big Data que permita gestionar información de pacientes y obtener reportes para apoyar la toma de decisiones.

## Herramientas utilizadas
- Python
- Visual Studio Code
- MongoDB
- Pandas y NumPy
- Matplotlib
- Jenkins
- GitHub

## Estructura del proyecto

```text
SaludDigital_2026/
│
├── data/
│   ├── base.csv
│   └── pacientes.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribución_por_sexo.png
│   ├── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   ├── job_jenkins1.png
│   ├── job_jenkins2.png
│   ├── job_jenkins3.png
│   ├── job_jenkins4.png
│   └── job_jenkins5.png
│
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
│
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Turismo.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
└── README.md
```

## Desarrollo del proyecto

### Fase 1. Creación de carpetas
Se crean las carpetas del proyecto utilizando Python, `os` y `pathlib`.

### Fase 2. Creación de la estructura
Se genera el archivo `base.csv` con los campos necesarios para registrar pacientes.

### Fase 3. Generación de datos
Se generan 100 000 registros simulados de pacientes en el archivo `pacientes.csv`, incluyendo algunos datos vacíos y duplicados.

### Fase 4. Proceso ETL
Se limpian los datos, se eliminan duplicados, se completan valores faltantes y se validan los tipos de datos. El resultado se guarda en `pacientes_clean.csv`.

### Fase 5. Almacenamiento en MongoDB Atlas
Se crea la base de datos `SaludDigital_2026` y la colección `pacientes`. Luego se insertan los registros limpios.

### Fase 6. Generación de reportes
Se utiliza Pandas y Matplotlib para generar:

- Gráfico de pacientes atendidos por servicio.
- Gráfico de distribución por sexo.
- Histograma de edades.
- Reporte del promedio de montos por distrito.

## Jenkins
Se configura un trabajo en Jenkins para ejecutar y comprobar el entorno del proyecto.

## Resultados esperados
- Datos de pacientes generados y almacenados en archivos CSV.
- Información limpia y organizada.
- Registros almacenados en MongoDB.
- Tres reportes gráficos.
- Ejecución comprobada mediante Jenkins.

## Conclusión
El proyecto permite organizar y analizar información de pacientes mediante herramientas de Big Data, facilitando la consulta de datos y la generación de reportes para el centro médico.


## 👨‍🏫 Autor
```bash
Proyecto desarrollado aplicando conceptos de Big Data, Vs Code, Python, MongoDB y Jenkins.
 Ivan Campos Acevedo
 
Fecha: 14.12.2026
```
