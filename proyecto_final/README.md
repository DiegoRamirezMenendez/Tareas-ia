#  Proyecto Final: Asistente Virtual RAG — Catálogo Chocoyogos
# Integrantes : WILBERTH OSWALDO CANUL CONCHA , OMAR ANTONIO HERRERA ESPINOSA , DIEGO RAMIREZ MENENDEZ

Sistema de **Generación Aumentada por Recuperación (RAG)** con arquitectura desacoplada (FastAPI + Streamlit + ChromaDB + Google Gemini). En lugar de depender del conocimiento general del modelo de lenguaje, el sistema busca evidencia verificable dentro del catálogo y documentos locales, obligando a la IA a responder únicamente con base en los fragmentos recuperados y citando sus fuentes exactas.

---

## Demostración en  video 

Haz clic en el siguiente enlace para ver el funcionamiento completo de la aplicación web (indexación de documentos, consultas en tiempo real, visualización de citas, imágenes de productos y manejo de abstenciones):

 **[Ver video de demostración del programa en la web](PEGAR_AQUI_EL_LINK_DE_TU_VIDEO)**

---

## Funcionamiento del Sistema (Ciclo RAG)

El flujo completo opera en cinco etapas secuenciales:

### 1. Segmentación por Ventana y Solape (`app/chunk.py`)
Los documentos fuente (`.md`, `.txt`, `.pdf`) se dividen en fragmentos manejables para evitar diluir su significado semántico y optimizar el envío de contexto:
* **Tamaño de ventana (`chunk_size = 250`):** Limpia saltos de línea excesivos y divide el texto en bloques de 250 palabras.
* **Traslape (`overlap = 50`):** Cada fragmento conserva las últimas 50 palabras del bloque anterior para evitar cortes de contexto (por ejemplo, separar el nombre de un producto de su precio o disponibilidad).
* **Metadatos adjuntos:** Cada fragmento conserva `source` (archivo origen), `title` (título del documento) y `chunk_index` (posición exacta) para su trazabilidad en la interfaz.

### 2. Vectorización Semántica (`app/embed.py`)
Mediante el modelo **`gemini-embedding-001`**, cada fragmento de texto se transforma en un vector numérico de alta dimensión (`list[float]`) que captura su significado semántico.
* Se utiliza el mismo modelo tanto para indexar documentos (`RETRIEVAL_DOCUMENT`) como para vectorizar las consultas del usuario (`RETRIEVAL_QUERY`), garantizando compatibilidad en el espacio vectorial.

### 3. Almacenamiento Vectorial y Búsqueda *Top-K* (`app/store.py`)
* **Persistencia local (`chroma/`):** Utiliza `PersistentClient` de **ChromaDB** para almacenar textos, metadatos y vectores en disco, manteniendo el índice intacto entre reinicios del servidor.
* **Similitud Coseno (`score`):** Calcula la cercanía angular entre el vector de la pregunta y los fragmentos indexados, normalizando la relevancia en un rango de `0.0` a `1.0`.
* **Recuperación *Top-K*:** Ordena los resultados por similitud descendente y selecciona los **K mejores fragmentos** (por defecto, `K = 3`).

### 4. Generación Anclada y Doble Filtro de Abstención (`app/generate.py`)
Los fragmentos recuperados se inyectan como evidencia numerada (`[1]`, `[2]`, `[3]`) en el prompt del modelo **`gemini-3.5-flash-lite`** con temperatura baja (`0.1`):
* **Anclaje (*Grounding*):** Restringe al modelo a responder exclusivamente en español con base en la evidencia entregada, prohibiendo inventar productos, precios o promociones.
* **Doble mecanismo anti-alucinaciones:**
  1. **Umbral numérico (`MIN_SIMILARITY_SCORE = 0.45`):** Si ningún fragmento alcanza el puntaje mínimo de similitud, la consulta se rechaza automáticamente sin invocar al modelo generativo.
  2. **Filtro semántico:** Si existen fragmentos temáticamente cercanos pero el producto específico no aparece en el catálogo, el modelo emite el prefijo `ABSTENERSE:`, activando la bandera `"abstained": true` en la respuesta JSON.

### 5. Arquitectura Desacoplada en la Web (`POST /ingest` y `POST /query`)
La interfaz de usuario nunca se comunica directamente con ChromaDB ni con la API de Google AI; toda la comunicación ocurre mediante peticiones HTTP REST:

1. **Indexación (`POST /ingest`):** El usuario carga archivos desde **Streamlit** (`localhost:8501`) $\rightarrow$ **FastAPI** (`localhost:8000`) ejecuta el *chunking*, solicita los embeddings a Google AI y persiste los vectores en **ChromaDB**.
2. **Consulta (`POST /query`):** El usuario envía una pregunta en **Streamlit** $\rightarrow$ **FastAPI** vectoriza la consulta, recupera los *top-k* fragmentos en **ChromaDB** y solicita la respuesta citada a **Gemini** $\rightarrow$ devuelve un JSON estructurado (`answer`, `citations`, `abstained`).
3. **Renderizado (`ui/streamlit_app.py`):** Streamlit procesa el JSON, muestra la respuesta o la alerta de abstención, despliega las tarjetas de evidencia (archivo fuente, fragmento textual y `score`) y renderiza la imagen del producto asociado cuando la cita incluye su ruta.

---

##  Detalles Técnicos y Estructura

### Stack Tecnológico
* **Lenguaje:** Python 3.10+
* **Backend / API REST:** FastAPI + Uvicorn
* **Frontend / Interfaz Web:** Streamlit
* **Base de Datos Vectorial:** ChromaDB (`PersistentClient`)
* **Modelos de IA (Google GenAI):** `gemini-embedding-001` (Embeddings) y `gemini-3.5-flash-lite` (Generación)
* **Procesamiento de Datos:** Scripts auxiliares para conversión de catálogo Excel a JSON (`excel_a_json.py`) y generación de corpus (`generar_corpus.py`)

### Estructura del Proyecto
```text
proyecto_final/
├── 📂 app/                         # Núcleo del backend y pipeline RAG (FastAPI)
│   ├── 📄 chunk.py                 # División de documentos y solape (window/overlap)
│   ├── 📄 embed.py                 # Generación de embeddings con gemini-embedding-001
│   ├── 📄 store.py                 # Gestión de ChromaDB y búsqueda por similitud coseno
│   └── 📄 generate.py              # Prompting anclado, citas y filtros de abstención
├── 📂 ui/                          # Interfaz gráfica web
│   └── 📄 streamlit_app.py         # Aplicación Streamlit (ingesta, chat, citas e imágenes)
├── 📂 data/                        # Documentos fuente y corpus procesado
├── 📂 chroma/                      # Almacenamiento persistente de vectores en disco
├── 📂 imagenes/                    # Recursos visuales del catálogo de productos
├── 📄 catalogo_chocoyogos.json     # Catálogo estructurado en formato JSON
├── 📄 Catalogo_RAG_Chocoyogos.xlsx # Fuente tabular original del catálogo
├── 📄 excel_a_json.py              # Script de transformación Excel -> JSON
├── 📄 generar_corpus.py            # Script de preparación del corpus textual
├── 📄 requirements.txt             # Dependencias de Python
├── 📄 .env.example                 # Plantilla de variables de entorno
└── 📄 README.md                    # Documentación técnica del proyecto
