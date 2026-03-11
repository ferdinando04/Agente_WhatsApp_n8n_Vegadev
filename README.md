<div align="center">
  <h1>🤖 Agente de Inteligencia Artificial Multicanal (WhatsApp)</h1>
  <p><strong>Atención al Cliente Autónoma, Generación de Leads y Agendamiento 24/7</strong></p>
  <img src="https://img.shields.io/badge/n8n-Workflow-ff6600?style=for-the-badge&logo=n8n" alt="n8n">
  <img src="https://img.shields.io/badge/OpenAI-GPT4-412991?style=for-the-badge&logo=openai" alt="OpenAI">
  <img src="https://img.shields.io/badge/WhatsApp-API-25D366?style=for-the-badge&logo=whatsapp" alt="WhatsApp">
  <img src="https://img.shields.io/badge/Integration-Calendar-blue?style=for-the-badge&logo=googlecalendar" alt="Calendar">
</div>

---

## 🎯 Sobre este Proyecto (Portafolio)

Este repositorio contiene la arquitectura base de un **Agente de Inteligencia Artificial Conversacional Avanzado**, diseñado en **n8n**. A diferencia de los chatbots tradicionales (basados en botones o reglas rígidas), este agente utiliza IA Generativa y modelos de procesamiento multimodal para ofrecer un servicio al cliente indiferinguible de un operador humano.

Desarrollado específicamente para escenarios de **Atención al Cliente, Soporte Técnico y Agendamiento de Citas (Calendar/Calendly)**.

---

## ✨ Características Principales de la Arquitectura

### 1. Procesamiento Multimodal (Audio, Imagen, Texto)
El agente no solo lee texto, sino que "escucha" y "ve" los mensajes del cliente a través de WhatsApp:
*   🎙️ **Whisper AI (Audio):** Si el cliente envía una nota de voz, el bot descarga el archivo `.ogg`, lo transcribe usando los modelos de OpenAI, procesa la intención y responde de forma coherente y conversacional.
*   📸 **Vision AI (Imágenes y Tickets):** Integra `GPT-4o-mini` para analizar fotografías enviadas por el usuario. Capaz de leer recibos, facturas, comprobantes de pago y extraer datos estructurados (JSON: Monto, Fecha, Producto, Entidad) para validación autónoma.

### 2. Memoria a Corto y Largo Plazo (Memoria de Sesión)
*   🧠 **Sincronización con CRM (Airtable/Supabase):** Antes de responder, el agente busca el historial de interacción del usuario en la base de datos a través de su número de teléfono (`remoteJid`).
*   Esto le permite tener contexto del cliente: *¿Es un cliente nuevo? ¿Ya tiene una cita agendada? ¿De qué hablamos ayer?*

### 3. Módulo de Agendamiento Autónomo (Calendar/Calendly)
*   📅 **Integración fluida:** El agente está programado para perfilar al prospecto y, una vez calificado, guiarlo hacia el cierre buscando espacios disponibles en tiempo real mediante APIs de calendarios (Google Calendar, Cal.com o Calendly).

### 4. Personalidad B2B Cuidada
*   ✨ **Prompt Engineering Avanzado:** Se estructuró un *System Prompt* robusto para garantizar respuestas profesionales, sin alucinaciones, evitando la pérdida del contexto comercial.

---

## 🛠️ Stack Tecnológico Utilizado

*   **Motor de Flujos:** `n8n` (Self-hosted / Cloud)
*   **LLMs & Transcripción:** `OpenAI GPT-4.0` / `GPT-4o-mini` / `Whisper`
*   **Base de Datos / CRM:** `Airtable` (Migrable a Supabase/PostgreSQL)
*   **Canal de Comunicación:** `API Oficial de Meta (WhatsApp Business)` / Proveedores alternativos (EvolutionAPI).

---

## 🚀 Cómo importar este flujo en tu instancia de n8n

1. Descarga el archivo `workflow.json` incluido en este repositorio.
2. Abre tu instancia de n8n.
3. En la esquina superior derecha, selecciona **Import from File**.
4. Haz clic en el botón, busca el archivo y n8n renderizará la arquitectura completa.
5. *Nota: Deberás actualizar las credenciales de tus nodos (OpenAI, Airtable, Meta) para que el flujo sea funcional en tu entorno.*

---

## 👤 Desarrollador: Fernando Vega
**Arquitecto de Soluciones Cloud & Automatización con IA**

¿Buscas integrar agentes de IA (Chatbots, Voicebots como Vapi/Retell) en tu agencia o negocio?  
Me especializo en arquitecturas complejas, diseño de prompts corporativos y despliegues escalables.

🤝 **Hablemos para escalar tu infraestructura y la de tus clientes.**
