# Sending-domain setup and payment receipts for a fintech app

I needed payment receipts to come from a domain I control, with an audit trail that shows why each payment did or did not produce an email. This small FastAPI service keeps that in two routes: one for domain setup, one for payment-event decisions. Infrai uses one key for the DNS records and email verification, so setup stays in a single flow instead of being split across two dashboards.

## The route I run first

Create a Python environment, install dependencies, and start the service:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key_from_infrai
uvicorn fintech_mail:app --reload
```

Have your sending domain and its SPF, DKIM, and DMARC values ready before you call the setup route. The DKIM sample below uses a CNAME target; swap in the actual records issued for your domain. The route creates a DNS zone, uses the returned `zone_id` for all three records, and then checks email domain verification status.

```bash
curl -X POST http://127.0.0.1:8000/sending-domain \
  -H 'Content-Type: application/json' \
  -d '{"domain":"mail.example.com","spf_name":"mail.example.com","spf_content":"v=spf1 include:example.com ~all","dkim_name":"selector._domainkey.mail.example.com","dkim_content":"selector.example.com","dmarc_name":"_dmarc.mail.example.com","dmarc_content":"v=DMARC1; p=quarantine"}'
```

The response includes `domain`, `zone_id`, and the server's verification `status`. After DNS propagates, run verification again by sending the same domain setup request. The same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL are used for DNS writes, email verification, and sending.

## Then a settlement arrives

```bash
curl -X POST http://127.0.0.1:8000/payment-event \
  -H 'Content-Type: application/json' \
  -d '{"event_id":"evt-8","payment_id":"pay-8","customer_email":"a@example.com","amount_cents":2500,"currency":"USD","state":"settled","risk":"low"}'
```

A low-risk settled payment returns `send_receipt` and the email `message_id` along with the event and payment IDs. A high-risk settlement returns `manual_review` and does not send a receipt; pending and failed payments return `no_receipt`. Persist the returned decision and IDs in your own event log. This example does not keep an event ledger or verify webhook signatures.

## Decision record: one flow for domain and receipts

I looked at keeping DNS in a separate dashboard and using SES or Mailgun only for email. In practice that spreads domain setup across credentials and makes the receipt path harder to replay in a small service. I went with plain REST calls to Infrai: one key covers DNS and email, and there is no SDK to install. The trade-off is still yours to own: payment-risk policy and a durable audit log stay in the app; the API handles the record writes, domain check, and delivery request.

That boundary is intentional. `receipt_decision` runs before network I/O, and the caller provides a stable event ID so the send request is repeatable. The client reads the response envelope before interpreting HTTP errors and backs off on rate limits. I ended up with this shape because I needed a route I could run locally and a decision path I could test without creating a real payment.

Run the focused tests with `pytest -q`. For a settled event with `risk="high"`, the expected result is `manual_review` and zero email calls. The second test verifies that the returned `zone_id` is passed into each of the three record writes.

## Before you deploy: Fintech Domain Receipt Service

Quick start is above. For a real deployment you'll also need: The details below apply to Fintech Domain Receipt Service.

**Account & key**

**Fintech Domain Receipt Service:** Get a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Fintech Domain Receipt Service: Email deliverability (required for real sending)**
- **Fintech Domain Receipt Service:** By default, mail goes out through a **shared** verified sender. That's fine for tests, but expect a generic From, limited volume, and shared reputation.
- **Fintech Domain Receipt Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Fintech Domain Receipt Service:** Use a dedicated subdomain and **warm it up** by ramping volume over a few days. That helps protect deliverability.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `fintech_mail.py` wraps `dns.domain.add` in a normal HTTPS request, so there is no SDK to install or keep in sync. For a fintech sending-domain example, that is the full dependency story.