# Lab 1 — Preprocesamiento de Texto · NLP

**Minería de Datos · Unidad 2 · UPCh 2026A**

---

## Requisitos previos

- Python 3.11 instalado y en el PATH
- Git Bash **o** CMD (símbolo del sistema)

---

## Setup del entorno (una sola vez)

### Git Bash

```bash
# 1. Crear el entorno virtual
python -m venv .venv

# 2. Activarlo
source .venv/Scripts/activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Descargar modelo de español de spaCy
python -m spacy download es_core_news_sm

# 5. Descargar recursos de NLTK
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab')"
```

### CMD (Símbolo del sistema)

```cmd
:: 1. Crear el entorno virtual
python -m venv .venv

:: 2. Activarlo
.venv\Scripts\activate.bat

:: 3. Instalar dependencias
pip install -r requirements.txt

:: 4. Descargar modelo de español de spaCy
python -m spacy download es_core_news_sm

:: 5. Descargar recursos de NLTK
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab')"
```

---

## Iniciar JupyterLab (cada vez que trabajes)

### Git Bash

```bash
source .venv/Scripts/activate
jupyter lab Lab1_Preprocesamiento_RESUELTO.ipynb
```

### CMD

```cmd
.venv\Scripts\activate.bat
jupyter lab Lab1_Preprocesamiento_RESUELTO.ipynb
```

> **Si jupyter no se reconoce**, usa la ruta directa al ejecutable del venv:
>
> ```bash
> # Git Bash
> .venv/Scripts/jupyter lab Lab1_Preprocesamiento_RESUELTO.ipynb
>
> # CMD
> .venv\Scripts\jupyter.exe lab Lab1_Preprocesamiento_RESUELTO.ipynb
> ```

---

## Archivos del proyecto

| Archivo | Descripción |
|---|---|
| `LAB1_resuelto.ipynb` | Notebook principal con todos los TODOs resueltos |
| `requirements.txt` | Dependencias del entorno virtual |
| `AI_USAGE.md` | Declaración de uso de IA (honestidad académica) |
| `corpus_crudo.json` | Corpus original en JSON (generado al ejecutar el notebook) |
| `corpus_procesado.json` | Corpus tokenizado para el Lab 2 (generado al ejecutar el notebook) |

---

## Desactivar el entorno virtual

```bash
deactivate
```
