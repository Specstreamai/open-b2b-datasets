# Open B2B Datasets: Sanctions, Tenders, SaaS Subprocessors, SEC Form D, FDA and Federal Contracts (CSV)

SpecStream, the live web data engine.

16 B2B datasets read from live government registers, procurement portals and company trust centers, published here as free sample CSVs of up to 50 rows each. Every sample names organizations only. SpecStream keeps each full dataset current, and it can be downloaded as CSV or Excel or pulled live through the SpecStream API and MCP server.

![Datasets](https://img.shields.io/badge/datasets-16-blue) ![Full rows](https://img.shields.io/badge/full%20rows-42%2C840-green) ![Format](https://img.shields.io/badge/format-CSV%20%7C%20Excel-lightgrey) ![Personal data](https://img.shields.io/badge/personal%20data-none-brightgreen)

**Coverage:** OFAC sanctioned entities, EU and UK public tenders, SaaS subprocessor disclosures (OpenAI, Anthropic, OpenRouter, Cloudflare), FDA 510(k) and PMA device decisions, FDA warning letters, SEC Form D private offerings, SAM.gov federal contract opportunities and a B2B manufacturer list.

## Contents

- [Dataset catalog](#dataset-catalog)
- [Quick start](#quick-start)
- [Dataset families and sources](#dataset-families-and-sources)
- [Full datasets, API and MCP](#full-datasets-api-and-mcp)
- [Licensing and personal data](#licensing-and-personal-data)

## Dataset catalog

Every row has a `Source` column that links the record to the page it was read from. Full row counts and prices are the latest snapshot of each list, read on December 2, 2026.

| Dataset | Sample CSV | Sample rows | Full rows | Key columns | Full list | One time price |
|---|---|---:|---:|---|---|---:|
| OFAC sanctioned entities in Russia | [`ofac-sanctioned-entities-russia.csv`](datasets/ofac-sanctioned-entities-russia.csv) | 50 | 3,689 | OFAC ID, Name, Type, Program tags, Listed, Business activity | [specstream.ai/data/sanctions/country/russia](https://specstream.ai/data/sanctions/country/russia) | $116.89 |
| OFAC sanctioned entities in Iraq | [`ofac-sanctioned-entities-iraq.csv`](datasets/ofac-sanctioned-entities-iraq.csv) | 42 | 42 | OFAC ID, Name, Type, Program tags, Listed, Target type | [specstream.ai/data/sanctions/country/iraq](https://specstream.ai/data/sanctions/country/iraq) | $15.00 |
| OFAC sanctioned entities in Iran | [`ofac-sanctioned-entities-iran.csv`](datasets/ofac-sanctioned-entities-iran.csv) | 46 | 1,078 | OFAC ID, Name, Type, Program tags, Listed, Business activity | [specstream.ai/data/sanctions/country/iran](https://specstream.ai/data/sanctions/country/iran) | $53.90 |
| Open tenders for motor vehicles in Europe and the UK | [`eu-uk-open-tenders-motor-vehicles.csv`](datasets/eu-uk-open-tenders-motor-vehicles.csv) | 50 | 889 | Tender, Buyer, Country, Estimated value, Deadline, CPV code | [specstream.ai/data/tenders/cpv/341-motor-vehicles](https://specstream.ai/data/tenders/cpv/341-motor-vehicles) | $44.45 |
| Open tenders for software and IT consultancy in Europe and the UK | [`eu-uk-open-tenders-software.csv`](datasets/eu-uk-open-tenders-software.csv) | 50 | 618 | Tender, Buyer, Country, Estimated value, Deadline, CPV code | [specstream.ai/data/tenders/cpv/722-software-programming-and-consultancy-services](https://specstream.ai/data/tenders/cpv/722-software-programming-and-consultancy-services) | $30.90 |
| Open tenders in Denmark | [`eu-open-tenders-denmark.csv`](datasets/eu-open-tenders-denmark.csv) | 50 | 228 | Tender, Buyer, Estimated value, Deadline, CPV name, Notice ID | [specstream.ai/data/tenders/country/denmark](https://specstream.ai/data/tenders/country/denmark) | $15.00 |
| Companies that name OpenRouter as a subprocessor | [`saas-companies-using-openrouter.csv`](datasets/saas-companies-using-openrouter.csv) | 49 | 338 | Company, Company domain, Vendor, Service, Processed in, First seen | [specstream.ai/data/subprocessors/vendor/openrouter](https://specstream.ai/data/subprocessors/vendor/openrouter) | $16.90 |
| Companies that name Anthropic as a subprocessor | [`saas-companies-using-anthropic.csv`](datasets/saas-companies-using-anthropic.csv) | 50 | 1,959 | Company, Company domain, Vendor, Service, Processed in, First seen | [specstream.ai/data/subprocessors/vendor/anthropic](https://specstream.ai/data/subprocessors/vendor/anthropic) | $97.95 |
| Companies that name OpenAI as a subprocessor | [`saas-companies-using-openai.csv`](datasets/saas-companies-using-openai.csv) | 50 | 1,843 | Company, Company domain, Vendor, Service, Processed in, First seen | [specstream.ai/data/subprocessors/vendor/openai](https://specstream.ai/data/subprocessors/vendor/openai) | $92.15 |
| Companies that name Cloudflare as a subprocessor | [`saas-companies-using-cloudflare.csv`](datasets/saas-companies-using-cloudflare.csv) | 50 | 2,090 | Company, Company domain, Vendor, Service, Processed in, First seen | [specstream.ai/data/subprocessors/vendor/cloudflare](https://specstream.ai/data/subprocessors/vendor/cloudflare) | $100.90 |
| FDA device clearances and approvals | [`fda-510k-device-clearances.csv`](datasets/fda-510k-device-clearances.csv) | 50 | 11,085 | Number, Pathway, Device name, Applicant, Decision date, Product code | [specstream.ai/data/fda-clearances](https://specstream.ai/data/fda-clearances) | $190.85 |
| FDA warning letters | [`fda-warning-letters.csv`](datasets/fda-warning-letters.csv) | 49 | 1,330 | Company, Issue date, Issuing office, Subject, Closeout letter posted | [specstream.ai/data/fda-warning-letters](https://specstream.ai/data/fda-warning-letters) | $66.50 |
| Form D filings in California | [`sec-form-d-fundings-california.csv`](datasets/sec-form-d-fundings-california.csv) | 50 | 6,072 | Company, CIK, Filed, Industry, Offering amount, Amount sold | [specstream.ai/data/form-d/state/california](https://specstream.ai/data/form-d/state/california) | $140.72 |
| Form D filings in New York | [`sec-form-d-fundings-new-york.csv`](datasets/sec-form-d-fundings-new-york.csv) | 50 | 4,467 | Company, CIK, Filed, Industry, Offering amount, Amount sold | [specstream.ai/data/form-d/state/new-york](https://specstream.ai/data/form-d/state/new-york) | $124.67 |
| Open federal contract opportunities | [`us-federal-contracts-sam-gov.csv`](datasets/us-federal-contracts-sam-gov.csv) | 50 | 6,945 | Title, Notice ID, Department, NAICS code, Set-aside, Response deadline | [specstream.ai/data/contracts](https://specstream.ai/data/contracts) | $149.45 |
| Mattress manufacturers in Brazil | [`b2b-mattress-manufacturers-brazil.csv`](datasets/b2b-mattress-manufacturers-brazil.csv) | 49 | 167 | Name, Website, City, Region, Category | [specstream.ai/data/businesses/mattress-manufacturing-companies/brazil](https://specstream.ai/data/businesses/mattress-manufacturing-companies/brazil) | $15.00 |

**Total:** 42,840 full rows across 16 datasets. One time prices run from $15.00 to $190.85.

## Quick start

Load any sample with pandas:

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/Specstreamai/open-b2b-datasets/main/datasets"

df = pd.read_csv(f"{BASE}/saas-companies-using-anthropic.csv")
print(df[["Company", "Company domain", "Service", "Processed in"]].head())
```

Query with DuckDB without downloading first:

```sql
SELECT Company, CIK, Industry, "Offering amount", "Amount sold"
FROM read_csv_auto('https://raw.githubusercontent.com/Specstreamai/open-b2b-datasets/main/datasets/sec-form-d-fundings-california.csv')
ORDER BY Filed DESC;
```

## Dataset families and sources

| Family | What it holds | Typical use |
|---|---|---|
| **OFAC sanctions** | Entities on the US Treasury OFAC lists by country of address, with program tags, listing date, business activity and target type | KYB and vendor screening, trade risk |
| **EU and UK tenders** | Open public procurement notices from TED and Contracts Finder with buyer, estimated value, deadline, CPV code and notice ID | Bid pipelines, GovTech sales, market sizing |
| **SaaS subprocessors** | Companies whose published subprocessor lists name a given vendor, with service, processing location and first and last seen dates | AI vendor adoption tracking, competitive intelligence, vendor risk |
| **FDA device decisions** | FDA 510(k) and PMA decisions with applicant company, product code, device class, panel and decision date | MedTech competitive analysis, regulatory intelligence |
| **FDA warning letters** | Warning letters with company, issuing office, subject and response and closeout status | Supplier quality, compliance monitoring |
| **SEC Form D** | Private offering notices by state with CIK, industry, entity type, offering amount, amount sold, investors and exemptions | Startup and fund discovery, private market research |
| **Federal contracts** | Open SAM.gov opportunities with department, office, NAICS, PSC, set-aside and response deadline | Federal sales pipelines, set-aside targeting |
| **Businesses** | Manufacturers by category and country with website, city, region and category confidence | Supplier sourcing, B2B market maps |

## Full datasets, API and MCP

### Download a full list

Each dataset has a live page on specstream.ai with checkout. Pay the one time price and download the full list as CSV or Excel; payment needs no account. The Monthly Pro Pass ($49/mo: 5,000 ready list rows a month and $49 of API credit) covers every list: [specstream.ai/v1/billing/credit-plans/checkout?plan=starter](https://specstream.ai/v1/billing/credit-plans/checkout?plan=starter)

### Search API

`GET https://api.specstream.ai/v1/web-search` returns live web results with their source URLs: $5 per 1,000 searches, and $1 per 1,000 on the fast tier (`speed=fast`) at a 937 ms median. Page reads through `POST /v1/extract` are $0.80 per 1,000 pages. New accounts get $2 of credit with no card, which is 2,000 fast searches: [specstream.ai/search-api](https://specstream.ai/search-api)

```bash
curl "https://api.specstream.ai/v1/web-search?q=companies+that+list+OpenAI+as+a+subprocessor&speed=fast" \
  -H "Authorization: Bearer $SPECSTREAM_API_KEY"
```

Moving from Google Custom Search, which Google ends for existing customers on January 1, 2027: [specstream.ai/migrate/google-custom-search](https://specstream.ai/migrate/google-custom-search)

### MCP server for Claude, ChatGPT, Cursor and Windsurf

SpecStream runs a remote MCP server at `https://api.specstream.ai/mcp`. It lets an assistant search the live web, read pages and build B2B lists like these, with the source page behind every value.

```bash
claude mcp add --transport http specstream https://api.specstream.ai/mcp
```

In Claude, ChatGPT, Cursor and Windsurf, add `https://api.specstream.ai/mcp` as a remote MCP server in the connector settings. Sign up: [specstream.ai/signup](https://specstream.ai/signup)

## Licensing and personal data

- **Sources.** Every dataset is read from official public sources: sanctions lists, public procurement portals, regulator databases (SEC, FDA, SAM.gov), company subprocessor pages and business registers.
- **Organizations only.** The samples hold no personal data: no person's name, email address, phone number or street address. Filer contacts, executives and directors, contracting officers, applicant street addresses and phone numbers are not in these files, and a row whose organization is named after a person is left out.
- **Traceability.** Every row has a `Source` link to the page it was read from.
- **License.** Terms for the samples and the full datasets: [specstream.ai/data/licence](https://specstream.ai/data/licence). Some datasets carry a `Licence` column with the upstream license of each row; follow it where it applies.

To report an error in a record, open an issue in this repository.

Built and maintained by [SpecStream](https://specstream.ai), the live web data engine.

## Related data and plans

* Open samples with DOIs: [UK new companies 2026](https://zenodo.org/records/24810777), [industrial manufacturers in 45 countries](https://zenodo.org/records/24808956) and [chain store locations across 11 countries](https://zenodo.org/records/24814024)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
