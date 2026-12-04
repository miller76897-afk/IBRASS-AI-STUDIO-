# IBRASS AI STUDIO v2 — monthly subscription foundation

## What is included
- Responsive website frontend from the project
- Express backend
- Email/password registration and login endpoints
- SQLite user and entitlement records
- One free video allowance per account
- Monthly subscription checkout scaffold using Paystack
- Paystack webhook signature verification scaffold
- Server-side AI story provider endpoint
- Video provider integration endpoint with free-trial protection
- Voice narration via browser speech synthesis
- Script and storyboard downloads

## Important: this is a foundation, not a finished commercial launch
The payment provider, AI providers, media storage, job polling, email verification, password reset, abuse prevention and production deployment still need configuration and end-to-end testing. Do not accept real payments until Paystack test-mode webhooks, plan events, renewals, cancellations and failed payments have been tested. The webhook event mapping may need adjustment to match your Paystack dashboard's exact subscription event payloads.

## Run locally
1. Install Node.js (current LTS).
2. Open a terminal in this folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Set a long random `JWT_SECRET`.
6. Run `npm start`.
7. Visit `http://localhost:3000`.

## Frontend connection note
The existing `index.html` from v1 is included in the project archive. To use account login and paid video features, connect its UI to:
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/me`
- `POST /api/billing/checkout`
- `GET /api/billing/status`
- `POST /api/video`

Send `Authorization: Bearer <token>` on authenticated API calls. Do not store secrets in frontend code. For a production site, use secure, httpOnly cookie sessions instead of localStorage bearer tokens.

## Paystack setup
- Have the responsible adult/business account holder create the Paystack account and monthly plan.
- Start in test mode.
- Put the plan code and secret test key in server environment variables.
- Configure the webhook URL as `https://YOUR-DOMAIN/api/billing/paystack-webhook`.
- Verify the provider's exact webhook event names and payloads in test mode.
- Switch to live mode only after the adult account holder has completed provider requirements and testing.

## Remaining integrations
- Add actual AI image provider endpoint and secure upload/storage.
- Add actual AI video provider endpoint, async job polling/webhook handling and final output URL.
- Add an AI voice provider if downloadable narration audio is needed; browser speech synthesis only speaks on the user's device.
- Add project persistence, moderation, quotas, monitoring, backups and legal/privacy pages before public launch.


## Image upload status
The frontend now includes local previews for character, background and reference images.
This is not persistent cloud upload yet. Before public launch, add private object storage
(e.g. Supabase Storage or an S3-compatible provider), signed upload URLs, access rules,
file scanning, and ownership checks. Do not send private user images to an AI provider
without clearly explaining that processing to the user.

## Important billing limitation
The subscription checkout and webhook are an integration scaffold, not a verified live
billing product. Confirm the current Paystack subscription plan/webhook payloads with
Paystack's official documentation and test account before production. A responsible adult
or guardian/business account holder must own and configure payment-provider accounts.
