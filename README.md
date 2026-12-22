# Renewals Tracker deals list

`deals.json` is a small public file that the Renewals Tracker app downloads. It holds UK market information:
cheapest broadband, SIM-only and fixed energy deals for new customers, April price rises by provider, social
tariffs, energy price cap dates, haggling tips, subscription prices, money-saving checks for other bills, and average private rents for each council area in England
(`rents`, from the ONS Price Index of Private Rents, updated monthly around the middle of the month; the app uses them
for the landlord rent review guide).

It also holds typical prices for landlord jobs (`trades`: gas safety check, electrical report, EPC and boiler service),
by area where someone publishes them, each checked against several sources with links and dates.

- It contains **no personal data**. Every phone gets the same file, and the matching against a person's bills
  happens on their phone.
- There are **no referral or affiliate links**. Links go to the provider's own website or to the regulator
  (Ofcom, Ofgem, FCA, GOV.UK).
- It is refreshed once a week by hand-checked research. Prices change often, so always check on the provider's
  site before switching.

The app checks the file's format strictly and ignores anything that doesn't fit, so a bad edit can't break it.
Keep `version` at 1 and update `checked` (YYYY-MM-DD) whenever the figures change.

## Landlord law changes

`law.json` is a separate small file of landlord law changes in England, used by the app's "Law changes for you" list.
Every entry links to an official source (GOV.UK, legislation.gov.uk, HSE or Parliament) and says whether it's law,
proposed or planned. It's general information, not legal advice. Entries are approved by the owner before they're added.
The app matches them to a landlord's properties on the phone, so nothing about anyone is sent. The highest `rev` wins:
raise it for every edit.

## Local council rules

`local-rules.json` lists local rules for landlords by council in England: selective licensing, additional licensing and
Article 4 directions for small HMOs. Each one links to the council's page and has the date it was checked. `check` means
we couldn't confirm it. It's general information, not legal advice, and the council has the final say. The highest `rev`
wins: raise it for every edit, and raise a council's own `rev` when its rules change so the app asks the landlord again.
