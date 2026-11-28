# The add-on trap: how to find the real monthly price of a sending tool

A pricing page rarely shows what you will pay. It shows the entry price for the plan with the smallest feature set, and the features you actually need are sold separately. Woodpecker is a textbook example: the headline plan is cheap, the API is an add-on, and so are LinkedIn and agency clients. Comparing it with Instantly shows how to build an honest monthly price.

## Step one: list what you need

Write the features that must be in your setup, not nice-to-haves. For an automated stack, the list is usually the API, webhooks, an agent connection (MCP) and enough volume.

## Step two: find the cheapest combination that has them

On Instantly, API v2 is on every paid Outreach plan, so Growth at $47 a month billed monthly ($37.60 billed annually) already has it. Webhooks start on Hyper Growth ($97 a month) and up, with 18 event types. The page states a documented 6,000 requests a minute per workspace.

On Woodpecker, no plan includes the API without an add-on. The 5,000-emails plan is $39 a month, or $26 a month billed annually, plus the Integrations, API, webhooks, MCP Server and CLI add-on at $20 a month, so $59 a month on monthly billing. That add-on processes one request at a time, and it has no annual discount.

## Step three: price the other add-ons

Woodpecker is priced on emails sent per month, from 5,000 ($39) to 1,000,000 ($999), with unlimited mailboxes and team members. LinkedIn, the API, agency clients and extra Lead Finder credits are add-ons, and hitting the monthly cap stops sending. Annual billing gives up to 33% off email plans (the 5,000 plan is $312 a year).

Instantly uses flat plans by emails a month and uploaded contacts (a fixed limit that does not reset monthly), with unlimited mailboxes and warmup. Its lead database and AI run on a separate credits subscription from $9 a month. Annual billing is 20% off Outreach plans and 10% off credits plans.

## Step four: check the agency numbers

If you run client work, Woodpecker's agency setup is $27 a month per client, with API endpoints that create client accounts and keys. Instantly has an Agency page with white-label and sub-workspaces. The page picks Woodpecker for email plus LinkedIn steps from one API and a cheaper agency setup.

## Step five: read the webhook details

Woodpecker's webhooks come with the API add-on, with 26 event types across email, LinkedIn and tasks, set per account rather than per campaign. Events arrive in batches of up to 100, with retries on exponential backoff. Instantly's webhooks, as noted, start higher in price, and a failing webhook is disabled with no retry schedule published.

## Step six: do not forget the data

Lead data is part of the monthly price too. Woodpecker includes Lead Finder credits, at 1.5 credits per email, and extra Lead Finder credits are an add-on. Instantly's SuperSearch, with 450M+ B2B leads, sits on its separate credits plan. If you buy contact data anyway, add the right line to each side before you compare totals.

## Step seven: verify the trial claims

Instantly's trial is 14 days, no card, and the pricing page lists 1,000 emails and 250 uploaded contacts, while the trial account showed 1,250 emails a month and API keys worked, but the help center says 1,000 emails and no API. Woodpecker's is 14 days, no card or phone. The signup page and in-app billing showed 500 sent emails on 25 Oct 2026, while the pricing file says 100. The API add-on is free during the trial, with 100 Lead Finder credits.

When pages disagree, trust the account you can see, and write the date next to it.

## The honest comparison

For the same job, an API-driven sending stack:

- Instantly: Growth, $47 a month billed monthly, API included.
- Woodpecker: $39 plan plus $20 API add-on, $59 a month on monthly billing.

Pick Instantly for heavy API work, with the API in the base plan and no add-on. Pick Woodpecker for email plus LinkedIn steps in one campaign and one API, and a cheaper agency setup. Both have official MCP servers.

The other points, including auth, keys and security, are on the [Instantly vs Woodpecker comparison of real monthly prices with add-ons](https://www.onegtmlab.dev/tool-directory/compare/instantly-vs-woodpecker), verified on 25 Oct 2026.

Jainendra Ojha, Founder and CEO, OneGTMLab
