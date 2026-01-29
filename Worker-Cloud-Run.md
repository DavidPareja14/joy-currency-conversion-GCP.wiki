<html><head></head><body><h1>Cloud Run Deployment</h1>
<p>This page explains how to deploy the Worker Service to Cloud Run, including VPC configuration for private Cloud SQL connectivity.</p>
<hr>
<h2>Prerequisites</h2>
<p>Before deploying to Cloud Run, ensure:</p>
<ul>
<li>✅ Cloud SQL instance created with private IP</li>
<li>✅ VPC Peering configured (Private Service Connection)</li>
<li>✅ Serverless VPC Access Connector created</li>
<li>✅ Secrets created in Secret Manager</li>
<li>✅ Worker code pushed to repository</li>
</ul>
<hr>
<h2>VPC Configuration</h2>
<p>Cloud Run is serverless and runs outside your VPC by default. To connect to Cloud SQL's private IP, you need two network components:</p>
<h3>1. VPC Peering (Private Service Connection)</h3>
<p>This connects your VPC to Google's service network where Cloud SQL lives.</p>
<p><strong>Why needed</strong>: Cloud SQL with private IP exists in a Google-managed VPC. VPC Peering creates a bridge between your VPC and Google's VPC.</p>
<h4>Setup VPC Peering</h4>
<p><strong>Step 1: Allocate IP range</strong></p>
<pre><code class="language-bash">gcloud compute addresses create google-managed-services-default \
  --global \
  --purpose=VPC_PEERING \
  --prefix-length=16 \
  --network=default
</code></pre>
<p>This reserves a <code>/16</code> IP range (e.g., <code>10.100.0.0/16</code>) for Google services.</p>
<p><strong>Step 2: Create the peering connection</strong></p>
<pre><code class="language-bash">gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-default \
  --network=default
</code></pre>
<p>This establishes the VPC peering between your <code>default</code> network and Google's service network.</p>
<p><strong>Step 3: Verify peering</strong></p>
<pre><code class="language-bash">gcloud services vpc-peerings list --network=default
</code></pre>
<p>Expected output:</p>
<pre><code>SERVICE                        NETWORK  PEERING_NAME         
servicenetworking.googleapis.com  default  servicenetworking-googleapis-com
</code></pre>
<h3>2. Serverless VPC Access Connector</h3>
<p>This allows Cloud Run to send traffic to your VPC (and through peering, to Cloud SQL).</p>
<p><strong>Why needed</strong>: Cloud Run needs a "connector" to route traffic into your private VPC network.</p>
<h4>Create VPC Connector</h4>
<pre><code class="language-bash">gcloud compute networks vpc-access connectors create cloud-run-connector \
  --region us-central1 \
  --network default \
  --range 10.8.0.0/28
</code></pre>
<p><strong>Parameters</strong>:</p>
<ul>
<li><code>--region</code>: Must match Cloud Run region</li>
<li><code>--network</code>: Your VPC network name</li>
<li><code>--range</code>: Dedicated IP range for the connector (must not overlap with existing ranges)</li>
</ul>
<p><strong>Verify connector</strong>:</p>
<pre><code class="language-bash">gcloud compute networks vpc-access connectors describe cloud-run-connector \
  --region us-central1
</code></pre>
<p>Expected state: <code>READY</code></p>
<hr>
<h2>Network Architecture</h2>
<pre><code>┌──────────────────┐
│   Cloud Run      │
│   (Worker)       │
└────────┬─────────┘
         │
         │ Serverless VPC
         │ Access Connector
         │
    ┌────▼─────────────┐
    │  Your VPC        │
    │  (default)       │
    └────┬─────────────┘
         │
         │ VPC Peering
         │
    ┌────▼──────────────┐
    │ Google Service VPC│
    │                   │
    │  ┌─────────────┐  │
    │  │ Cloud SQL   │  │
    │  │ Private IP  │  │
    │  └─────────────┘  │
    └───────────────────┘
</code></pre>
<hr>
<h2>Building and Pushing the Image</h2>
<h3>Build Image with Cloud Build</h3>
<p>From the <code>worker/</code> directory:</p>
<pre><code class="language-bash">gcloud builds submit --tag gcr.io/joy-currency-conversion/currency-worker
</code></pre>
<p>This:</p>
<ol>
<li>Uploads your code to Cloud Storage</li>
<li>Builds the Docker image using your <code>Dockerfile</code></li>
<li>Pushes the image to Container Registry</li>
</ol>
<p><strong>Verify image</strong>:</p>
<pre><code class="language-bash">gcloud container images list --repository=gcr.io/joy-currency-conversion
</code></pre>
<hr>
<h2>Deploying to Cloud Run</h2>
<h3>Deploy Command</h3>
<pre><code class="language-bash">gcloud run deploy currency-worker \
  --image gcr.io/joy-currency-conversion/currency-worker:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GCP_PROJECT_ID=joy-currency-conversion,DB_NAME=currency_conversion,CLOUD_SQL_CONNECTION_NAME=joy-currency-conversion:us-central1:currency-conversion-db \
  --add-cloudsql-instances joy-currency-conversion:us-central1:currency-conversion-db \
  --vpc-connector cloud-run-connector \
  --vpc-egress private-ranges-only
</code></pre>
<h3>Parameters Explained</h3>

Parameter | Purpose
-- | --
--image | Container image to deploy
--platform managed | Use fully managed Cloud Run
--region | Deployment region (must match connector)
--allow-unauthenticated | Allow public access (protected by Cloud Scheduler auth)
--set-env-vars | Environment variables for the container
--add-cloudsql-instances | Enables Cloud SQL connection
--vpc-connector | Routes traffic through VPC
--vpc-egress private-ranges-only | Only private IPs use VPC, public traffic goes direct


<p><strong>Grant all roles</strong>:</p>
<pre><code class="language-bash">PROJECT_NUMBER=$(gcloud projects describe joy-currency-conversion --format="value(projectNumber)")

gcloud projects add-iam-policy-binding joy-currency-conversion \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

gcloud projects add-iam-policy-binding joy-currency-conversion \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/cloudsql.client"

gcloud projects add-iam-policy-binding joy-currency-conversion \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/pubsub.publisher"
</code></pre>
<hr>
<h2>Deployment from Console</h2>
<p>Alternatively, deploy from the GCP Console:</p>
<ol>
<li>Go to <strong>Cloud Run</strong> → <strong>CREATE SERVICE</strong></li>
<li><strong>Container image URL</strong>: <code>gcr.io/joy-currency-conversion/currency-worker:latest</code></li>
<li><strong>Service name</strong>: <code>currency-worker</code></li>
<li><strong>Region</strong>: <code>us-central1</code></li>
<li><strong>Authentication</strong>: Allow unauthenticated invocations</li>
<li><strong>Connections</strong> tab:
<ul>
<li>Add Cloud SQL connection: <code>joy-currency-conversion:us-central1:currency-conversion-db</code></li>
</ul>
</li>
<li><strong>Networking</strong> tab:
<ul>
<li>VPC connector: <code>cloud-run-connector</code></li>
<li>Egress: Route only requests to private IPs</li>
</ul>
</li>
<li><strong>Variables &amp; Secrets</strong> tab:
<ul>
<li>Add environment variables (GCP_PROJECT_ID, DB_NAME, etc.)</li>
</ul>
</li>
<li>Click <strong>CREATE</strong></li>
</ol>
<hr>
<h2>Verify Deployment</h2>
<h3>Get Service URL</h3>
<pre><code class="language-bash">gcloud run services describe currency-worker \
  --region us-central1 \
  --format="value(status.url)"
</code></pre>
<p>Output example: <code>https://currency-worker-xxxxx-uc.a.run.app</code></p>
<h3>Test Endpoint</h3>
<pre><code class="language-bash">curl -X POST https://currency-worker-xxxxx-uc.a.run.app/check-thresholds
</code></pre>
<p>Expected response:</p>
<pre><code class="language-json">{
  "message": "thresholds checked successfully",
  "status": "success"
}
</code></pre>
<h3>View Logs</h3>
<pre><code class="language-bash">gcloud run services logs read currency-worker \
  --region us-central1 \
  --limit 50
</code></pre>
<hr>
<h2>Updating the Service</h2>
<h3>Rebuild and Redeploy</h3>
<pre><code class="language-bash"># Build new image
cd worker/
gcloud builds submit --tag gcr.io/joy-currency-conversion/currency-worker

# Deploy automatically uses :latest tag
gcloud run deploy currency-worker \
  --image gcr.io/joy-currency-conversion/currency-worker:latest \
  --region us-central1
</code></pre>
<p>Cloud Run will:</p>
<ol>
<li>Pull the new image</li>
<li>Create a new revision</li>
<li>Gradually shift traffic to the new revision</li>
<li>Keep the old revision as backup</li>
</ol>
<h3>Rollback to Previous Revision</h3>
<pre><code class="language-bash"># List revisions
gcloud run revisions list --service currency-worker --region us-central1

# Rollback
gcloud run services update-traffic currency-worker \
  --region us-central1 \
  --to-revisions=currency-worker-00005=100
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Service Won't Start</h3>
<p><strong>Check logs</strong>:</p>
<pre><code class="language-bash">gcloud run services logs read currency-worker --region us-central1 --limit 50
</code></pre>
<p><strong>Common issues</strong>:</p>
<ul>
<li>Missing VPC connector</li>
<li>Incorrect Cloud SQL connection name</li>
<li>Missing IAM permissions</li>
<li>Secrets not accessible</li>
</ul>
<h3>Cloud SQL Connection Timeout</h3>
<p><strong>Verify VPC connector</strong>:</p>
<pre><code class="language-bash">gcloud compute networks vpc-access connectors describe cloud-run-connector --region us-central1
</code></pre>
<p>State must be <code>READY</code>.</p>
<p><strong>Verify VPC peering</strong>:</p>
<pre><code class="language-bash">gcloud services vpc-peerings list --network=default
</code></pre>
<p>Must show active peering with <code>servicenetworking.googleapis.com</code>.</p>
<p><strong>Check service account permissions</strong>:</p>
<pre><code class="language-bash">gcloud projects get-iam-policy joy-currency-conversion \
  --flatten="bindings[].members" \
  --filter="bindings.members:*compute@developer.gserviceaccount.com"
</code></pre>
<p>Must include <code>roles/cloudsql.client</code>.</p>
<h3>External API Timeout</h3>
<p>If Exchange Rates API calls time out:</p>
<p><strong>Check VPC egress setting</strong>:</p>
<pre><code class="language-bash">gcloud run services describe currency-worker --region us-central1 \
  --format="value(spec.template.metadata.annotations['run.googleapis.com/vpc-access-egress'])"
</code></pre>
<p>Should be: <code>private-ranges-only</code></p>
<p>If it's <code>all-traffic</code>, update:</p>
<pre><code class="language-bash">gcloud run services update currency-worker \
  --region us-central1 \
  --vpc-egress private-ranges-only
</code></pre>
<hr>
<h2>Cost Considerations</h2>
<h3>Cloud Run Pricing</h3>
<ul>
<li><strong>CPU/Memory</strong>: Charged per 100ms of request processing</li>
<li><strong>Requests</strong>: Charged per million requests</li>
<li><strong>Free tier</strong>: 2 million requests/month, 360,000 GB-seconds</li>
</ul>
<h3>VPC Connector Pricing</h3>
<ul>
<li><strong>Per connector</strong>: ~$0.07/hour (~$50/month)</li>
<li><strong>Data processing</strong>: $0.008/GB</li>
</ul>
<p><strong>Optimization</strong>: Use <code>--vpc-egress private-ranges-only</code> to minimize data through connector.</p>
<hr>
<h2>Security Best Practices</h2>
<h3>For Production</h3>
<ol>
<li>
<p><strong>Remove unauthenticated access</strong>:</p>
<pre><code class="language-bash">gcloud run services update currency-worker \
  --region us-central1 \
  --no-allow-unauthenticated
</code></pre>
</li>
<li>
<p><strong>Use Cloud Scheduler with OIDC</strong>: Authenticates requests using service account tokens</p>
</li>
<li>
<p><strong>Restrict VPC egress</strong>: Use <code>private-ranges-only</code> to limit traffic through VPC</p>
</li>
<li>
<p><strong>Use custom service account</strong>: Create a dedicated service account with minimal permissions instead of using default compute account</p>
</li>
<li>
<p><strong>Enable Cloud Armor</strong>: Add DDoS protection and WAF rules</p>
</li>
</ol></body></html>