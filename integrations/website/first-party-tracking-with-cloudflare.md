---
description: Serve the LeadBoxer script from your own subdomain with a Cloudflare Worker
---

# Keep tracking working with ad blockers

Some ad blockers and privacy extensions block `leadboxer.com` when it is loaded by another website. Visitors who use them are not tracked.

If your website runs on Cloudflare, you can serve the LeadBoxer script from a subdomain of your own site (for example `t.example.com`). The browser then only talks to your domain, and a small Cloudflare Worker passes the tracking data on to LeadBoxer.

### What it takes

1. Create a Cloudflare Worker with the code from the developer guide.
2. Connect it to a subdomain of your site.
3. Change the LeadBoxer script tag (or your Google Tag Manager tag) to load from that subdomain.

It takes about 10 minutes. Credits and the data you see in the App don't change.

### Step by step

Follow the developer guide: [Serve the tracking script and collect hits on your own domain](https://developers.leadboxer.com/docs/white-labeling-the-leadboxer-tracking-script-with-cloudflare).

### Related

* [Lead Tracking Pixel](lead-tracking-pixel.md)
* [Google Tag Manager (GTM)](google-tag-manager-gtm.md)
* [Send events from your server](send-events-from-your-server.md)
