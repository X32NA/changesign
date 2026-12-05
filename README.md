# ChangeSign (working name)

Change orders and quote follow-ups for small contractors.

## Current state: clickable demo

`index.html` is a self-contained demo with sample data, used to show contractors the idea before the real app is built. It runs entirely in the browser (data is kept in localStorage) and sends nothing.

What it shows:
- Jobs with the original quote, signed changes, and unsigned changes
- Creating a change order with labour, material and credit lines, photos, and 5% GST
- On-phone client signature and the signed PDF-style copy
- Emailing a signing link (simulated)
- Quote follow-ups with automatic reminders on day 3, 7 and 14 (simulated)

## Planned stack for version 1

Vercel (hosting), Supabase (logins, data, photos), Stripe (subscriptions), an email-sending service (reminders and PDFs).
