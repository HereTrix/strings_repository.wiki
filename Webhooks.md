# Webhooks

Webhooks deliver real-time event notifications to an external URL whenever something changes in your project — a translation is updated, a key is created, a file is imported, and so on. Use them to trigger CI builds, notify Slack, or sync with external systems.

## Creating a Webhook

1. Select your project on the dashboard

2. Go to **Settings** → **Webhooks**

3. Click **Add webhook**

4. Enter the **endpoint URL** (must accept HTTP POST)

5. Optionally enter a **Bearer token** — sent as `Authorization: Bearer <token>` with every request

6. Optionally enter a **signing secret** — used to generate an HMAC-SHA256 signature in the `X-Signature` header so you can verify the payload origin

7. Select the **events** you want to subscribe to

8. Optionally customize the **payload template** (see below)

9. Click **Save**

## Supported Events

| Event | Trigger |
|-------|---------|
| `translation.created` | A new translation value is added |
| `translation.updated` | A translation value is changed |
| `translation.status_changed` | A translation status changes (e.g., new → approved) |
| `token.created` | A new localization key is created |
| `token.deleted` | A localization key is deleted |
| `token.status_changed` | A key is marked deprecated or re-activated |
| `language.added` | A language is added to the project |
| `language.removed` | A language is removed |
| `import.completed` | A file import finishes |
| `member.invited` | A team member is invited |
| `member.role_changed` | A member's role is changed |

## Payload Templates

By default the payload is a JSON object with event metadata. You can customize it using Jinja2 template syntax:

```
New translation for {{token}} in {{language}}: {{value}}
```

Available variables depend on the event type. Common variables: `{{token}}`, `{{language}}`, `{{value}}`, `{{status}}`, `{{editor}}`.

## Verifying Payloads

When a signing secret is configured, each request includes:

```
X-Signature: sha256=<hmac-hex>
```

Compute `HMAC-SHA256(secret, raw-request-body)` on your server and compare it to the header value to confirm the request came from StringsRepository.

## Testing a Webhook

1. Open the webhook from **Settings** → **Webhooks**

2. Click **Verify** — a test payload is sent to the endpoint immediately

3. Check the response status in the **Delivery logs**

## Viewing Delivery Logs

1. Open the webhook

2. Click **Logs**

3. Each entry shows: timestamp, event type, HTTP status, response body, and any error

---

**See also:** [Access tokens](Access-tokens) — authenticating integrations that respond to webhook events
