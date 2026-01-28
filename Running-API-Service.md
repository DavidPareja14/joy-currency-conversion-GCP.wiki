# Running the API Service

This page explains how to run the API Service both locally and in production on Compute Engine.

---

## Local Development

### Prerequisites

- Docker and Docker Compose installed
- `.env` file configured in the root directory

### Environment Setup

Create a `.env` file in the root directory:

```bash
# Exchange Rates API
EXCHANGE_RATES_API_KEY=your_api_key_here

# Database (local MySQL)
DB_HOST=mysql
DB_PORT=3306
DB_USER=app
DB_PASSWORD=app_password
DB_NAME=currency_conversion
```

**⚠️ Note**: This file is in `.gitignore` and should never be committed.

### Running with Docker Compose

#### Option 1: Run API Service Only

From the root directory:

```bash
docker-compose up
```

This starts:
- API Service on port `8080`
- MySQL database on port `3306`

#### Option 2: Run All Services (API + Worker)

From the root directory:

```bash
docker-compose up
```

This starts:
- API Service on port `8080`
- Worker Service on port `8081`
- MySQL database on port `3306`

### Verify It's Running

```bash
# Health check
curl http://localhost:8080/convert

# Expected response
{
  "from": "EUR",
  "to": "COP",
  "rate": 4523.45,
  "date": "2026-01-26",
  "timestamp": 1706227200
}
```

### View Logs

```bash
# All services
docker-compose logs -f

# API service only
docker-compose logs -f currency-converter
```

### Stop Services

```bash
docker-compose down
```

---

## Production Deployment (Compute Engine)

### Prerequisites

- Compute Engine VM created and running
- Cloud SQL instance configured with private IP
- Cloud SQL Proxy installed and running on the VM
- Service account with proper IAM roles

### Deployment Steps

#### 1. SSH into the VM

```bash
gcloud compute ssh currency-converter-vm --zone=us-central1-a
```

#### 2. Clone the Repository

```bash
cd /opt
sudo git clone <your-repo-url> app
cd app
```

#### 3. Deploy with Docker Compose

```bash
sudo docker compose -f docker-compose.prod.yml up -d --build
```

The `-d` flag runs containers in detached mode (background).

#### 4. Verify Deployment

```bash
# Check container status
sudo docker compose -f docker-compose.prod.yml ps

# View logs
sudo docker compose -f docker-compose.prod.yml logs -f
```

Expected log output:

```
🚀 Iniciando aplicación en modo: production
📦 Configurando Cloud SQL (producción)
🔐 Obteniendo 'DB_USER' desde Secret Manager
✅ Secreto 'DB_USER' obtenido correctamente
🔐 Obteniendo 'DB_PASSWORD' desde Secret Manager
✅ Secreto 'DB_PASSWORD' obtenido correctamente
📡 DSN Cloud SQL: app@unix(/cloudsql/...))/currency_conversion
🔌 Conectando a MySQL...
✅ Conexión a MySQL establecida
🔧 Inicializando esquema de base de datos...
✅ Esquema inicializado correctamente
🚀 Servidor escuchando en :8080 (ambiente: production)
```

#### 5. Test the Endpoint

From your local machine:

```bash
# Replace with your VM's external IP
curl http://EXTERNAL_IP:8080/convert
```

---

## Production Configuration

### docker-compose.prod.yml

```yaml
services:
  currency-converter:
    build: .
    ports:
      - "8080:8080"
    environment:
      - PORT=8080
      - GCP_PROJECT_ID=joy-currency-conversion
      - DB_NAME=currency_conversion
      - CLOUD_SQL_CONNECTION_NAME=joy-currency-conversion:us-central1:currency-conversion-db
    volumes:
      - /cloudsql:/cloudsql  # Mounts Cloud SQL Proxy socket
```

### How It Works

1. **Environment Detection**: The app detects it's in production by checking for `GCP_PROJECT_ID`
2. **Secret Manager**: Automatically fetches secrets (`DB_USER`, `DB_PASSWORD`, `EXCHANGE_RATES_API_KEY`)
3. **Cloud SQL Connection**: Connects via Unix socket at `/cloudsql/[CONNECTION_NAME]`
4. **Schema Initialization**: Creates tables if they don't exist

---

## Updating the Application

### 1. Pull Latest Changes

```bash
cd /opt/app
sudo git pull origin main
```

### 2. Rebuild and Restart

```bash
sudo docker compose -f docker-compose.prod.yml up -d --build
```

The `--build` flag forces a rebuild of the image with the latest code.

### 3. Verify Update

```bash
sudo docker compose -f docker-compose.prod.yml logs -f
```

---

## Managing the Service

### Start Services

```bash
sudo docker compose -f docker-compose.prod.yml up -d
```

### Stop Services

```bash
sudo docker compose -f docker-compose.prod.yml down
```

### Restart Services

```bash
sudo docker compose -f docker-compose.prod.yml restart
```

### View Container Status

```bash
sudo docker compose -f docker-compose.prod.yml ps
```

### Access Container Shell

```bash
sudo docker compose -f docker-compose.prod.yml exec currency-converter sh
```

---

## Troubleshooting

### Application Won't Start

**Check logs**:
```bash
sudo docker compose -f docker-compose.prod.yml logs currency-converter
```

**Common issues**:
- Cloud SQL Proxy not running: `sudo systemctl status cloud-sql-proxy`
- Missing secrets: Verify secrets exist in Secret Manager
- IAM permissions: Ensure service account has `Secret Manager Secret Accessor` and `Cloud SQL Client` roles

### Database Connection Fails

**Verify socket exists**:
```bash
ls -la /cloudsql/
```

**Check proxy logs**:
```bash
sudo journalctl -u cloud-sql-proxy -n 50 --no-pager
```

**Test connection manually**:
```bash
mysql -u app -p \
  --socket=/cloudsql/joy-currency-conversion:us-central1:currency-conversion-db \
  currency_conversion
```

### Port Already in Use

**Check what's using port 8080**:
```bash
sudo lsof -i :8080
```

**Stop conflicting service**:
```bash
sudo docker compose -f docker-compose.prod.yml down
```

---

## Firewall Rules

To access the API from the internet, ensure firewall rules allow traffic on port 8080:

```bash
gcloud compute firewall-rules create allow-api-8080 \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=0.0.0.0/0
```

**⚠️ Security Note**: For production, restrict `--source-ranges` to specific IPs or use a load balancer with Cloud Armor.