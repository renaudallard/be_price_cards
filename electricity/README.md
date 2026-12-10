# Electricity cards

What homeassistant_be_electricity_prices read from each supplier's tariff card,
written daily by its `archive_cards.yml` workflow.

- `coverage.md`: the index of one sheet per supplier under `coverage/`; each
  sheet lists per contract and region the months held, each linking to its card
  and to what was parsed out of it.
- `cards/<supplier>/<contract>/<region>/<YYYY-MM>.json`: the card as the
  integration parsed it. This is what an installation reads for a past month.
- `texts/<YYYY-MM>/<sha256>.txt`: the document text a parse read, stored once
  and shared between the cards that read it. A card handed over inside another
  document is a `{{card:<sha256>}}` reference rather than a second copy of it.
- `pdfs.json`: which release holds each card, by SHA-256.
- `unparsed.json`: the cards kept that no reader could read, or that were read
  with a figure out of its bounds, by the row they would have become; a live
  card read that way is listed with the pages it was found on.
- `vat.json`: per month, the VAT rate the cards agree on (three suppliers or
  more stating one rate and none another), residential and professional; a
  month they disagree on is listed as disputed and read by no installation.
- `law.json`: per month, the household and the protected customer's excise
  the integration bills from the law, read from Justel; a month it no longer
  gives keeps what was written. Under `energy_fund`, per year, the Flemish
  energy fund of a connection nobody is domiciled at, read from vlaanderen.be;
  a year it no longer gives keeps what was written.
- `network.json`: per month and DSO, what each regulator's sheet gives a
  custom entry taking its network from it (Fluvius, Brugel, the CWaPE),
  excluding VAT; a month no longer read keeps what was written.

The PDFs themselves are the assets of the `electricity-<YYYY-MM>` releases of
this repository, one release per month of cards, each file named by its SHA-256.
