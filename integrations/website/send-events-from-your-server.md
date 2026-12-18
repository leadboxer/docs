---
description: Send sign-ups, trials and other backend events to LeadBoxer
---

# Send events from your server

You can send events to LeadBoxer from your own backend, app server or automation tool, for example when someone signs up, starts a trial, upgrades or pays an invoice. They show up in the lead's clickstream next to their website visits.

### What you need

* Your dataset ID (in the App, under your dataset settings)
* A developer who can add a small HTTP call to your backend

### The short version

Your server calls `https://log.leadboxer.com/` with:

* `si`: your dataset ID
* `ti`: the name of the event, for example `trial_started`
* `ip`: the IP address of the visitor who did it (otherwise LeadBoxer sees your server's IP and shows your hosting company)
* the visitor's browser user agent as the `User-Agent` header
* `uid` (the LeadBoxer user ID from `ot_uid()` in the browser) or `email`, so the event lands on the right lead

Each event uses 1 credit, the same as a pageview.

### Step by step

The developer guide has the full list of parameters and copy-paste examples for cURL, Node.js, Python and PHP: [Server-side event tracking](https://developers.leadboxer.com/docs/server-side-events).

### Related

* [How to track user logins](how-to-track-user-logins.md)
* [Keep tracking working with ad blockers](first-party-tracking-with-cloudflare.md)
