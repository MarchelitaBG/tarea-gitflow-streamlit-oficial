# 🐧 Dashboard Penguins con Streamlit y GitFlow

![Python](https://img.shields.io/badge/Python-3.9-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.50-red)
![Pytest](https://img.shields.io/badge/Pytest-15%20passed-green)
![GitFlow](https://img.shields.io/badge/GitFlow-Herramienta%20git--flow-orange)
![Release](https://img.shields.io/badge/Release-v1.0.0-purple)

---

## 📌 Descripción

**Dashboard Penguins con Streamlit y GitFlow** es una aplicación web desarrollada en Python para el análisis visual del dataset `penguins.csv`.

El proyecto permite validar, cargar, visualizar y analizar información del conjunto de datos **Palmer Penguins**, aplicando una estrategia formal de control de versiones basada en **GitFlow**, utilizando la herramienta real:

```bash
git flow
```

La solución incorpora:

- Validaciones de archivo CSV.
- Carga controlada de datos.
- Dashboard interactivo.
- Visualización tabular.
- Filtros por especie e isla.
- Estadísticas descriptivas.
- Pruebas automatizadas con Pytest.
- Versionamiento con ramas `main`, `develop`, `feature/*`, `release/*`.
- Liberación de versión mediante `git flow release`.
- Tag `v1.0.0`.

---

## 🎯 Objetivo General

Desarrollar una aplicación web con **Streamlit** para el análisis visual del dataset `penguins.csv`, aplicando la metodología **GitFlow mediante la herramienta `git flow`**, durante el ciclo de desarrollo, integración, pruebas y liberación de la versión estable.

---

## ✅ Objetivos Específicos

- Implementar funciones de validación para archivos CSV.
- Construir una aplicación principal en Streamlit.
- Visualizar datos mediante gráficos interactivos.
- Incorporar visualización tabular del dataset.
- Agregar filtros dinámicos por especie e isla.
- Crear pruebas unitarias con Pytest.
- Gestionar el desarrollo mediante la herramienta `git flow`.
- Crear funcionalidades mediante `git flow feature start`.
- Integrar funcionalidades mediante `git flow feature finish`.
- Preparar una versión estable mediante `git flow release start`.
- Finalizar la liberación mediante `git flow release finish`.
- Publicar el repositorio en GitHub con ramas y tags.

---

## 🧰 Tecnologías Utilizadas

| Tecnología | Versión / Referencia | Uso dentro del proyecto |
|---|---:|---|
| Python | 3.9 | Lenguaje principal |
| Streamlit | 1.50 | Framework web para el dashboard |
| Pandas | 2.x | Lectura y procesamiento de datos |
| Plotly | 5.x | Gráficos interactivos |
| Pytest | 8.4 | Pruebas unitarias |
| Git | 2.52 | Control de versiones |
| git-flow | AVH Edition | Herramienta para aplicar GitFlow |
| GitHub | Cloud | Repositorio remoto |
| AlmaLinux | 9.7 | Máquina virtual de desarrollo |

---

## 🏗️ Arquitectura del Sistema

```text
Usuario
   │
   ▼
Navegador Web
   │
   ▼
app.py
   │
   ├── dashboard.py
   ├── tabla_datos.py
   ├── carga_datos.py
   └── validaciones.py
           │
           ▼
      data/penguins.csv
```

La arquitectura es modular. Cada archivo tiene una responsabilidad específica, facilitando el mantenimiento, las pruebas, la documentación y la trazabilidad del proyecto.

---

## 📂 Estructura del Proyecto

```text
tarea-gitflow-streamlit-oficial/
├── app.py
├── README.md
├── informe.md
├── requirements.txt
├── data/
│   └── penguins.csv
├── src/
│   ├── __init__.py
│   ├── validaciones.py
│   ├── carga_datos.py
│   ├── dashboard.py
│   └── tabla_datos.py
├── tests/
│   ├── __init__.py
│   └── test_validaciones.py
└── docs/
    └── capturas/
```

| Carpeta / Archivo | Descripción |
|---|---|
| `app.py` | Aplicación principal de Streamlit |
| `data/penguins.csv` | Dataset utilizado para el análisis |
| `src/validaciones.py` | Funciones de validación |
| `src/carga_datos.py` | Carga validada del CSV |
| `src/dashboard.py` | Métricas y gráficos interactivos |
| `src/tabla_datos.py` | Visualización tabular |
| `tests/test_validaciones.py` | Pruebas unitarias con Pytest |
| `requirements.txt` | Dependencias del proyecto |
| `docs/capturas/` | Evidencias visuales |

---

## 🌳 GitFlow aplicado con herramienta `git flow`

El proyecto fue desarrollado utilizando **GitFlow mediante la herramienta real `git flow`**, no solamente mediante ramas creadas manualmente.

### Inicialización de GitFlow

```bash
git flow init
```

Durante la inicialización se configuraron las ramas y prefijos:

```text
Production branch: main
Development branch: develop
Feature prefix: feature/
Release prefix: release/
Hotfix prefix: hotfix/
Support prefix: support/
Version tag prefix: v
```

---

## 🔀 Flujo de ramas utilizado

```text
main
 │
 └── develop
       ├── feature/validaciones
       ├── feature/carga-datos
       ├── feature/tabla-datos
       ├── feature/dashboard
       ├── feature/app-streamlit
       ├── feature/pruebas-pytest
       ├── feature/filtros-dashboard
       └── feature/documentacion
              │
              ▼
        release/1.0.0
              │
              ▼
        main + tag v1.0.0
```

---

## 🧩 Funcionalidades desarrolladas con `git flow feature`

Cada funcionalidad fue creada usando:

```bash
git flow feature start NOMBRE_FEATURE
```

y cerrada con:

```bash
git flow feature finish NOMBRE_FEATURE
```

| Feature | Comando de inicio | Propósito |
|---|---|---|
| `validaciones` | `git flow feature start validaciones` | Funciones de validación del archivo CSV |
| `carga-datos` | `git flow feature start carga-datos` | Carga validada del dataset |
| `tabla-datos` | `git flow feature start tabla-datos` | Visualización tabular |
| `dashboard` | `git flow feature start dashboard` | Métricas y gráficos |
| `app-streamlit` | `git flow feature start app-streamlit` | Aplicación principal |
| `pruebas-pytest` | `git flow feature start pruebas-pytest` | Pruebas automatizadas |
| `filtros-dashboard` | `git flow feature start filtros-dashboard` | Filtros y estadísticas |
| `documentacion` | `git flow feature start documentacion` | README e informe técnico |

---

## 🏷️ Release y versión estable

La versión estable fue preparada mediante la herramienta `git flow`.

Crear release:

```bash
git flow release start 1.0.0
```

Finalizar release:

```bash
git flow release finish 1.0.0
```

La finalización del release integra los cambios en:

```text
main
develop
```

y genera el tag:

```text
v1.0.0
```

---

## ⚙️ Instalación

Clonar el repositorio:

```bash
git clone https://github.com/cefer181/tarea-gitflow-streamlit-oficial.git
cd tarea-gitflow-streamlit-oficial
```

Crear y activar entorno virtual:

```bash
python3 -m venv venv
source venv/bin/activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

---

## 🚀 Ejecución

```bash
streamlit run app.py --server.address 0.0.0.0 --server.port 8503
```

Abrir en el navegador:

```text
http://IP_SERVIDOR:8503
```

---

## 📊 Funcionalidades

### Dashboard principal

Incluye indicadores generales:

- Total de registros.
- Total de especies.
- Total de islas.
- Masa corporal promedio.

### Gráficos interactivos

- Cantidad de pingüinos por especie.
- Distribución de masa corporal por especie.
- Relación entre longitud y profundidad del pico.

### Visualización tabular

Permite revisar directamente los registros cargados desde `penguins.csv`.

### Filtros

Permite filtrar por:

- Especie.
- Isla.

### Estadísticas descriptivas

Presenta valores como:

- Conteo.
- Promedio.
- Desviación estándar.
- Mínimo.
- Máximo.
- Percentiles.

---

## 🧪 Pruebas Automatizadas

Ejecutar:

```bash
pytest -v
```

Resultado esperado:

```text
15 passed
```

Las pruebas validan:

- Extensión `.csv`.
- Extensión `.CSV` en mayúsculas.
- Extensión incorrecta `.xlsx`.
- Extensión incorrecta `.txt`.
- Existencia del archivo.
- Archivo no vacío.
- Columnas requeridas.
- DataFrame no vacío.
- Carga correcta del CSV.
- Retorno de un `DataFrame`.
- Número correcto de columnas.
- Excepciones controladas.

---

## 📌 Comandos GitFlow utilizados

```bash
git flow init

git flow feature start validaciones
git flow feature finish validaciones

git flow feature start carga-datos
git flow feature finish carga-datos

git flow feature start tabla-datos
git flow feature finish tabla-datos

git flow feature start dashboard
git flow feature finish dashboard

git flow feature start app-streamlit
git flow feature finish app-streamlit

git flow feature start pruebas-pytest
git flow feature finish pruebas-pytest

git flow feature start filtros-dashboard
git flow feature finish filtros-dashboard

git flow feature start documentacion
git flow feature finish documentacion

git flow release start 1.0.0
git flow release finish 1.0.0
```

---

## 📸 Evidencias

Las capturas del proyecto se encuentran en:

```text
docs/capturas/
```

Se recomienda incluir evidencias de:

- Inicialización con `git flow init`.
- Creación de features con `git flow feature start`.
- Cierre de features con `git flow feature finish`.
- Release con `git flow release start`.
- Finalización con `git flow release finish`.
- Dashboard principal.
- Visualización tabular.
- Estadísticas descriptivas.
- Ejecución de Pytest.
- Ramas en GitHub.
- Tag `v1.0.0`.

---

## 📚 Documentación adicional

Se recomienda revisar también:

```text
informe.md
docs/README_Premium.docx
docs/README_Premium.pdf
```

---

## 👥 Autores

| Integrante | Rol |
|---|---|
| Marcela Baldeón | Revisión funcional, validación y apoyo documental |
| César Jácome | Desarrollo, GitFlow, pruebas y documentación técnica |

---

## ✅ Conclusión

El proyecto permitió aplicar la metodología **GitFlow utilizando la herramienta real `git flow`**, incorporando buenas prácticas de modularidad, pruebas automatizadas, versionamiento, documentación técnica y liberación formal mediante release y tag de versión.

