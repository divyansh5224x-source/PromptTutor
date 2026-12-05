# Brightloop

```
cp .env.example .env      # DATABASE_URL (PostgreSQL), AUTH_SECRET (32+ chars), CRON_SECRET
npm install
npm test                  # 17 unit tests: money, discounts, tax, state machines, plan rules
npm run db:push && npm run db:seed
npm run dev               # admin@brightloop.dev / Admin#12345   customer: shop@example.com / Shop#12345
npm run billing           # or POST /api/cron/billing with "Authorization: Bearer $CRON_SECRET"
```
Seed data includes one subscription that is already due, so the first billing run creates a draft invoice.
Emails (reset links, invoices) print to the server log until SMTP_URL is set.
