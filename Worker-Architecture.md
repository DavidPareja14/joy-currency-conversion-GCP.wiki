<html><head></head><body><h1>Worker Architecture</h1>
<p>This page explains how the Worker Service processes favorite conversions and publishes notifications to Pub/Sub.</p>
<hr>
<h2>Overview</h2>
<p>The Worker Service is a serverless application deployed on Cloud Run that periodically checks currency exchange rates against user-defined thresholds and triggers notifications when thresholds are exceeded.</p>
<p><strong>Evolution</strong>: The worker was initially implemented with direct HTTP calls to Cloud Function. Later, it was migrated to use Pub/Sub for asynchronous messaging, improving scalability and decoupling.</p>
<p><strong>Key Responsibilities</strong>:</p>
<ol>
<li>Query favorite conversions from Cloud SQL</li>
<li>Fetch current exchange rates from the API</li>
<li>Compare rates against thresholds</li>
<li>Publish notifications to Pub/Sub for exceeded thresholds</li>
</ol>
<hr>
<h2>Architecture Diagram</h2>
<pre><code>┌─────────────────┐
│ Cloud Scheduler │
│  (Every 6hrs)   │
└────────┬────────┘
         │ HTTP POST
         ▼
┌─────────────────────────┐
│   Worker (Cloud Run)    │
│                         │
│  1. Query Favorites     │
│     (max 3)             │
│         │               │
│         ▼               │
│  2. Fetch Exchange      │
│     Rates (API)         │
│         │               │
│         ▼               │
│  3. Check Thresholds    │
│         │               │
│         ▼               │
│  4. Publish to Pub/Sub  │
└────────┬────────────────┘
         │
         ▼
   ┌──────────┐
   │ Pub/Sub  │
   │  Topic   │
   └──────────┘
         │
         ▼
   ┌──────────────┐
   │ Cloud Func.  │
   │ (Send Email) │
   └──────────────┘
</code></pre>
<hr>
<h2>Code Structure</h2>
<p>The worker is organized into modular files:</p>
<pre><code>worker/
├── config/
│   ├── config.go      # Environment and secrets management
│   └── database.go    # Cloud SQL connection
├── main.go            # HTTP server and endpoints
├── logic.go           # Core business logic
├── notifier.go        # Notifier interface definition
├── pubsub_notifier.go # Pub/Sub implementation
└── Dockerfile
</code></pre>
<hr>
<h2>Processing Flow</h2>
<h3>1. Receive Request from Cloud Scheduler</h3>
<p><strong>Endpoint</strong>: <code>POST /check-thresholds</code></p>
<p>Cloud Scheduler invokes this endpoint with OIDC authentication.</p>
<pre><code class="language-go">// main.go
func checkThresholdsHandler(w http.ResponseWriter, r *http.Request) {
    log.Println("📊 Starting threshold check...")
    
    if err := CheckThresholdsAndNotify(r.Context(), appConfig.APIKey); err != nil {
        // Handle error
    }
    
    // Return success response
}
</code></pre>
<h3>2. Query Favorites from Database</h3>
<p><strong>Function</strong>: <code>GetAllFavorites()</code> in <code>logic.go</code></p>
<p>Retrieves favorite conversions from Cloud SQL with a limit:</p>
<pre><code class="language-go">func GetAllFavorites() ([]FavoriteConversion, error) {
    rows, err := db.Query(`
        SELECT id, email, currency_origin, currency_destination, threshold 
        FROM favorite_conversions
    `)
    // ... parse results
}
</code></pre>
<p><strong>Limit</strong>: Maximum of <strong>3 favorites</strong> per execution to stay within API rate limits (100 requests/month).</p>
<pre><code class="language-go">maxChecks := 3
if len(favorites) &gt; maxChecks {
    favorites = favorites[:maxChecks]
}
</code></pre>
<h3>3. Fetch Exchange Rates</h3>
<p><strong>Function</strong>: <code>GetExchangeRate(apiKey, base, target string)</code> in <code>logic.go</code></p>
<p>Calls the Exchange Rates API for each favorite:</p>
<pre><code class="language-go">func GetExchangeRate(apiKey, base, target string) (float64, error) {
    url := fmt.Sprintf("https://api.exchangeratesapi.io/v1/latest?access_key=%s&amp;base=%s", 
        apiKey, base)
    
    resp, err := http.Get(url)
    // ... parse response and extract rate
    
    return rate, nil
}
</code></pre>
<h3>4. Check Thresholds</h3>
<p><strong>Function</strong>: <code>CheckThresholdsAndNotify()</code> in <code>logic.go</code></p>
<p>Compares current rates against user-defined thresholds:</p>
<pre><code class="language-go">for _, fav := range favorites {
    rate, err := GetExchangeRate(apiKey, fav.CurrencyOrigin, fav.CurrencyDestination)
    
    if rate &gt;= fav.Threshold {
        // Threshold exceeded, send notification
        notification := EmailNotification{
            Email:               fav.Email,
            CurrencyOrigin:      fav.CurrencyOrigin,
            CurrencyDestination: fav.CurrencyDestination,
            CurrentRate:         rate,
            Threshold:           fav.Threshold,
        }
        
        notifier.SendNotification(ctx, notification)
    }
}
</code></pre>
<h3>5. Publish to Pub/Sub</h3>
<p><strong>Interface</strong>: <code>Notifier</code> in <code>logic.go</code></p>
<p>The worker uses an interface to decouple notification logic:</p>
<pre><code class="language-go">type Notifier interface {
    SendNotification(ctx context.Context, notification EmailNotification) error
}
</code></pre>
<p><strong>Implementation</strong>: <code>PubSubNotifier</code> in <code>pubsub_notifier.go</code></p>
<p>Publishes messages to a Pub/Sub topic:</p>
<pre><code class="language-go">func (n *PubSubNotifier) SendNotification(ctx context.Context, notification EmailNotification) error {
    data, err := json.Marshal(notification)
    
    result := n.topic.Publish(ctx, &amp;pubsub.Message{
        Data: data,
    })
    
    _, err = result.Get(ctx)
    return err
}
</code></pre>
<p><strong>Message Format</strong>:</p>
<pre><code class="language-json">{
  "email": "user@example.com",
  "currency_origin": "EUR",
  "currency_destination": "COP",
  "current_rate": 4550.0,
  "threshold": 4500.0
}
</code></pre>
<hr>
<h2>Why Use an Interface?</h2>
<p>The <code>Notifier</code> interface allows easy switching between notification implementations without changing core business logic.</p>
<h3>Evolution of Notification Strategy</h3>
<p><strong>Version 1: Direct HTTP to Cloud Function</strong></p>
<pre><code class="language-go">// notifier.go - HTTPNotifier implementation
notifier = NewHTTPNotifier(functionURL)
</code></pre>
<p>The worker made direct HTTP POST requests to the Cloud Function URL. This approach was:</p>
<ul>
<li>✅ Simple and straightforward</li>
<li>❌ Tightly coupled (worker needs to know Function URL)</li>
<li>❌ Synchronous (worker waits for Function response)</li>
<li>❌ Less fault-tolerant (if Function fails, notification is lost)</li>
</ul>
<p><strong>Version 2: Pub/Sub (Current)</strong></p>
<pre><code class="language-go">// pubsub_notifier.go - PubSubNotifier implementation
notifier = NewPubSubNotifier(projectID, topicID)
</code></pre>
<p>The worker publishes messages to a Pub/Sub topic, which then triggers the Cloud Function. This approach is:</p>
<ul>
<li>✅ Decoupled (worker doesn't know about Function)</li>
<li>✅ Asynchronous (worker doesn't wait)</li>
<li>✅ Fault-tolerant (Pub/Sub retries on failure)</li>
<li>✅ Scalable (can add multiple subscribers)</li>
</ul>
<h3>Benefits of the Interface Pattern</h3>
<ul>
<li><strong>Decoupling</strong>: Business logic doesn't know how notifications are sent</li>
<li><strong>Easy migration</strong>: Changed implementation without modifying <code>CheckThresholdsAndNotify()</code></li>
<li><strong>Testability</strong>: Easy to mock for unit tests</li>
<li><strong>Flexibility</strong>: Can swap implementations based on environment or requirements</li>
</ul>
<hr>
<h2>Rate Limiting Strategy</h2>
<p>To respect the Exchange Rates API free tier (100 requests/month):</p>

Configuration | Value | Impact
-- | -- | --
Max favorites per run | 3 | Limits API calls per execution
Cloud Scheduler frequency | Every 6 hours | 4 executions/day
Monthly API calls | ~90 | Well within 100 limit


<p><strong>Formula</strong>: <code>3 favorites × 4 runs/day × 30 days = 360 potential calls</code></p>
<p>With only 3 processed per run: <code>3 × 4 × 30 = 360</code> (if all favorites checked each time)</p>
<p>In practice: Often fewer than 3 favorites exist, so actual usage is lower.</p>
<hr>
<h2>Error Handling</h2>
<p>The worker implements robust error handling:</p>
<h3>API Errors</h3>
<pre><code class="language-go">if err != nil {
    log.Printf("Error getting rate for %s-&gt;%s: %v", 
        fav.CurrencyOrigin, fav.CurrencyDestination, err)
    continue  // Skip this favorite, process next
}
</code></pre>
<h3>Pub/Sub Errors</h3>
<pre><code class="language-go">if err := notifier.SendNotification(ctx, notification); err != nil {
    log.Printf("Error sending notification to %s: %v", fav.Email, err)
    continue  // Log error but continue processing
}
</code></pre>
<h3>Database Errors</h3>
<pre><code class="language-go">if err != nil {
    return fmt.Errorf("error getting favorites: %w", err)  // Fail entire run
}
</code></pre>
<p><strong>Strategy</strong>:</p>
<ul>
<li><strong>Transient errors</strong> (API calls, notifications): Log and continue</li>
<li><strong>Critical errors</strong> (database connection): Fail the entire execution</li>
</ul>
<hr>
<h2>Logging</h2>
<p>The worker provides detailed logging for monitoring:</p>
<pre><code>📊 Starting threshold check...
Found 3 favorite conversions to check
Checking user@example.com: rate=4550.00, threshold=4500.00
✅ Notification sent to user@example.com (rate 4550.00 &gt;= threshold 4500.00)
</code></pre>
<p>These logs are available in Cloud Run:</p>
<pre><code class="language-bash">gcloud run services logs read currency-worker --region us-central1
</code></pre>
<hr>
<h2>Additional Endpoints</h2>
<h3>Health Check</h3>
<p><strong>Endpoint</strong>: <code>GET /health</code></p>
<p>Returns <code>200 OK</code> for Cloud Run health checks.</p>
<h3>Delete All Favorites (Development)</h3>
<p><strong>Endpoint</strong>: <code>DELETE /delete-all-favorites</code></p>
<p>Removes all favorites from the database. Useful for testing.</p>
<p><strong>Response</strong>:</p>
<pre><code class="language-json">{
  "message": "all favorites deleted",
  "rows_affected": 5
}
</code></pre>
<p><strong>⚠️ Note</strong>: This endpoint should be protected or removed in production.</p>
<hr>
<h2>Configuration</h2>
<p>The worker loads configuration from environment variables and Secret Manager:</p>
<pre><code class="language-go">type Config struct {
    Port          string
    Environment   Environment
    APIKey        string          // From Secret Manager
    PubSubTopicID string          // From Secret Manager
    DBConfig      DatabaseConfig
}
</code></pre>
<p><strong>Environment variables</strong>:</p>
<ul>
<li><code>GCP_PROJECT_ID</code>: Project ID for GCP services</li>
<li><code>CLOUD_SQL_CONNECTION_NAME</code>: Cloud SQL instance identifier</li>
<li><code>DB_NAME</code>: Database name</li>
</ul>
<p><strong>Secrets</strong> (Secret Manager):</p>
<ul>
<li><code>EXCHANGE_RATES_API_KEY</code></li>
<li><code>DB_USER</code></li>
<li><code>DB_PASSWORD</code></li>
<li><code>PUBSUB_TOPIC_ID</code></li>
</ul></body></html>