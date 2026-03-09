# 📰 news-digest-n8n

> Workflow de prueba de concepto en n8n: recibe noticias scrapeadas, las resume con IA local, genera un PDF y lo distribuye por Telegram y correo.

---

## ¿Qué hace este flujo?

1. **Recibe datos** de un scraper vía Webhook (o los simula con un nodo Code de prueba)
2. **Separa** cada noticia individualmente para no sobrecargar a la IA
3. **Resume** cada noticia con un AI Agent usando Ollama (llama3.1) con un prompt estricto de formato
4. **Agrupa** los resúmenes en un solo array
5. **Genera un PDF** con diseño de tarjetas usando HTML + Gotenberg
6. **Distribuye** el PDF por Telegram y Gmail simultáneamente

---

## Diagrama del flujo

```
[Webhook / Manual Trigger]
        │
        ▼
[Code — Simulador de scraper]
        │
        ▼
[Split Out — una noticia por item]
        │
        ▼
[AI Agent — Ollama llama3.1]
        │
        ▼
[Aggregate — reagrupa los resúmenes]
        │
     ┌──┴──────────────────┐
     │ (bypass para tests) │
     ▼                     ▼
[Flujo sin IA]      (viene del Aggregate)
     └──────────┬──────────┘
                ▼
    [Code — Genera HTML → binario]
                │
                ▼
    [HTTP Request — Gotenberg → PDF]
                │
        ┌───────┴───────┐
        ▼               ▼
   [Telegram]        [Gmail]
```

---

## Modos de ejecución

### Flujo completo (con IA)
Activa el nodo **"Flujo completo"** (Manual Trigger). Pasa por el simulador de scraping → Split Out → AI Agent → Aggregate → HTML → PDF → envío.

### Flujo sin IA (para tests)
Activa el nodo **"Flujo sin IA"**. Bypasea todo el bloque de IA e inyecta directamente los resúmenes ya formateados, conectándose al nodo de generación de HTML. Útil para probar el PDF y el envío sin gastar tiempo de inferencia.

---

## Requisitos

### Servicios (Docker Compose)
```yaml
services:
  n8n:        # Orquestador
  ollama:     # LLM local (llama3.1)
  gotenberg:  # Conversión HTML → PDF
```

### Credenciales necesarias en n8n
| Servicio | Tipo |
|---|---|
| Ollama | URL local (`http://ollama:11434`) |
| Telegram | Bot Token |
| Gmail | OAuth2 |

---

## Instalación

```bash
# 1. Clona el repositorio
git clone https://github.com/alejandromolina-aircury/news-digest-n8n.git
cd news-digest-n8n

# 2. Levanta los servicios
docker compose up -d

# 3. Importa el workflow en n8n
# n8n UI → Workflows → Import → selecciona NewsDigest.json

# 4. Configura las credenciales en n8n (Ollama, Telegram, Gmail)

# 5. Descarga el modelo en Ollama
docker exec -it rag_ollama ollama pull llama3.1
```

---

## Estructura del repositorio

```
news-digest-n8n/
├── My_workflow.json     # Workflow exportado de n8n
├── docker-compose.yml   # Servicios necesarios
└── README.md
```

---

## Formato de entrada del Webhook

Si quieres alimentar el flujo desde un scraper real, envía un POST al webhook:

```bash
curl -X POST http://localhost:5678/webhook/728c25ef-bdcd-4229-889a-a7d3861f0b57 \
  -H "Content-Type: application/json" \
  -d '{
    "noticias": [
      {
        "id": 1,
        "titulo": "Título de la noticia",
        "categoria": "Tecnología",
        "contenido": "Texto completo del artículo..."
      }
    ]
  }'
```

---

## Formato de salida del AI Agent

El prompt fuerza al modelo a responder siempre con esta estructura:

```
{EMOJI} **{Título optimizado}**

- {Qué ha ocurrido}
- {Por qué importa}
- {Impacto o próximo paso}

🔗 Leer más: {url}
```

Si el contenido es insuficiente (<100 caracteres), el agente responde `[NOTICIA DESCARTADA - Contenido insuficiente]` y se descarta automáticamente.

---

## Notas

- Este workflow es un **prototipo / prueba de concepto**, no está preparado para producción tal cual.
- El nodo **"Flujo sin IA"** debe desconectarse del Aggregate cuando se usa el flujo completo, y reconectarse cuando se quiere testear sin IA.
- Gotenberg debe estar corriendo y accesible en `http://gotenberg:3000` dentro de la red Docker.
- El PDF se puede descargar directamente desde el output binario del nodo HTTP Request en la UI de n8n.