# Scanova confirmation workflow

## Import and configure

1. Import [scanova-registration-confirmation.json](scanova-registration-confirmation.json) into n8n with **Import from File**.
2. Assign the **Header Auth** credential with header name `x-scanova-secret` and the value from the app's `N8N_WEBHOOK_SECRET` to the webhook, ticket retrieval, QR, send reservation, status, retry status, and dispatcher nodes.
3. Replace `https://scanova.example.com` in the Scanova HTTP nodes with the deployed HTTPS app origin. Set `sender` in **Format Confirmation Email** to the dedicated Gmail mailbox.
4. In **Send Confirmation Email**, connect that mailbox using a **Gmail OAuth2 API** credential. Enable custom scopes and request only `https://www.googleapis.com/auth/gmail.send` where supported. The HTTP Request node sends a MIME message with a plain-text alternative and inline QR PNG. [Gmail OAuth](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/) · [Gmail send scope](https://developers.google.com/workspace/gmail/api/auth/scopes)
5. Deploy the app's email send reservation support and test the Gmail credential. Publish the replacement workflow and point `N8N_WEBHOOK_URL` to its **Production URL** if the URL changes. Only one published workflow can own the production webhook path.

## Contract

The webhook receives a POST with only the delivery UUID. Use the [dummy payload](sample-webhook-payload.json) to check that a well-formed but unclaimed delivery stops before sending. The application's webhook POST and back-channel requests all use TLS in production. Webhook acceptance means n8n received the notification.

Attendees use the public registration form and enter the address where they want the confirmation. Scanova confirms the registration, issues the QR ticket, and queues an email through the connected sender mailbox. Recipients can use Gmail or another provider.

| Backend request | Expected response |
| --- | --- |
| POST /api/scanova/automation/claim with `{ "deliveryId": "uuid" }` | `claimed: false` stops a duplicate or ineligible send. `claimed: true` includes a short-lived `claim_token`, the recipient, name, and event facts. |
| GET /api/scanova/automation/qr?deliveryId=… with `x-scanova-claim` | `image/png`. The workflow receives binary data and converts it to the base64 content of a CID attachment. |
| POST /api/scanova/automation/status with `{ "deliveryId": "uuid", "claim": "uuid", "outcome": "begin" }` | `{ "recorded": true }` grants the current attempt permission to send. A duplicate or expired claim returns false. |
| POST /api/scanova/automation/status with `{ "deliveryId": "uuid", "claim": "uuid", "outcome": "sent", "providerReference": "provider-id" }` | `{ "recorded": true }` records the result. `rejected` records a definitive failure. `retry` schedules another attempt only if sending had not started. |
| POST /api/scanova/automation/dispatch | Reserves due deliveries atomically and returns `{ "dispatched": number }`. |

Gmail acceptance records `sent` and a Gmail message ID. If Gmail might have accepted the message, Scanova holds the delivery for review. Check the sender’s Sent folder before resending. The workflow disables saving execution data because ticket and contact details pass through its nodes.

## Acceptance checks

1. In staging, use an event with at least one slot and an email inbox you control. Submit a registration. Confirm the QR ticket is visible in the browser and the embedded QR works in the received email. Verify its log changes from pending to sent with a provider ID.
2. Replay the same delivery UUID while it is in progress and after the callback. Verify the provider shows one send.
3. Use an invalid provider credential in a staging copy. Confirm the registration remains confirmed with a usable QR, the email is marked failed, and the administrator can queue a retry after fixing the credential.
4. Exercise an unavailable webhook before the send reservation and a Gmail timeout after it. Verify the first is retryable and the second is held for review.
5. Try the wrong header and an invalid delivery payload, and confirm no email is sent. Use only authorized fixture addresses.
