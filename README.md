# US Credit Union Email Readiness Index, 2026-Q4

The public email records (MX, SPF, DMARC, with DKIM reported) of federally insured US credit unions, read from DNS and graded A to F.

- **Canonical page:** https://roimaxi.com/research/credit-union-email-readiness-index
- **Publisher:** ROI Maximizer (https://roimaxi.com)
- **Edition:** 2026-Q4 (the first)
- **Records read:** 8 December 2026
- **Published on the canonical page:** 8 December 2026. This repository copy: 9 December 2026
- **Next edition:** due 9 March 2027
- **Licence:** CC BY 4.0 (see `LICENSE`)
- **Sister dataset:** the same checks on every FDIC-insured bank: https://github.com/muhalaa/us-bank-email-readiness-index

Each credit union in the index also has its own page on roimaxi.com with the records as published; the link is in the `page` column.

## What is in it

| File | Rows | What it is |
|---|---|---|
| `data/credit-union-email-readiness-index.csv` | 1,000 | The 1,000 largest federally insured credit unions by total assets that report a usable website, one row per credit union, with grade and each check's result. |
| `data/credit-union-email-readiness-by-size.csv` | 9 | Every federally insured credit union that reports a usable website (3,689 credit unions), aggregated by asset band, by charter type and in summary groups. No credit union is named. |
| `data/credit-union-email-readiness-by-state.csv` | 54 | The same 3,689 credit unions, aggregated by the state or territory of the main office. No credit union is named. |

The data is about institutions and their public DNS records. It contains no personal data: no names of people, no email addresses, no contact details.

## Headline figures (2026-Q4)

Every federally insured credit union that reports a usable website (3,689 credit unions, 3,665 graded, records read 8 December 2026):

| Reading | Value |
|---|---|
| Grade A | 38.1% (1,396) |
| Grade D or F | 25.2% (924) |
| DMARC p=reject | 19.9% (731) |
| DMARC not enforcing (no record, p=none or invalid) | 53.7% |
| No DMARC record at all | 838 |
| SPF over the 10-lookup limit (estimate) | 233 |

By size, the share not enforcing DMARC runs from 12% of the 25 credit unions with $10bn or more in assets to 70.3% of the 1,904 graded credit unions under $100m.

The 1,000 largest (all graded): 58.6% grade A, 5.0% grade D or F, 34.8% at p=reject, 26.8% not enforcing DMARC.

For comparison, the bank index read every FDIC-insured bank the same way on 9 November 2026: 60.8% grade A and 27.6% not enforcing DMARC. Under $1bn in assets, 58.5% of credit unions and 30.7% of banks do not enforce DMARC.

## Method

**The credit union list.** From the NCUA 5300 Call Report quarterly data, cycle 2026-06 (https://ncua.gov/analysis/credit-union-corporate-call-report-data/quarterly-data), fetched on 8 December 2026: FOICU.txt (name, charter, city, state), FS220.txt (ACCT_010, total assets) and FS220D.txt (Acct_891, website).

- 4,299 credit unions filed. 85 privately insured credit unions were left out, leaving 4,214 federally insured.
- 408 reported no website. 117 more were left out because the address could not stand for the credit union's own domain: 83 were cut off by the NCUA's 35-character field, 25 sat on a shared platform or social site (a home-banking host, facebook.com), 8 were a page on another organisation's site, and 1 was not a web address.
- That leaves 3,689 credit unions with a usable domain. All of them count in the aggregates. The 1,000 largest by total assets, down to $313.7m, are also published one by one.

**The domain.** The website each credit union reports to the NCUA, reduced to its registrable domain (scheme, `www.` and paths removed), by the same rule as the bank index.

**Redirects.** Many credit unions report an old address that now only forwards to a new one after a rebrand or a merger. Each homepage was requested (redirects followed, nothing else read), and where it landed on another domain, that domain was graded: 106 of 3,689. A landing on a bot check, a parked or lapsed domain, a shared platform or a .edu or .gov site was not adopted. Where the homepage did not load (100), the reported domain was graded. After redirects, 13 credit unions share a domain with another (usually after a merger), so 3,676 domains were checked; credit unions on the same domain get the same result. The index file keeps both: `reported_website_domain` (as filed) and `domain` (as checked). The bank index does not take this redirect step.

**DNS.** Public DNS-over-HTTPS: Cloudflare (`cloudflare-dns.com`), with Google (`dns.google`) as the fallback.

**The checks.** The same code as the free email setup checker at https://roimaxi.com/tools/email-setup-checker and the bank index:

- **MX:** the domain's MX records. No MX, or a null MX, fails.
- **SPF:** the SPF record, parsed, with includes and redirects followed and DNS lookups counted against the limit of 10 in RFC 7208. No record or `+all` fails; `?all` warns; `~all` and `-all` pass. Two SPF records or a syntax error fail. A record with no `all`, an estimated lookup count over 10, or an include with no SPF record warns.
- **DMARC:** the record at `_dmarc.<domain>`, or the organisational domain's when the checked domain inherits it, parsed for `p=`, `sp=`, `pct=` and `rua=`. No record fails; `p=none` warns; `p=quarantine` and `p=reject` pass unless `pct` is below 100 or `sp=none` (warn). A record with no valid `p=` warns when it has `rua=`, otherwise fails. Two DMARC records fail.
- **DKIM:** keys looked for on 10 common selectors (google, selector1, selector2, default, k1, s1, s2, resend, mail, dkim). Reported only, never graded: a key found is real, but a key not found proves nothing, because a domain's selectors cannot be listed from outside.

## How grades are computed

MX, SPF and DMARC each end in pass, warn or fail. The grade is capped by the worst findings, never averaged:

| Grade | Rule | Meaning |
|---|---|---|
| A | no fail, no warn | Nothing in the records will stop mail |
| B | one warn | One setting does less than it seems to |
| C | two or more warns | Two settings do less than they seem to |
| D | one fail | One required record is missing or broken |
| F | two or more fails | Two or more essentials are missing or broken |

A credit union is not graded when its domain did not exist in DNS or a graded lookup failed on the day: 24 of 3,689 in this edition, none of them in the 1,000-row index.

## Columns

### `credit-union-email-readiness-index.csv`

| Column | Type | Description |
|---|---|---|
| `edition` | string | Edition of the index, `2026-Q4`. |
| `rank_by_assets` | integer | Rank by total assets among the 1,000 credit unions (1 = largest). |
| `credit_union` | string | Credit union name as filed with the NCUA. |
| `ncua_charter` | integer | NCUA charter number, the NCUA's identifier for the credit union. |
| `charter_type` | string | `federal` or `state`. |
| `city` | string | Main-office city, as filed with the NCUA. |
| `state` | string | Main-office state or territory, two-letter code. |
| `total_assets_usd` | integer | Total assets as reported to the NCUA for 30 June 2026, in US dollars. (The bank file uses thousands of dollars.) |
| `domain` | string | The registrable domain that was checked, after following the homepage redirect where one was adopted. |
| `reported_website_domain` | string | The registrable domain of the website as reported to the NCUA. |
| `grade` | string | A, B, C, D or F. Empty when not graded. |
| `mx_state` | string | MX check result: pass or fail. |
| `spf_state` | string | SPF check result: pass, warn or fail. |
| `dmarc_state` | string | DMARC check result: pass, warn or fail. |
| `mx_provider` | string | Inbound mail provider inferred from MX host names only: microsoft, google, proofpoint, mimecast, barracuda, cisco, self (MX hosts under the credit union's own domain), other, none (no MX). A credit union that routes through a gateway and then into Microsoft 365 counts as the gateway. |
| `spf_lookups` | integer | Estimated DNS lookups needed to evaluate the SPF record. Empty when there is no SPF record. |
| `spf_all` | string | How the SPF record ends: `-all`, `~all`, `?all`. Empty when there is no `all` or no record. |
| `spf_over_limit` | string | `yes` when the estimated lookup count is over 10, else `no`. |
| `dmarc_policy` | string | DMARC `p=` value: reject, quarantine, none; `missing` when there is no record; `invalid` when a record has no valid `p=`. |
| `dmarc_pct` | integer | DMARC `pct=` value when set. Empty means not set, which DMARC reads as 100. |
| `dmarc_rua` | string | `yes` when the record asks for aggregate reports (`rua=`), else `no`. |
| `dkim_selectors_found` | string | Space-separated list of the 10 common selectors on which a DKIM key was found. Empty means none of the 10 (not proof that there is no DKIM). |
| `checked` | date | Date the records were read (YYYY-MM-DD). |
| `page` | string | The credit union's page on roimaxi.com, with the records as published. |

### `credit-union-email-readiness-by-size.csv`

One row per group. Shares (`_pct`) are percentages of graded credit unions, to one decimal place.

| Column | Description |
|---|---|
| `edition`, `checked` | Edition; date the records were read. |
| `size_band` | Asset band (`$10bn and over`, `$1bn to $10bn`, `$100m to $1bn`, `Under $100m`), a charter group (`Federal charters`, `State charters`), or a summary group: the 1,000 largest, every other credit union, all credit unions with a website. |
| `credit_unions`, `graded`, `not_graded` | Credit unions in the group; graded; not graded. |
| `grade_a` ... `grade_f` | Count at each grade. |
| `grade_a_pct`, `grade_d_or_f_pct` | Share at grade A; share at D or F. |
| `dmarc_reject`, `dmarc_quarantine`, `dmarc_none`, `dmarc_missing` | Count by DMARC policy. |
| `dmarc_reject_pct`, `dmarc_enforcing_pct` | Share at p=reject; share at p=quarantine or p=reject. |
| `spf_missing`, `spf_over_limit` | Credit unions with no SPF record; over the 10-lookup limit. |
| `dkim_found_pct` | Share with a DKIM key on at least one of 10 common selectors (a lower bound). |
| `mx_microsoft` ... `mx_none` | Count by inferred inbound mail provider (same values as `mx_provider` above). |

### `credit-union-email-readiness-by-state.csv`

| Column | Description |
|---|---|
| `edition`, `checked` | Edition; date the records were read. |
| `state`, `state_name` | Main-office state or territory. |
| `credit_unions`, `graded`, `not_graded` | Credit unions with a main office there; graded; not graded. |
| `grade_a`, `grade_a_pct` | At grade A; share of graded. |
| `dmarc_reject` | At p=reject. |
| `dmarc_not_enforcing`, `dmarc_not_enforcing_pct` | No DMARC record, p=none or an invalid record; share of graded. |
| `dmarc_missing` | No DMARC record. |
| `grade_d_or_f`, `grade_d_or_f_pct` | At grade D or F; share of graded. |
| `under_100m_credit_unions`, `under_100m_graded`, `under_100m_dmarc_not_enforcing`, `under_100m_dmarc_not_enforcing_pct`, `under_100m_dmarc_missing` | The same, for credit unions with under $100m in total assets. |
| `fewer_than_20_graded` | `yes` when fewer than 20 credit unions were graded. Read the counts there: one credit union moves the share by 5 points or more. |

## Limitations

- A grade reads a credit union's main web domain on one day. A credit union may send member mail from another domain with its own records, and records change.
- It says nothing about a credit union's inbound filtering beyond what the MX host names show, and nothing about its security as a whole.
- DKIM is a lower bound: only 10 common selectors were tried.
- The SPF lookup count is an estimate. Records that use macros or unreachable includes may count differently at a receiver.
- The MX provider is inferred from host names only.
- The domain comes from the NCUA call report, corrected only by following homepage redirects. Where the reported address is out of date and does not redirect, the checked domain may not be the one the credit union mails from.
- Credit unions that report no usable website (525 of 4,214 federally insured) are not in any figure.
- Credit union and bank figures were read a month apart (8 December and 9 November 2026).

## Corrections

A credit union that has changed its records can ask for a re-check through the canonical page or by opening an issue on this repository. The whole list is re-read every quarter.

## How to cite

> ROI Maximizer. *US Credit Union Email Readiness Index*, edition 2026-Q4. https://roimaxi.com/research/credit-union-email-readiness-index

BibTeX:

```bibtex
@misc{roimaxi_credit_union_email_readiness_2026q4,
  author       = {{ROI Maximizer}},
  title        = {US Credit Union Email Readiness Index, 2026-Q4},
  year         = {2026},
  month        = dec,
  howpublished = {\url{https://roimaxi.com/research/credit-union-email-readiness-index}},
  note         = {Dataset, CC BY 4.0. Mirror: https://github.com/muhalaa/us-credit-union-email-readiness-index}
}
```

`CITATION.cff` in this repository holds the same citation in machine-readable form.

## Licence

Data released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may share and adapt it for any purpose, including commercial use, as long as you credit ROI Maximizer and link to https://roimaxi.com/research/credit-union-email-readiness-index. Full text in `LICENSE`.

The credit union list and assets come from the NCUA 5300 Call Report data, which is public US government data. The DNS records are public.
