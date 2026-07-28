# Ecosistema de Automatización Comercial con IA

Ecosistema desarrollado en n8n con IA (Google Gemini), base de datos en Airtable, resiliencia y validación Human-in-the-Loop.

## 🔗 Enlaces Obligatorios
* **Base de Datos (Airtable - Modo Lectura):** https://airtable.com/invite/l?inviteId=invL2pQW9puAuud5V&inviteToken=394a8784b377abe3b3413bfb606689ab555f2cce70099b97e42b6bcde72e2097&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts
* **Video Demo (3 min):** https://www.loom.com/share/6400ff4c44cd470f91f277818bcf74d1

## 📂 Contenido de la Entrega
* **Documentación:** `Arquitectura_Ecosistema_IA.pdf`
* **Flujo n8n:** `My workflow (1)` (Archivo JSON)
* **Evidencias:** Carpeta con las 5 capturas de pantalla del flujo y Airtable.
Lógica del Caso de Uso: Este ecosistema automatiza la atención comercial de un negocio. Cuando un cliente envía una consulta, el sistema la procesa mediante un nodo disparador en n8n, evalúa el mensaje utilizando IA (Google Gemini) para clasificar al usuario (por ejemplo, detectando si es un cliente VIP), y almacena los datos de forma estructurada en Airtable. Además, cuenta con un mecanismo de validación humana (Human-in-the-Loop) antes de emitir la respuesta final.
