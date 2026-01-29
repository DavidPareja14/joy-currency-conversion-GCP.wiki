<html><head></head><body><h1>Docker Compose Setup</h1>
<p>This page explains how to run all services (API, Worker, and MySQL) locally using Docker Compose.</p>
<hr>
<h2>Overview</h2>
<p>The project includes a <code>docker-compose.yml</code> file that orchestrates all services for local development:</p>
<ul>
<li><strong>API Service</strong>: Main application (port 8080)</li>
<li><strong>Worker Service</strong>: Threshold checker (port 8081)</li>
<li><strong>MySQL Database</strong>: Shared database (port 3306)</li>
</ul>
<p>All services share the same MySQL instance, simulating the Cloud SQL setup in production.</p>
<hr>
<h2>Prerequisites</h2>
<h3>Install Docker Desktop</h3>
<p><strong>macOS</strong>:</p>
<ul>
<li>Download from: https://www.docker.com/products/docker-desktop</li>
<li>Install and start Docker Desktop</li>
<li>Verify: <code>docker --version</code> and <code>docker-compose --version</code></li>
</ul>
<p><strong>Linux</strong>:</p>
<pre><code class="language-bash"># Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
</code></pre>
<hr>
<h2>Environment Configuration</h2>
<h3>API Service <code>.env</code></h3>
<p>Create <code>.env</code> file in the <strong>root directory</strong>:</p>
<pre><code class="language-bash"># Exchange Rates API
EXCHANGE_RATES_API_KEY=your_api_key_here

# Database (Docker MySQL)
DB_HOST=mysql
DB_PORT=3306
DB_USER=app
DB_PASSWORD=app_password
DB_NAME=currency_conversion
</code></pre>
<p><strong>⚠️ Important</strong>: This file is in <code>.gitignore</code> and should never be committed.</p>
<h3>Worker Service <code>.env</code></h3>
<p>Create <code>worker/.env</code> file:</p>
<pre><code class="language-bash"># Server port
PORT=8081

# Database (Docker MySQL)
DB_HOST=mysql
DB_PORT=3306
DB_USER=app
DB_PASSWORD=app_password
DB_NAME=currency_conversion

# Exchange Rates API
EXCHANGE_RATES_API_KEY=your_api_key_here

# Pub/Sub topic (for local testing, can use placeholder)
PUBSUB_TOPIC_ID=currency-threshold-notifications
</code></pre>
<hr>
<h2>Docker Compose Configuration</h2>
<p><strong>File</strong>: <code>docker-compose.yml</code> (root directory)</p>
<pre><code class="language-yaml">services:
  currency-converter:
    build: .
    ports:
      - "8080:8080"
    env_file:
      - .env
    environment:
      - PORT=8080
      - GOOGLE_APPLICATION_CREDENTIALS=/tmp/keys/adc.json
      - PROJECT_ID=joy-currency-conversion
      - DB_HOST=mysql
      - DB_PORT=3306
      - DB_USER=app
      - DB_PASSWORD=app_password
      - DB_NAME=currency_conversion
    volumes:
      - $HOME/.config/gcloud/application_default_credentials.json:/tmp/keys/adc.json:ro
    depends_on:
      - mysql

  worker:
    build: ./worker
    ports:
      - "8081:8081"
    env_file:
      - worker/.env
    environment:
      - PORT=8081
      - DB_HOST=mysql
      - DB_PORT=3306
      - DB_USER=app
      - DB_PASSWORD=app_password
      - DB_NAME=currency_conversion
    depends_on:
      - mysql

  mysql:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=currency_conversion
      - MYSQL_USER=app
      - MYSQL_PASSWORD=app_password
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
</code></pre>
<h3>Key Configuration Points</h3>
<p><strong>Networking</strong>:</p>
<ul>
<li>All services are in the same Docker network (created automatically)</li>
<li>Services communicate using service names (<code>mysql</code>, <code>currency-converter</code>, <code>worker</code>)</li>
<li>Ports are exposed to host machine for external access</li>
</ul>
<p><strong>Dependencies</strong>:</p>
<ul>
<li>API and Worker both <code>depends_on</code> MySQL</li>
<li>Docker Compose starts MySQL first, then API and Worker</li>
</ul>
<p><strong>Data Persistence</strong>:</p>
<ul>
<li><code>mysql_data</code> volume persists database data across container restarts</li>
<li>Data survives <code>docker-compose down</code> (but not <code>docker-compose down -v</code>)</li>
</ul>
<hr>
<h2>Running the Services</h2>
<h3>Start All Services</h3>
<p>From the root directory:</p>
<pre><code class="language-bash">docker-compose up
</code></pre>
<p><strong>What happens</strong>:</p>
<ol>
<li>Builds images for API and Worker (if not already built)</li>
<li>Pulls MySQL 8.0 image (if not already pulled)</li>
<li>Creates network and volume</li>
<li>Starts MySQL</li>
<li>Starts API and Worker once MySQL is ready</li>
<li>Shows combined logs from all services</li>
</ol>
<p><strong>First run</strong>: Takes 2-3 minutes to build images and download MySQL.</p>
<h3>Start in Background (Detached Mode)</h3>
<pre><code class="language-bash">docker-compose up -d
</code></pre>
<p>Services run in the background. View logs separately:</p>
<pre><code class="language-bash">docker-compose logs -f
</code></pre>
<h3>Build and Start</h3>
<p>Force rebuild of images:</p>
<pre><code class="language-bash">docker-compose up --build
</code></pre>
<p>Use this after code changes to rebuild images.</p>
<hr>
<h2>Verifying Services</h2>
<h3>Check Running Containers</h3>
<pre><code class="language-bash">docker-compose ps
</code></pre>
<p>Expected output:</p>
<pre><code>NAME                          STATUS    PORTS
currency-conversion-api-1     Up        0.0.0.0:8080-&gt;8080/tcp
currency-conversion-worker-1  Up        0.0.0.0:8081-&gt;8081/tcp
currency-conversion-mysql-1   Up        0.0.0.0:3306-&gt;3306/tcp
</code></pre>
<h3>Test API Service</h3>
<pre><code class="language-bash">curl http://localhost:8080/convert
</code></pre>
<p>Expected response:</p>
<pre><code class="language-json">{
  "from": "EUR",
  "to": "COP",
  "rate": 4523.45,
  "date": "2026-01-26",
  "timestamp": 1706227200
}
</code></pre>
<h3>Create a Favorite</h3>
<pre><code class="language-bash">curl -X POST http://localhost:8080/favorites \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "currency_origin": "EUR",
    "currency_destination": "COP",
    "threshold": 4500.0
  }'
</code></pre>
<h3>Test Worker Service</h3>
<pre><code class="language-bash">curl -X POST http://localhost:8081/check-thresholds
</code></pre>
<p>Expected response:</p>
<pre><code class="language-json">{
  "message": "thresholds checked successfully",
  "status": "success"
}
</code></pre>
<hr>
<h2>Viewing Logs</h2>
<h3>All Services</h3>
<pre><code class="language-bash">docker-compose logs -f
</code></pre>
<h3>Specific Service</h3>
<pre><code class="language-bash"># API only
docker-compose logs -f currency-converter

# Worker only
docker-compose logs -f worker

# MySQL only
docker-compose logs -f mysql
</code></pre>
<h3>Last N Lines</h3>
<pre><code class="language-bash">docker-compose logs --tail=50 currency-converter
</code></pre>
<hr>
<h2>Stopping Services</h2>
<h3>Stop (Keep Containers)</h3>
<pre><code class="language-bash">docker-compose stop
</code></pre>
<p>Containers are stopped but not removed. Start again with <code>docker-compose start</code>.</p>
<h3>Down (Remove Containers)</h3>
<pre><code class="language-bash">docker-compose down
</code></pre>
<p>Removes containers and network, but <strong>keeps volumes</strong> (database data persists).</p>
<h3>Down with Volumes (⚠️ Deletes Data)</h3>
<pre><code class="language-bash">docker-compose down -v
</code></pre>
<p>Removes everything including database data. Use for a clean slate.</p>
<hr>
<h2>Accessing the Database</h2>
<h3>Using MySQL Client</h3>
<p>If you have <code>mysql</code> client installed:</p>
<pre><code class="language-bash">mysql -h 127.0.0.1 -P 3306 -u app -p
# Password: app_password
</code></pre>
<h3>Using Docker Exec</h3>
<p>Access MySQL from within the container:</p>
<pre><code class="language-bash">docker-compose exec mysql mysql -u app -p currency_conversion
# Password: app_password
</code></pre>
<h3>Common Queries</h3>
<pre><code class="language-sql">-- View all favorites
SELECT * FROM favorite_conversions;

-- Count favorites
SELECT COUNT(*) FROM favorite_conversions;

-- Delete all favorites
DELETE FROM favorite_conversions;
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Port Already in Use</h3>
<p><strong>Error</strong>: <code>Bind for 0.0.0.0:8080 failed: port is already allocated</code></p>
<p><strong>Solution</strong>: Another service is using the port.</p>
<pre><code class="language-bash"># Find process using port 8080
lsof -i :8080

# Kill process
kill -9 &lt;PID&gt;

# Or change port in docker-compose.yml
ports:
  - "8090:8080"  # Use port 8090 on host
</code></pre>
<h3>MySQL Connection Failed</h3>
<p><strong>Error in logs</strong>: <code>Error connecting to MySQL</code></p>
<p><strong>Solutions</strong>:</p>
<ol>
<li>Wait longer - MySQL takes 10-15 seconds to initialize on first run</li>
<li>Check MySQL logs: <code>docker-compose logs mysql</code></li>
<li>Verify credentials match in <code>.env</code> and <code>docker-compose.yml</code></li>
</ol>
<h3>API Key Not Working</h3>
<p><strong>Error</strong>: <code>exchange rates API returned status 401</code></p>
<p><strong>Solution</strong>: Check <code>EXCHANGE_RATES_API_KEY</code> in <code>.env</code> file is correct.</p>
<h3>Container Won't Start</h3>
<p><strong>Error</strong>: <code>cannot start service</code></p>
<p><strong>Solutions</strong>:</p>
<pre><code class="language-bash"># Remove old containers
docker-compose down

# Remove old images
docker-compose down --rmi all

# Rebuild from scratch
docker-compose up --build
</code></pre>
<h3>Database Data Persists Unwantedly</h3>
<p><strong>Issue</strong>: Old test data remains after restart.</p>
<p><strong>Solution</strong>: Remove volume to start fresh:</p>
<pre><code class="language-bash">docker-compose down -v
docker-compose up
</code></pre>
<hr>
<h2>Development Workflow</h2>
<h3>Typical Development Cycle</h3>
<ol>
<li><strong>Make code changes</strong> in <code>main.go</code>, <code>logic.go</code>, or <code>worker/</code> files</li>
<li><strong>Rebuild and restart</strong>:
<pre><code class="language-bash">docker-compose up --build
</code></pre></li>
<li><strong>Test endpoints</strong> with curl or Postman</li>
<li><strong>View logs</strong> to debug:
<pre><code class="language-bash">docker-compose logs -f currency-converter
</code></pre></li>
<li><strong>Repeat</strong> until feature is working</li>
</ol>
<h3>Hot Reload (Advanced)</h3>
<p>For faster iteration without rebuilding:</p>
<p><strong>Option A</strong>: Run services outside Docker during development</p>
<pre><code class="language-bash"># In one terminal
cd /path/to/project
go run main.go logic.go

# In another terminal
cd /path/to/project/worker
go run main.go logic.go notifier.go pubsub_notifier.go
</code></pre>
<p><strong>Option B</strong>: Use volume mounts to sync code (not covered in this guide)</p>
<hr>
<h2>Differences from Production</h2>

Aspect | Local | Production
-- | -- | --
Database | Docker MySQL | Cloud SQL (private IP)
API Deployment | Docker Compose | Compute Engine
Worker Deployment | Docker Compose | Cloud Run
Secrets | .env files | Secret Manager
Networking | Docker network | VPC + VPC Connector
Function | Not running locally | Cloud Functions


<p><strong>Note</strong>: Pub/Sub and Cloud Function are <strong>not</strong> part of local setup. Worker will fail when trying to publish messages locally unless you configure it to use the real Pub/Sub topic (requires GCP credentials).</p>
<hr>
<h2>Testing Worker with Real Pub/Sub (Optional)</h2>
<p>If you want to test the full flow locally including Pub/Sub:</p>
<h3>Setup Application Default Credentials</h3>
<pre><code class="language-bash">gcloud auth application-default login
</code></pre>
<h3>Update <code>worker/.env</code></h3>
<pre><code class="language-bash"># Add GCP project ID
GCP_PROJECT_ID=joy-currency-conversion

# Use real Pub/Sub topic
PUBSUB_TOPIC_ID=currency-threshold-notifications
</code></pre>
<h3>Restart Worker</h3>
<pre><code class="language-bash">docker-compose restart worker
</code></pre>
<p>Now the Worker will publish to the real Pub/Sub topic in GCP, which triggers the Cloud Function.</p>
<p><strong>⚠️ Caution</strong>: This uses production resources. Use for testing only.</p>
<hr>
<h2>Cleanup</h2>
<h3>Remove Everything</h3>
<pre><code class="language-bash"># Stop and remove containers, networks, volumes
docker-compose down -v

# Remove images
docker-compose down --rmi all

# Remove unused Docker resources
docker system prune -a
</code></pre>
<h3>Keep Database Data</h3>
<pre><code class="language-bash"># Stop and remove containers, but keep volumes
docker-compose down
</code></pre>
<p>Data persists in the <code>mysql_data</code> volume. Next <code>docker-compose up</code> will use existing data.</p>
<hr>
<h2>Summary</h2>
<p><strong>To start developing</strong>:</p>
<pre><code class="language-bash"># 1. Create .env files
# 2. Start services
docker-compose up

# 3. Test API
curl http://localhost:8080/convert

# 4. Test Worker
curl -X POST http://localhost:8081/check-thresholds
</code></pre>
<p><strong>To stop</strong>:</p>
<pre><code class="language-bash">docker-compose down
</code></pre>
<p><strong>To rebuild after changes</strong>:</p>
<pre><code class="language-bash">docker-compose up --build
</code></pre>
<p><strong>To start fresh (delete data)</strong>:</p>
<pre><code class="language-bash">docker-compose down -v
docker-compose up
</code></pre></body></html>