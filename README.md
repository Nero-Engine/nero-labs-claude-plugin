# Nero Labs Data Tools

Bulk jobs on spreadsheets, Google Sheets and Apify datasets, done from a conversation with Claude. Give Claude a sheet, a CSV link, a list of links or an Apify dataset and ask for the job in plain words. Claude picks the right Nero Labs tool, runs it in the cloud and replies with the result.

## What it does

| Ask Claude to... | Skill | Apify Actor | Price (Free plan rate) |
|---|---|---|---|
| Keep only rows that match a rule, sort, take the top N | `filter-dataset-rows` | [Dataset Filter & Transform](https://apify.com/nerolabs/dataset-filter-transform) | $0.002 per row kept |
| Remove duplicates and clean a messy list | `clean-and-dedupe-data` | [Dataset Cleaner & Exporter](https://apify.com/nerolabs/dataset-cleaner-exporter) | $0.002 per record |
| VLOOKUP or join two lists on a key | `join-two-datasets` | [Dataset Join & Merge](https://apify.com/nerolabs/dataset-join-merge) | $0.002 per joined row |
| Get the full text, author and date of every article in a list of news or blog links | `extract-article-text` | [Bulk Article Extractor](https://apify.com/nerolabs/bulk-article-extractor) | $0.002 per article |
| Read many RSS feeds or websites and get only the new posts | `read-rss-feeds` | [RSS Feed Reader](https://apify.com/nerolabs/rss-feed-reader) | $0.001 per item |
| Merge many lists or scraper runs and remove duplicates across them | `merge-datasets-remove-duplicates` | [Merge Datasets & Remove Duplicates](https://apify.com/nerolabs/dataset-merge-dedupe) | $0.001 per merged row |
| Count, sum, average per group, pivot tables | `group-by-and-pivot` | [Dataset Aggregate, Group By & Pivot](https://apify.com/nerolabs/dataset-aggregate-pivot) | $0.001 per input row |
| Show only new or changed rows since last time | `find-new-or-changed-rows` | [Dataset Diff & Change Detector](https://apify.com/nerolabs/dataset-diff-detector) | $0.005 per difference |
| Read text from images and scanned PDFs (OCR) | `ocr-images-and-scanned-pdfs` | [Bulk OCR](https://apify.com/nerolabs/bulk-ocr-image-pdf-to-text) | $0.005 per page |
| Pull text and tables out of PDFs | `extract-text-from-pdfs` | [PDF Extractor](https://apify.com/nerolabs/dataset-pdf-extract) | $0.01 per PDF |
| Screenshot every website in a list | `screenshot-websites` | [Website Screenshot Tool](https://apify.com/nerolabs/bulk-website-screenshots) | $0.002 per screenshot |
| SEO audit every website in a list | `seo-audit-websites` | [SEO Audit Tool](https://apify.com/nerolabs/bulk-seo-audit) | $0.005 per page |
| Download every image or file in a list | `download-files-from-links` | [Bulk Image & File Downloader](https://apify.com/nerolabs/bulk-file-downloader) | $0.004 per file |
| Transcribe audio and video | `transcribe-audio-and-video` | [Bulk Transcription](https://apify.com/nerolabs/bulk-transcription) | $0.01 per minute |
| Check PageSpeed and Core Web Vitals of many sites | `check-website-speed` | [Bulk PageSpeed & Lighthouse Checker](https://apify.com/nerolabs/bulk-pagespeed-checker) | $0.005 per report |
| Score and review phone calls | `score-call-recordings` | [Call Score](https://apify.com/nerolabs/call-score) | $0.04 per call minute |
| Enrich job posts: salary, seniority, remote, visa, skills | `enrich-job-posts` | [Job Post Enricher](https://apify.com/nerolabs/job-post-enricher) | $0.003 per job |
| Analyse reviews: sentiment, complaints, business reports, reply drafts | `analyze-customer-reviews` | [Review Analyzer](https://apify.com/nerolabs/review-analyzer) | $0.002 per review |
| Minimum wage at any US address on any date | `us-minimum-wage` | [US Minimum Wage by Address and Date](https://apify.com/nerolabs/us-minimum-wage) | $0.003 per lookup |
| Check a job post against pay transparency laws | `check-pay-transparency-rules` | [Pay Transparency Law Checker](https://apify.com/nerolabs/pay-transparency-rules) | $0.003 per check |
| Which US states a seller must register in for sales tax | `check-sales-tax-nexus` | [US Sales Tax Economic Nexus Checker](https://apify.com/nerolabs/us-sales-tax-nexus) | $0.003 per check |
| Who to notify after a data breach, and by when | `breach-notification-deadlines` | [Data Breach Notification Deadlines](https://apify.com/nerolabs/breach-notification-deadlines) | $0.003 per check |
| Find contact emails, phones and socials on websites | `find-website-contact-details` | [Website Email Extractor, Phone & Contact Finder (CSV, Sheet)](https://apify.com/nerolabs/website-contact-finder) | $0.02 per website contact |
| Validate an email list before sending | `validate-email-list` | [Bulk Email Validator & List Cleaner: MX, Disposable & Typos](https://apify.com/nerolabs/email-list-cleaner) | $0.002 per address |
| Validate and format phone numbers | `validate-phone-numbers` | [Bulk Phone Number Validator & Cleaner: Carrier, CSV or Sheet](https://apify.com/nerolabs/phone-number-validator) | $0.002 per phone number |
| See what tech a website runs on (Shopify, WordPress...) | `detect-website-tech-stack` | [Tech Stack Detector: Wappalyzer & BuiltWith Alt, CSV or Sheet](https://apify.com/nerolabs/tech-stack-detector) | $0.005 per website |
| Check domain age, expiry and WHOIS | `check-domain-whois-age` | [WHOIS Lookup & Domain Age Checker: Bulk Expiry, RDAP from CSV](https://apify.com/nerolabs/domain-whois-checker) | $0.005 per domain |
| Classify, tag or extract from every row with AI | `ai-enrich-rows` | [Dataset AI Enrichment: Bulk LLM & GPT Classify and Extract](https://apify.com/nerolabs/dataset-ai-enrich) | $0.005 per row enriched |
| Make charts and a PDF report from data | `make-charts-and-pdf-report` | [Chart Generator & PDF Report from Any Dataset, CSV or JSON](https://apify.com/nerolabs/dataset-charts-report) | $0.03 per chart |
| Load data into Postgres, Supabase or MySQL | `push-data-to-database` | [Dataset to Postgres, Supabase & MySQL (Database Push)](https://apify.com/nerolabs/dataset-to-database) | $0.002 per row written |
| Check if a UK business or trader is legit | `verify-uk-business` | [UK Business Trust Check: Verify Any UK Company or Trader](https://apify.com/nerolabs/uk-business-trust-check) | $0.05 per business checked |
| Full risk report on a UK company | `uk-company-risk-report` | [UK Company Risk Report (Companies House + Gazette)](https://apify.com/nerolabs/uk-company-risk-report) | $0.5 per risk report delivered |
| Watch UK companies for new filings and director changes | `monitor-uk-companies-house` | [UK Companies House Monitor: Filings, Directors & PSC Alerts](https://apify.com/nerolabs/uk-companies-house-monitor) | $0.01 per company lookup |
| Alerts on new SEC filings (8-K, Form 4, 13D) | `monitor-sec-filings` | [SEC Filings Monitor: EDGAR 8-K, Form 4 Insider & 13D Alerts](https://apify.com/nerolabs/sec-edgar-filing-monitor) | $0.1 per result |
| Look up or watch Irish companies | `ireland-company-lookup` | [Ireland CRO Company Registry Lookup & Monitor: Filing Alerts](https://apify.com/nerolabs/ireland-cro-monitor) | $0.01 per company lookup |
| Look up or watch Polish companies (KRS) | `poland-company-lookup` | [Poland KRS Company Registry Lookup & Monitor (KYB)](https://apify.com/nerolabs/poland-krs-monitor) | $0.01 per company record returned |
| Find the nearest UK tip for a postcode | `find-uk-tip-recycling-centre` | [UK Waste & Tip Finder](https://apify.com/nerolabs/uk-waste-tip-finder) | $0.02 per site found |
| FFXIV market board prices and deal alerts | `ffxiv-market-prices` | [FFXIV Market Board Price Checker + Deal Monitor](https://apify.com/nerolabs/ffxiv-market-monitor) | $0.01 per item price checked |
| Irish passport application status | `ireland-passport-status` | [Ireland Passport Application Status Tracker](https://apify.com/nerolabs/ireland-passport-tracker) | $0.01 per application lookup |
| Australia visa processing times | `australia-visa-processing-times` | [Australia Visa Processing Time Monitor](https://apify.com/nerolabs/au-visa-processing-monitor) | $0.01 per visa processing-time lookup |
| New Zealand visa processing times | `new-zealand-visa-processing-times` | [New Zealand Visa Processing Time Monitor](https://apify.com/nerolabs/nz-visa-processing-monitor) | $0.01 per visa processing-time lookup |

Each skill tells Claude when to use its tool, what to pass, what it costs and how to read the result. Full pricing, including small per-file export and webhook charges, is in each skill and on each Actor's Apify page.

## Use it

1. Add the plugin, then connect its **Nero Labs** connector and sign in with your Apify account (free to create at apify.com; new accounts include free monthly credit).
2. Ask in plain words, for example:
   - "Filter this Apify dataset to rows with no website"
   - "Screenshot every site in this Google Sheet"
   - "Transcribe the recordings in this CSV with speaker labels"
   - "Which of these 300 sites have a slow mobile PageSpeed score?"
3. Claude runs the tool and answers with the result: a table, counts and download links. Results also stay in your Apify account.

Before a run likely to cost more than about $1, Claude tells you the estimate and sets a cap.

## Pricing and billing

Runs are billed per result to **your own Apify account** at the Actor's pay-per-event price shown above. There is no subscription and no charge from this plugin itself. Failed links, blocked sites and skipped items are not charged. Paid Apify plans get tier discounts.

## Not professional advice

The visa, immigration, passport, pay, tax, breach-deadline and company-risk skills give general information from official public sources. It is not legal, immigration or tax advice. Check the official source or a qualified adviser before acting on it. Claude is instructed to say so in every answer from these skills:

- Visa and immigration: `australia-visa-processing-times`, `new-zealand-visa-processing-times`, `ireland-passport-status`, and the visa sponsorship field of `enrich-job-posts` (it only records what a job post says).
- Law and deadlines: `breach-notification-deadlines`, `check-pay-transparency-rules`.
- Pay and tax: `us-minimum-wage`, `check-sales-tax-nexus`.
- Company risk and trust: `uk-company-risk-report` and `verify-uk-business` (an automated read of public records, not a finding of wrongdoing).

## Where contact and people data comes from, and how to opt out

- **`find-website-contact-details`** reads only a business's own public website pages (the home page and contact-like pages on the same site). It returns role inboxes such as info@ and sales@ by default, never guesses an address, and honours robots.txt. Opt out, two ways: add `User-agent: nerolabs-website-contact-finder` and `Disallow: /` to the site's robots.txt, or email founder@neroengine.com from an address at the domain to be put on the tool's do-not-read list, which the tool obeys on every run (the row comes back as `opted_out` and is not charged). Privacy concerns also go to founder@neroengine.com. **Legal basis:** Nero Labs does not hold, store or see these contact details. Each run reads the public pages live and the results go only to the Apify account of the person who ran it. That person is the controller and needs their own lawful basis for using the details; for contacting a business at its published role inbox this is normally legitimate interests (UK GDPR and EU GDPR Article 6(1)(f)), and marketing email rules such as the UK's PECR still apply to them.
- **Registry tools** (`uk-company-risk-report`, `verify-uk-business`, `monitor-uk-companies-house`, `ireland-company-lookup`, `poland-company-lookup`, `monitor-sec-filings`) read only the named official public registers (Companies House, The Gazette, the UK Sanctions List, the Food Standards Agency, the Irish CRO, the Polish KRS, SEC EDGAR). They can show officer, board or insider names as the register publishes them. Nero Labs cannot change a register entry: ask the register itself to correct, protect or remove it. For anything Nero Labs itself can do about a request, email founder@neroengine.com.
- **`validate-email-list`** and **`validate-phone-numbers`** only check the addresses and numbers the user supplies. They look up nobody's details. A person who wants their address or number removed should ask the owner of the list.

## Data

The plugin itself stores nothing and contains no code: it is instructions (skills) plus one connector.

- **Connector:** Apify's hosted MCP server at `mcp.apify.com`, limited to the 41 Nero Labs Actors listed above. You sign in to it with Apify OAuth. Claude sends the inputs you give (dataset IDs, file and sheet links, lists of URLs, inline rows) to Apify, which runs the Actor in your Apify account and stores the results in your account's datasets and key-value stores, under your Apify data retention settings.
- **Links you supply:** the Actors download the files, sheets, websites and media you point them at.
- **Outside services used by some Actors:**
  - Bulk Transcription and Call Score send the audio of your recordings to OpenAI's speech and language API (`api.openai.com`) to transcribe and review them.
  - Bulk PageSpeed & Lighthouse Checker sends each page URL to Google's PageSpeed Insights API (`googleapis.com`).
  - HTTP Request Sender sends your rows to the API endpoint you choose, with the credentials you give it.
  - Dataset to Postgres, Supabase & MySQL writes your rows into the database you choose, with the connection string you give it.
  - Dataset AI Enrichment and the Chart Generator's optional summary send row text to AI models through Apify's OpenRouter Actor (openrouter.ai).
  - Website Contact Finder, Tech Stack Detector and UK Business Trust Check read the public websites you list; Trust Check and the company tools query official registers (Companies House, The Gazette, UK Sanctions List, Food Standards Agency, Ireland CRO, Poland KRS, SEC EDGAR).
  - The monitors read their public sources (Universalis, OpenStreetMap, Irish DFA passport tracker, Australian Home Affairs, Immigration New Zealand). Where a site blocks a request, the page is skipped and reported as blocked, and no tool in this plugin tries to get round a block.
  - The data tools (filter, clean, join, pivot, diff, OCR, PDF, screenshots, downloads, email and phone validation, WHOIS) work inside the Apify run, apart from reading the links, domains and DNS records you give them.
- Nero Labs, the publisher, receives the usual Apify developer statistics (run counts and charges), not your data.

Full privacy policy: [PRIVACY.md](PRIVACY.md).

## Changelog

- **1.10.0 (19 December 2026):** (1) Removed the residential proxy option and any other way round a site's blocking from the article extractor, contact finder and tech stack skills; a blocked page is now skipped and reported as blocked. (2) Added a "not legal, immigration or tax advice" notice, which Claude must include in its answer, to the visa, immigration, passport, pay, tax, breach-deadline and company-risk skills. (3) Added data source and opt-out statements for every skill that returns business contact details or named officers; the contact finder now has a do-not-read list a business can join. (4) Removed `uk-self-storage-prices` and `uscis-processing-times`, because their Actors always fetch through a residential proxy.

## Support

Open an issue on any Actor's **Issues** tab on Apify (for example https://apify.com/nerolabs/dataset-filter-transform/issues), or on this repository.

## About

Built by Nero Labs (Nero Engine Group Ltd, UK). All Actors: https://apify.com/nerolabs. Licence: MIT.
