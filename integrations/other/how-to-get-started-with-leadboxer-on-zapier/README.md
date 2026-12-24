# Zapier

The LeadBoxer app for Zapier sends your leads to the tools you already use (CRM, Slack, Google Sheets, email and 7,000+ more), and enriches data from other apps with LeadBoxer lookups. You don't need to write any code.

{% hint style="info" %}
**New in December 2026: LeadBoxer for Zapier 2.0.** It connects with your API key only and uses the official LeadBoxer API. Zaps built on the old version (where you logged in with email and API key) stop working on **31 January 2027**. To move a Zap over, open it, pick the LeadBoxer step again, and connect with your API key.
{% endhint %}

## What you can do

**Triggers** (start a Zap):

* **New Lead**: a company or person visits your website for the first time.
* **New Lead Visit**: a lead starts a new visit. You can filter on a page, for example `"/pricing"`.

Both triggers let you pick a dataset (website) from a list, choose which lead types to include (identified companies, identified people, unidentified visitors), and set a minimum lead score.

**Searches** (look up data in a Zap step):

* **Find Company by IP**: the company behind an IP address.
* **Find Company by Domain**: firmographics for a company domain.
* **Find Person by Email**: the professional profile behind a work email.
* **Find People by Persona**: people at a company who match job titles.
* **Find Work Email**: the work email of one of those people.

**Action:**

* **Get Credit Balance**: the credits you have left. This is free.

Lookups use credits only when they find something. See [Pricing explained](../../../fundamentals/leadboxer-pricing-explained.md) for credit costs.

## Connect LeadBoxer

1. In Zapier, click **Create** → **Zaps** and search for **LeadBoxer**.
2. Pick a trigger (for example **New Lead**) or a search.
3. Click **Sign in** and paste your LeadBoxer **API key**. You find it in LeadBoxer under [Integrations → API key](https://app.leadboxer.com/integrations-connectors/data/api-key). No API key yet? Get a free one at [signup.leadboxer.com](https://signup.leadboxer.com).
4. Choose your **Dataset** from the list. If you track several websites, make one Zap per dataset; you can add the dataset name as a tag in the next steps to keep track of where leads come from.
5. (Optional) Choose the **Lead Types** and a **Minimum Lead Score**, for example 20, so only your best leads move on.
6. Click **Test trigger**, add the app you want to send the lead to, and turn the Zap on.

New Lead and New Lead Visit check for new leads every few minutes (how often depends on your Zapier plan).

## Guides

* [Connect LeadBoxer to Salesforce with Zapier](connect-leadboxer-to-salesforce-with-zapier.md)
* [Connect LeadBoxer to Pipedrive with Zapier](connect-leadboxer-to-pipedrive-with-zapier.md)
* [Connect LeadBoxer to Slack with Zapier](connect-leadboxer-to-slack-with-zapier.md)
* [Advanced Zapier usage](advanced-zapier-usage.md): call the LeadBoxer API from a Zap.
* [Zapier webhook](zapier-webhook.md): send data from other tools into LeadBoxer.

Find the app on Zapier: [zapier.com/apps/leadboxer/integrations](https://zapier.com/apps/leadboxer/integrations). For developers: [Zapier on the developer portal](https://developers.leadboxer.com/docs/zapier).

Still need help? [Contact us](mailto:hello@leadboxer.com)
