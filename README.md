# Ejercicios de AI Engineering

Repositorio de ejercicios del curso de AI Engineering de Coderhouse.

## Temario

El curso construye progresivamente un sistema de IA: comienza con un cliente de
LLM y suma cadenas, recuperación de información, agentes y una API.

1. **Clientes de LLM asíncronos:** `asyncio`, concurrencia y tiempos límite;
   clientes de OpenAI y Anthropic, streaming, Pydantic, configuración, mock y
   manejo de errores con reintentos.
2. **Cadenas con LangChain:** LCEL, prompts, parsers, salidas estructuradas y
   validadas, reintentos y alternativas ante fallos.
3. **Embeddings y búsqueda local:** preparación y división de documentos,
   similitud semántica, ChromaDB y un primer sistema RAG.
4. **RAG en la nube:** Pinecone, ingesta y metadatos, filtros, búsqueda híbrida
   y evaluación de la recuperación.
5. **Agentes con LangGraph:** grafos, estado, herramientas, ciclo ReAct y
   memoria persistente.
6. **Sistemas multiagente:** colaboración y jerarquías, patrón supervisor,
   comunicación y estado compartido.
7. **Producción (asincrónico):** API con FastAPI, Redis, trazas con Phoenix o
   LangSmith, costos y participación humana.
8. **Proyecto integrador (asincrónico):** aplicación que reúne RAG, agentes con
   memoria, API, observabilidad y ejecución reproducible.

Las clases 1 a 6 son en vivo; los módulos 7 y 8 son asincrónicos. Cada
preentrega aporta una pieza al proyecto final.

## Ejercicios

- [Ejercicio 1: cliente asíncrono para LLM](ai-engineering-ejercicio-01-llm-async-client/), incluido como submódulo Git.

Para clonar este repositorio junto con sus submódulos:

```bash
git clone --recurse-submodules git@github.com:FabianNorbertoEscobar/ai-engineering-ejercicios.git
```

Si ya clonaste el repositorio, inicializalos con:

```bash
git submodule update --init --recursive
```
