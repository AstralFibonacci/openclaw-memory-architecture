# TOOLING.md

**Type:** Project service connections
**Loaded:** Every session this project is active

This file documents every external service connected to this project and how to reconnect if the agent loses context.

---

## Connected Services

### (Example) Supabase

- **Project URL:** `https://xxxx.supabase.co`
- **Purpose:** Database, auth, storage
- **Reconnect:** Use `SUPABASE_URL` and `SUPABASE_ANON_KEY` from `.env`
- **Dashboard:** https://supabase.com/dashboard/project/xxxx
- **Notes:** Row-level security enabled on all user tables

---

### (Example) Stripe

- **Purpose:** Payments and subscriptions
- **Mode:** Test / Live
- **Webhook endpoint:** `/api/webhooks/stripe`
- **Reconnect:** `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` from `.env`
- **Notes:** Webhook registered for `checkout.session.completed` and `customer.subscription.updated`

---

### (Example) Resend

- **Purpose:** Transactional email
- **From address:** `noreply@yourdomain.com`
- **Reconnect:** `RESEND_API_KEY` from `.env`
- **Notes:** Domain verified. Templates defined in `src/emails/`

---

## Environment Variables

> List of all `.env` keys this project needs (values NOT stored here).

```
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
RESEND_API_KEY=
```

---

## Reconnection Protocol

If any service appears disconnected:
1. Check `.env` file exists and has correct keys
2. Verify service dashboard for API key validity
3. Check service status page for outages
4. Re-test with a minimal API call before resuming work
