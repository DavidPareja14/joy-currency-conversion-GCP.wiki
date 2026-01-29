<html><head></head><body><h1>Function Implementation</h1>
<p>This page explains the Cloud Function code structure and how it handles Pub/Sub messages to send email notifications.</p>
<hr>
<h2>Overview</h2>
<p>The Cloud Function is a Python 3.12 serverless function that:</p>
<ol>
<li>Receives messages from Pub/Sub (Push subscription)</li>
<li>Decodes and parses the notification data</li>
<li>Sends email via Gmail SMTP</li>
</ol>
<p><strong>Deployment</strong>: Cloud Functions<br>
<strong>Runtime</strong>: Python 3.12<br>
<strong>Trigger</strong>: HTTP (Pub/Sub Push)</p>
<hr>
<h2>File Structure</h2>
<pre><code>function/
├── main.py           # Function entry point and email logic
└── requirements.txt  # Python dependencies
</code></pre>
<p>Simple and focused - only two files needed.</p>
<hr>
<h2>Dependencies</h2>
<p><strong>File</strong>: <code>function/requirements.txt</code></p>
<pre><code class="language-txt">functions-framework==3.*
Flask==3.0.0
</code></pre>
<p><strong>Explanation</strong>:</p>
<ul>
<li><code>functions-framework</code>: Allows local testing and provides HTTP decorators</li>
<li><code>Flask</code>: Web framework (used by functions-framework)</li>
</ul>
<p><strong>Note</strong>: Standard library modules (<code>smtplib</code>, <code>email</code>, <code>base64</code>, <code>json</code>) are included with Python.</p>
<hr>
<h2>Main Function Entry Point</h2>
<p><strong>File</strong>: <code>function/main.py</code></p>
<pre><code class="language-python">import functions_framework
from flask import jsonify
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
import os
import base64
import json

@functions_framework.http
def send_email_notification(request):
    # Function implementation
</code></pre>
<p><strong><code>@functions_framework.http</code></strong>: Decorator that marks this as an HTTP-triggered function.</p>
<p><strong>Entry point name</strong>: <code>send_email_notification</code> - must match deployment configuration.</p>
<hr>
<h2>Request Processing Flow</h2>
<h3>1. Extract Request Body</h3>
<pre><code class="language-python">@functions_framework.http
def send_email_notification(request):
    request_json = request.get_json(silent=True)
    
    if not request_json:
        return jsonify({"error": "invalid request body"}), 400
</code></pre>
<p><strong><code>silent=True</code></strong>: Suppresses errors if body is not JSON.</p>
<h3>2. Detect Message Format</h3>
<p>The function supports two formats for backward compatibility:</p>
<pre><code class="language-python"># Extract message from Pub/Sub format
if 'message' in request_json:
    # Pub/Sub Push format
    pubsub_message = request_json['message']
    if 'data' not in pubsub_message:
        return jsonify({"error": "no data in pubsub message"}), 400
    
    # Decode base64 message
    data_base64 = pubsub_message['data']
    data_decoded = base64.b64decode(data_base64).decode('utf-8')
    data = json.loads(data_decoded)
else:
    # Direct HTTP call (backward compatibility)
    data = request_json
</code></pre>
<p><strong>Two formats</strong>:</p>
<p><strong>Format 1 - Pub/Sub Push</strong> (current):</p>
<pre><code class="language-json">{
  "message": {
    "data": "eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCAuLi59",
    "messageId": "123456789",
    "publishTime": "2026-01-26T10:30:00.000Z"
  }
}
</code></pre>
<p><strong>Format 2 - Direct HTTP</strong> (legacy):</p>
<pre><code class="language-json">{
  "email": "user@example.com",
  "currency_origin": "EUR",
  "currency_destination": "COP",
  "current_rate": 4550.0,
  "threshold": 4500.0
}
</code></pre>
<p>This allows testing the function directly without Pub/Sub.</p>
<h3>3. Extract and Validate Fields</h3>
<pre><code class="language-python">email = data.get('email')
currency_origin = data.get('currency_origin')
currency_destination = data.get('currency_destination')
current_rate = data.get('current_rate')
threshold = data.get('threshold')

if not all([email, currency_origin, currency_destination, current_rate, threshold]):
    return jsonify({"error": "missing required fields"}), 400
</code></pre>
<p><strong>Required fields</strong>:</p>
<ul>
<li><code>email</code>: Recipient email address</li>
<li><code>currency_origin</code>: Source currency (e.g., "EUR")</li>
<li><code>currency_destination</code>: Target currency (e.g., "COP")</li>
<li><code>current_rate</code>: Current exchange rate</li>
<li><code>threshold</code>: User's configured threshold</li>
</ul>
<h3>4. Build Email Content</h3>
<pre><code class="language-python">subject = f"Currency Alert: {currency_origin} to {currency_destination}"

body = f"""
Hello,

Your currency conversion threshold has been reached!

Details:
- From: {currency_origin}
- To: {currency_destination}
- Current Rate: {current_rate}
- Your Threshold: {threshold}

The current rate is now above your configured threshold.

Best regards,
Currency Conversion Service
"""
</code></pre>
<p>Simple plain-text email with clear formatting.</p>
<h3>5. Send Email and Handle Errors</h3>
<pre><code class="language-python">try:
    send_email(email, subject, body)
    return jsonify({"message": "email sent successfully", "status": "success"}), 200
except Exception as e:
    print(f"Error sending email: {e}")
    return jsonify({"error": str(e), "status": "error"}), 500
</code></pre>
<p><strong>Error handling</strong>:</p>
<ul>
<li>Catches all exceptions during email sending</li>
<li>Logs error to Cloud Functions logs</li>
<li>Returns 500 status to trigger Pub/Sub retry</li>
</ul>
<hr>
<h2>Email Sending Logic</h2>
<h3>SMTP Configuration</h3>
<pre><code class="language-python">def send_email(to_email, subject, body):
    smtp_server = os.environ.get('SMTP_SERVER', 'smtp.gmail.com')
    smtp_port = int(os.environ.get('SMTP_PORT', '587'))
    smtp_user = os.environ.get('SMTP_USER')
    smtp_password = os.environ.get('SMTP_PASSWORD')
    
    if not smtp_user or not smtp_password:
        raise ValueError("SMTP credentials not configured")
</code></pre>
<p><strong>Environment variables</strong>:</p>
<ul>
<li><code>SMTP_SERVER</code>: Gmail SMTP server (default: <code>smtp.gmail.com</code>)</li>
<li><code>SMTP_PORT</code>: SMTP port (default: <code>587</code> for STARTTLS)</li>
<li><code>SMTP_USER</code>: Gmail address (from Secret Manager)</li>
<li><code>SMTP_PASSWORD</code>: Gmail app password (from Secret Manager)</li>
</ul>
<h3>Build Email Message</h3>
<pre><code class="language-python">msg = MIMEMultipart()
msg['From'] = smtp_user
msg['To'] = to_email
msg['Subject'] = subject

msg.attach(MIMEText(body, 'plain'))
</code></pre>
<p><strong><code>MIMEMultipart</code></strong>: Allows attachments and HTML (though we only use plain text).</p>
<p><strong><code>MIMEText</code></strong>: Attaches the body as plain text.</p>
<h3>Send via SMTP</h3>
<pre><code class="language-python">server = smtplib.SMTP(smtp_server, smtp_port)
server.starttls()  # Upgrade to encrypted connection
server.login(smtp_user, smtp_password)
text = msg.as_string()
server.sendmail(smtp_user, to_email, text)
server.quit()
</code></pre>
<p><strong>STARTTLS</strong>: Encrypts the connection before sending credentials.</p>
<p><strong>Flow</strong>:</p>
<ol>
<li>Connect to SMTP server</li>
<li>Upgrade to TLS encryption</li>
<li>Authenticate with Gmail app password</li>
<li>Send email</li>
<li>Close connection</li>
</ol>
<hr>
<h2>Environment Variables and Secrets</h2>
<h3>Configuration</h3>
<p>The function needs these environment variables:</p>

Variable | Source | Value
-- | -- | --
SMTP_SERVER | Deployment config | smtp.gmail.com
SMTP_PORT | Deployment config | 587
SMTP_USER | Secret Manager | Your Gmail address
SMTP_PASSWORD | Secret Manager | Gmail app password


<p><strong>Key point</strong>: Return 500 for transient failures (SMTP errors) to trigger retries, but 400 for permanent failures (bad data) to avoid infinite retries.</p>
<hr>
<h2>Testing Locally</h2>
<h3>Install Dependencies</h3>
<pre><code class="language-bash">cd function/
pip install -r requirements.txt
</code></pre>
<h3>Set Environment Variables</h3>
<pre><code class="language-bash">export SMTP_SERVER=smtp.gmail.com
export SMTP_PORT=587
export SMTP_USER=your-email@gmail.com
export SMTP_PASSWORD=your-app-password
</code></pre>
<h3>Run Locally</h3>
<pre><code class="language-bash">functions-framework --target=send_email_notification --debug
</code></pre>
<p>Function runs on <code>http://localhost:8080</code></p>
<h3>Test with cURL</h3>
<p><strong>Direct format</strong>:</p>
<pre><code class="language-bash">curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "currency_origin": "EUR",
    "currency_destination": "COP",
    "current_rate": 4550.0,
    "threshold": 4500.0
  }'
</code></pre>
<p><strong>Pub/Sub format</strong>:</p>
<pre><code class="language-bash">curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "data": "eyJlbWFpbCI6InRlc3RAZXhhbXBsZS5jb20iLCJjdXJyZW5jeV9vcmlnaW4iOiJFVVIiLCJjdXJyZW5jeV9kZXN0aW5hdGlvbiI6IkNPUCIsImN1cnJlbnRfcmF0ZSI6NDU1MC4wLCJ0aHJlc2hvbGQiOjQ1MDAuMH0="
    }
  }'
</code></pre>
<p>The base64 string decodes to the same JSON as the direct format.</p>
<hr>
<h2>Logging</h2>
<p>The function logs to Cloud Functions logs:</p>
<pre><code class="language-python">print(f"Error sending email: {e}")
</code></pre>
<p><strong>View logs</strong>:</p>
<pre><code class="language-bash">gcloud functions logs read send-email-notification --limit 50
</code></pre>
<p><strong>Best practices</strong>:</p>
<ul>
<li>Log all errors with context</li>
<li>Log successful sends for auditing</li>
<li>Don't log sensitive data (passwords, full email content)</li>
</ul>
<p><strong>Example log output</strong>:</p>
<pre><code>2026-01-26 10:30:15.123 send_email_notification: Email sent successfully to user@example.com
2026-01-26 10:35:20.456 send_email_notification: Error sending email: Authentication failed
</code></pre>
<hr>
<h2>Security Considerations</h2>
<h3>Secrets Management</h3>
<p>✅ <strong>Good</strong>: Credentials stored in Secret Manager, not in code<br>
✅ <strong>Good</strong>: Secrets mounted as environment variables at runtime<br>
❌ <strong>Avoid</strong>: Hardcoding passwords in code<br>
❌ <strong>Avoid</strong>: Committing <code>.env</code> files with credentials</p>
<h3>SMTP Authentication</h3>
<p>✅ <strong>Good</strong>: Using Gmail app password (revocable)<br>
✅ <strong>Good</strong>: STARTTLS encryption<br>
❌ <strong>Avoid</strong>: Using main account password<br>
❌ <strong>Avoid</strong>: Unencrypted SMTP</p>
<h3>Input Validation</h3>
<p>✅ <strong>Good</strong>: Validating required fields<br>
✅ <strong>Good</strong>: Checking for missing data<br>
⚠️ <strong>Consider</strong>: Email address format validation<br>
⚠️ <strong>Consider</strong>: Rate limiting per recipient</p>
<hr>
<h2>Performance Considerations</h2>
<h3>Cold Starts</h3>
<p><strong>What</strong>: First invocation after idle period takes longer (~1-3 seconds).</p>
<p><strong>Why</strong>: Cloud Functions must initialize the runtime environment.</p>
<p><strong>Impact</strong>: Minimal for our use case (not latency-sensitive).</p>
<h3>Concurrent Executions</h3>
<p>Cloud Functions automatically scales to handle multiple messages:</p>
<ul>
<li>Each instance handles one request at a time</li>
<li>GCP spins up new instances as needed</li>
<li>Our low volume (~90 messages/month) uses minimal instances</li>
</ul>
<h3>SMTP Connection</h3>
<p>Each function invocation:</p>
<ol>
<li>Opens new SMTP connection</li>
<li>Sends one email</li>
<li>Closes connection</li>
</ol>
<p>For high volume, consider connection pooling or using SendGrid API.</p>
<hr>
<h2>Improvements for Production</h2>
<h3>1. Email Templates</h3>
<p>Replace string formatting with HTML templates:</p>
<pre><code class="language-python">from string import Template

html_template = Template("""
&lt;html&gt;
  &lt;body&gt;
    &lt;h2&gt;Currency Alert&lt;/h2&gt;
    &lt;p&gt;Your threshold has been reached!&lt;/p&gt;
    &lt;ul&gt;
      &lt;li&gt;From: $origin&lt;/li&gt;
      &lt;li&gt;To: $destination&lt;/li&gt;
      &lt;li&gt;Rate: $rate&lt;/li&gt;
    &lt;/ul&gt;
  &lt;/body&gt;
&lt;/html&gt;
""")

html_body = html_template.substitute(
    origin=currency_origin,
    destination=currency_destination,
    rate=current_rate
)
</code></pre>
<h3>2. Error Classification</h3>
<p>Distinguish transient vs permanent errors:</p>
<pre><code class="language-python">def is_transient_error(error):
    transient_patterns = [
        'timeout',
        'connection reset',
        'temporarily unavailable'
    ]
    return any(pattern in str(error).lower() for pattern in transient_patterns)

try:
    send_email(email, subject, body)
    return jsonify({"status": "success"}), 200
except Exception as e:
    if is_transient_error(e):
        return jsonify({"error": "transient"}), 500  # Retry
    else:
        return jsonify({"error": "permanent"}), 400  # Don't retry
</code></pre>
<h3>3. Structured Logging</h3>
<p>Use structured JSON logs for better querying:</p>
<pre><code class="language-python">import json

log_entry = {
    "severity": "INFO",
    "message": "Email sent successfully",
    "recipient": email,
    "timestamp": datetime.utcnow().isoformat()
}
print(json.dumps(log_entry))
</code></pre>
<h3>4. Metrics and Monitoring</h3>
<p>Track success/failure rates:</p>
<pre><code class="language-python">from google.cloud import monitoring_v3

# Increment success counter
client = monitoring_v3.MetricServiceClient()
# ... write custom metric
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Function Not Triggered</h3>
<p><strong>Check</strong>:</p>
<ul>
<li>Pub/Sub subscription configured correctly</li>
<li>Subscription has Push delivery type</li>
<li>Endpoint URL matches function URL</li>
<li>Service account has Function Invoker role</li>
</ul>
<h3>Email Not Sent</h3>
<p><strong>Check logs</strong>:</p>
<pre><code class="language-bash">gcloud functions logs read send-email-notification --limit 50 | grep -i error
</code></pre>
<p><strong>Common issues</strong>:</p>
<ul>
<li>Invalid SMTP credentials</li>
<li>Gmail app password expired</li>
<li>Recipient email invalid</li>
<li>Network connectivity issues</li>
</ul>
<h3>Function Returns 400</h3>
<p><strong>Cause</strong>: Missing required fields in message.</p>
<p><strong>Solution</strong>: Check Worker's message format and ensure all fields are included.</p>
<h3>Function Returns 500</h3>
<p><strong>Cause</strong>: SMTP error or credentials issue.</p>
<p><strong>Solution</strong>: Check SMTP_USER and SMTP_PASSWORD secrets, verify Gmail app password is valid.</p></body></html>