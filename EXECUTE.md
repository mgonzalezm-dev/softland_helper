# EXECUTE.md — softland_helper

Guía operativa **paso a paso** para ejecutar el MVP **softland_helper** (Python + FastAPI + SQL Server/Softland + OpenAI).  
Incluye comandos, flujos de prueba, despliegue y **runbook de troubleshooting**.

> Requisitos previos: contar con el repo `softland_helper` (con su README.md), credenciales de **SQL Server (RO)** o **API Softland Cloud**, y acceso de red saliente a **443**.

---

## 0) Checklist inicial

- [ ] Tienes el archivo **.env** (creado desde `.env.example`) con: `API_KEY`, `SQL_*` *o* `SOFTLAND_API_*`, timeouts, moneda, etc.
- [ ] (On-Prem) Existen las **vistas** `vwProductos`, `vwInventario`, `vwPrecios` (o SP equivalentes) con **índices** recomendados.
- [ ] **TLS/HTTPS** disponible (dominio) o un **túnel temporal** (Cloudflare Tunnel/ngrok).
- [ ] ODBC Driver **18** instalado si vas a conectarte a SQL Server desde Linux/Windows.
- [ ] Puerto local **8080** libre.

---

## 1) Configurar variables de entorno

```bash
# Dentro del directorio del proyecto
cp .env.example .env
# Edita .env con tus valores: API_KEY, SQL_*, USE_SOFTLAND_CLOUD, etc.
```

Valores clave en `.env` (resumen):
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

# Softland Cloud (alternativa)
USE_SOFTLAND_CLOUD=false
SOFTLAND_API_BASE=https://api.softlandcloud.tld
SOFTLAND_API_TOKEN=Bearer xxxxx

# Operación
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

## 2) Preparar la capa de datos (On-Prem)

> Si usas **Softland Cloud**, salta a la sección de ejecución (no necesitas SQL).

Crear **vistas** (ajusta nombres/joins a tus tablas reales):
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

Índices recomendados: `SKU`, (`SKU`,`Bodega`), (`SKU`,`Lista`), (`SKU`,`ClienteId`).

---

## 3) Opción A — Ejecutar con Docker (recomendada)

> La imagen instala **ODBC 18** y dependencias (según el `Dockerfile`).

```bash
# Construir imagen
docker build -t softland_helper:latest .

# Ejecutar contenedor (API en :8080)
docker run --rm -p 8080:8080 --env-file .env --name softland_helper softland_helper:latest

# Ver logs
docker logs -f softland_helper
```

### Con Redis opcional (cache)
```bash
docker compose up --build
docker compose ps
docker compose logs -f
```

---

## 4) Opción B — Ejecutar local con Python (pip)

### 4.1 Instalar ODBC 18 (si On-Prem con SQL Server)

**Linux (Debian/Ubuntu):**
```bash
sudo apt-get update
sudo apt-get install -y curl gnupg unixodbc-dev
curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
source /etc/os-release
echo "deb [arch=amd64] https://packages.microsoft.com/config/$ID/$VERSION_ID/prod.list" | sudo tee /etc/apt/sources.list.d/mssql-release.list
sudo apt-get update
sudo ACCEPT_EULA=Y apt-get install -y msodbcsql18
```

**Windows:**
- Instala **ODBC Driver 18 for SQL Server** (MSI oficial).
- Abre `odbcad32.exe` → pestaña **Drivers** → verifica **ODBC Driver 18 for SQL Server**.

### 4.2 Crear venv, instalar dependencias y correr
```bash
python -m venv .venv
# Linux/Mac
source .venv/bin/activate
# Windows (PowerShell)
# .\.venv\Scripts\Activate.ps1

pip install -U pip
pip install fastapi "uvicorn[standard]" pydantic sqlmodel sqlalchemy pyodbc python-dotenv structlog fastapi-cache2 redis slowapi httpx prometheus-client

# Levantar API
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

---

## 5) Probar endpoints (curl)

```bash
# Productos por SKU
curl -H "X-API-Key: $(grep API_KEY .env | cut -d= -f2)" "http://localhost:8080/productos?sku=ABC-123"

# Productos por texto
curl -H "X-API-Key: $(grep API_KEY .env | cut -d= -f2)" "http://localhost:8080/productos?texto=notebook&limit=10&offset=0"

# Inventario
curl -H "X-API-Key: $(grep API_KEY .env | cut -d= -f2)" "http://localhost:8080/inventario?sku=ABC-123"

# Precios por lista
curl -H "X-API-Key: $(grep API_KEY .env | cut -d= -f2)" "http://localhost:8080/precios?sku=ABC-123&lista=MAYORISTA"

# Health/Ready/Metrics/Version
curl "http://localhost:8080/health"
curl "http://localhost:8080/ready"
curl "http://localhost:8080/metrics"
curl "http://localhost:8080/version"
```

> Consejo: prueba con **5 SKUs**, **2 bodegas**, **1 lista** y **1 cliente** para validar los principales flujos.

---

## 6) Exponer temporalmente con túnel (si no tienes DNS/SSL)

**Cloudflare Tunnel**
```bash
cloudflared tunnel --url http://localhost:8080
# Obtendrás una URL https://xxxxx.trycloudflare.com
```

**ngrok**
```bash
ngrok http 8080
# Obtendrás una URL https://xxxxx.ngrok.io
```

> Recuerda: el cliente/Action debe enviar `X-API-Key`.

---

## 7) Exportar OpenAPI y configurar ChatGPT Actions

```bash
# Exportar OpenAPI (JSON)
curl -s http://localhost:8080/openapi.json > openapi.json
```

En **ChatGPT (Create a GPT → Actions)**:
- Sube `openapi.json` (o YAML).
- Configura **Security**: Header `X-API-Key`.
- Instrucciones del sistema (sugerido):
  - “No inventes datos. Si falta `sku`, `bodega`, `lista` o `cliente`, pídelo. Devuelve siempre bodega, moneda e impuesto. En `/precios`, prioridad cliente > lista.”

---

## 8) Tests automatizados (si están creados)

```bash
pytest -q
```

- Cubre 200/400/404/429/500, validación de regex, serialización **Decimal**, y mocks de timeouts/reintentos.

---

## 9) Runbook de troubleshooting

### A) La API no inicia / fallo al arrancar
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8080 --log-level debug
```
- Verifica `.env` (valores obligatorios).
- En Docker: `docker logs -f softland_helper` para stacktrace.
- Revisa que el **puerto 8080** esté libre.

### B) Error ODBC / pyodbc (Linux)
**Síntomas:** `Data source name not found`, `No module named 'pyodbc'`.
```bash
odbcinst -q -d   # Debe listar "ODBC Driver 18 for SQL Server"
sudo ACCEPT_EULA=Y apt-get install -y msodbcsql18 unixodbc-dev
pip install --force-reinstall pyodbc
```
- Asegura que la cadena de conexión usa **Driver 18** y respeta `SQL_ENCRYPT`/`SQL_TRUST_CERT`.

### C) No conecta a SQL Server
**Síntomas:** `Login failed`, `timeout`.
```bash
# Si tienes sqlcmd:
sqlcmd -S SERVIDOR_SQL -U usuario_ro -P '****' -Q "SELECT 1"
# O prueba el puerto:
nc -vz SERVIDOR_SQL 1433
```
- Verifica firewall, credenciales RO y permisos sobre las **vistas**.
- Ajusta `Encrypt/TrustServerCertificate` según tu TLS.

### D) 401 Unauthorized
- Falta/incorrecto header `X-API-Key`.
- En Actions: configura **Security → Header X-API-Key** con el valor del `.env`.

### E) 404 / 400
- **400**: parámetros obligatorios ausentes (p. ej., `/precios` requiere `sku` y `lista` **o** `cliente`).  
- **404**: sin filas (SKU inexistente, bodega sin stock, cliente sin precio).  
- Verifica que las **vistas** proyecten columnas con los **aliases** esperados.

### F) 429 Too Many Requests
- Subiste el tráfico; ajusta el umbral del **rate-limit** (por API Key) o espera ventana.

### G) CORS (si hay front web)
- Restringe/agrega el origen en la configuración CORS de `app/main.py`.

### H) TLS / proxy inverso
- NGINX/IIS deben reenviar a `localhost:8080` (o el puerto configurado) y usar **certificado válido**.
- Ajusta timeouts del proxy, ej.: `proxy_read_timeout 15s`.

### I) Lento (>2 s) / timeouts
- Añade **índices** en SQL y valida uso de **vistas**.
- Activa **cache** (Redis si hay concurrencia).
- Revisa `.env`: `REQUEST_TIMEOUT_SECONDS`, `DB_QUERY_TIMEOUT_SECONDS` (10–15s).

### J) Docker no levanta / falla ODBC
```bash
docker build --no-cache -t softland_helper:latest .
docker run --rm -p 8080:8080 --env-file .env softland_helper:latest
docker logs -f softland_helper
```
- Verifica que el `Dockerfile` instaló `msodbcsql18` correctamente.

### K) ChatGPT Actions falla (401/422)
- Sube el **openapi.json** actualizado.
- Security: Header `X-API-Key` seteado.
- Repite la llamada con `curl`. Si con `curl` funciona, ajusta la config del Action.

---

## 10) Comandos útiles extra

```bash
# Dev con reload
uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload

# Exportar OpenAPI a YAML (si tienes yq)
curl -s http://localhost:8080/openapi.json > openapi.json
cat openapi.json | yq -P > openapi.yaml

# Monitorizar /ready
watch -n 2 "curl -s http://localhost:8080/ready"
```

---

## 11) Resumen “happy path”

1. Copia y ajusta `.env`.  
2. (On-Prem) Crea **vistas** e **índices**.  
3. Ejecuta con **Docker**:
   ```bash
   docker build -t softland_helper:latest .
   docker run --rm -p 8080:8080 --env-file .env softland_helper:latest
   ```
4. Prueba con `curl` los 3 endpoints.  
5. Exporta `openapi.json` y configura **ChatGPT Actions** con `X-API-Key`.  
6. (Opcional) Exponer por túnel **cloudflared/ngrok**.

---

## 12) Plantillas rápidas (copiar/pegar)

**Docker run (detached)**:
```bash
docker run -d --restart unless-stopped -p 8080:8080 --env-file .env --name softland_helper softland_helper:latest
```

**Docker Compose básico (API + Redis)**:
```yaml
services:
  api:
    build: .
    env_file: .env
    ports: ["8080:8080"]
    depends_on: ["redis"]
  redis:
    image: redis:7
    ports: ["6379:6379"]
```

**Makefile (atajos)**:
```makefile
.PHONY: run dev test openapi build up logs
dev:
	uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
run:
	docker run --rm -p 8080:8080 --env-file .env softland_helper:latest
build:
	docker build -t softland_helper:latest .
up:
	docker compose up --build -d
logs:
	docker compose logs -f
test:
	pytest -q
openapi:
	curl -s http://localhost:8080/openapi.json > openapi.json
```

---

## 13) Contacto y escalamiento

- **Operación**: si `/ready` falla o la latencia p95 > 2s de forma sostenida, escalar a TI (DB/Red).  
- **Seguridad**: rotar `API_KEY` y validar acceso de vistas solo a la cuenta RO.  
- **Evolución** (post-MVP): JWT/roles, Redis productivo, CI/CD con E2E, métricas/alarmas avanzadas.

---

> Con este documento puedes levantar el servicio, diagnosticar problemas típicos y conectar **ChatGPT Actions** en minutos. ¡Éxitos!
