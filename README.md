# CCA Cert Guides

Free certification study guides for Cyber Compliance Academy. All guides are free lead magnets that point readers to the Discord community.

## Subdomain map

Each folder is one guide, deployed as its own site on its own subdomain:

| Folder | Subdomain | Guide |
| --- | --- | --- |
| securityplus | securityplus.cyber-compliance-academy.com | CompTIA Security+ (SY0-801), 30 practice questions |
| google-cybersecurity | google-cybersecurity.cyber-compliance-academy.com | Google Cybersecurity Certificate, 35 practice questions |
| cisa | cisa.cyber-compliance-academy.com | ISACA CISA, 30 practice questions |
| cissp | cissp.cyber-compliance-academy.com | ISC2 CISSP, 40 practice questions |
| iso27001 | iso27001.cyber-compliance-academy.com | ISO 27001 Lead Auditor, 30 practice questions |
| crisc | crisc.cyber-compliance-academy.com | ISACA CRISC, 29 practice questions |

## Hosting setup (per guide)

Create one site per guide in Netlify (same as the GRC Academy app) or Cloudflare Pages:

1. Connect this repo.
2. Set the publish / root directory to the guide's folder (for example `securityplus`).
3. No build command, the folder's index.html is the whole site.
4. Add the custom domain from the table above.

## Updating a guide

Edit the guide's index.html (or replace it with a fresh export) and push to main. The site redeploys automatically. Exam dates, prices, and question counts live in the page itself, so updates are just file edits.
