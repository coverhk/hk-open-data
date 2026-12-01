# Hong Kong MPF and VHIS open data

Machine-readable snapshots of the Hong Kong datasets published by [CoverHK](https://coverhk.com), an independent Hong Kong insurance and MPF comparison reference. Every record traces to an official source and carries a `lastVerified` date.

| File | Contents | Primary source |
| --- | --- | --- |
| [`data/mpf-funds.csv`](data/mpf-funds.csv), [`data/mpf-funds.json`](data/mpf-funds.json) | MPF constituent funds: scheme, trustee, category, fund expense ratio, risk class, fund size, 1/3/5/10-year annualised returns | [MPFA MPF Fund Platform](https://mfp.mpfa.org.hk) |
| [`data/vhis-plans.csv`](data/vhis-plans.csv), [`data/vhis-plans.json`](data/vhis-plans.json) | Voluntary Health Insurance Scheme (VHIS) certified plans: certification reference, tier, limits, deductible options, standard premiums by age | [Health Bureau VHIS Office](https://www.vhis.gov.hk) |
| [`data/plans.json`](data/plans.json) | Insurance, savings, annuity (QDAP) and ILAS plan clause records | Insurer brochures and policy wordings |

Each JSON file has a header (`dataset`, `source`, `lastVerified`, `count`) followed by `records`. Every record links back to its page on coverhk.com.

## Updates

A [scheduled workflow](.github/workflows/sync.yml) pulls the live files from `https://coverhk.com/data/` every Monday and commits any change, so this repository mirrors the site. The site itself is the canonical copy.

## Notes

- Figures are reference data, not advice or an offer of any product. Past fund performance does not indicate future returns, and premiums change at renewal. Check the insurer's or trustee's current documents before deciding.
- Read the explanation of how the data is collected and checked at [coverhk.com/en/methodology](https://coverhk.com/en/methodology).

## Licence

[CC BY 4.0](LICENSE). Credit "CoverHK (coverhk.com)" and link to the relevant coverhk.com page.
