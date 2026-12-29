# Article I Action — congressional contact dataset

A dated, official and public-source contact reference for preparing individualized civic correspondence. The included contacts were identified during the December 28–29, 2026 outreach effort. This is a historical reference, **not an automated mailing list**.

**Snapshot:** December 29, 2026 · 119th Congress<br>
**Coverage:** 475 official contact routes (395 House, 80 Senate) across 468 offices; 23 office-designated redirects and 7 independently sourced replacements are identified in dedicated CSV subsets.

The CSVs contain official work email addresses supported by published sources or explicitly designated for general or relevant legislative correspondence in official office routing responses. Role information is corroborated against an office or public record. They exclude personal addresses, private correspondence, urgent-only referrals, casework-only addresses, unverified addresses, known failed routes and delivery logs. A route with no known failure does not establish present employment, successful receipt or a human response.

## Files

| File | Contents |
|---|---|
| [data/house_contacts.csv](data/house_contacts.csv) | House representatives and delegates, with public-source official contact routes. |
| [data/senate_contacts.csv](data/senate_contacts.csv) | Senate official contact routes. |
| [data/office_redirects.csv](data/office_redirects.csv) | Subset of office-designated general or relevant legislative routes. |
| [data/verified_replacements.csv](data/verified_replacements.csv) | Subset of independently sourced replacements for inactive or unsuitable routes. |
| [data/direct_member_or_office.csv](data/direct_member_or_office.csv) | Published official direct member/office subset. |
| [AGENTS.md](AGENTS.md) | Instructions for verifying recipients and preparing individualized, reviewable drafts. |
| [CAMPAIGN.md](CAMPAIGN.md) | Campaign position, source links, and example drafts. |

## Data dictionary

- `congress`, `chamber`, `state`, `district`, `member`, `member_role`: dated roster information.
- `contact_name`, `contact_role`, `official_email`, `contact_kind`: published official work contact information.
- `member_website`, `member_roster_source`, `address_source`, `employment_source`: public reference URLs or a dated general office-routing provenance label; confirm the role and exact address through the office before use.
- `verification_status`: historical evidence status, not today's verification.
- `routing_category`, `route_evidence`: separate published contacts, general office/legislative referrals, issue-specific legislative referrals and independently sourced replacements. These are historical candidates, not instructions to send.
- `as_of`: snapshot date.

The 120th Congress begins at noon Eastern January 3, 2027. Check the current roster, role and exact address before drafting a message. Prefer your own elected officials and their official constituent contact channels. Never infer an address or circumvent an office's contact restrictions.

## Official contact resources

- [House representative finder](https://www.house.gov/representatives/find-your-representative)
- [House Clerk roster](https://clerk.house.gov/Members/ViewMemberList)
- [Senate contact directory](https://www.senate.gov/senators/senators-contact.htm)
- [House quarterly disbursement records](https://www.house.gov/the-house-explained/open-government/statement-of-disbursements)

Read AGENTS.md before using this reference. Review and personalize every draft, use your own identity, and send only with the sender's explicit approval. Respect office contact preferences and service limits.
