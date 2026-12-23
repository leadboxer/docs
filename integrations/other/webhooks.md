---
description: Send leads to your own tools the moment they visit, enter a segment or get a tag
---

# Webhooks

A webhook sends lead data from LeadBoxer to another tool in real time. As soon as a lead visits your website, enters a segment or gets a tag, LeadBoxer posts a message to a web address (URL) that you choose. Use it with Zapier, Make, n8n or your own server, for example to create a deal in your CRM when a target account looks at your pricing page.

Webhooks work on every plan. Each delivered lead uses 1 credit.

<figure><img src="../../.gitbook/assets/webhooks-page.png" alt="The Webhooks page in LeadBoxer App with one webhook and its recent deliveries"><figcaption></figcaption></figure>

## Add a webhook

You need to be an account admin. Other users can see webhooks but not change them.

1. In your other tool, create a step that receives a webhook and copy its URL. In Zapier this is **Webhooks by Zapier > Catch Hook**, in Make a **Custom webhook** and in n8n the **Webhook** node, set to POST. The URL must start with `https://`.
2. In LeadBoxer App, go to [Integrations → Data → Webhooks](https://app.leadboxer.com/integrations-connectors/data/webhooks) and click **Add webhook**.
3. Paste the URL and give the webhook a name.
4. Under **Lead activity**, choose the dataset and, if you want, a [segment](../../fundamentals/elements/segments.md).
5. Choose what should send a message, see the table below, and click **Add webhook**.
6. Copy the **signing secret**. It is shown only once. A developer can use it to check that messages really come from LeadBoxer. You don't need it for Zapier, Make or n8n.
7. Open the webhook and click **Send test** to check that your tool receives it.

<figure><img src="../../.gitbook/assets/webhooks-add.png" alt="The Add webhook window with a dataset, a segment and three triggers"><figcaption></figcaption></figure>

| Option | When a message is sent |
| ------ | ---------------------- |
| **Enters the segment** | Once, the first time a lead matches the segment |
| **Gets a tag** | When a tag is added to a lead: in the App, by the API or by a workflow |
| **Visits your site** | Each new visit, at most once every 5 minutes per lead |
| **Credits running low** | When your account has used 80% or 100% of its credits. Free |

{% hint style="info" %}
Choose a segment, so you only get the leads you care about. Without a segment, every visit in the dataset sends a message and uses 1 credit. When you choose a segment, the App shows about how many leads a day to expect.
{% endhint %}

## Add a webhook to a segment

You can also turn it on while you save a segment. In the last step, tick **Send the leads of this segment to a webhook in real time** and paste the URL.

<figure><img src="../../.gitbook/assets/webhooks-segment.png" alt="The Real time (webhook) option in the last step of the Create Segment window"><figcaption></figcaption></figure>

## Check deliveries

Open a webhook to see its recent deliveries and whether your tool accepted them. LeadBoxer tries a failed message again, up to 7 times in about 35 hours. Click **Send again** to retry one yourself; this works for 7 days.

If every message fails for 3 days, LeadBoxer turns the webhook off and emails the owners and admins of your account. Fix the problem in your other tool, then turn the webhook back on with the switch.

## What does it cost?

* 1 credit for each lead message that your tool accepts
* Test messages, failed messages and credit alerts are free

If you run out of credits on the Free plan, lead messages stop until you have credits again. On a paid plan or pay-as-you-go they continue as extra usage. See [LeadBoxer Credits](../../fundamentals/elements/leadboxer-credits.md).

## Good to know

* An account can have up to 10 webhooks.
* The message contains the lead and company data that LeadBoxer knows, including personal data such as an email address. Only send it to tools you trust.
* If you delete a segment, its webhooks are turned off.

For developers: the [Webhooks guide](https://developers.leadboxer.com/docs/webhooks-guide) describes the message format, how to check the signature and the API.
