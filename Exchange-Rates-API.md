<html><head></head><body><h1>Exchange Rates API Integration</h1>
<p>This page explains how the API Service integrates with exchangeratesapi.io to fetch real-time currency conversion rates.</p>
<hr>
<h2>API Endpoint Used</h2>
<p>We use the <strong>Latest Rates Endpoint</strong> from exchangeratesapi.io:</p>
<pre><code>https://api.exchangeratesapi.io/v1/latest?access_key=YOUR_API_KEY&amp;base=EUR
</code></pre>
<p><strong>Official Documentation</strong>: <a href="https://exchangeratesapi.io/documentation/">exchangeratesapi.io - Latest Rates Endpoint</a></p>
<hr>
<h2>Configuration</h2>
<h3>API Key Setup</h3>
<p>The API key must be stored in a <code>.env</code> file in the root directory (same level as <code>main.go</code>).</p>
<p><strong>Create <code>.env</code> file</strong>:</p>
<pre><code class="language-bash">EXCHANGE_RATES_API_KEY=your_api_key_here
</code></pre>
<p><strong>⚠️ Important</strong>: This file is listed in <code>.gitignore</code> and must <strong>never</strong> be committed to version control.</p>
<hr>
<h2>Free Tier Limitations</h2>
<p>The free tier of exchangeratesapi.io has the following restrictions:</p>

Limitation | Value
-- | --
Monthly requests | 100 requests/month
Base currency | EUR only
Historical data | Not available
HTTPS | Not available (HTTP only)


<h3>Impact on Our System</h3>
<p>Due to the <strong>100 requests/month</strong> limit:</p>
<ul>
<li>The Worker Service is configured to check a <strong>maximum of 3 favorites</strong> per execution</li>
<li>Cloud Scheduler runs <strong>every 6 hours</strong> (4 times/day)</li>
<li>Maximum monthly usage: 3 favorites × 4 runs/day × 30 days = <strong>360 potential requests</strong></li>
</ul>
<p>To stay within limits, we currently process only <strong>3 favorites per run</strong>, consuming approximately <strong>90 requests/month</strong>.</p>
<hr>
<h2>Response Format</h2>
<p><strong>Request</strong>:</p>
<pre><code class="language-http">GET https://api.exchangeratesapi.io/v1/latest?access_key=ABC123&amp;base=EUR
</code></pre>
<p><strong>Response</strong>:</p>
<pre><code class="language-json">{
  "success": true,
  "timestamp": 1706227200,
  "base": "EUR",
  "date": "2026-01-26",
  "rates": {
    "COP": 4523.45,
    "USD": 1.09,
    "GBP": 0.86,
    ...
  }
}
</code></pre>
<hr>
<h2>Code Implementation</h2>
<p>The API call is implemented in <code>logic.go</code>:</p>
<pre><code class="language-go">func ConvertEURToCOP(apiKey string) (*ConversionResponse, error) {
    url := fmt.Sprintf("https://api.exchangeratesapi.io/v1/latest?access_key=%s&amp;base=EUR", apiKey)
    
    resp, err := http.Get(url)
    // ... error handling and parsing
    
    copRate := exchangeResp.Rates["COP"]
    return &amp;ConversionResponse{
        From: "EUR",
        To: "COP",
        Rate: copRate,
        // ...
    }, nil
}
</code></pre>
<hr>
<h2>Why EUR-only Base Currency?</h2>
<p>The free tier <strong>only allows EUR as the base currency</strong>. This is why:</p>
<ul>
<li>All conversions in the system use <code>EUR</code> as the origin</li>
<li>The <code>POST /favorites</code> endpoint enforces <code>currency_origin = "EUR"</code></li>
<li>Attempting to use other base currencies will fail</li>
</ul>
<p>To support other base currencies, you would need to upgrade to a paid plan.</p>
<hr>
<h2>Error Handling</h2>
<p>The code handles the following error scenarios:</p>
<ul>
<li><strong>Network errors</strong>: Connection timeout or DNS failures</li>
<li><strong>API errors</strong>: Non-200 status codes</li>
<li><strong>Invalid responses</strong>: Missing <code>success</code> field or missing currency rates</li>
<li><strong>Rate limit exceeded</strong>: API returns 429 status code</li>
</ul>
<p>All errors are logged and returned to the client with appropriate HTTP status codes.</p>
<hr>
<h2>Production Considerations</h2>
<p>For production deployments:</p>
<ul>
<li><strong>Upgrade to a paid plan</strong> if you need more than 100 requests/month</li>
<li><strong>Implement caching</strong> to reduce API calls (e.g., cache rates for 1 hour)</li>
<li><strong>Add retry logic</strong> with exponential backoff for transient failures</li>
<li><strong>Monitor API usage</strong> to avoid hitting rate limits</li>
</ul>
