<html><head></head><body><h1>Cloud Functions Deployment</h1>
<p>This page explains how to deploy the email notification function to Google Cloud Functions.</p>
<hr>
<h2>Prerequisites</h2>
<p>Before deploying:</p>
<ul>
<li>✅ Gmail App Password created and stored in Secret Manager</li>
<li>✅ Secrets <code>SMTP_USER</code> and <code>SMTP_PASSWORD</code> exist</li>
<li>✅ Service account has <code>Secret Manager Secret Accessor</code> role</li>
<li>✅ <code>function/</code> directory contains <code>main.py</code> and <code>requirements.txt</code></li>
</ul>
<hr>
<h2>Deployment Command</h2>
<p>From the <code>function/</code> directory:</p>
<pre><code class="language-bash">gcloud functions deploy send-email-notification \
  --runtime python312 \
  --trigger-http \
  --allow-unauthenticated \
  --region us-central1 \
  --entry-point send_email_notification \
  --set-env-vars SMTP_SERVER=smtp.gmail.com,SMTP_PORT=587 \
  --set-secrets SMTP_USER=SMTP_USER:latest,SMTP_PASSWORD=SMTP_PASSWORD:latest
</code></pre>
<h3>Parameters Explained</h3>

Parameter | Purpose
-- | --
--runtime python312 | Use Python 3.12 runtime
--trigger-http | Function triggered by HTTP requests
--allow-unauthenticated | Allow public access (Pub/Sub will call it)
--region us-central1 | Deploy to same region as other services
--entry-point | Function name to execute (send_email_notification)
--set-env-vars | Environment variables (SMTP server config)
--set-secrets | Mount secrets as environment variables


<p><strong>Deployment time</strong>: 2-3 minutes</p>
<hr>
<h2>What Happens During Deployment</h2>
<ol>
<li><strong>Code upload</strong>: Uploads <code>main.py</code> and <code>requirements.txt</code> to Cloud Storage</li>
<li><strong>Build</strong>: Cloud Build creates a container image with Python 3.12 and dependencies</li>
<li><strong>Image storage</strong>: Stores image in Artifact Registry (<code>gcf-artifacts</code>)</li>
<li><strong>Deploy</strong>: Creates/updates the Cloud Function with the new image</li>
<li><strong>URL generation</strong>: Provides a public URL to invoke the function</li>
</ol>
<hr>
<h2>Get Function URL</h2>
<p>After deployment:</p>
<pre><code class="language-bash">gcloud functions describe send-email-notification \
  --region us-central1 \
  --format="value(serviceConfig.uri)"
</code></pre>
<p>Example output:</p>
<pre><code>https://us-central1-joy-currency-conversion.cloudfunctions.net/send-email-notification
</code></pre>
<p><strong>Save this URL</strong> - you'll need it for:</p>
<ul>
<li>Pub/Sub subscription endpoint</li>
<li>Testing</li>
</ul>
<hr>
<h2>Testing the Function</h2>
<h3>Direct HTTP Test</h3>
<pre><code class="language-bash">curl -X POST https://us-central1-joy-currency-conversion.cloudfunctions.net/send-email-notification \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your-email@gmail.com",
    "currency_origin": "EUR",
    "currency_destination": "COP",
    "current_rate": 4600.0,
    "threshold": 4500.0
  }'
</code></pre>
<p>Expected response:</p>
<pre><code class="language-json">{
  "message": "email sent successfully",
  "status": "success"
}
</code></pre>
<p>Check your inbox for the test email.</p>
<hr>
<h2>Viewing Logs</h2>
<pre><code class="language-bash">gcloud functions logs read send-email-notification \
  --region us-central1 \
  --limit 50
</code></pre>
<p>Successful execution shows:</p>
<pre><code>2026-01-26 10:30:15 send_email_notification: Function execution started
2026-01-26 10:30:16 send_email_notification: Function execution took 982 ms
</code></pre>
<hr>
<h2>Updating the Function</h2>
<h3>After Code Changes</h3>
<p>Simply redeploy with the same command:</p>
<pre><code class="language-bash">gcloud functions deploy send-email-notification \
  --runtime python312 \
  --trigger-http \
  --allow-unauthenticated \
  --region us-central1 \
  --entry-point send_email_notification \
  --set-env-vars SMTP_SERVER=smtp.gmail.com,SMTP_PORT=587 \
  --set-secrets SMTP_USER=SMTP_USER:latest,SMTP_PASSWORD=SMTP_PASSWORD:latest
</code></pre>
<p>Cloud Functions automatically versions deployments and rolls out the new version.</p>
<h3>Update Secrets Only</h3>
<p>If you only update secrets in Secret Manager, no redeployment needed. The function automatically uses the <code>latest</code> version.</p>
<hr>
<h2>Deployment from Console</h2>
<p>Alternatively, deploy from the GCP Console:</p>
<ol>
<li>Go to <strong>Cloud Functions</strong> → <strong>CREATE FUNCTION</strong></li>
<li><strong>Basics</strong>:
<ul>
<li>Function name: <code>send-email-notification</code></li>
<li>Region: <code>us-central1</code></li>
<li>Trigger: HTTP</li>
<li>Authentication: Allow unauthenticated</li>
</ul>
</li>
<li><strong>Runtime, build, connections and security settings</strong>:
<ul>
<li><strong>Runtime</strong>: Python 3.12</li>
<li><strong>Entry point</strong>: <code>send_email_notification</code></li>
<li><strong>Environment variables</strong>:
<ul>
<li><code>SMTP_SERVER</code> = <code>smtp.gmail.com</code></li>
<li><code>SMTP_PORT</code> = <code>587</code></li>
</ul>
</li>
<li><strong>Secret references</strong>:
<ul>
<li><code>SMTP_USER</code> → <code>SMTP_USER:latest</code></li>
<li><code>SMTP_PASSWORD</code> → <code>SMTP_PASSWORD:latest</code></li>
</ul>
</li>
</ul>
</li>
<li><strong>Code</strong>:
<ul>
<li><strong>Source</strong>: Inline editor</li>
<li>Copy <code>main.py</code> content</li>
<li>Copy <code>requirements.txt</code> content</li>
</ul>
</li>
<li>Click <strong>DEPLOY</strong></li>
</ol>
<hr>
<h2>IAM Permissions</h2>
<p>The service account needs:</p>
<pre><code class="language-bash">PROJECT_NUMBER=$(gcloud projects describe joy-currency-conversion --format="value(projectNumber)")

gcloud secrets add-iam-policy-binding SMTP_USER \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

gcloud secrets add-iam-policy-binding SMTP_PASSWORD \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
</code></pre>
<hr>
<h2>Common Issues</h2>
<h3>"Secret not found"</h3>
<p><strong>Error</strong>: <code>Secret projects/.../secrets/SMTP_USER was not found</code></p>
<p><strong>Solution</strong>: Create the secret in Secret Manager first.</p>
<h3>"Permission denied"</h3>
<p><strong>Error</strong>: <code>Permission denied on secret</code></p>
<p><strong>Solution</strong>: Grant <code>secretAccessor</code> role to service account.</p>
<h3>"Function execution timeout"</h3>
<p><strong>Error</strong>: Function times out (default: 60 seconds)</p>
<p><strong>Solution</strong>: Increase timeout:</p>
<pre><code class="language-bash">gcloud functions deploy send-email-notification \
  --timeout=120s \
  # ... other parameters
</code></pre>
<h3>"SMTP authentication failed"</h3>
<p><strong>Check logs</strong>:</p>
<pre><code class="language-bash">gcloud functions logs read send-email-notification --limit 20
</code></pre>
<p><strong>Solution</strong>: Verify Gmail App Password is correct in Secret Manager.</p>
<hr>
<h2>Configuration Summary</h2>
<p><strong>What gets deployed</strong>:</p>
<ul>
<li>Python code (<code>main.py</code>)</li>
<li>Dependencies (<code>requirements.txt</code>)</li>
<li>Environment variables (SMTP server/port)</li>
<li>Secret references (SMTP credentials)</li>
</ul>
<p><strong>What gets created</strong>:</p>
<ul>
<li>Container image (in Artifact Registry)</li>
<li>Cloud Function service</li>
<li>Public HTTPS endpoint</li>
</ul>
<p><strong>Runtime behavior</strong>:</p>
<ul>
<li>Scales automatically (0 to many instances)</li>
<li>Pulls secrets at runtime</li>
<li>Logs to Cloud Functions logs</li>
<li>Returns HTTP responses to Pub/Sub</li>
</ul>
<hr>
<h2>Cost</h2>
<p>Cloud Functions pricing:</p>
<ul>
<li><strong>Invocations</strong>: $0.40 per million</li>
<li><strong>Compute time</strong>: $0.0000025 per GB-second</li>
<li><strong>Free tier</strong>: 2 million invocations/month</li>
</ul>
<p><strong>Our usage</strong>: ~90 invocations/month = <strong>$0</strong> (well within free tier)</p>
<hr>
<h2>Next Steps</h2>
<p>After deployment:</p>
<ol>
<li>Get function URL</li>
<li>Configure Pub/Sub subscription to use this URL</li>
<li>Test end-to-end flow with Worker</li>
<li>Monitor logs for successful email delivery</li>
</ol></body></html>