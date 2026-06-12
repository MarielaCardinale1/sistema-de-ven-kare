# Sistema Automático de Ventas

Reemplazo de ManyChat y Calendly con sistema propio. Costo de licencias: **$0/mes**.

**Flujo:** comentario/DM en Meta → respuesta automática → captura de email en el chat → lead en Google Sheets → propuesta por Gmail → link de agenda (Google Calendar).

## Arquitectura

```
Instagram / Messenger / WhatsApp
        │  (webhooks Meta, gratis)
        ▼
Cloudflare Worker  ──────  responde DMs, comment-to-DM, captura email
        │
        ▼
Google Apps Script ──────  orquestador 24/7 en la nube de Google
   │         │        │
   ▼         ▼        ▼
 Sheets    Gmail   Calendar
 (CRM)  (propuestas) (agenda propia, Fase 3)
```

## Stack (todo gratis)

| Componente | Herramienta |
|---|---|
| Mensajería Meta | Graph API / Messenger / WA Cloud API |
| Webhook | Node.js en Cloudflare Workers (100k req/día free) |
| Orquestación | Google Apps Script (triggers gratis, sin servidor) |
| CRM | Google Sheets |
| Email | Gmail API (~500 mails/día) |
| Agenda | Google Calendar API + página propia |
| IA agentes | Gemini API free tier |
| Emails prospectos | Captura en chat + Hunter.io free |

## Estructura del repo

```
├── README.md              ← este archivo (propuesta completa abajo)
├── fase-1/
│   ├── GUIA-FASE-1.md     ← guía paso a paso de despliegue
│   ├── webhook/           ← Cloudflare Worker (Node.js)
│   │   ├── wrangler.toml
│   │   └── src/index.js
│   └── apps-script/
│       └── Code.gs        ← CRM + envío de propuesta
├── fase-2/                ← follow-ups y clasificación de respuestas (pendiente)
├── fase-3/                ← agenda propia con Google Calendar (pendiente)
├── fase-4/                ← WhatsApp Cloud API (pendiente)
└── fase-5/                ← agentes de mercado y GEO (pendiente)
```

## Roadmap

| Fase | Entregable | Estado |
|---|---|---|
| 1 | Webhook Meta + captura email + propuesta automática | ✅ código listo, falta desplegar |
| 2 | Follow-ups (2 y 5 días) + clasificación de respuestas | ⬜ |
| 3 | Página de agenda con Google Calendar + recordatorios | ⬜ |
| 4 | WhatsApp Cloud API | ⬜ |
| 5 | Agentes de mercado y GEO + informes automáticos | ⬜ |

## Reglas de plataforma (no negociables)

- Solo se puede escribir a quien escribió primero; ventana de 24 h para respuestas libres.
- Límite ~200 mensajes automáticos/hora en Instagram (el worker debe encolar si se viraliza un post).
- Nada de scraping de LinkedIn ni Meta (suspenden cuentas): la captura de emails es **dentro del chat, consentida**.
- App de Meta requiere revisión para uso público (días de demora — iniciarla temprano).

## Prospección (sin scraping)

1. **Comment-to-DM**: palabra clave en posts propios → DM automático → email en el chat.
2. Participación en cuentas del nicho para que escriban primero.
3. Complemento: crawler propio de webs de prospectos (mailto:) + Hunter.io free (25/mes).
4. Descartado: API de Google Maps (cara), scraping LinkedIn/Meta (riesgo).

## Agentes de investigación (Fase 5)

- **Mercado**: monitorea competidores, precios, contenido que funciona; informe semanal por mail.
- **GEO** (Generative Engine Optimization): analiza visibilidad en respuestas de IA (ChatGPT, Gemini, AI Overviews) + mapeo de prospectos por zona; informe quincenal.
- Corren como tareas programadas gratis (Apps Script o GitHub Actions) con Gemini API free tier.

## Cómo arrancar (para el equipo)

1. Leer `fase-1/GUIA-FASE-1.md` y seguirla en orden (Google → Meta → Cloudflare → conexión → prueba).
2. Los textos del bot se editan en `fase-1/webhook/src/index.js` (objeto `MSG`).
3. El texto de la propuesta se edita en `fase-1/apps-script/Code.gs` (`cuerpoPropuesta()`).
4. Secretos (tokens) **nunca** se commitean: van con `npx wrangler secret put`.

## Documento de referencia

La propuesta formal para presentar está en `Propuesta - Sistema Automático de Ventas.docx`.
