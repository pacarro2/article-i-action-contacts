# Article I Action — congressional contact dataset

A dated, public-source reference for preparing individualized civic correspondence. The included contacts were identified during the December 28, 2026 outreach effort. This is a historical reference, **not an automated mailing list**.

**Snapshot:** December 28, 2026 · 119th Congress  
**Coverage:** 400 published official contact routes (332 House, 68 Senate) across 398 offices.

The CSVs contain official work email addresses linked to published sources for both the exact address and employment. They exclude private correspondence, personal details, unpublished office redirects, unverified addresses, and delivery logs. A published address and employment record do not establish present employment or delivery.

## Files

| File | Contents |
|---|---|
| [data/house_contacts.csv](data/house_contacts.csv) | House representatives and delegates, with public-source official contact routes. |
| [data/senate_contacts.csv](data/senate_contacts.csv) | Senate official contact routes. |
| [AGENTS.md](AGENTS.md) | Instructions for verifying recipients and preparing individualized, reviewable drafts. |
| [CAMPAIGN.md](CAMPAIGN.md) | Campaign position, source links, and example drafts. |

## Data dictionary

- `congress`, `chamber`, `state`, `district`, `member`, `member_role`: dated roster information.
- `contact_name`, `contact_role`, `official_email`, `contact_kind`: published official work contact information.
- `member_website`, `member_roster_source`, `address_source`, `employment_source`: public reference URLs to independently verify the address and role.
- `verification_status`: historical evidence status, not today's verification.
- `as_of`: snapshot date.

The 120th Congress begins at noon Eastern January 3, 2027. Check the current roster, role and exact address before drafting a message. Prefer your own elected officials and their official constituent contact channels. Never infer an address or circumvent an office's contact restrictions.

## Official contact resources

- [House representative finder](https://www.house.gov/representatives/find-your-representative)
- [House Clerk roster](https://clerk.house.gov/Members/ViewMemberList)
- [Senate contact directory](https://www.senate.gov/senators/senators-contact.htm)
- [House quarterly disbursement records](https://www.house.gov/the-house-explained/open-government/statement-of-disbursements)

Read AGENTS.md before using this reference. Review and personalize every draft, use your own identity, and send only with the sender's explicit approval. Respect office contact preferences and service limits.
