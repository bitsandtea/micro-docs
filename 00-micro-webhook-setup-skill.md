# Micro Webhook Integration — Coding Agent Prompt

## PROMPT START

You are implementing a Micro marketplace webhook integration. Micro is a digital-goods marketplace. When a buyer purchases one of our products on Micro, two things happen:

1. **Micro sends your server a `claim.created` webhook** — you must store the token and link it to an entitlement.
2. **Micro redirects the buyer to your claim page** — you must read the token from the URL, look up the entitlement, and fulfill it. Then you call Micro back to mark the order as delivered.

Implement both sides completely. All endpoint paths, payload shapes, header names, and security requirements are specified below — do not deviate from them.

---

## Configuration (stored as environment variables)

```
MICRO_WEBHOOK_SECRET=<the callback_secret from your Micro vendor dashboard>
MICRO_BASE_URL=https://trymicro.io
```

The `MICRO_WEBHOOK_SECRET` is a single shared secret used **both directions**:
- Verify the `X-Webhook-Signature` header on inbound `claim.created` events from Micro.
- Sign the `X-Vendor-Signature` header on your outbound `claim-consumed` calls to Micro.

**Never expose this secret in client-side code or logs.**

---

## Part 1 — Inbound Webhook: Receive `claim.created`

### Endpoint

```
POST /webhooks/micro
Content-Type: application/json
X-Webhook-Signature: <hmac-sha256-hex>
```

### Payload

```json
{
  "event": "claim.created",
  "claimToken": "a3f9c2e1...",
  "vendorAssetId": "your-internal-product-id",
  "microOrderId": "order_01JXXXXXXX"
}
```

- `claimToken` — a one-time 64-character hex token (256-bit random). The buyer will present this on your claim page.
- `vendorAssetId` — the value you set in `metadata.vendor_asset_id` on the product in your Micro vendor panel. Use this to know which product/entitlement to prepare.
- `microOrderId` — the Micro order ID, for your records.

There are also test events where the payload includes `"test": true`. When you receive a test event, **do not provision a real entitlement** — just return 200 and log it.

### Signature verification (required)

Before processing, verify the HMAC-SHA256 signature:

```
expected = HMAC-SHA256(MICRO_WEBHOOK_SECRET, rawRequestBody)
received = request.headers["X-Webhook-Signature"]
valid    = timingSafeEqual(expected, received)
```

You **must** read the raw request body as bytes/string before parsing JSON, or the HMAC will not match.

If the signature is invalid, return `401 Unauthorized`. Do not process the event.

**Implementation examples:**

```js
// Node.js / Express
const crypto = require("crypto")

app.post("/webhooks/micro", express.raw({ type: "application/json" }), (req, res) => {
  const rawBody = req.body.toString("utf8")
  const received = req.headers["x-webhook-signature"] ?? ""
  const expected = crypto.createHmac("sha256", process.env.MICRO_WEBHOOK_SECRET)
    .update(rawBody)
    .digest("hex")

  if (!crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(received))) {
    return res.status(401).json({ error: "Invalid signature" })
  }

  const payload = JSON.parse(rawBody)
  // ... handle payload
  res.status(200).json({ ok: true })
})
```

```python
# Python / Flask
import hmac, hashlib
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/webhooks/micro", methods=["POST"])
def micro_webhook():
    raw_body = request.get_data()
    received = request.headers.get("X-Webhook-Signature", "")
    expected = hmac.new(
        os.environ["MICRO_WEBHOOK_SECRET"].encode(),
        raw_body,
        hashlib.sha256
    ).hexdigest()

    if not hmac.compare_digest(expected, received):
        return jsonify({"error": "Invalid signature"}), 401

    payload = request.get_json()
    # ... handle payload
    return jsonify({"ok": True}), 200
```

```php
// PHP
function verify_micro_signature(string $secret, string $raw_body, string $received): bool {
    $expected = hash_hmac("sha256", $raw_body, $secret);
    return hash_equals($expected, $received);
}

$raw_body = file_get_contents("php://input");
$received = $_SERVER["HTTP_X_WEBHOOK_SIGNATURE"] ?? "";

if (!verify_micro_signature(getenv("MICRO_WEBHOOK_SECRET"), $raw_body, $received)) {
    http_response_code(401);
    echo json_encode(["error" => "Invalid signature"]);
    exit;
}

$payload = json_decode($raw_body, true);
// ... handle payload
http_response_code(200);
echo json_encode(["ok" => true]);
```

### What to do after verifying

1. If `payload.test === true`: log the event and return `200`. Do not provision anything.
2. Otherwise, store a mapping in your database:

```
claimToken  → vendorAssetId + status: "PENDING"
```

You will look this up when the buyer lands on your claim page. Do not provision the entitlement yet — wait for the buyer to arrive and authenticate.

Return `200` (any `2xx` is accepted). Micro retries up to 3 times with exponential backoff (500 ms, 1 s, 2 s) if you return a non-2xx.

---

## Part 2 — Claim Page: Fulfill the Entitlement

### How the buyer arrives

After purchase, Micro shows the buyer a "Claim Your Asset" button. Clicking it sends the browser to:

```
https://yourplatform.com/claim?claimId={token}&claimAssetId={vendorAssetId}
```

Where:
- `claimId` — the same `claimToken` from the `claim.created` webhook.
- `claimAssetId` — the same `vendorAssetId` you set in product metadata.

The `redirect_base_url` you set in your Micro vendor dashboard is the base URL; Micro appends the query params automatically.

### What your claim page must do

Build a page at the path you configured as `redirect_base_url` (e.g. `/claim`). It must:

1. Read `claimId` and `claimAssetId` from the query string.
2. Look up the `claimId` in your database (the record you saved when you received the `claim.created` webhook).
3. If the token does not exist or was already consumed: show an error ("This claim link is invalid or has already been used.").
4. If the buyer is **not authenticated**: show a login or sign-up form. After auth, redirect back to the same URL so the claim flow resumes.
5. Once the buyer is authenticated:
   a. Grant the entitlement identified by `claimAssetId` to the authenticated user.
   b. Mark the token as consumed in your database so it cannot be reused.
   c. Call Micro's `claim-consumed` endpoint (Part 3 below).
   d. Show a success screen to the buyer.

**Important:** Do not require the buyer's email to match anything from Micro. The `claimId` token is the only connection — the buyer may sign in with a completely different email on your platform.

**Important:** A claim token is single-use. Once consumed, mark it in your DB and reject any repeat attempts.

---

## Part 3 — Outbound Callback: Confirm Delivery to Micro

Once you have granted the entitlement, POST back to Micro so the order is marked as delivered:

### Endpoint

```
POST https://trymicro.io/api/webhooks/claim-consumed
Content-Type: application/json
X-Vendor-Signature: <hmac-sha256-hex>

{
  "claimToken": "a3f9c2e1..."
}
```

### How to sign

```
body      = JSON.stringify({ "claimToken": "<token>" })
signature = HMAC-SHA256(MICRO_WEBHOOK_SECRET, body)
header    = "X-Vendor-Signature: " + signature
```

### Implementation examples

```js
// Node.js
const crypto = require("crypto")

async function confirmClaimConsumed(claimToken) {
  const body = JSON.stringify({ claimToken })
  const signature = crypto
    .createHmac("sha256", process.env.MICRO_WEBHOOK_SECRET)
    .update(body)
    .digest("hex")

  const res = await fetch("https://trymicro.io/api/webhooks/claim-consumed", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Vendor-Signature": signature,
    },
    body,
  })

  if (!res.ok) {
    console.error("Micro claim-consumed failed:", res.status, await res.text())
  }
}
```

```python
# Python
import hmac, hashlib, json, requests

def confirm_claim_consumed(claim_token: str):
    body = json.dumps({"claimToken": claim_token})
    signature = hmac.new(
        os.environ["MICRO_WEBHOOK_SECRET"].encode(),
        body.encode(),
        hashlib.sha256
    ).hexdigest()

    resp = requests.post(
        "https://trymicro.io/api/webhooks/claim-consumed",
        headers={
            "Content-Type": "application/json",
            "X-Vendor-Signature": signature,
        },
        data=body,
    )
    resp.raise_for_status()
```

**Expected response:** `200 { "ok": true }`

This endpoint is idempotent — it is safe to call more than once for the same token.

If you skip this step, the order stays in "pending fulfillment" on Micro. The buyer still has their asset, but the order will not show as delivered.

---

## Micro Vendor Dashboard Setup

Before testing, configure the following in your Micro vendor panel under **Settings → Webhook**:

| Field | What to enter |
|---|---|
| **Callback URL** | The full HTTPS URL of your inbound webhook endpoint, e.g. `https://yourplatform.com/webhooks/micro` |
| **Claim Redirect URL** | The base URL of your claim page, e.g. `https://yourplatform.com/claim` |
| **Webhook Secret** | Auto-generated — copy this value and set it as `MICRO_WEBHOOK_SECRET` in your environment |

Then, for each product you list on Micro, set the metadata field:

**Products → [your product] → Metadata**

| Key | Value |
|---|---|
| `vendor_asset_id` | Your internal identifier for this product/SKU (e.g. `game-key-minecraft-java`, `plan-pro`) |

This value becomes `vendorAssetId` in the `claim.created` payload and `claimAssetId` in the redirect URL.

---

## Full Flow Summary

```
Buyer checks out on Micro
         │
         ▼
Micro → POST /webhooks/micro          (claim.created, signed with shared secret)
         │   → verify X-Webhook-Signature
         │   → store { claimToken → vendorAssetId, status: PENDING }
         │   → return 200
         │
         ▼
Micro redirects buyer's browser to:
  https://yourplatform.com/claim?claimId={token}&claimAssetId={assetId}
         │
         ▼
Your claim page
         │   → read claimId + claimAssetId from query params
         │   → look up claimId in DB → find associated entitlement
         │   → ensure buyer is authenticated (login/signup if needed)
         │   → grant entitlement to buyer
         │   → mark token as CONSUMED in DB
         │
         ▼
Your server → POST https://trymicro.io/api/webhooks/claim-consumed
                   (body: { claimToken }, signed with shared secret)
         │   → Micro marks order as delivered
         │
         ▼
Buyer sees success screen
```

---

## Security Checklist

Implement all of the following before going live:

- [ ] Verify `X-Webhook-Signature` on every inbound `claim.created` event before processing
- [ ] Use `timingSafeEqual` (or `hmac.compare_digest` / `hash_equals`) — never plain string equality
- [ ] `MICRO_WEBHOOK_SECRET` is an environment variable, not hardcoded in source
- [ ] Your webhook and claim endpoints only accept HTTPS
- [ ] Claim tokens are single-use — check `status` before granting, mark `CONSUMED` after
- [ ] Test events (`"test": true`) are detected and skipped without provisioning
- [ ] `claim-consumed` is called only after the entitlement is actually granted

---

## Testing

Use the **Test Webhook** tab in your Micro vendor panel (**Settings → Webhook → Test**) to:

1. Send a test `claim.created` event to your configured `callback_url`. The panel shows the full request and response.
2. Simulate the redeem redirect — opens `{redirect_base_url}?claimId={testToken}&claimAssetId={assetId}` in a new tab so you can walk through the buyer flow end to end.

Test events include `"test": true` in the payload — your handler must detect this and skip real provisioning.

## PROMPT END
