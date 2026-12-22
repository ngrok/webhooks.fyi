---
title: Instasent Webhook Specs, Events, and Examples
pageTitle: Instasent Webhooks Specs | Examples | How to integrate
description: Webhook specifications for Instasent including supported events, security specs, sample code and documentation.
---

Instasent is RCS and SMS messaging infrastructure for marketing teams and AI agents, with a built-in customer data platform (CDP). Instasent uses webhooks to notify your systems when something happens to your messages, contacts, campaigns or flows, such as an RCS or SMS being delivered, a link being clicked, a reply arriving or a recipient unsubscribing. Events follow the Standard Webhooks format.

{% table %}
---
* ## Specifications
* - **[HMAC Authentication](/security/hmac)**
  - **[Replay Prevention](/security/replay-prevention)**: ✅
  - **[Forward Compatibility](/ops-experience/versioning)**: ✅
  - **[Zero Downtime Rotation](/ops-experience/key-rotation)**: ✅
---
* ## Supported Events
* - [A2P Messaging API event types ↗](https://docs.instasent.com/a2p-messaging-api/http/webhook-events)
  - [Platform event types ↗](https://docs.instasent.com/platform-api/product-api/webhooks/event-types)
---
* ## Security Headers
* - **Signature Header**: `webhook-signature` (sent with `webhook-id` and `webhook-timestamp`)
  - **Hash**: sha256
  - **Encode**: base64
  - **Signature Header Format**: `v1,signature` (space-separated when there is more than one)
  - **payload**: `webhook-id.webhook-timestamp.request_body`
  - **Timestamp Format**: Unix time in seconds
---
* ## Documentation
* - [A2P Messaging API webhooks ↗](https://docs.instasent.com/a2p-messaging-api/http/webhooks)
  - [Platform webhooks ↗](https://docs.instasent.com/platform-api/product-api/webhooks/receiving-and-verifying)
---
* ## SDKs and Sample Code
* - Any [Standard Webhooks library ↗](https://www.standardwebhooks.com) can verify Instasent events
{% /table %}

---

## Sample Validation

```js
const crypto = require('crypto')
const hmacSecret = process.env.WEBHOOK_SECRET // "whsec_..."
app.post('/instasent-webhook', express.raw({ type: 'application/json' }), (req, res) => {
  //01: Get id, timestamp and signatures
  const id = req.headers['webhook-id']
  const timestamp = req.headers['webhook-timestamp']
  const signatures = (req.headers['webhook-signature'] || '').split(' ')

  //02: Validate replay prevention with 5 minute timeframe
  if (!id || !/^\d+$/.test(timestamp || '') || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) {
    return res.status(401).send('Request expired')
  }

  //03: Validate signature
  const key = Buffer.from(hmacSecret.replace(/^whsec_/, ''), 'base64')
  const expected = crypto.createHmac('sha256', key).update(`${id}.${timestamp}.`).update(req.body).digest()
  const valid = signatures.some((s) => {
    const [version, signature] = s.split(',')
    if (version !== 'v1' || !signature) return false
    const received = Buffer.from(signature, 'base64')
    return received.length === expected.length && crypto.timingSafeEqual(received, expected)
  })
  if (!valid) return res.status(401).send('Request unauthorized')

  //04: Process message
  res.json({ message: 'Success' })
})
```
