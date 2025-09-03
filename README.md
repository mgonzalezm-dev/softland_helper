# softland_helper

## Descripcion
softland_helper es un MVP de consulta en lenguaje natural para Softland que expone, de forma segura y estandarizada, datos solo lectura de productos, inventario y precios a través de una API FastAPI (Python 3.11+). La integración con Softland funciona en dos contextos: On-Premise (consultas parametrizadas vía SQL Server con ODBC 18 y usuario de solo lectura) o Cloud (consumiendo el API Gateway del proveedor con Bearer token), normalizando ambos hacia los mismos contratos HTTP. El proyecto publica 3 endpoints (/productos, /inventario, /precios), incluye validación de parámetros, caché corto, rate-limit por API Key y observabilidad lista para producción básica (/health, /ready, /metrics, /version). La seguridad se basa en HTTPS + header X-API-Key, principio de mínimo privilegio en la BD y logs estructurados con correlation-id; las respuestas son deterministas y no inventan datos. Para el chat, puede conectarse en minutos mediante ChatGPT Actions usando el OpenAPI generado, o integrarse con el SDK de OpenAI (function/tool calling) desde un orquestador propio.

---

## Tabla de contenidos
- [Objetivo](#objetivo)
- [Arquitectura](#arquitectura)
- [Alcance (MVP)](#alcance-mvp)
- [Requisitos previos](#requisitos-previos)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Variables de entorno](#variables-de-entorno)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Capa de datos](#capa-de-datos)
- [API HTTP (contratos)](#api-http-contratos)
- [Ejemplos de requests/responses](#ejemplos-de-requestsresponses)
- [Seguridad](#seguridad)
- [Observabilidad](#observabilidad)
- [OpenAPI y ChatGPT Actions](#openapi-y-chatgpt-actions)
- [Pruebas](#pruebas)
- [Despliegue](#despliegue)
- [Operación](#operación)
- [Checklist de aceptación](#checklist-de-aceptación)
- [Roadmap post-MVP](#roadmap-post-mvp)
- [Licencia](#licencia)

---

## Objetivo
Proveer un **chatbot consultivo** que responda preguntas como:
- “¿Cual es el Stock del SKU `ABC-123` en Bodega Norte?”
- “¿Cual es el Precio del SKU `ABC-123` para el cliente `RUT-XYZ`?”
- “Búscame ‘notebook 16GB’”

El bot **no inventa datos** y siempre responde con **información real de Softland** mediante una **API intermedia**.

---

## Arquitectura

```
[Usuario] —ChatGPT (Action)—
               │  (OpenAPI + X-API-Key)
               ▼
        [softland_helper API]  ← FastAPI
               │
       ┌───────┴─────────┐
       │                 │
 [On-Prem: SQL Server]   [Cloud: API Softland]
  (RO via ODBC 18)         (Bearer token)
```

- **API intermedia** estandariza y protege el acceso (solo lectura, validación, cache, rate-limit, auditoría).
- **LLM**: ChatGPT Actions (o SDK de OpenAI si prefieres integrar el LLM en backend).

---

## Alcance (MVP)
- **Endpoints**: `/productos`, `/inventario`, `/precios`.
- **Lectura únicamente** (sin escrituras).
- **Seguridad**: `X-API-Key` + HTTPS + rate-limit.
- **Observabilidad**: `/health`, `/ready`, `/metrics`, `/version`.
- **Tiempo de respuesta típico**: < 1–2 s en consultas comunes.

---

## Requisitos previos
**Comunes**
- Python **3.11+**.
- TLS/HTTPS (dominio o túnel temporal: Cloudflare Tunnel/ngrok).

**On-Prem Softland (SQL Server)**
- Acceso a **SQL Server** con **usuario de solo lectura**.
- **Microsoft ODBC Driver 18** + `pyodbc` (Linux requiere `unixODBC`).

**Softland Cloud (alternativa)**
- **Base URL** y **token** del API Gateway (Bearer).

---

## Estructura del proyecto
```
softland_helper/
├── .env.example
├── .gitignore
├── Dockerfile
├── Makefile
├── README.md
├── docker-compose.yml
├── openapi.yaml
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── requirements.txt
│   ├── core/
│   │   ├── __init__.py
│   │   ├── cache.py
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── logging_conf.py
│   │   ├── rate_limit.py
│   │   └── security.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── models.py
│   ├── observability/
│   │   ├── __init__.py
│   │   ├── health.py
│   │   └── metrics.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── inventario.py
│   │   ├── precios.py
│   │   └── productos.py
│   └── utils/
│       ├── __init__.py
│       ├── deps.py
│       └── errors.py
└── tests/
    ├── __init__.py
    ├── test_inventario.py
    ├── test_precios.py
    └── test_productos.py
```

---

## Variables de entorno
Crea `.env` (usa `.env.example` como guía):

```dotenv
APP_ENV=dev
PORT=8080
API_KEY=pon_una_llave_larga

# On-Prem (SQL Server)
SQL_HOST=SERVIDOR_SQL
SQL_DB=SoftlandDB
SQL_USER=usuario_ro
SQL_PASS=********
SQL_ENCRYPT=true
SQL_TRUST_CERT=true

# Softland Cloud (si aplica)
USE_SOFTLAND_CLOUD=false
SOFTLAND_API_BASE=https://api.softlandcloud.tld
SOFTLAND_API_TOKEN=Bearer xxxxx

# Rendimiento/operación
REQUEST_TIMEOUT_SECONDS=10
DB_QUERY_TIMEOUT_SECONDS=10
CACHE_TTL_SECONDS=45
READINESS_CHECK_SQL=SELECT 1
DEFAULT_CURRENCY=CLP
TIMEZONE=UTC

# Cache opcional
REDIS_URL=redis://localhost:6379/0
```

---

## Instalación y ejecución

**Con `pip`**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install fastapi "uvicorn[standard]" pydantic sqlmodel sqlalchemy pyodbc python-dotenv structlog fastapi-cache2 redis slowapi httpx prometheus-client
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

**Con Docker (recomendado en Linux/ODBC)**
```bash
docker build -t softland_helper:latest .
docker run --env-file .env -p 8080:8080 softland_helper:latest
```

**Con Docker Compose (API + Redis)**
```bash
docker compose up --build
```

---

## Capa de datos

### On-Prem (SQL Server)
Crear estas **vistas** (o SPs) con **solo** las columnas requeridas. Recomendado: índices en `SKU`, (`SKU`,`Bodega`), (`SKU`,`Lista`), (`SKU`,`ClienteId`).

```sql
CREATE VIEW dbo.vwProductos AS
SELECT p.Id AS id, p.SKU AS sku, p.Nombre AS nombre, p.Unidad AS unidad, p.Categoria AS categoria
FROM dbo.TABLA_PRODUCTOS p;

CREATE VIEW dbo.vwInventario AS
SELECT i.SKU AS sku, i.Bodega AS bodega, i.Stock AS stock
FROM dbo.TABLA_INVENTARIO i;

CREATE VIEW dbo.vwPrecios AS
SELECT pr.SKU AS sku, pr.Lista AS lista, pr.ClienteId AS cliente_id,
       pr.PrecioNeto AS precio_neto, pr.Impuesto AS impuesto, pr.Moneda AS moneda
FROM dbo.TABLA_PRECIOS pr;
```

### Softland Cloud
No se usa SQL. `app/db.py` consumirá el **API de Softland** con `httpx` (Bearer) y normalizará las respuestas a los mismos contratos.

---

## API HTTP (contratos)

### `GET /productos`
**Query**: `sku` **o** `texto` (uno es obligatorio), `limit<=50`, `offset` opcional  
**200** → `Producto[]` • **400** parámetros inválidos • **404** sin resultados
```json
[
  { "id": 101, "sku": "ABC-123", "nombre": "Notebook 16GB", "unidad": "UN", "categoria": "Tecnología" }
]
```

### `GET /inventario`
**Query**: `sku` (obligatorio), `bodega` opcional  
**200** → `Inventario` • **400** parámetros • **404** sin stock
```json
{
  "sku": "ABC-123",
  "stock_total": 37,
  "detalle": [
    { "bodega": "CENTRO", "stock": 12 },
    { "bodega": "NORTE", "stock": 25 }
  ]
}
```

### `GET /precios`
**Query**: `sku` (obligatorio) y **uno** de: `lista` **o** `cliente`  
**Regla**: prioridad **cliente > lista**  
**200** → `Precio` • **400** parámetros • **404** sin precio
```json
{
  "sku": "ABC-123",
  "lista": "MAYORISTA",
  "cliente": null,
  "precio_neto": 459990.00,
  "impuesto": 87498.10,
  "moneda": "CLP"
}
```

### Errores estándar
Formato:
```json
{ "code": "BAD_REQUEST", "message": "sku requerido", "details": null, "request_id": "e6c2..." }
```
Códigos: `400`, `404`, `429`, `500`, `401` (auth).

---

## Ejemplos de requests/responses

**Productos por SKU**
```bash
curl -H "X-API-Key: $API_KEY" "https://api.tu-dominio.com/productos?sku=ABC-123"
```

**Productos por texto**
```bash
curl -H "X-API-Key: $API_KEY" "https://api.tu-dominio.com/productos?texto=notebook&limit=10&offset=0"
```

**Inventario**
```bash
curl -H "X-API-Key: $API_KEY" "https://api.tu-dominio.com/inventario?sku=ABC-123&bodega=NORTE"
```

**Precios (por cliente)**
```bash
curl -H "X-API-Key: $API_KEY" "https://api.tu-dominio.com/precios?sku=ABC-123&cliente=RUT-XYZ"
```

---

## Seguridad
- **Autenticación**: header `X-API-Key` (rotación mensual recomendada).
- **Autorización** (post-MVP): por rol (bodega/listas permitidas).
- **TLS/HTTPS** obligatorio. Prohibido HTTP (redirige 80→443).
- **Rate-limit**: p. ej., **60 req/min** por API Key.
- **Validación**: SKU regex `^[A-Za-z0-9._-]{1,32}$`; sanitizar entradas.
- **Principio de mínimo privilegio** en SQL (usuario RO).
- **Logs** sin PII; enmascarar credenciales.

---

## Observabilidad
- **Health**: `/health` (vivo), `/ready` (DB/Softland OK, ejecuta `READINESS_CHECK_SQL`).
- **Métricas**: `/metrics` (Prometheus): RPS, latencia p95, 4xx/5xx, cache hit ratio, fallos DB.
- **Versionado**: `/version` (commit y fecha build).
- **Logging**: `structlog` JSON + **correlation-id** (request_id), timestamps **UTC**.

---

## OpenAPI y ChatGPT Actions

1) Levanta el servicio:
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

2) Exporta **OpenAPI**:
```bash
curl -s http://localhost:8080/openapi.json > openapi.json
```

3) En **ChatGPT (Create a GPT → Actions)**:
- Sube el `openapi.json` (o conviértelo a YAML).
- Configura **Security**: Header `X-API-Key`.
- Instrucciones del sistema (sugerido):
  - “No inventes datos. Si falta `sku`, `bodega`, `lista` o `cliente`, pídelo. Devuelve siempre bodega, moneda e impuesto. Para `/precios`, prioridad cliente > lista.”

*(Alternativa)* Integrar **openai-python** y definir **Tools/Function Calling** en tu backend en lugar de Actions.

---

## Pruebas
- **Manual (curl/Postman/Bruno)**: casos felices y bordes (SKU inexistente, bodega sin stock, cliente sin lista, 400 por parámetros, 429 por rate-limit).
- **Automatizadas (pytest)**:
```bash
pytest -q
```
- Tests de contrato (200/400/404/429/500), validación de regex, serialización **Decimal**, timeouts y reintentos mockeados.

---

## Despliegue

**Docker + NGINX (Linux)**
- `proxy_read_timeout 15s`, TLS 1.2+, ciphers modernos.
- Upstream a `localhost:8080`.
- Healthcheck Docker hacia `/ready`.

**IIS (Windows)**
- URL Rewrite + ARR como reverse proxy.
- Certificado TLS válido.

**Exposición temporal**
- **Cloudflare Tunnel** o **ngrok** (restringe por IP si es posible + `X-API-Key`).

---

## Operación
- **Alertas**: caída `/ready`, p95 > 2 s, tasa 5xx > umbral.
- **Retención de logs**: 7–14 días (MVP) + rotación.
- **Rotación de secretos**: `API_KEY` mensual; tokens Softland con política del proveedor.
- **Backups**: no aplica a app (stateless); versiona vistas/SP.

---

## Checklist de aceptación
- `/productos` por **sku** y por **texto** (con `limit/offset`).
- `/inventario` consolida `stock_total` y lista por bodega.
- `/precios` respeta prioridad **cliente > lista** y retorna `moneda` + `impuesto`.
- Errores uniformes y auditables con `request_id`.
- `/health`, `/ready`, `/metrics`, `/version` operativos.
- **OpenAPI** probado en **ChatGPT Actions** con auth por header.
- Latencia típica **< 2 s** y rate-limit efectivo.

---

## Licencia
Este proyecto se entrega como **plantilla MVP**; adapta licenciamiento según políticas internas del cliente y dependencias usadas.

---

> **Listo para empezar**: con `.env` configurado, vistas creadas y TLS disponible (o túnel), puedes levantar `softland_helper` hoy y conectar **ChatGPT Actions** en menos de una hora.
