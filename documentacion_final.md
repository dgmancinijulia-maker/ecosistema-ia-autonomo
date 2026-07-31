# Ecosistema de Automatización Comercial con IA y HITL (Documentación de Entrega)

## 📦 Contenido de la Entrega Actual
Esta entrega final incluye todos los elementos técnicos y documentales requeridos para la evaluación del ecosistema automatizado:
* **Flujo Automatizado en n8n:** Archivo `.json` exportado con la lógica completa del sistema (Trigger, Filtro, Airtable, Google Gemini, validación condicional, Slack y nodos de resiliencia).
* **Base de Datos Relacional:** Estructura configurada en Airtable con relaciones entre Leads y Entidades Organizacionales (Empresas), optimizada para el seguimiento comercial[cite: 3].
* **Mecanismos de Resiliencia y HITL:** Implementación de rutas de error automatizadas y puntos de parada interactivos con validación humana mediante Slack y nodos `Wait`[cite: 3].
* **Evidencias Visuales:** Capturas de pantalla del happy path y estados de ejecución ubicadas en la carpeta de evidencias del repositorio.

---

## 🔗 Enlaces Obligatorios
* **Base de Datos (Airtable - Modo Lectura):** https://airtable.com/invite/l?inviteId=invL2pQW9puAuud5V&inviteToken=394a8784b377abe3b3413bfb606689ab555f2cce70099b97e42b6bcde72e2097&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts
* **Video de Explicación y Demostración:** https://www.loom.com/share/3f2d9b93a4ae4f96a24fec7d45268d67
* **Archivo del Flujo:** Disponible en el repositorio (`workflow_final.json`).

---

## 📊 1. Mapa de Arquitectura
El sistema opera mediante un flujo automatizado de 8 etapas principales que garantizan la trazabilidad:
1. **Trigger:** Captura el formulario inicial de leads de forma automatizada.
2. **Filter:** Filtra campos vacíos o nulos para prevenir ejecuciones basura y llamadas innecesarias[cite: 3].
3. **Airtable (Creación):** Almacena el lead inicial en el sistema con estado "Pendiente".
4. **IA (Google Gemini):** Procesa el contexto comercial y genera la propuesta o análisis de necesidades requerido[cite: 3].
5. **IF (Condicional):** Evalúa la respuesta generada por la IA para determinar si el proceso continúa automáticamente o requiere validación estricta[cite: 3].
6. **Slack + Wait:** Envía una alerta de validación humana (*Human-in-the-Loop*) al canal correspondiente y pausa la ejecución de forma segura hasta recibir confirmación[cite: 3].
7. **Airtable (Actualización):** Modifica el estado del registro a "Procesado por IA" tras la aprobación[cite: 3].

---

## 🗂️ 2. Estructuras de Datos
La arquitectura de almacenamiento en Airtable se compone de tablas relacionales optimizadas[cite: 3]:
* **Tabla Leads:** Contiene los campos de Nombre, Email, Notas/Necesidades del cliente y Estado actual.
* **Tabla Empresa (Entidad Organizacional):** Vinculada de manera relacional para permitir asociar múltiples leads a una cuenta corporativa unificada[cite: 3].

---

## 💰 3. Optimización de Costos
* **Selección de Modelos:** Se emplean modelos eficientes y económicos (como variantes optimizadas de Gemini o GPT-4o-mini) para tareas rutinarias y clasificación masiva, reservando modelos avanzados únicamente para análisis complejos de propuestas[cite: 3].
* **Control de Ejecuciones:** El uso de nodos de filtrado temprano evita llamadas redundantes a la API de IA, reduciendo drásticamente los costes operativos del ecosistema[cite: 3].

---

## 🛡️ 4. Seguridad, Resiliencia y HITL
* **Minimización de Datos:** Solo se transmiten y procesan los campos estrictamente necesarios para la gestión comercial.
* **Manejo de Errores:** Configuración de salidas de error conectadas a un *Error Handler* en Airtable que marca automáticamente el registro como `Error de Procesamiento` ante cualquier fallo de la API, evitando interrupciones silenciosas[cite: 3].
* **Validación Humana (HITL):** El nodo `Wait` combinado con Slack detiene los procesos críticos para que un operador verifique el contenido generado antes de avanzar comercialmente[cite: 3].

---

## 📈 5. Dashboard de Control
El sistema cuenta con vistas personalizadas en Airtable que actúan como panel de control operativo, permitiendo supervisar en tiempo real:
* La tasa de conversión y estado de los leads procesados.
* El registro y control centralizado de incidencias o errores de procesamiento[cite: 3].
