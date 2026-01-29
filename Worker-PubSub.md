# Pub/Sub Integration

This page explains how the Worker publishes messages to Pub/Sub and how the Cloud Function subscribes to receive them.

---

## Overview

Pub/Sub provides asynchronous messaging between the Worker and Cloud Function, decoupling the services and improving reliability.

**Message Flow**:
```
Worker → Pub/Sub Topic → Subscription → Cloud Function → Email
```

---

## Architecture

```
┌─────────────────┐
│     Worker      │
│   (Cloud Run)   │
└────────┬────────┘
         │ Publish message
         ▼
┌──────────────────────────┐
│      Pub/Sub Topic       │
│ currency-threshold-      │
│    notifications         │
└────────┬─────────────────┘
         │
         │ Push delivery
         ▼
┌──────────────────────────┐
│  Pub/Sub Subscription    │
│ currency-notifications-  │
│      to-function         │
└────────┬─────────────────┘
         │ HTTP POST
         ▼
┌──────────────────────────┐
│    Cloud Function        │
│  send-email-notification │
└──────────────────────────┘
```

---

## Creating the Topic

A **topic** is the channel where messages are published.

### From Console

1. Go to **Pub/Sub** → **Topics**
2. Click **CREATE TOPIC**
3. **Topic ID**: `currency-threshold-notifications`
4. **Encryption**: Google-managed encryption key (default)
5. **Add a default subscription**: ❌ Uncheck (we'll create it separately)
6. Click **CREATE**

### From Command Line

```bash
gcloud pubsub topics create currency-threshold-notifications
```

### Verify Topic

```bash
gcloud pubsub topics list
```

---

## Creating the Subscription

A **subscription** connects the topic to a consumer (Cloud Function).

### From Console

1. Go to **Pub/Sub** → **Topics** → Select `currency-threshold-notifications`
2. Click on **SUBSCRIPTIONS** tab
3. Click **CREATE SUBSCRIPTION**
4. Configuration:
   - **Subscription ID**: `currency-notifications-to-function`
   - **Delivery type**: **Push**
   - **Endpoint URL**: `https://us-central1-joy-currency-conversion.cloudfunctions.net/send-email-notification`
   - **Enable authentication**: ✅ Check
   - **Service account**: Select compute default service account
   - **Message retention duration**: 7 days (default)
   - **Expiration period**: Never expire
5. Click **CREATE**

### From Command Line

```bash
gcloud pubsub subscriptions create currency-notifications-to-function \
  --topic=currency-threshold-notifications \
  --push-endpoint=https://us-central1-joy-currency-conversion.cloudfunctions.net/send-email-notification \
  --push-auth-service-account=92574776446-compute@developer.gserviceaccount.com
```

Replace the project number and function URL with your actual values.

---

## Push vs Pull Subscriptions

### Push (What We Use)

**How it works**: Pub/Sub calls your endpoint (Cloud Function) via HTTP POST.

**Advantages**:
- ✅ No code needed to poll for messages
- ✅ Cloud Function triggered automatically
- ✅ Simpler implementation
- ✅ Built-in retry logic

**When to use**: Serverless functions, webhooks, services with HTTP endpoints.

### Pull (Alternative)

**How it works**: Your application actively requests messages from Pub/Sub.

**Advantages**:
- ✅ More control over message processing
- ✅ Batch processing
- ✅ Custom retry logic

**When to use**: Worker services, batch jobs, custom processing logic.

---

## Publishing Messages from Worker

### Code Implementation

The Worker uses `PubSubNotifier` to publish messages:

**File**: `worker/pubsub_notifier.go`

```go
type PubSubNotifier struct {
    client *pubsub.Client
    topic  *pubsub.Topic
}

func NewPubSubNotifier(projectID, topicID string) (*PubSubNotifier, error) {
    ctx := context.Background()
    
    client, err := pubsub.NewClient(ctx, projectID)
    if err != nil {
        return nil, fmt.Errorf("failed to create pubsub client: %w", err)
    }

    topic := client.Topic(topicID)
    
    return &PubSubNotifier{
        client: client,
        topic:  topic,
    }, nil
}

func (n *PubSubNotifier) SendNotification(ctx context.Context, notification EmailNotification) error {
    // Marshal notification to JSON
    data, err := json.Marshal(notification)
    if err != nil {
        return fmt.Errorf("error marshaling notification: %w", err)
    }

    // Publish message to topic
    result := n.topic.Publish(ctx, &pubsub.Message{
        Data: data,
    })

    // Wait for publish to complete
    _, err = result.Get(ctx)
    if err != nil {
        return fmt.Errorf("error publishing message: %w", err)
    }

    return nil
}
```

### Message Format

Messages are published as JSON:

```json
{
  "email": "user@example.com",
  "currency_origin": "EUR",
  "currency_destination": "COP",
  "current_rate": 4550.0,
  "threshold": 4500.0
}
```

This data is serialized and sent as the `Data` field in the Pub/Sub message.

---

## Receiving Messages in Cloud Function

### Pub/Sub Message Structure

When Pub/Sub pushes a message to the Cloud Function, it wraps the data:

```json
{
  "message": {
    "data": "eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCAiY3VycmVuY3lfb3JpZ2luIjoiRVVSIiwgImN1cnJlbmN5X2Rlc3RpbmF0aW9uIjoiQ09QIiwgImN1cnJlbnRfcmF0ZSI6NDU1MC4wLCAidGhyZXNob2xkIjo0NTAwLjB9",
    "messageId": "123456789",
    "publishTime": "2026-01-26T10:30:00.000Z"
  },
  "subscription": "projects/joy-currency-conversion/subscriptions/currency-notifications-to-function"
}
```

**Key field**: `message.data` contains the base64-encoded JSON payload.

### Cloud Function Implementation

**File**: `function/main.py`

```python
import base64
import json

@functions_framework.http
def send_email_notification(request):
    request_json = request.get_json(silent=True)
    
    # Extract message from Pub/Sub format
    if 'message' in request_json:
        pubsub_message = request_json['message']
        
        # Decode base64 data
        data_base64 = pubsub_message['data']
        data_decoded = base64.b64decode(data_base64).decode('utf-8')
        data = json.loads(data_decoded)
    else:
        # Direct HTTP call (backward compatibility)
        data = request_json
    
    # Extract fields
    email = data.get('email')
    current_rate = data.get('current_rate')
    threshold = data.get('threshold')
    # ... process and send email
```

**Flow**:
1. Extract `message.data` from Pub/Sub envelope
2. Decode from base64 to string
3. Parse JSON string to dictionary
4. Use data to send email

---

## IAM Permissions

### Worker Needs Pub/Sub Publisher Role

The Worker's service account must be able to publish to the topic:

```bash
gcloud projects add-iam-policy-binding joy-currency-conversion \
  --member="serviceAccount:92574776446-compute@developer.gserviceaccount.com" \
  --role="roles/pubsub.publisher"
```

### Subscription Needs to Invoke Cloud Function

The service account used in the subscription must be able to call the Cloud Function:

```bash
gcloud functions add-invoker-policy-binding send-email-notification \
  --region=us-central1 \
  --member="serviceAccount:92574776446-compute@developer.gserviceaccount.com"
```

---

## Testing the Integration

### Manually Publish a Test Message

Test the subscription without running the full worker:

```bash
gcloud pubsub topics publish currency-threshold-notifications \
  --message='{"email":"test@example.com","currency_origin":"EUR","currency_destination":"COP","current_rate":4600.0,"threshold":4500.0}'
```

**Check**:
- Cloud Function logs: `gcloud functions logs read send-email-notification --limit 50`
- Email should arrive at `test@example.com`

### End-to-End Test

Trigger the full flow via Cloud Scheduler or manual invocation:

```bash
curl -X POST https://currency-worker-xxxxx-uc.a.run.app/check-thresholds
```

**Monitor**:
1. Worker logs: Check for "Notification sent to..."
2. Pub/Sub metrics: Messages published
3. Cloud Function logs: Message received and processed
4. Email delivery

---

## Monitoring

### Pub/Sub Metrics

View in **Pub/Sub** → **Topics** → Select topic → **METRICS**:

- **Published messages**: Total messages sent to topic
- **Unacked messages**: Messages not yet processed
- **Oldest unacked message age**: Backlog indicator

### Subscription Metrics

View in **Pub/Sub** → **Subscriptions** → Select subscription → **METRICS**:

- **Delivery attempts**: How many times Pub/Sub tried to deliver
- **Acked messages**: Successfully processed messages
- **Push request latency**: Time to deliver to Function

### Alerts

Set up alerting for:
- High unacked message count (processing lag)
- High delivery failure rate (Function errors)
- Old unacked messages (stuck messages)

---

## Error Handling and Retries

### Retry Policy

Pub/Sub automatically retries failed deliveries with exponential backoff:

- **Minimum backoff**: 10 seconds
- **Maximum backoff**: 600 seconds (10 minutes)
- **Retry duration**: 7 days (message retention period)

### Dead Letter Queue (Optional)

For production, configure a dead letter topic to capture messages that fail repeatedly:

```bash
# Create dead letter topic
gcloud pubsub topics create currency-notifications-dead-letter

# Update subscription with dead letter policy
gcloud pubsub subscriptions update currency-notifications-to-function \
  --dead-letter-topic=currency-notifications-dead-letter \
  --max-delivery-attempts=5
```

Messages that fail 5 times will be moved to the dead letter topic for manual investigation.

---

## Message Ordering

**Note**: Our implementation does **not** use message ordering.

- Messages are processed independently
- No guaranteed delivery order
- Idempotent processing recommended (same message processed twice should be safe)

For use cases requiring ordering, enable `message_ordering` on the subscription.

---

## Cleanup and Troubleshooting

### List All Topics

```bash
gcloud pubsub topics list
```

### List Subscriptions for a Topic

```bash
gcloud pubsub topics list-subscriptions currency-threshold-notifications
```

### Delete Subscription

```bash
gcloud pubsub subscriptions delete currency-notifications-to-function
```

### Delete Topic

```bash
gcloud pubsub topics delete currency-threshold-notifications
```

**⚠️ Warning**: Deleting a topic deletes all its subscriptions.

### Common Issues

**Message not delivered**:
- Check Cloud Function allows unauthenticated or subscription has proper auth
- Verify service account has Function Invoker role
- Check Cloud Function logs for errors

**Messages piling up**:
- Cloud Function may be failing (check logs)
- Function may be too slow (consider scaling or optimization)
- Check subscription metrics for delivery attempts

**Duplicate messages**:
- Pub/Sub guarantees at-least-once delivery
- Implement idempotency in Cloud Function to handle duplicates safely

---

## Cost Considerations

### Pub/Sub Pricing

- **Message ingress**: First 10GB free, then $40/TB
- **Message delivery**: Free for Push, $0.40/TB for Pull
- **Storage**: $0.27/GB/month (for retained messages)

### Our Usage

- **Messages per month**: ~90 (3 favorites × 4 runs/day × 30 days)
- **Message size**: ~200 bytes each
- **Total data**: ~18KB/month

**Cost**: Effectively $0 (well within free tier)

---

## Best Practices

### For Production

1. **Enable dead letter queues**: Capture repeatedly failing messages
2. **Set appropriate retention**: Balance storage cost vs. replay needs
3. **Monitor metrics**: Set up alerts for backlogs and failures
4. **Implement idempotency**: Handle duplicate deliveries gracefully
5. **Use message attributes**: Add metadata (e.g., priority, source) for filtering
6. **Configure ACKs properly**: Acknowledge only after successful processing

### For Development

1. **Use separate topics**: Dev, staging, prod environments
2. **Test with manual publishes**: Validate end-to-end without running full system
3. **Monitor logs closely**: Both Worker and Function logs during testing
4. **Clean up test subscriptions**: Avoid unnecessary subscriptions accumulating