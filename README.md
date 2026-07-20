# 🦑 KrakenFinAI - El Detective de Gastos (Alura Challenge)

## 📖 Descripción General
KrakenFinAI es un agente de inteligencia artificial financiero diseñado para ayudar a los usuarios a clasificar sus gastos, aplicar la regla presupuestaria 50/30/20 y responder dudas sobre políticas contables. Utiliza arquitectura RAG (Retrieval-Augmented Generation) para interactuar con bases de conocimiento dinámicas (PDF/CSV) y emite diagnósticos precisos sin alucinaciones.

## 🏗️ Arquitectura de la Solución
El proyecto está dividido en un frontend interactivo y un backend automatizado:

1. **Frontend (Dashboard):** Interfaz web desarrollada en HTML/CSS/JS con diseño *Glassmorphism*. Gestiona el chat interactivo y la carga de archivos documentales.
2. **Backend (Orquestador RAG):** Implementado centralmente en **n8n**.
3. **Pipeline de Ingesta (Backend):** Recibe documentos vía Webhook, extrae el texto, genera embeddings y los almacena directamente en la base de datos vectorial de n8n.
4. **Pipeline del Agente (Backend):** Un flujo orquestado por un AI Agent que procesa las consultas del usuario, utiliza una herramienta de búsqueda para recuperar contexto documental y formatea la respuesta final usando un modelo LLM.

## 🛠️ Tecnologías y Herramientas
* **n8n:** Orquestación de flujos (Backend) y Agent Workflow.
* **HTML / CSS / Vanilla JS:** Interfaz de usuario (Frontend).
* **Gemini 1.5 Flash (Google AI):** Motor de lenguaje principal (LLM).
* **n8n Simple Vector Store:** Base de datos vectorial nativa en memoria para almacenar la base de conocimiento (Vector Store).
* **Oracle Cloud Infrastructure (OCI):** Despliegue en la nube (Cloud Hosting).

## 🚀 Instrucciones de Ejecución (Local)
1. Clona este repositorio: `git clone https://github.com/tu-usuario/krakenfinai.git`
2. Importa los archivos `.json` ubicados en la carpeta `/workflows` dentro de una instancia local o en la nube de n8n.
3. Configura tus credenciales (API Keys) de Google Gemini dentro de n8n.
4. Activa (Active) ambos flujos y copia la URL del Webhook de producción del flujo de ingesta y del chat.
5. Abre el archivo `index.html`, reemplaza las URLs de los Webhooks en el código JS y en el Iframe, y abre el archivo en tu navegador (puedes usar Live Server).

## 💬 Ejemplos de Interacción

**Pregunta 1: Reglas Contables y RAG**
> **Usuario:** "Según el documento de políticas, ¿cómo debo registrar contablemente un reembolso de Amazon?"
> **KrakenFinAI:** "Según las políticas de KrakenFinAI: Las transacciones negativas o etiquetadas como reembolso deben restarse del gasto total de su categoría correspondiente. Nunca deben sumarse como un nuevo gasto."

**Pregunta 2: Análisis de Estrategia**
> **Usuario:** "¿Cuál es la diferencia en la estrategia del Fondo de Emergencia entre un empleado fijo y un freelancer?"
> **KrakenFinAI:** "Para un empleado fijo el fondo debe cubrir 3 meses de necesidades básicas. Para un freelancer, debido a su variabilidad, debe cubrir 6 meses, promediando sus ingresos previos."