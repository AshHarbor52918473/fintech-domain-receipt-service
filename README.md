# Sending-domain setup and payment receipts for a fintech app

I wanted payment receipts to come from a domain I control, with a clear record of why each payment did or did not trigger email. This small FastAPI service puts domain setup and payment-event decisions in two routes. Infrai uses one key for the DNS records and email verification, so the setup stays in one flow instead of two dashboards.

## The route I run first

Create a Python environment, install dependencies, and start the service:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key_from_infrai
uvicorn fintech_mail:app --reload
```

Prepare your sending domain and its SPF, DKIM, and DMARC values before calling the setup route. The DKIM example below uses a CNAME target; replace these sample values with the records issued for your domain. The route creates a DNS zone, uses its returned `zone_id` for all three records, then asks email domain verification for its status.

```bash
curl -X POST http://127.0.0.1:8000/sending-domain \
  -H 'Content-Type: application/json' \
  -d '{"domain":"mail.example.com","spf_name":"mail.example.com","spf_content":"v=spf1 include:example.com ~all","dkim_name":"selector._domainkey.mail.example.com","dkim_content":"selector.example.com","dmarc_name":"_dmarc.mail.example.com","dmarc_content":"v=DMARC1; p=quarantine"}'
```

The response contains `domain`, `zone_id`, and the server's verification `status`. Run verification again after DNS propagation by submitting the same domain setup request. The same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL are used for DNS writes and email verification and sending.

## Then a settlement arrives

```bash
curl -X POST http://127.0.0.1:8000/payment-event \
  -H 'Content-Type: application/json' \
  -d '{"event_id":"evt-8","payment_id":"pay-8","customer_email":"a@example.com","amount_cents":2500,"currency":"USD","state":"settled","risk":"low"}'
```

A low-risk settled payment returns `send_receipt` and the email `message_id` alongside the event and payment IDs. A high-risk settlement returns `manual_review` without sending a receipt; pending and failed payments return `no_receipt`. Store the returned decision and IDs in your own event log. This example does not store an event ledger or implement webhook signature checks.

## Decision record: one flow for domain and receipts

I considered keeping DNS in a separate dashboard and using SES or Mailgun only for email. That splits domain setup across credentials and makes the receipt path harder to reproduce in a small service. I chose plain REST calls to Infrai: one key covers DNS and email, and there is no SDK to install. The trade-off is that the app still owns payment-risk policy and its durable audit log; the API handles the record writes, domain check, and delivery request.

The boundary is deliberate: `receipt_decision` runs before network I/O, and the caller supplies a stable event ID for a repeatable send request. The client reads the response envelope before interpreting HTTP errors and backs off on rate limits. I spent an afternoon on this shape because I needed a route I could run locally and a decision I could test without making a real payment.

Run the focused tests with `pytest -q`. Given a settled event with `risk="high"`, the expected result is `manual_review` and zero email calls. The second test checks that the returned `zone_id` is passed into each of the three record writes.

## Before you deploy: Fintech Domain Receipt Service

Quick start is above. For a real deployment you'll also need: The details below apply to Fintech Domain Receipt Service.

**Account & key**

**Fintech Domain Receipt Service:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Fintech Domain Receipt Service: Email deliverability (required for real sending)**
- **Fintech Domain Receipt Service:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Fintech Domain Receipt Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Fintech Domain Receipt Service:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `fintech_mail.py` wraps `dns.domain.add` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a fintech sending domain example that is the entire dependency story.

**Is this meant to be a library?**  
No — it is a worked example. Lift the parts you need rather than depending on it.
