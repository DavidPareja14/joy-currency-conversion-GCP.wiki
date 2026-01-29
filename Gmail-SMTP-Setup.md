<html><head></head><body><h1>Gmail SMTP Configuration</h1>
<p>This page explains how to configure Gmail to send emails via SMTP using App Passwords.</p>
<hr>
<h2>Overview</h2>
<p>The Cloud Function uses Gmail's SMTP server to send email notifications. For security reasons, Gmail requires <strong>App Passwords</strong> instead of your regular account password.</p>
<p><strong>SMTP Server</strong>: <code>smtp.gmail.com</code><br>
<strong>Port</strong>: <code>587</code> (STARTTLS)<br>
<strong>Authentication</strong>: App Password</p>
<hr>
<h2>Why App Passwords?</h2>
<h3>Security Benefits</h3>
<p>✅ <strong>Revocable</strong>: Can be revoked without changing your main password<br>
✅ <strong>App-specific</strong>: Each app has its own password<br>
✅ <strong>Limited scope</strong>: Can't access all account features<br>
✅ <strong>Audit trail</strong>: Can track which app accessed your account</p>
<h3>Restrictions</h3>
<p>❌ <strong>Requires 2-Step Verification</strong>: Must enable 2FA on your Google account<br>
❌ <strong>Not for personal password</strong>: Can't use your regular Gmail password</p>
<hr>
<h2>Prerequisites</h2>
<p>Before creating an App Password, you must enable 2-Step Verification on your Google account.</p>
<h3>Enable 2-Step Verification</h3>
<ol>
<li>Go to https://myaccount.google.com/security</li>
<li>Under "Signing in to Google", find <strong>2-Step Verification</strong></li>
<li>Click <strong>GET STARTED</strong></li>
<li>Follow the prompts to set up:
<ul>
<li>Phone number verification</li>
<li>Backup codes</li>
<li>Alternative verification methods</li>
</ul>
</li>
<li>Complete setup</li>
</ol>
<p><strong>⚠️ Important</strong>: Keep your backup codes in a safe place in case you lose access to your phone.</p>
<hr>
<h2>Creating a Gmail App Password</h2>
<h3>Step-by-Step Instructions</h3>
<ol>
<li>
<p><strong>Go to App Passwords page</strong>:</p>
<ul>
<li>Visit: https://myaccount.google.com/apppasswords</li>
<li>Or: Google Account → Security → 2-Step Verification → App passwords</li>
</ul>
</li>
<li>
<p><strong>Select app and device</strong>:</p>
<ul>
<li><strong>App</strong>: Select <strong>"Mail"</strong> or <strong>"Other (Custom name)"</strong></li>
<li>If you select "Other", enter: <code>Cloud Function Email Service</code></li>
</ul>
</li>
<li>
<p><strong>Generate password</strong>:</p>
<ul>
<li>Click <strong>GENERATE</strong></li>
<li>Google displays a 16-character password</li>
<li>Example: <code>abcd efgh ijkl mnop</code></li>
</ul>
</li>
<li>
<p><strong>Copy the password</strong>:</p>
<ul>
<li><strong>⚠️ Critical</strong>: Copy it immediately - you can't view it again</li>
<li>Remove spaces: <code>abcdefghijklmnop</code></li>
<li>Store it securely (you'll add it to Secret Manager)</li>
</ul>
</li>
<li>
<p><strong>Click DONE</strong></p>
</li>
</ol>
<hr>
<h2>Storing Credentials in Secret Manager</h2>
<h3>Create SMTP_USER Secret</h3>
<p>Store your Gmail address:</p>
<pre><code class="language-bash">echo -n "your-email@gmail.com" | gcloud secrets create SMTP_USER --data-file=-
</code></pre>
<p><strong>Replace</strong> <code>your-email@gmail.com</code> with your actual Gmail address.</p>
<h3>Create SMTP_PASSWORD Secret</h3>
<p>Store the App Password (without spaces):</p>
<pre><code class="language-bash">echo -n "abcdefghijklmnop" | gcloud secrets create SMTP_PASSWORD --data-file=-
</code></pre>
<p><strong>Replace</strong> <code>abcdefghijklmnop</code> with your actual 16-character App Password.</p>
<p><strong>⚠️ Note</strong>: Use <code>echo -n</code> to avoid adding a newline character.</p>
<h3>Verify Secrets</h3>
<pre><code class="language-bash">gcloud secrets list
</code></pre>
<p>You should see:</p>
<pre><code>NAME            CREATED              REPLICATION_POLICY  LOCATIONS
SMTP_PASSWORD   2026-01-26T10:00:00  automatic           -
SMTP_USER       2026-01-26T10:00:00  automatic           -
</code></pre>
<hr>
<h2>Grant Access to Secrets</h2>
<p>The Cloud Function's service account needs permission to read these secrets.</p>
<h3>Get Project Number</h3>
<pre><code class="language-bash">gcloud projects describe joy-currency-conversion --format="value(projectNumber)"
</code></pre>
<p>Example output: <code>92574776446</code></p>
<h3>Grant Secret Accessor Role</h3>
<pre><code class="language-bash">PROJECT_NUMBER=$(gcloud projects describe joy-currency-conversion --format="value(projectNumber)")

gcloud secrets add-iam-policy-binding SMTP_USER \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

gcloud secrets add-iam-policy-binding SMTP_PASSWORD \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
</code></pre>
<h3>Verify Permissions</h3>
<pre><code class="language-bash">gcloud secrets get-iam-policy SMTP_USER
gcloud secrets get-iam-policy SMTP_PASSWORD
</code></pre>
<p>Should show the service account with <code>roles/secretmanager.secretAccessor</code>.</p>
<hr>
<h2>SMTP Configuration Details</h2>
<h3>Connection Settings</h3>

Setting | Value | Description
-- | -- | --
Server | smtp.gmail.com | Gmail's SMTP server
Port | 587 | STARTTLS (TLS encryption)
Security | STARTTLS | Upgrades plain connection to encrypted
Authentication | Required | Must provide username and password
Username | Your Gmail address | Full email address
Password | App Password | 16-character generated password


<p><strong>Our usage</strong>: ~3-12 emails/day (well within limits).</p>
<hr>
<h2>Security Best Practices</h2>
<h3>Protect Your App Password</h3>
<p>✅ <strong>Do</strong>:</p>
<ul>
<li>Store in Secret Manager (not in code)</li>
<li>Use separate App Passwords for different apps</li>
<li>Revoke App Password if compromised</li>
<li>Review active App Passwords periodically</li>
</ul>
<p>❌ <strong>Don't</strong>:</p>
<ul>
<li>Commit App Passwords to Git</li>
<li>Share App Passwords</li>
<li>Use the same App Password for multiple services</li>
<li>Email App Passwords</li>
</ul>
<h3>Revoke App Password</h3>
<p>If you suspect your App Password is compromised:</p>
<ol>
<li>Go to https://myaccount.google.com/apppasswords</li>
<li>Find the App Password in the list</li>
<li>Click <strong>REVOKE</strong></li>
<li>Generate a new one</li>
<li>Update Secret Manager with new password:
<pre><code class="language-bash">echo -n "new-password" | gcloud secrets versions add SMTP_PASSWORD --data-file=-
</code></pre></li>
</ol>
<h3>Monitor Account Activity</h3>
<p>Regularly check: https://myaccount.google.com/device-activity</p>
<p>Look for:</p>
<ul>
<li>Unfamiliar locations</li>
<li>Suspicious access times</li>
<li>Unknown devices</li>
</ul>
<hr>
<h2>Alternative Email Providers</h2>
<p>If Gmail doesn't meet your needs, consider:</p>
<h3>SendGrid</h3>
<p><strong>Pros</strong>:</p>
<ul>
<li>Free tier: 100 emails/day</li>
<li>API-based (simpler than SMTP)</li>
<li>Better for high volume</li>
<li>Detailed analytics</li>
</ul>
<p><strong>Cons</strong>:</p>
<ul>
<li>Requires account signup</li>
<li>Requires API key management</li>
</ul>
<p><strong>SMTP Settings</strong>:</p>
<pre><code>Server: smtp.sendgrid.net
Port: 587
Username: apikey
Password: Your SendGrid API key
</code></pre>
<h3>AWS SES (Simple Email Service)</h3>
<p><strong>Pros</strong>:</p>
<ul>
<li>Very low cost</li>
<li>High volume support</li>
<li>Good deliverability</li>
</ul>
<p><strong>Cons</strong>:</p>
<ul>
<li>More complex setup</li>
<li>Requires AWS account</li>
<li>Requires domain verification</li>
</ul>
<h3>Mailgun</h3>
<p><strong>Pros</strong>:</p>
<ul>
<li>Free tier: 5,000 emails/month</li>
<li>Good documentation</li>
<li>Easy setup</li>
</ul>
<p><strong>Cons</strong>:</p>
<ul>
<li>Requires account signup</li>
<li>Credit card required (even for free tier)</li>
</ul>
<hr>
<h2>Updating Credentials</h2>
<h3>Update SMTP_USER</h3>
<pre><code class="language-bash">echo -n "new-email@gmail.com" | gcloud secrets versions add SMTP_USER --data-file=-
</code></pre>
<h3>Update SMTP_PASSWORD</h3>
<pre><code class="language-bash">echo -n "new-app-password" | gcloud secrets versions add SMTP_PASSWORD --data-file=-
</code></pre>
<p><strong>Note</strong>: Cloud Function automatically uses the latest version. No redeployment needed.</p>
<h3>Verify Update</h3>
<pre><code class="language-bash">gcloud secrets versions list SMTP_USER
gcloud secrets versions list SMTP_PASSWORD
</code></pre>
<p>Latest version should show as <code>ENABLED</code>.</p>
<hr>
<h2>Troubleshooting Checklist</h2>
<p>When emails aren't sending, check:</p>
<ul>
<li>✅ 2-Step Verification enabled on Google account</li>
<li>✅ App Password created (not regular password)</li>
<li>✅ App Password copied without spaces</li>
<li>✅ SMTP_USER contains full email address</li>
<li>✅ SMTP_PASSWORD contains 16-character App Password</li>
<li>✅ Secrets exist in Secret Manager</li>
<li>✅ Service account has <code>secretAccessor</code> role on both secrets</li>
<li>✅ Cloud Function has correct environment variables</li>
<li>✅ Port 587 not blocked by firewall</li>
<li>✅ Gmail sending limits not exceeded</li>
<li>✅ Recipient email address is valid</li>
</ul>
<hr>
<h2>Monitoring Email Delivery</h2>
<h3>Gmail Sent Mail</h3>
<p>Check your Gmail account's <strong>Sent</strong> folder to verify emails were sent.</p>
<h3>Cloud Function Logs</h3>
<pre><code class="language-bash">gcloud functions logs read send-email-notification --limit 50
</code></pre>
<p>Look for:</p>
<ul>
<li><code>Email sent successfully</code> (success)</li>
<li><code>SMTPAuthenticationError</code> (credential issue)</li>
<li><code>SMTPServerDisconnected</code> (connection issue)</li>
</ul>
<h3>Failed Deliveries</h3>
<p>If emails are sent but not received:</p>
<ul>
<li>Check recipient's spam folder</li>
<li>Verify recipient email address</li>
<li>Check Gmail's "Sent Mail" for delivery status</li>
</ul></body></html>