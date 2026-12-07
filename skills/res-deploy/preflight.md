# Deploy checklist: {{your app}}

Date: {{YYYY-MM-DD}}  Commit: {{sha}}  Deployment authorization: {{source and scope}}

## Preflight (record result and whether each item blocks this release)

- [ ] e2e suite green: {{n passed / n}}
- [ ] no open S1 or S2 bugs
- [ ] parity against RES release scope: {{n/n}}, feature score {{n}}
- [ ] identity sweep findings reviewed (`sweep.py` if configured)
- [ ] store listing passes (`listing.py` exit 0), if shipping to stores
- [ ] production build passes
- [ ] privacy policy and terms live, every processor listed
- [ ] account deletion works
- [ ] favicon, titles, OG image, emails and app icon reviewed against RES barriers

## Production

- [ ] production data isolation, backups and migrations planned
- [ ] env vars set (names match .env.example)
- [ ] payments, if used: live products, prices and webhook verification; authorized transaction test
- [ ] OAuth redirect URIs and origins include the production domain
- [ ] Google OAuth verification approved (if using sensitive scopes)
- [ ] email sending domain verified

## Domain

- [ ] A @ -> {{value}}
- [ ] CNAME www -> {{value}}
- [ ] SPF, DKIM, DMARC set
- [ ] canonical host chosen, the other redirects
- [ ] HTTPS valid

## Watch

- [ ] error tracking
- [ ] uptime checks
- [ ] analytics
- [ ] core flow done on the live site, desktop and phone
