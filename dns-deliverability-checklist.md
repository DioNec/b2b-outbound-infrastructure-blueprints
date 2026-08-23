# Enterprise Cold Email DNS Setup Checklist

## 1. Domain Purchase & Setup
- Purchase secondary domains (.com, .co, .io) using Cloudflare or Namecheap.
- Avoid using the primary corporate domain for cold outreach.

## 2. DNS Authentication Records
- MX Records: Point to Google Workspace or Microsoft 365.
- SPF Record: v=spf1 include:_spf.google.com ~all (or Microsoft equivalent).
- DKIM Record: Generate 2048-bit key in Admin Console and add as TXT record.
- DMARC Record: v=DMARC1; p=none; rua=mailto:dmarc-reports@yourdomain.com

## 3. Tracking & Warmup
- Set up Custom Tracking Domain (CTD) in Instantly/Smartlead pointed to cname.instantly.ai.
- Enable automated warmup for minimum 14–21 days before sending live campaigns.
