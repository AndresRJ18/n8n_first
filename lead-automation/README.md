# Automatización de Captura de Leads Inmobiliarios

Sistema de automatización que captura leads desde un formulario web y los procesa automáticamente usando **n8n** (plataforma de automatización self-hosted).

## Flujo de automatización

```
Formulario Web (index.html)
         │
         ▼
   Webhook (n8n)          ← recibe los datos del lead via HTTP POST
         │
         ▼
   Nodo Set/Format        ← estructura y valida los datos
         │
    ┌────┴────┐
    ▼         ▼
Google     Gmail
Sheets     Notificación   ← alerta instantánea al agente comercial
(log CRM)
```

## Tecnologías usadas

- **n8n** — automatización de flujos (equivalente self-hosted a Make/Zapier)
- **Webhooks** — comunicación en tiempo real entre el form y n8n
- **Google Sheets API** — almacenamiento de leads como base de datos liviana
- **Gmail API** — notificaciones automáticas a agentes
- **HTML5 / JavaScript** — formulario de captura con validación y feedback visual

## Cómo correr el proyecto

### 1. Levantar n8n

```bash
npx n8n
```

Abre `http://localhost:5678` y crea tu cuenta local.

### 2. Crear el workflow en n8n

1. **Webhook node**
   - Method: `POST`
   - Path: `lead-inmobiliario`
   - Response Mode: Last Node

2. **Set node** — mapear campos del body:
   - `nombre_completo`, `email`, `telefono`, `tipo_propiedad`, `distrito`, `presupuesto`, `fecha`, `estado`

3. **Google Sheets node**
   - Operation: Append Row
   - Conectar con OAuth de Google
   - Hoja: "Leads Inmobiliarios"

4. **Gmail node**
   - Subject: `Nuevo lead: {{ $json.nombre_completo }}`
   - Body: datos del lead formateados

5. **Activar** el workflow (toggle ON)

### 3. Abrir el formulario

Abre `index.html` directamente en el browser (o sirve con Live Server en VS Code).

> Asegúrate de que la URL del webhook en `index.html` coincida con la de tu n8n.

### 4. Probar

Llena el formulario → verifica la nueva fila en Google Sheets → verifica el email recibido.

## Datos que captura el formulario

| Campo | Descripción |
|-------|-------------|
| nombre_completo | Nombre y apellido del prospecto |
| email | Correo electrónico |
| telefono | WhatsApp / teléfono de contacto |
| tipo_propiedad | Departamento, Casa, Oficina, etc. |
| distrito | Zona de interés en Lima |
| presupuesto | Rango de inversión en USD |
| mensaje | Requerimientos adicionales |
| fecha | Timestamp automático (hora Lima) |
| fuente | "Formulario Web" |
| estado | "Nuevo" (para gestión en CRM) |

## Posibles extensiones

- Integración con **GoHighLevel CRM** via API REST
- Notificación por **WhatsApp** usando Twilio o la API de Meta
- Panel de leads en tiempo real con WebSockets
- Scoring automático de leads según presupuesto/zona
- Despliegue de n8n en **Google Cloud Platform (GCP)** para producción
