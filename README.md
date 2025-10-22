# RAG Menu API

Una API de Retrieval-Augmented Generation (RAG) que responde preguntas sobre menús de restaurantes usando LangChain, Google Gemini y ChromaDB.

## Características

- **API REST** con FastAPI
- **RAG Pipeline** con LangChain
- **Vector Database** con ChromaDB  
- **AI Model** Google Gemini
- **Procesamiento de PDFs** para menús de restaurantes
- **CORS habilitado** para frontend

## Requisitos Previos

- Python 3.10+
- Google API Key (para Gemini)
- Git

## Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/JosueACG17/Rag-Api.git
```

### 2. Crear entorno virtual
```bash
python -m venv venv

# En Windows
venv\Scripts\activate

# En Linux/Mac
source venv/bin/activate
```

### 3. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4. Configurar variables de entorno
Crea un archivo `.env` en la raíz del proyecto:

```env
GOOGLE_API_KEY=TU_API_KEY_DE_GEMINI

EMBEDDING_MODEL=models/gemini-embedding-001
GEN_MODEL=gemini-2.5-flash
PERSIST_DIR=./data/chroma_menu_db_v2
PDF_PATH=./data/menu.pdf
K_RETRIEVAL=5

```

> **Obtener Google API Key**: Ve a [Google AI Studio](https://makersuite.google.com/app/apikey) y genera tu clave API gratuita.

## Ejecutar el Proyecto

### Iniciar el servidor
```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

El servidor estará disponible en: `http://localhost:8000`

### Documentación API
Una vez corriendo, puedes ver la documentación interactiva en:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

## Uso de la API

### Endpoint Principal: `/chat`

**POST** `/chat`

```json
{
  "message": "¿Qué platos vegetarianos tienen?",
  "history": [
    {
      "role": "user", 
      "content": "Hola"
    },
    {
      "role": "assistant", 
      "content": "¡Hola! ¿En qué puedo ayudarte?"
    }
  ]
}
```

**Respuesta:**
```json
{
  "answer": "Basándome en el menú, tenemos varias opciones vegetarianas..."
}
```

### Ejemplo con curl
```bash
curl -X POST "http://localhost:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "¿Cuáles son los precios de las pizzas?",
    "history": []
  }'
```

## Estructura del Proyecto

```
Rag_Api/
├── app.py              # API FastAPI principal
├── rag_pipeline.py     # Pipeline RAG con LangChain
├── requirements.txt    # Dependencias Python
├── .env               # Variables de entorno 
├── .gitignore         # Archivos ignorados por git
├── data/              # Datos y base de datos
│   └── chroma_menu_db_v2/  # Base de datos ChromaDB
│   └── menu.pdf
└── README.md          # Este archivo
```
