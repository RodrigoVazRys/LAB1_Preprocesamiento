# AI_USAGE.md — Declaración de Uso de Inteligencia Artificial

**Laboratorio:** Lab 1 — Pipeline de Preprocesamiento de Texto  
**Alumno:** Rodrigo Vázquez Reyes
**Fecha:** 2026-06-16  
**Materia:** Minería de Datos · Unidad 2 — Del Texto al Significado · UPCh 2026A

---

## Herramienta utilizada

| Campo | Detalle |
|---|---|
| **Modelo** | Claude Sonnet 4.5 (Thinking) — Anthropic |
| **Interfaz** | Antigravity IDE (asistente de codificación) |
| **Fecha de uso** | 2026-06-16 |

---

## Declaración de uso por celda

### Celda 0 — Entorno
- **Uso de IA:** Ninguno. El código de entorno venía provisto en el notebook original.

### Celda 1.a — Estadísticas de longitud
- **Qué generó la IA:** La estructura de las métricas con `df['texto'].str.split().str.len()` y la llamada a `.describe()`.
- **Qué cambié / razoné yo:** Seleccioné las métricas relevantes (n_docs, mean_chars, mean_words) y comprendí por qué se usa `split()` ingenuo aquí: es intencional, para mostrar la diferencia con spaCy en el paso siguiente.

### Celda 1.b — Detección de ruido (regex)
- **Qué generó la IA:** Las expresiones regulares `RE_HTML` y `RE_EMOJI`, y el bucle de impresión.
- **Qué cambié / razoné yo:** Analicé carácter a carácter el patrón `<[^>]+>` (HTML) y el rango Unicode `[\U0001F300-\U0001FAFF]` (emojis). Puedo explicar cada componente.

### Celda 2.a — Tokenización spaCy vs split
- **Qué generó la IA:** La estructura de comparación `[token.text for token in nlp(ejemplo)]`.
- **Qué cambié / razoné yo:** Identifiqué las 2 diferencias concretas: manejo de puntuación pegada y separación del emoji como token independiente.

### Celda 2.b — Función `normalizar`
- **Qué generó la IA:** El esqueleto de la función con las llamadas a `unicodedata.normalize`, `re.sub` para HTML/URLs, y `str.strip`.
- **Qué cambié / razoné yo:** Tomé la decisión de `quitar_acentos=True` como valor por defecto para el buscador, argumentada en la celda Markdown correspondiente.

### Celda 3.a — Stopwords personalizadas
- **Qué generó la IA:** La estructura de `CONSERVAR` y `MIS_STOPWORDS`.
- **Qué cambié / razoné yo:** Decidí qué palabras conservar (`no`, `sin`, `más`) y justifiqué cada una con criterio de dominio (noticias de Chiapas).

### Celda 4 — Stemming vs. Lemmatización
- **Qué generó la IA:** Las funciones `tokens_stemming` y `tokens_lemma`.
- **Qué cambié / razoné yo:** Analicé los vocabularios resultantes, conté los tokens y justifiqué la elección de lemmatización con los números reales del corpus.

### Celda 5 — `preprocesar` y pipeline final
- **Qué generó la IA:** La función `preprocesar` unificando pasos anteriores.
- **Qué cambié / razoné yo:** Verifiqué que la función sea idempotente (corpus e índice pasan por el mismo pipeline) y que el JSON de salida sea válido para el Lab 2.

---

## Declaración final

El uso de IA se limitó a estructurar el código y generar borradores. **Todas las decisiones técnicas** (qué acentos quitar, qué stopwords conservar, qué método de reducción elegir) fueron analizadas, comprendidas y razonadas por el alumno. El alumno puede defender oralmente cualquier línea de este laboratorio.

> *"Lo generó la IA" no es justificación válida — La IA fue herramienta, no autor.*
