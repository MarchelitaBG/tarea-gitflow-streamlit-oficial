# 📄 Informe Técnico Profesional  
# Dashboard Penguins con Streamlit y GitFlow

![Python](https://img.shields.io/badge/Python-3.9-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.50-red)
![Pytest](https://img.shields.io/badge/Pytest-15%20passed-green)
![GitFlow](https://img.shields.io/badge/GitFlow-Herramienta%20git--flow-orange)
![Release](https://img.shields.io/badge/Release-v1.0.0-purple)

---

## Portada

| Campo | Información |
|---|---|
| **Proyecto** | Dashboard Penguins con Streamlit y GitFlow |
| **Tipo de documento** | Informe técnico de instalación, desarrollo, pruebas y versionamiento |
| **Dataset** | `penguins.csv` |
| **Metodología aplicada** | GitFlow |
| **Herramienta utilizada** | `git-flow` AVH Edition |
| **Sistema operativo** | AlmaLinux 9.7 |
| **Integrantes** | Marcela Baldeón / César Jácome |
| **Versión objetivo** | `v1.0.0` |
| **Fecha** | Julio 2026 |

---

## Control del Documento

| Versión | Fecha | Descripción | Responsable |
|---|---|---|---|
| 1.0 | Julio 2026 | Elaboración del informe técnico profesional en formato Markdown | César Jácome |

---

## Índice General

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)  
2. [Objetivos](#2-objetivos)  
3. [Alcance del Proyecto](#3-alcance-del-proyecto)  
4. [Herramientas y Tecnologías Utilizadas](#4-herramientas-y-tecnologías-utilizadas)  
5. [Arquitectura del Sistema](#5-arquitectura-del-sistema)  
6. [Instalación de GitFlow](#6-instalación-de-gitflow)  
7. [Creación del Proyecto Limpio](#7-creación-del-proyecto-limpio)  
8. [Inicialización de Git y GitFlow](#8-inicialización-de-git-y-gitflow)  
9. [Estructura Inicial del Proyecto](#9-estructura-inicial-del-proyecto)  
10. [Desarrollo por Funcionalidades con GitFlow](#10-desarrollo-por-funcionalidades-con-gitflow)  
11. [Ejecución de Pruebas Automatizadas](#11-ejecución-de-pruebas-automatizadas)  
12. [Ejecución de la Aplicación Streamlit](#12-ejecución-de-la-aplicación-streamlit)  
13. [Release y Tag de Versión](#13-release-y-tag-de-versión)  
14. [Publicación en GitHub](#14-publicación-en-github)  
15. [Conclusiones Técnicas](#15-conclusiones-técnicas)  
16. [Recomendaciones](#16-recomendaciones)  
17. [Anexos](#17-anexos)  

---

## Índice de Figuras

| Figura | Descripción |
|---:|---|
| Figura 1 | Verificación de instalación de git-flow AVH Edition |
| Figura 2 | Commit inicial del repositorio base con archivo `.gitignore` |
| Figura 3 | Verificación de ramas `develop` y `main` |
| Figura 4 | Evidencia de la feature `carga-datos` |
| Figura 5 | Evidencia de la feature `tabla-datos` |
| Figura 6 | Historial luego de integrar `dashboard` |
| Figura 7 | Historial luego de integrar `app-streamlit` |
| Figura 8 | Ejecución de Pytest con 15 pruebas superadas |
| Figura 9 | Dashboard principal en Streamlit |
| Figura 10 | Gráficos interactivos del dashboard |
| Figura 11 | Visualización tabular del dataset |
| Figura 12 | Filtro dinámico por especie |
| Figura 13 | Filtro dinámico por isla |

---

## Índice de Tablas

| Tabla | Descripción |
|---:|---|
| Tabla 1 | Control del documento |
| Tabla 2 | Herramientas y tecnologías utilizadas |
| Tabla 3 | Estructura del proyecto |
| Tabla 4 | Funcionalidades desarrolladas con GitFlow |
| Tabla 5 | Pruebas automatizadas implementadas |
| Tabla 6 | Comandos principales de GitFlow |

---

# 1. Resumen Ejecutivo

El presente informe técnico documenta el proceso completo de instalación, configuración, desarrollo, pruebas y versionamiento de una aplicación web denominada **Dashboard Penguins con Streamlit y GitFlow**.

La aplicación permite analizar visualmente el archivo `penguins.csv` mediante una interfaz web desarrollada con **Streamlit**, incorporando validación de datos, carga controlada del dataset, visualización tabular, dashboard interactivo, filtros dinámicos, estadísticas descriptivas y pruebas automatizadas con **Pytest**.

A diferencia de una simulación manual de ramas, el proyecto fue desarrollado aplicando **GitFlow mediante la herramienta real `git-flow`**, utilizando comandos formales como:

```bash
git flow init
git flow feature start
git flow feature finish
git flow release start
git flow release finish
```

Este informe también incluye evidencias visuales del procedimiento, capturas de ejecución y referencias a las figuras incorporadas en el documento.

---

# 2. Objetivos

## 2.1 Objetivo General

Desarrollar una aplicación web con **Streamlit** para el análisis visual del dataset `penguins.csv`, aplicando la metodología **GitFlow mediante la herramienta `git-flow`** durante el ciclo de desarrollo, integración, pruebas, documentación y liberación de una versión estable.

## 2.2 Objetivos Específicos

- Instalar y verificar la herramienta `git-flow` en AlmaLinux.
- Crear un proyecto limpio versionado con Git.
- Configurar las ramas base `main` y `develop`.
- Inicializar GitFlow mediante `git flow init`.
- Desarrollar funcionalidades independientes mediante ramas `feature/*`.
- Integrar cada funcionalidad mediante `git flow feature finish`.
- Implementar una aplicación modular con Streamlit.
- Validar la carga del archivo `penguins.csv`.
- Incorporar dashboard, gráficos, tabla, filtros y estadísticas.
- Ejecutar pruebas automatizadas con Pytest.
- Preparar una versión estable mediante `release/1.0.0`.
- Generar el tag `v1.0.0`.
- Documentar el proceso con evidencias y capturas.

---

# 3. Alcance del Proyecto

El alcance del proyecto comprende:

- Instalación de herramientas necesarias en AlmaLinux.
- Configuración del repositorio local.
- Aplicación de GitFlow usando la herramienta `git-flow`.
- Desarrollo de una aplicación Streamlit funcional.
- Inclusión del dataset `penguins.csv`.
- Implementación de pruebas automatizadas.
- Elaboración de README e informe técnico.
- Preparación de release y tag.
- Publicación en GitHub.

No se utilizó rama `hotfix`, debido a que el trabajo académico no contempla correcciones de emergencia sobre producción.

---

# 4. Herramientas y Tecnologías Utilizadas

**Tabla 2. Herramientas y tecnologías utilizadas**

| Tecnología | Versión / Referencia | Uso dentro del proyecto |
|---|---:|---|
| AlmaLinux | 9.7 | Sistema operativo base |
| Python | 3.9 | Lenguaje principal |
| Streamlit | 1.50 | Framework web para el dashboard |
| Pandas | 2.x | Lectura y procesamiento de datos |
| Plotly | 5.x | Gráficos interactivos |
| Pytest | 8.4 | Pruebas automatizadas |
| Git | 2.52 | Control de versiones |
| git-flow | AVH Edition | Implementación real de GitFlow |
| GitHub | Cloud | Repositorio remoto |

---

# 5. Arquitectura del Sistema

La solución utiliza una arquitectura modular, donde cada archivo tiene una responsabilidad específica.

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

Esta separación facilita el mantenimiento del código, las pruebas unitarias y la trazabilidad de cambios por funcionalidad.

---

# 6. Instalación de GitFlow

## 6.1 Instalación de dependencias

Primero se instalaron las herramientas necesarias para trabajar con Git y compilar la herramienta `git-flow`.

```bash
cd /opt
dnf install git make util-linux -y
```

## 6.2 Descarga e instalación de git-flow AVH Edition

Luego se descargó el repositorio oficial de `gitflow-avh` y se realizó la instalación.

```bash
cd /opt
rm -rf gitflow-avh
git clone https://github.com/petervanderdoes/gitflow-avh.git
cd gitflow-avh
make install
```

## 6.3 Verificación de instalación

Para confirmar la instalación se ejecutó:

```bash
git flow version
```

El resultado evidenció que la herramienta quedó instalada correctamente.


![Figura 1. Verificación de instalación de git-flow AVH Edition.](docs/capturas/figura_01_verificacion_git_flow_version.png)

**Figura 1. Verificación de instalación de git-flow AVH Edition.**


---

# 7. Creación del Proyecto Limpio

## 7.1 Creación de carpeta de trabajo

Se creó un proyecto limpio en `/opt` para evitar mezclar archivos anteriores.

```bash
cd /opt
rm -rf tarea-gitflow-streamlit-oficial
mkdir tarea-gitflow-streamlit-oficial
cd tarea-gitflow-streamlit-oficial
```

## 7.2 Inicialización del repositorio Git

```bash
git init
```

## 7.3 Configuración de usuario Git

```bash
git config user.name "Cesar Jacome"
git config user.email "TU_CORREO_GITHUB"
```

## 7.4 Creación del archivo `.gitignore`

```bash
cat > .gitignore << 'EOF'
venv/
__pycache__/
*.pyc
.pytest_cache/
.streamlit/
.DS_Store
EOF
```

## 7.5 Commit base del repositorio

```bash
git add .gitignore
git commit -m "chore: inicializar repositorio base"
```


![Figura 2. Commit inicial del repositorio base con archivo .gitignore.](docs/capturas/figura_02_commit_inicial_gitignore.png)

**Figura 2. Commit inicial del repositorio base con archivo .gitignore.**


---

# 8. Inicialización de Git y GitFlow

## 8.1 Cambio de rama `master` a `main`

Como Git puede iniciar el repositorio con la rama `master`, se renombró a `main`.

```bash
git branch -M main
```

## 8.2 Inicialización de GitFlow

Se inicializó GitFlow con:

```bash
git flow init
```

Durante la configuración se utilizaron los siguientes valores:

```text
Branch name for production releases: main
Branch name for next release development: develop
Feature branches: feature/
Bugfix branches: bugfix/
Release branches: release/
Hotfix branches: hotfix/
Support branches: support/
Version tag prefix: v
```

## 8.3 Verificación de ramas

Al finalizar la inicialización, el repositorio quedó con las ramas:

```text
develop
main
```


![Figura 3. Verificación de ramas develop y main luego de finalizar una feature.](docs/capturas/figura_03_ramas_develop_main.png)

**Figura 3. Verificación de ramas develop y main luego de finalizar una feature.**


---

# 9. Estructura Inicial del Proyecto

## 9.1 Creación de carpetas y archivos base

```bash
mkdir -p src tests docs/capturas data
touch app.py README.md informe.md requirements.txt
touch data/penguins.csv
touch src/__init__.py src/validaciones.py src/carga_datos.py
touch src/dashboard.py src/tabla_datos.py
touch tests/__init__.py tests/test_validaciones.py
```

## 9.2 Registro de estructura inicial en Git

```bash
git add .
git commit -m "chore: crear estructura inicial del proyecto Streamlit"
```

## 9.3 Estructura final del proyecto

**Tabla 3. Estructura del proyecto**

| Archivo / Carpeta | Descripción |
|---|---|
| `app.py` | Aplicación principal Streamlit |
| `data/penguins.csv` | Dataset utilizado |
| `src/validaciones.py` | Validaciones de archivo CSV |
| `src/carga_datos.py` | Carga validada de datos |
| `src/dashboard.py` | Métricas y gráficos |
| `src/tabla_datos.py` | Visualización tabular |
| `tests/test_validaciones.py` | Pruebas automatizadas |
| `README.md` | Documentación principal |
| `informe.md` | Informe técnico |
| `docs/capturas/` | Evidencias visuales |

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

---

# 10. Desarrollo por Funcionalidades con GitFlow

El desarrollo fue organizado por funcionalidades, utilizando el siguiente patrón:

```bash
git flow feature start NOMBRE_FEATURE
# desarrollo y commit de cambios
git flow feature finish NOMBRE_FEATURE
```

**Tabla 4. Funcionalidades desarrolladas con GitFlow**

| Feature | Propósito | Comando principal |
|---|---|---|
| `validaciones` | Validaciones CSV | `git flow feature start validaciones` |
| `carga-datos` | Carga validada del dataset | `git flow feature start carga-datos` |
| `tabla-datos` | Visualización tabular | `git flow feature start tabla-datos` |
| `dashboard` | Métricas y gráficos | `git flow feature start dashboard` |
| `app-streamlit` | Aplicación principal | `git flow feature start app-streamlit` |
| `pruebas-pytest` | Pruebas automatizadas | `git flow feature start pruebas-pytest` |
| `filtros-dashboard` | Filtros y estadísticas | `git flow feature start filtros-dashboard` |
| `documentacion` | README e informe técnico | `git flow feature start documentacion` |

## 10.1 Feature 1: Validaciones

```bash
git flow feature start validaciones
```

Se implementó el archivo:

```text
src/validaciones.py
```

Este módulo permite validar:

- Extensión `.csv`.
- Existencia del archivo.
- Archivo no vacío.
- Columnas requeridas.
- DataFrame con registros.

Commit utilizado:

```bash
git add src/validaciones.py
git commit -m "feat: agregar funciones de validacion para archivos CSV"
git flow feature finish validaciones
```

## 10.2 Feature 2: Carga de Datos

```bash
git flow feature start carga-datos
```

Se implementó el módulo:

```text
src/carga_datos.py
```

También se agregó el archivo:

```text
data/penguins.csv
```

El dataset contiene 40 registros y 7 columnas.

```bash
wc -l data/penguins.csv
```

Resultado esperado:

```text
41 data/penguins.csv
```


![Figura 4. Evidencia de la feature carga-datos y cierre con git flow feature finish.](docs/capturas/figura_04_feature_carga_datos.png)

**Figura 4. Evidencia de la feature carga-datos y cierre con git flow feature finish.**


## 10.3 Feature 3: Visualización Tabular

```bash
git flow feature start tabla-datos
```

Se implementó el archivo:

```text
src/tabla_datos.py
```

Este módulo permite mostrar los registros del dataset mediante `st.dataframe()`.

```bash
git add src/tabla_datos.py
git commit -m "feat: agregar visualizacion tabular de datos"
git flow feature finish tabla-datos
```


![Figura 5. Evidencia de la feature tabla-datos y cierre con git flow.](docs/capturas/figura_05_feature_tabla_datos.png)

**Figura 5. Evidencia de la feature tabla-datos y cierre con git flow.**


## 10.4 Feature 4: Dashboard Interactivo

```bash
git flow feature start dashboard
```

Se implementó el archivo:

```text
src/dashboard.py
```

El dashboard incluye:

- Total de registros.
- Total de especies.
- Total de islas.
- Masa corporal promedio.
- Gráfico de barras por especie.
- Gráfico de caja por masa corporal.
- Gráfico de dispersión entre variables del pico.

```bash
git add src/dashboard.py
git commit -m "feat: agregar dashboard interactivo con graficos"
git flow feature finish dashboard
```


![Figura 6. Historial del proyecto luego de integrar la feature dashboard.](docs/capturas/figura_06_feature_dashboard.png)

**Figura 6. Historial del proyecto luego de integrar la feature dashboard.**


## 10.5 Feature 5: Aplicación Principal Streamlit

```bash
git flow feature start app-streamlit
```

Se implementó el archivo principal:

```text
app.py
```

La aplicación incluye:

- Configuración de página.
- Título principal.
- Carga del dataset.
- Mensaje de validación correcta.
- Menú lateral de navegación.
- Integración del dashboard.
- Integración de la tabla de datos.

```bash
git add app.py
git commit -m "feat: crear aplicacion principal en Streamlit"
git flow feature finish app-streamlit
```


![Figura 7. Historial del proyecto luego de integrar la aplicación principal Streamlit.](docs/capturas/figura_07_feature_app_streamlit.png)

**Figura 7. Historial del proyecto luego de integrar la aplicación principal Streamlit.**


## 10.6 Feature 6: Pruebas Automatizadas con Pytest

```bash
git flow feature start pruebas-pytest
```

Se implementó el archivo:

```text
tests/test_validaciones.py
```

Las pruebas fueron diseñadas para validar reglas críticas de carga y estructura del dataset.

```bash
git add tests/test_validaciones.py
git commit -m "test: agregar pruebas automatizadas con pytest"
git flow feature finish pruebas-pytest
```


![Figura 8. Ejecución de Pytest con 15 pruebas superadas y cierre de la feature pruebas-pytest.](docs/capturas/figura_08_pytest_feature_pruebas.png)

**Figura 8. Ejecución de Pytest con 15 pruebas superadas y cierre de la feature pruebas-pytest.**


## 10.7 Feature 7: Filtros y Estadísticas Descriptivas

```bash
git flow feature start filtros-dashboard
```

Se actualizó `app.py` para incorporar:

- Filtro por especie.
- Filtro por isla.
- Vista de estadísticas descriptivas.
- Validación de registros filtrados.

```bash
git add app.py
git commit -m "feat: agregar filtros interactivos y estadisticas descriptivas"
git flow feature finish filtros-dashboard
```

## 10.8 Feature 8: Documentación

```bash
git flow feature start documentacion
```

Se actualizaron los archivos:

```text
README.md
informe.md
```

La documentación contiene el procedimiento técnico, los comandos utilizados, capturas, figuras, conclusiones y recomendaciones.

---

# 11. Ejecución de Pruebas Automatizadas

## 11.1 Preparación del entorno virtual

```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## 11.2 Ejecución de pruebas

```bash
pytest -v
```

**Tabla 5. Pruebas automatizadas implementadas**

| N.º | Prueba | Resultado esperado |
|---:|---|---|
| 1 | Extensión `.csv` correcta | Aprobado |
| 2 | Extensión `.CSV` en mayúsculas | Aprobado |
| 3 | Extensión `.xlsx` incorrecta | Aprobado |
| 4 | Extensión `.txt` incorrecta | Aprobado |
| 5 | Existencia del archivo | Aprobado |
| 6 | Archivo no vacío | Aprobado |
| 7 | Columnas requeridas | Aprobado |
| 8 | Columnas faltantes | Aprobado |
| 9 | DataFrame no vacío | Aprobado |
| 10 | DataFrame vacío | Aprobado |
| 11 | Carga correcta del CSV | Aprobado |
| 12 | Retorno de DataFrame | Aprobado |
| 13 | Número correcto de columnas | Aprobado |
| 14 | Archivo inexistente | Aprobado |
| 15 | Extensión incorrecta en carga | Aprobado |

Resultado esperado:

```text
15 passed
```

---

# 12. Ejecución de la Aplicación Streamlit

## 12.1 Comando de ejecución

```bash
streamlit run app.py --server.address 0.0.0.0 --server.port 8503
```

## 12.2 Acceso desde navegador

```text
http://IP_SERVIDOR:8503
```

En las evidencias se observa que la aplicación carga correctamente el dataset y presenta el dashboard principal.


![Figura 9. Dashboard principal ejecutado en Streamlit.](docs/capturas/figura_09_dashboard_principal.png)

**Figura 9. Dashboard principal ejecutado en Streamlit.**


El dashboard también muestra gráficos interactivos para analizar masa corporal y relación entre longitud y profundidad del pico.


![Figura 10. Gráficos interactivos de masa corporal y relación de variables.](docs/capturas/figura_10_graficos_dashboard.png)

**Figura 10. Gráficos interactivos de masa corporal y relación de variables.**


La aplicación permite visualizar los datos en formato tabular.


![Figura 11. Visualización tabular del dataset penguins.csv.](docs/capturas/figura_11_visualizacion_tabular.png)

**Figura 11. Visualización tabular del dataset penguins.csv.**


Finalmente, se incorporaron filtros dinámicos para analizar el dataset por especie e isla.


![Figura 12. Filtro dinámico por especie en la aplicación Streamlit.](docs/capturas/figura_12_filtro_especie.png)

**Figura 12. Filtro dinámico por especie en la aplicación Streamlit.**



![Figura 13. Filtro dinámico por isla en la aplicación Streamlit.](docs/capturas/figura_13_filtro_isla.png)

**Figura 13. Filtro dinámico por isla en la aplicación Streamlit.**


---

# 13. Release y Tag de Versión

## 13.1 Creación del release

Una vez finalizadas las features, se debe crear una rama de release:

```bash
git flow release start 1.0.0
```

## 13.2 Validaciones antes de finalizar release

Antes de cerrar el release se recomienda ejecutar:

```bash
pytest -v
git status
git log --oneline --decorate --graph --all
```

## 13.3 Finalización del release

```bash
git flow release finish 1.0.0
```

Durante este proceso, GitFlow integra la versión estable en:

```text
main
develop
```

y genera el tag:

```text
v1.0.0
```

## 13.4 Verificación del tag

```bash
git tag
```

Resultado esperado:

```text
v1.0.0
```

---

# 14. Publicación en GitHub

## 14.1 Configuración del repositorio remoto

```bash
git remote add origin https://github.com/cefer181/tarea-gitflow-streamlit-oficial.git
```

## 14.2 Subida de ramas principales

```bash
git push -u origin main
git push -u origin develop
```

## 14.3 Subida de tags

```bash
git push origin --tags
```

## 14.4 Verificación recomendada en GitHub

Se debe verificar que el repositorio contenga:

- Rama `main`.
- Rama `develop`.
- Archivo `README.md`.
- Archivo `informe.md`.
- Carpeta `data/` con `penguins.csv`.
- Carpeta `src/` con módulos Python.
- Carpeta `tests/` con pruebas.
- Carpeta `docs/capturas/` con evidencias.
- Tag `v1.0.0`.

---

# 15. Conclusiones Técnicas

1. El uso de la herramienta real `git-flow` permitió aplicar formalmente la metodología GitFlow, evitando que el flujo de ramas sea únicamente una simulación manual.

2. La separación del desarrollo en features independientes facilitó la organización del código, la trazabilidad de cambios y la integración controlada hacia la rama `develop`.

3. La aplicación de pruebas automatizadas con Pytest permitió validar las funciones críticas relacionadas con extensión de archivo, estructura del dataset, existencia de datos y carga correcta del CSV.

4. La arquitectura modular de la aplicación permitió separar validaciones, carga de datos, dashboard, tabla y aplicación principal, mejorando la mantenibilidad del proyecto.

5. La fase de release permite preparar una versión estable antes de integrarla en `main` y generar el tag `v1.0.0`, cumpliendo con el flujo formal de GitFlow.

---

# 16. Recomendaciones

- Mantener capturas de pantalla de los comandos `git flow init`, `git flow feature start`, `git flow feature finish`, `git flow release start` y `git flow release finish`.
- Ejecutar `pytest -v` antes de crear el release.
- No utilizar rama `hotfix` porque el alcance académico no lo requiere.
- Subir a GitHub las ramas `main`, `develop` y el tag `v1.0.0`.
- Verificar que las imágenes referenciadas en este informe existan dentro de `docs/capturas/`.
- Mantener el README y el informe técnico actualizados con la URL final del repositorio.

---

# 17. Anexos

## 17.1 Comandos principales de instalación

```bash
cd /opt
dnf install git make util-linux -y
rm -rf gitflow-avh
git clone https://github.com/petervanderdoes/gitflow-avh.git
cd gitflow-avh
make install
git flow version
```

## 17.2 Comandos principales del proyecto

**Tabla 6. Comandos principales de GitFlow**

| Etapa | Comando |
|---|---|
| Inicializar GitFlow | `git flow init` |
| Crear feature | `git flow feature start NOMBRE_FEATURE` |
| Finalizar feature | `git flow feature finish NOMBRE_FEATURE` |
| Crear release | `git flow release start 1.0.0` |
| Finalizar release | `git flow release finish 1.0.0` |
| Ver tags | `git tag` |
| Subir tags | `git push origin --tags` |

## 17.3 Checklist de entrega

- [ ] Repositorio publicado en GitHub.
- [ ] Rama `main` disponible.
- [ ] Rama `develop` disponible.
- [ ] Tag `v1.0.0` disponible.
- [ ] README actualizado.
- [ ] Informe técnico actualizado.
- [ ] Dataset `penguins.csv` incluido.
- [ ] Pruebas Pytest ejecutadas.
- [ ] Capturas ubicadas en `docs/capturas/`.

---

**Fin del informe técnico.**
