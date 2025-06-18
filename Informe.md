# 🎓 Homologación de Carreras Universitarias – UTPL

Este proyecto forma parte de un reto universitario para apoyar a la Universidad Técnica Particular de Loja (UTPL) en su estrategia de atracción y homologación de estudiantes provenientes de otras instituciones de educación superior.

---

## 📌 Descripción del Proyecto

El objetivo es construir una herramienta de inteligencia de negocios que permita **visualizar qué carreras ofrecidas por universidades del Ecuador son similares a las que ofrece la UTPL**, incluso cuando los nombres no coincidan exactamente. 

Se utiliza emparejamiento semántico (fuzzy matching) y visualización con Power BI para asistir en la toma de decisiones académicas.

---

## 🎯 Objetivos

- Identificar carreras similares entre universidades usando técnicas de análisis de texto.
- Permitir la exploración por:
  - Nombre de carrera
  - Campo amplio
  - Modalidad
  - Nivel de formación
  - Provincia de origen
- Visualizar resultados mediante un dashboard interactivo en Power BI.

---

## ⚙️ Tecnologías Utilizadas

| Herramienta         | Descripción                                      |
|---------------------|--------------------------------------------------|
| Python              | Limpieza de datos y lógica de emparejamiento     |
| `pandas`            | Manipulación de datos                            |
| `fuzzywuzzy`        | Comparación semántica de cadenas                 |
| `openpyxl`          | Lectura/escritura de archivos Excel              |
| Power BI            | Dashboard y visualización de datos               |

---

## 🧹 Limpieza y Preprocesamiento de Datos

- Conversión de texto a mayúsculas
- Eliminación de espacios y tildes innecesarios
- Unificación de modalidades:
  - `"A DISTANCIA"` y `"DISTANCIA"` → `"DISTANCIA"`
  - `"PRESENCIAL/VIRTUAL"` → `"HIBRIDA"`
- Eliminación de duplicados y valores nulos en campos clave

Archivo resultante: `oferta_academica_limpio_completo.xlsx`

---

## 🔍 Emparejamiento Semántico (Fuzzy Matching)

Se comparan carreras de otras universidades con las de la UTPL utilizando:

- Campo común: `CAMPO_AMPLIO`
- Algoritmo: `fuzz.token_set_ratio` (de FuzzyWuzzy)
- Resultado: carrera UTPL más similar + score de similitud

Resultado generado: `emparejamientoutpl.xlsx`

---

## 📊 Visualización con Power BI

El dashboard incluye:

- **Panel de filtros**: Universidad, Modalidad, Provincia, Similitud
- **Gráfico de barras**: Carreras UTPL más emparejadas
- **Gráfico de dispersión**: Score de similitud por carrera
- **Tabla de detalles**: Emparejamientos con ID, origen, similitud, etc.
- Estilo visual institucional (colores UTPL)

---

## 🖼️ Capturas de Pantalla

> *(Puedes insertar imágenes aquí con la sintaxis Markdown)*

```markdown
![Panel de Filtros](images/filtros.png)
![Gráfico de Carreras](images/carreras_barras.png)
![Gráfico de Similitud](images/score_similitud.png)
