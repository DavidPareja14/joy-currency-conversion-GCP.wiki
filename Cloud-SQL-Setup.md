<html><head></head><body><h1>Cloud SQL Configuration</h1>
<p>This page explains how Cloud SQL is configured with private IP and how the API Service connects using Cloud SQL Proxy.</p>
<hr>
<h2>Architecture Overview</h2>
<pre><code>┌─────────────────────────┐
│   Compute Engine VM     │
│  ┌──────────────────┐   │
│  │  Docker          │   │
│  │  ┌────────────┐  │   │
│  │  │ API App    │  │   │
│  │  └─────┬──────┘  │   │
│  └────────┼─────────┘   │
│           │ Unix Socket │
│           │ /cloudsql/  │
│  ┌────────▼─────────┐   │
│  │ Cloud SQL Proxy  │   │
│  └────────┬─────────┘   │
└───────────┼─────────────┘
            │
            │ Private IP
            │ (VPC Network)
            │
      ┌─────▼──────┐
      │ Cloud SQL  │
      │  (MySQL)   │
      │ Private IP │
      └────────────┘
</code></pre>
<hr>
<h2>Why Private IP?</h2>
<p>We configured Cloud SQL with <strong>private IP only</strong> (no public IP) for the following reasons:</p>
<h3>Security Benefits</h3>
<ul>
<li>✅ <strong>Not exposed to the internet</strong>: Eliminates attack surface from external threats</li>
<li>✅ <strong>VPC isolation</strong>: Only resources within the same VPC can access the database</li>
<li>✅ <strong>No firewall rules needed</strong>: No need to manage IP whitelists</li>
<li>✅ <strong>Reduced attack vectors</strong>: No brute force attempts from public internet</li>
</ul>
<h3>Performance Benefits</h3>
<ul>
<li>✅ <strong>Lower latency</strong>: Traffic stays within Google's internal network</li>
<li>✅ <strong>No egress charges</strong>: Internal traffic is free</li>
</ul>
<h3>Compliance</h3>
<ul>
<li>✅ <strong>Better security posture</strong>: Meets security best practices for production databases</li>
<li>✅ <strong>Audit-friendly</strong>: Demonstrates defense-in-depth strategy</li>
</ul>
<hr>
<h2>Why Cloud SQL Proxy?</h2>
<p>When using <strong>private IP</strong>, applications cannot connect directly to Cloud SQL. The <strong>Cloud SQL Proxy</strong> acts as an intermediary.</p>
<h3>What Cloud SQL Proxy Does</h3>
<ol>
<li><strong>Authentication</strong>: Handles IAM-based authentication automatically</li>
<li><strong>Encryption</strong>: Encrypts connections between the app and Cloud SQL</li>
<li><strong>Connection Management</strong>: Manages connection pooling and reconnection logic</li>
<li><strong>Unix Socket Interface</strong>: Provides a local socket that apps can connect to</li>
</ol>
<h3>Connection Flow</h3>
<pre><code>App → Unix Socket (/cloudsql/) → Cloud SQL Proxy → Private Network → Cloud SQL
</code></pre>
<p>Without the proxy, the application would need to:</p>
<ul>
<li>Manage IAM authentication manually</li>
<li>Handle SSL/TLS encryption</li>
<li>Implement retry logic</li>
<li>Know the internal IP address</li>
</ul>
<p>The proxy abstracts all of this complexity.</p>
<hr>
<h2>Cloud SQL Proxy Setup on Compute Engine</h2>
<h3>1. Install Cloud SQL Proxy</h3>
<p>SSH into your Compute Engine VM and run:</p>
<pre><code class="language-bash"># Download the proxy binary
sudo curl -o /usr/local/bin/cloud-sql-proxy \
  https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.8.2/cloud-sql-proxy.linux.amd64

# Make it executable
sudo chmod +x /usr/local/bin/cloud-sql-proxy

# Verify installation
cloud-sql-proxy --version
</code></pre>
<h3>2. Create Socket Directory</h3>
<pre><code class="language-bash">sudo mkdir -p /cloudsql
sudo chmod 777 /cloudsql
</code></pre>
<p>This directory will contain Unix sockets for each Cloud SQL instance.</p>
<h3>3. Create Systemd Service</h3>
<p>Create the service file:</p>
<pre><code class="language-bash">sudo nano /etc/systemd/system/cloud-sql-proxy.service
</code></pre>
<p>Paste this configuration:</p>
<pre><code class="language-ini">[Unit]
Description=Cloud SQL Proxy
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/cloud-sql-proxy \
  --unix-socket /cloudsql \
  --private-ip \
  joy-currency-conversion:us-central1:currency-conversion-db
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
</code></pre>
<p><strong>Important</strong>: Replace <code>joy-currency-conversion:us-central1:currency-conversion-db</code> with your actual connection name.</p>
<h3>4. Start and Enable the Service</h3>
<pre><code class="language-bash"># Reload systemd
sudo systemctl daemon-reload

# Start the proxy
sudo systemctl start cloud-sql-proxy

# Enable auto-start on boot
sudo systemctl enable cloud-sql-proxy

# Check status
sudo systemctl status cloud-sql-proxy
</code></pre>
<p>You should see: <code>Active: active (running)</code></p>
<h3>5. Verify Socket Creation</h3>
<pre><code class="language-bash">ls -la /cloudsql/
</code></pre>
<p>You should see a socket file like:</p>
<pre><code>srwxrwxrwx  1 root root  0  joy-currency-conversion:us-central1:currency-conversion-db
</code></pre>
<hr>
<h2>Docker Compose Configuration</h2>
<p>The <code>docker-compose.prod.yml</code> file mounts the socket directory into the container:</p>
<pre><code class="language-yaml">services:
  currency-converter:
    build: .
    ports:
      - "8080:8080"
    environment:
      - CLOUD_SQL_CONNECTION_NAME=joy-currency-conversion:us-central1:currency-conversion-db
      - DB_NAME=currency_conversion
    volumes:
      - /cloudsql:/cloudsql  # ← Critical: mounts the socket directory
</code></pre>
<p>The application then connects using the Unix socket path:</p>
<pre><code class="language-go">// In database.go
socketPath := fmt.Sprintf("/cloudsql/%s", db.ConnectionName)
dsn := fmt.Sprintf("%s:%s@unix(%s)/%s?parseTime=true",
    db.User,
    db.Password,
    socketPath,
    db.Name,
)
</code></pre>
<hr>
<h2>IAM Permissions Required</h2>
<p>The Compute Engine service account needs the <strong>Cloud SQL Client</strong> role to connect through the proxy:</p>
<pre><code class="language-bash">gcloud projects add-iam-policy-binding joy-currency-conversion \
  --member="serviceAccount:currency-converter-app@joy-currency-conversion.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"
</code></pre>
<hr>
<h2>Cloud SQL Instance Configuration</h2>
<h3>Instance Settings</h3>

Setting | Value
-- | --
Instance ID | currency-conversion-db
MySQL Version | 8.0
Region | us-central1
Public IP | ❌ Disabled
Private IP | ✅ Enabled
VPC Network | default


<h3>Database and User</h3>
<p><strong>Database</strong>:</p>
<ul>
<li>Name: <code>currency_conversion</code></li>
</ul>
<p><strong>User</strong>:</p>
<ul>
<li>Username: <code>app</code></li>
<li>Password: Stored in Secret Manager (<code>DB_PASSWORD</code>)</li>
<li>Host: <code>%</code> (allows connection from any host)</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<h3>Check Proxy Logs</h3>
<pre><code class="language-bash">sudo journalctl -u cloud-sql-proxy -n 50 --no-pager
</code></pre>
<p>Look for errors related to authentication or connection issues.</p>
<h3>Verify Connection Name</h3>
<p>Ensure the connection name matches exactly:</p>
<pre><code class="language-bash">gcloud sql instances describe currency-conversion-db --format="value(connectionName)"
</code></pre>
<h3>Test Connection Manually</h3>
<p>From inside the VM:</p>
<pre><code class="language-bash">mysql -u app -p \
  --socket=/cloudsql/joy-currency-conversion:us-central1:currency-conversion-db \
  currency_conversion
</code></pre>
<h3>Common Issues</h3>
<ul>
<li><strong>Socket not found</strong>: Proxy service not running or incorrect connection name</li>
<li><strong>Authentication failed</strong>: Service account lacks <code>Cloud SQL Client</code> role</li>
<li><strong>Connection timeout</strong>: Private IP not configured or VPC peering missing</li>
</ul></body></html>