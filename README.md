# Agente Inmobiliario con LangGraph

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![LangGraph](https://img.shields.io/badge/LangGraph-1.0+-green?logo=langchain)
![OpenAI](https://img.shields.io/badge/GPT--4o--mini-OpenAI-black?logo=openai)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)

Agente conversacional para buscar y explorar propiedades inmobiliarias en CABA y GBA.
El usuario describe lo que busca en lenguaje natural y el agente filtra, detalla y muestra fotos de las propiedades disponibles.

---

## El problema que resuelve

Los portales inmobiliarios tradicionales obligan al usuario a completar formularios con filtros rígidos.
Este agente permite hacer consultas como:

> *"Busco una casa de 4 ambientes en GBA Norte con jardín, hasta 220 mil dólares"*
> *"Mostrame las fotos del baño de la segunda opción"*

Y el agente entiende el contexto de la conversación para responder correctamente.

---

## Arquitectura

```
Usuario
  │
  ▼
┌─────────────┐
│  interprete │  Resuelve referencias contextuales ("segunda opción" → ID 4)
└──────┬──────┘
       │ pasa mensaje / responde directamente → END
       ▼
┌─────────────┐
│    agent    │  LLM (GPT-4o-mini) con acceso a herramientas
└──────┬──────┘
       │ tool_calls → ejecuta tools y vuelve al agent
       │ sin tool_calls
       ▼
┌─────────────┐
│   contexto  │  Post-procesamiento (extensible)
└──────┬──────┘
       ▼
    Respuesta
```

**Por qué este diseño:** el nodo `interprete` actúa antes del LLM para resolver ambigüedades contextuales (ej: "segunda opción") de forma determinística, sin depender de que el modelo razone correctamente sobre el historial.

---

## Herramientas disponibles

| Tool | Descripción |
|------|-------------|
| `buscar_propiedades_tool` | Filtra por ubicación, operación, ambientes y precio máximo. Devuelve hasta 5 resultados ordenados por precio |
| `detalle_propiedad_tool` | Datos completos de una propiedad por ID |
| `fotos_ambiente_tool` | URLs de fotos de un ambiente específico (baño, cocina, living...) |
| `fotos_todas_tool` | Todas las fotos organizadas por ambiente |

---

## Demo rápido

```python
from langchain_core.messages import HumanMessage

# Búsqueda inicial
estado = workflow.invoke({
    "messages": [HumanMessage(content="Busco departamento 2 ambientes en Palermo hasta 150k USD")]
})

# Consulta contextual
estado = workflow.invoke({
    "messages": estado["messages"] + [
        HumanMessage(content="Mostrame las fotos del baño de la segunda opción")
    ]
})
```

---

## Cómo correrlo

### Google Colab (recomendado)

1. Abrí el notebook en Colab
2. Guardá tu API key de OpenAI en **Secrets** (`🔑`) con el nombre `OPENAI_API_KEY`
3. Ejecutá todas las celdas en orden

### Local

```bash
# 1. Clonar el repo
git clone https://github.com/gelv9/portfolio-ai.git
cd portfolio-ai/agente-inmobiliario

# 2. Instalar dependencias
pip install "langchain>=0.3.0" "langchain-openai>=0.2.0" "langgraph>=0.2.0" python-dotenv

# 3. Configurar API key
echo "OPENAI_API_KEY=sk-..." > .env

# 4. Abrir el notebook
jupyter notebook agente_inmobiliario.ipynb
```

---

## Stack técnico

- **[LangGraph](https://github.com/langchain-ai/langgraph)** — grafo de estados con nodos y aristas condicionales
- **[LangChain](https://github.com/langchain-ai/langchain)** — abstracción del LLM y definición de tools con `@tool`
- **GPT-4o-mini** — modelo de OpenAI para razonamiento y selección de herramientas
- **Python 3.10+**

---

## Estructura del proyecto

```
agente-inmobiliario/
├── agente_inmobiliario.ipynb   ← notebook principal
├── propiedades.json            ← dataset de 10 propiedades (CABA/GBA)
└── README.md
```

---

## Decisiones de diseño interesantes

**¿Por qué un nodo `interprete` separado del LLM?**
En las pruebas iniciales, cuando el usuario pedía "la segunda opción" el LLM a veces fallaba al razonar sobre el historial de herramientas. Separar esa lógica en un nodo Python determinístico eliminó esos errores sin aumentar la latencia ni el costo.

**¿Por qué `temperature=0`?**
El agente debe tomar decisiones consistentes sobre qué herramienta usar y con qué parámetros. La variabilidad del LLM es deseable en generación creativa, no en orquestación de APIs.

---

*Proyecto de portfolio — Gabriel Elvaz | [github.com/gelv9](https://github.com/gelv9)*
