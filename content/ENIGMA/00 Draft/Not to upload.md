---
tags:
draft: "true"
---


# Prompt situación actual


Me queda un mes y medio de trabajo y me gustaría poder encontrar trabajo. Es final de año y se que es una epoca complicada. Llevo 11 años en el mundo de desarrollo de software, he programado full stack con javascript, php, symfony, html, css, bases de datos sql y json etc.. ahora en la epoca de la IA no estoy actualizado pero ya estoy tomando este asunto enserio para poder encontrar trabajo y demostrar mi experiencia. He pensado en ir haciendo un porfolio, he montado un obsidizan con quartz para poder compartirlo a las eempresas, tambien he pensado en subir algo a mi repo de github si es necesario. Todo debe estar enfocado al mundo de la inteligencia artificial. Quiero en este mes y medio hacer todo lo posible pero sin perder los fundamentos de vista y sin saltarse pasos, encontrar un equilibrio.

Por ahora he instalado opencode en local, lo he hecho funcionar con el modelo k2-horizon y mimo-v2.6. Acabo de comprar la suscripcion tambien de opencode go y estoy haciendo un curso llamado

# Curso de Desarrollo con IA del canal de Youtube MoureDev que te emiten un certificado.

Cuales serían los pasos que en este tiempo debería intentar dar?

En un foro de reddit encontre esta guía, podrias actualizarla, eliminar o quitar con la información actualizada a dia de hoy que más pueda solicitar el mercado laboral?

**0 · Usar bien un modelo (sin programar)** → [Learn Prompting](https://learnprompting.org/es/docs/introduction), en español

**15 · Python, lo justo** → [Python para todos](https://es.py4e.com/), de la Universidad de Míchigan, en español

**30 · Hablar con un modelo desde tu código** → [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners), de Microsoft, con traducción al español

**45 · Que conteste con tus documentos (RAG)** → [RAG from scratch](https://github.com/langchain-ai/rag-from-scratch), de LangChain

**60 · Que haga cosas: herramientas y agentes** → [Curso de agentes de Hugging Face](https://huggingface.co/learn/agents-course)

**75 · Saber si funciona de verdad** → [Guía de evaluación de Hugging Face](https://github.com/huggingface/evaluation-guidebook)

**90 · Que lo puedan usar otros** → [Gradio](https://www.gradio.app/guides/quickstart) para ponerle una pantalla y [Hugging Face Spaces](https://huggingface.co/docs/hub/spaces) para subirlo gratis

**100 · Entender qué hay debajo** → [Karpathy, Zero to Hero](https://karpathy.ai/zero-to-hero.html)





## REVELIO-LABS

### **Experimento 1. API con FastAPI**
1-2 h

Pídele que cree una pequeña API para gestionar tareas (TODO).

- CRUD básico.
    
- Pydantic para validar datos.
    
- Separación entre endpoints y lógica de negocio.
    
- Tests con Pytest.
    

**Objetivo:** comprobar si entiendes la estructura y el funcionamiento de un backend Python.

### **Experimento 2. PostgreSQL y Docker**
Ampliar la API de tareas del laboratorio anterior para sustituir el almacenamiento en memoria por una base de datos PostgreSQL.

**Qué debes implementar:**

- Levantar PostgreSQL mediante Docker Compose.
    
- Conectar FastAPI utilizando SQLAlchemy 2 y Psycopg.
    
- Crear el modelo `Task` y sus operaciones CRUD.
    
- Configurar Alembic y crear una migración.
    
- Mantener los datos aunque se reinicie la aplicación o el contenedor.
    

**Qué debes aprender:**

- Conceptos de Docker: imágenes, contenedores y volúmenes.
    
- SQLAlchemy: Engine, Session, consultas y transacciones.
    
- Alembic: gestión de migraciones.
    
- Conexión entre FastAPI y PostgreSQL.
    

**Objetivo:** comprender cómo una aplicación Python se conecta a una base de datos relacional, gestiona datos persistentes y mantiene su estructura mediante migraciones.

**Criterio de finalización:** poder crear una tarea, detener y reiniciar la aplicación y comprobar que la tarea sigue almacenada en PostgreSQL.

### **Experimento 3. Integración con un LLM**
2-3 h

Crea un pequeño programa Python que:

- Envíe una consulta a un modelo.
    
- Reciba una respuesta estructurada en JSON.
    
- Utilice una herramienta mediante function calling.
    
- Gestione errores de la API.
    

**Objetivo:** comprender cómo conectar una aplicación tradicional con un modelo de IA.

### **Experimento 4. Mini RAG**
2-3 h

Un programa que:

- Lea un documento TXT o Markdown.
    
- Lo divida en fragmentos.
    
- Genere embeddings.
    
- Recupere los fragmentos relevantes.
    
- Responda mediante un LLM utilizando ese contexto.
    

**Objetivo:** entender las piezas fundamentales del RAG antes de incorporarlas a REVELIO.