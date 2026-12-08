---
title: Paymos Webhook Specs, Events, and Examples
pageTitle: Paymos Webhooks Specs | Examples | How to integrate
description: Webhook specifications for Paymos including supported events, security headers, replay protection, secret rotation, and official documentation.
---

[Paymos](https://paymos.io) is a custodial crypto payment processor for USDT, USDC, USD1, DAI, and gold-backed XAUT across 13 mainnet networks. Paymos sends signed HTTPS `POST` webhooks when an invoice, a withdrawal, or a payment-channel deposit changes state.

{% table %}
---
* ## Specifications
* - **[HMAC Authentication](/security/hmac)**
  - **[Replay Prevention](/security/replay-prevention)**: ✅ (300-second tolerance window)
  - **[Forward Compatibility](/ops-experience/versioning)**: ❌ (stable v1 envelope)
  - **[Zero Downtime Rotation](/ops-experience/key-rotation)**: ✅ (24-hour dual `v1` overlap, plus immediate rotation option)
---
* ## Supported Events
* - **[Official Event Catalog ↗](https://paymos.io/docs/webhooks/events)** (18 event types across `Invoice`, `Withdrawal`, and `Payment channel` categories)
---
* ## Security Headers
* - **Signature Header**: `X-Webhook-Signature`
  - **Timestamp Header**: `X-Webhook-Timestamp` (Unix seconds, mirrors `t` in signature header)
  - **Delivery ID Header**: `X-Webhook-Id` (`evt_…`, for logging; deduplicate on signed `event_id` in body)
  - **Hash**: sha256
  - **Encode**: hex (lowercase)
  - **Signature Header Format**: `t={timestamp},v1={hmac_hex}` (two `v1` entries during 24-hour secret rotation)
  - **Signed Payload**: `{timestamp}.{raw_body}`
  - **Timestamp Format**: Unix seconds
---
* ## Delivery & Retries
* - **Timeout**: 10 seconds (must return HTTP `2xx`)
  - **Attempts**: up to 11 total attempts (1 initial + 10 retries) with exponential backoff (~16 hours)
  - **Replay**: failed events can be replayed from the dashboard
  - **Environments**: Production and Sandbox maintain isolated endpoints and `whsec_…` secrets
---
* ## Documentation
* - [Webhooks Overview ↗](https://paymos.io/docs/webhooks)
  - [Verify Signatures ↗](https://paymos.io/docs/webhooks/verify)
  - [Event Catalog ↗](https://paymos.io/docs/webhooks/events)
  - [Payload Contract ↗](https://paymos.io/docs/webhooks/payloads)
  - [Delivery & Retries ↗](https://paymos.io/docs/webhooks/retry)
---
* ## SDKs
* Paymos provides official server SDKs with built-in timing-safe HMAC-SHA256 webhook verification:
  - [Server SDKs Overview ↗](https://paymos.io/docs/server-sdks)
  - [GitHub (`Paymos-labs`) ↗](https://github.com/Paymos-labs)
{% /table %}
