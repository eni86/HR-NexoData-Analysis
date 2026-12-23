# HR Analytics Dashboard — NexoData Solutions (Power BI)

[English](#english) | [Español](#español)

---

## English

Capstone data analytics project (**ClikaTech**) focused on evaluating equal opportunity, employee turnover, and time spent without an assigned project (*bench*) at a fictional regional firm (**NexoData Solutions**).

### Project Files
- **Power BI Dashboard:** `NexoData_HR_Analytics.pbix` *(replace with your exact filename)*
- **Technical Report (PDF):** `Descripcion_del_preceso_analisis.pdf` *(replace with your exact filename)*

### Data Source & Context
The dataset is inspired by a generic employee dataset from [Kaggle](https://www.kaggle.com/datasets/tawfikelmetwally/employee-dataset), modified to simulate realistic regional HR records for Latin America with intentional source inconsistencies for cleaning practice. After deduplication, the final dataset contains **4,653 unique employee records** (down from 4,668 raw rows).

### Data Cleaning & Modeling
- **Power Query (M):** Split full names into first and last name, corrected malformed dates, normalized city names (e.g., consolidating *Ciudad de México* variants into `CDMX` and mapping `CABA` to `Buenos Aires`), removed duplicates, and calculated employee age dynamically.
- **Data Quality Notes:** Flagged **73 employees** missing an email address and excluded the raw `DNI` column from `dim_empleado` after detecting duplicate records that differed only in that field.
- **Dimensional Modeling (Star Schema):**
  - `fact_empleados` — employee tenure, `EverBenched`, `ExperienceInCurrentDomain`, `LeaveOrNot`, and hire date.
  - `dim_empleado` — demographics, education level, dynamically calculated age, and sorted age bracket (`Franja Etaria`).
  - `dim_ubicacion` — country and index (`Ciudad` hidden in the model view due to 1:1 country-city mapping).
  - `dim_calendario` — date table generated dynamically in **DAX**.

### Key Findings
- **High, targeted turnover:** **34.39%** overall turnover rate, peaking among employees with a master's degree (**48%**, per the technical report and `.pbix`) and in the **22–25** age bracket (**40.5%**).
- **Gender parity:** parity index of **0.69** (lower share of women than men), with distinct turnover and bench dynamics across genders.
- **Young age structure:** age-replacement index of **2.32** (predominance of employees under 31). Overall, **10.27%** of the workforce has been on the bench at least once, peaking in the **31–35** bracket (**11.1%**).

### Dashboard Preview
![Demographic Study](Employees1.jpg)
![Gender Analysis](Employees2.jpg)
![Age analysis](Employees3.jpg)

### Tech Stack
- Power BI
- Power Query (M)
- DAX
- Dimensional Modeling (Star Schema)

---

## Español

Proyecto final de analítica de datos (**ClikaTech**) orientado a evaluar la igualdad de oportunidades, la rotación de personal y la permanencia sin proyecto asignado (*banca*) en una firma regional ficticia (**NexoData Solutions**).

### Archivos del proyecto
- **Tablero Power BI:** `NexoData_HR_Analytics.pbix` *(reemplazar por tu nombre exacto)*
- **Informe técnico (PDF):** `Descripcion_del_preceso_analisis.pdf` *(reemplazar por tu nombre exacto)*

### Origen de los datos y contexto
Los datos están inspirados en un dataset público de empleados de [Kaggle](https://www.kaggle.com/datasets/tawfikelmetwally/employee-dataset), modificado para simular registros de RR. HH. en Latinoamérica con inconsistencias de origen introducidas para practicar limpieza. Tras eliminar duplicados, la base final cuenta con **4.653 empleados únicos** (a partir de 4.668 registros iniciales).

### Limpieza y modelado de datos
- **Power Query (M):** Separación de nombre y apellido, corrección de fechas con errores, normalización de ciudades (unificación de variantes de *Ciudad de México* en `CDMX` y sustitución de `CABA` por `Buenos Aires`), eliminación de duplicados y cálculo dinámico de la edad.
- **Auditoría de calidad:** Se detectaron **73 empleados** sin correo electrónico asignado y se excluyó la columna `DNI` de `dim_empleado` tras encontrar registros duplicados que solo diferían en ese campo.
- **Modelado dimensional (Esquema en estrella):**
  - `fact_empleados` — antigüedad, `EverBenched`, experiencia en el área actual, `LeaveOrNot` y fecha de ingreso.
  - `dim_empleado` — datos demográficos, nivel educativo, edad calculada dinámicamente y franja etaria ordenada.
  - `dim_ubicacion` — país e índice (`Ciudad` oculta en la vista de modelo al existir una sola ciudad por país).
  - `dim_calendario` — tabla calendario generada dinámicamente en **DAX**.

### Hallazgos clave
- **Rotación alta y focalizada:** tasa general del **34,39%**, con mayor incidencia en perfiles con maestría (**48%**, según el informe técnico y el `.pbix`) y en la franja etaria de **22–25 años** (**40,5%**).
- **Paridad de género:** índice de paridad de **0,69** (menor proporción de mujeres respecto a varones), con dinámicas diferenciadas de rotación y banca.
- **Estructura etaria joven:** índice de relevo etario de **2,32** (predominio de menores de 31 años). El **10,27%** del plantel estuvo alguna vez en banca, con un pico en el tramo **31–35 años** (**11,1%**).

### Vista previa del tablero
![Estudio demográfico](Employees1.jpg)
![Estudio por Género](Employees2.jpg)
![Estudio por franja etaria](Employees3.jpg)

### Stack
- Power BI
- Power Query (M)
- DAX
- Modelado Dimensional (Star Schema)

---

### Author / Autora
**Jenifer García-Montejo Barneche** — [Portfolio](https://lilith86.pythonanywhere.com) · [GitHub](https://github.com/eni86)
