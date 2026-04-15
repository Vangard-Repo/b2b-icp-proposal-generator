🎯 B2B Automation Niche & ICP Generator (n8n + DeepSeek)

![alt text](https://raw.githubusercontent.com/Vangard-Repo/b2b-icp-proposal-generator/main/b2b-icp-generator-agent.PNG)

(Nota: Reemplaza "URL_DE_TU_CAPTURA_DE_PANTALLA.png" con la imagen de tu flujo en n8n)

🚀 Sobre este Proyecto
Este repositorio contiene la arquitectura de un Agente Consultor de Negocios Automatizado. Diseñado originalmente como un sistema de Onboarding para estudiantes de automatización, pero perfectamente escalable como un Lead Magnet B2B de ultra-alta conversión.
El sistema toma datos no estructurados de un usuario (sus habilidades blandas/duras, historial laboral, aversiones y herramientas que domina) y utiliza Inteligencia Artificial para diseñar un modelo de negocio de automatización personalizado, identificando su Perfil de Cliente Ideal (ICP) y redactando su estrategia de outreach en frío (Cold Email/DM).

📺 Mira la demostración en video de este sistema funcionando aquí

⚙️ ¿Cómo funciona el flujo?
Este flujo demuestra una orquestación avanzada de LLMs en cadena (LLM Chaining) dentro de n8n:

📝 Captura de Datos (n8n Form Trigger): Un formulario web responsivo y estilizado con CSS personalizado captura el contexto laboral y psicológico del lead/estudiante.

🧠 Análisis Estratégico B2B (DeepSeek Agent): El primer LLM actúa como un Arquitecto de Soluciones Senior. Aplica la "Regla del Dolor Operativo" para cruzar la industria anterior del usuario con oportunidades de automatización, escupiendo un JSON estructurado con:
Nicho Dorado.
Dolor Invisible (NSVP).
Solución Técnica en n8n.
Hoja de Ruta de 3 pasos.
Datos para el Agente de Outreach (Oferta de bajo riesgo).

🎨 Renderizado Dinámico de UI (LLM HTML Generator): En lugar de enviar texto plano, un segundo modelo LLM toma el JSON analítico y escribe código HTML/CSS en línea (Inline CSS) optimizado para clientes de correo electrónico.

✉️ Entrega Automatizada (Gmail API): El sistema envía un reporte diagnóstico visualmente impecable directamente a la bandeja de entrada del usuario en menos de 2 minutos.

🛠️ Stack Tecnológico Utilizado
Orquestador: n8n (Self-hosted)
Modelos AI: DeepSeek (Razonamiento Lógico y Generación de Código HTML)
Framework AI: LangChain (Agents & Structured Output Parsers)
Frontend: n8n Forms (Custom UI/CSS)
Distribución: Google Workspace (Gmail API)

⚠️ Nota de Seguridad
El archivo .json proporcionado está sanitizado. Tokens de APIs (DeepSeek), credenciales de OAuth2 (Google) y Webhook IDs han sido eliminados por seguridad.

💼 Escala tus procesos de captación
Si eres un creador de cursos, consultor o agencia y quieres dejar de enviar PDFs estáticos para empezar a entregar Auditorías y Diagnósticos personalizados por IA en tiempo real a tus leads, hablemos.

🌐 Visita mi web corporativa: vangard-ai.com

📩 Contrátame a través de Workana:Mi Perfil de Workana
