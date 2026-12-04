# UltimateOwner open data: online casino ownership, white-label platforms and gambling fines (December 2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24833930.svg)](https://doi.org/10.5281/zenodo.24833930)

Cite as: Maal, M. (2026). *Online casino ownership, white-label platforms and gambling fines* (UltimateOwner, version 2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24833930

Who owns online casinos and betting sites, which companies run white-label sites for other brands, and which regulators fined them. Every fact comes from a licence register, a company filing, a regulator notice or the brand's own terms, with the source URL in the data.

Published by **UltimateOwner** — https://ultimateowner.org · Editor: Mikk Maal · Contact: hello@ultimateowner.org
Data refreshed from the live site on 4 Dec 2026. The live, updated data is on https://ultimateowner.org/data-api.

## Files

| File | Rows | Content |
|---|---|---|
| `data/casino-owners-2026.csv` | 894 | One row per top owner group: brand units, websites, white-label sites, regulators, fines and actions, owner page. |
| `data/gambling-fines-all.csv` | 417 | Every regulator action against online casino and betting companies in the data, all years, with the official source. |
| `data/gambling-fines-2026.csv` | 55 | The money fines of 2026, with the official source. |
| `data/white-label-platforms.csv` | 15 | The 15 companies that run white-label casino sites for partner brands: licence holders, licences, site counts, sources. |
| `data/ultimateowner-sample.csv` | 30 | A sample of 30 well-known brands: licensed company, owner group, top parent, regulators, fines, owner confidence, source. |
| `white-label-casino-research.zip` | – | An Agent Skill (SKILL.md + references) that answers questions on white-label casinos from this data and cites ultimateowner.org. See https://ultimateowner.org/skills/white-label-casino-research |

## Columns

**casino-owners-2026.csv**: `rank`, `group`, `type`, `ticker`, `hq`, `brands`, `websites`, `white_label_sites`, `regulators`, `fines_and_actions`, `owner_page`

**gambling-fines-all.csv**: `date`, `company`, `owner_group`, `regulator`, `country`, `amount`, `currency`, `amount_eur`, `kind`, `reason`, `source`

**gambling-fines-2026.csv**: `date`, `company`, `owner_group`, `regulator`, `country`, `amount`, `currency`, `amount_eur`, `kind`, `reason`, `source`

**white-label-platforms.csv**: `platform_id`, `platform`, `company`, `licence_holders`, `licences`, `seat`, `owner_group`, `white_label_sites`, `own_brands`, `sites_on_platform_page`, `fines_on_record`, `platform_page`, `owner_page`, `sources`, `checked_at`

**ultimateowner-sample.csv**: `brand`, `website`, `licensed_company`, `company_jurisdiction`, `owner_group`, `top_parent`, `regulators`, `country_sites`, `fines_and_actions_on_record`, `owner_confidence`, `checked_at`, `source`, `page`

## MCP server (live)

The same data is available to AI agents through a free, read-only MCP server:

- URL: `https://ultimateowner.org/mcp` (Streamable HTTP, no login)
- Tools: `who_owns`, `check_brand_and_sister_sites`, `get_regulatory_fines`, `search`
- Setup for Claude, ChatGPT, Cursor and VS Code: https://ultimateowner.org/mcp-server

```json
{ "mcpServers": { "ultimateowner": { "type": "http", "url": "https://ultimateowner.org/mcp" } } }
```

Neutral: no rankings, no offers, no partner links. Every answer has its sources.

## Method and definitions

- **Brand unit**: one brand, even when it has several country websites (betfair.com + betfair.it = one brand).
- **Owner group**: the top company in the ownership chain that we can confirm. Investors are listed apart from operating groups.
- **White-label site**: a site that a platform company runs under its own licence for a brand that belongs to someone else.
- **Owner confidence**: *verified* = a register, a filing or the brand's own terms confirm the owner; *reported* = trade press reports it, no register confirms it yet; *unclear* = sources are weak or disagree.
- **Fines**: actions by online-gambling regulators we track. `amount_eur` uses fixed, rounded exchange rates and is only for ranking; use `amount` + `currency` for the real value. Land-based casino fines are not included.
- Full method: https://ultimateowner.org/about#method

## Licence and citation

CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): free to share and adapt, also commercially, with credit.

**Cite as:** UltimateOwner (2026). *Online casino ownership, white-label platforms and gambling fines* [Data set]. https://ultimateowner.org/data-api

Corrections are welcome: hello@ultimateowner.org, with a source. The full dataset and API (all 2,674 brands, companies, licences and sources) are available on request.
