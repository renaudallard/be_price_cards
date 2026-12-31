# dots

One row per contract and region, one column per month the archive holds.
Each month links to what it was parsed from and to what came out of it: `pdf` is the
card itself, in the cards repository's releases, `page` the text of a page as it
was read, and `json` the card as the integration parsed it, both in this repository.
A month marked `(mirror)` was copied from the supplier's own archive rather than
captured while it was current; a month marked `(not parsed)` is a card the archive
holds but no reader could read, so there is no JSON to link; a month marked
`(copy of YYYY-MM)` holds that earlier month's card, still in force in it; a blank
cell is a month the archive does not hold.

| contract | region | 2026-11 | 2026-12 | 2027-01 |
| --- | --- | --- | --- | --- |
| dots_dynamic | flanders | [pdf](https://github.com/renaudallard/be_price_cards/releases/download/electricity-2026-11/9a42673f9c37c93197c614f971f8f2e84080e168727a0c48a53d14958ea596f9.pdf) [json](https://github.com/renaudallard/be_price_cards/blob/main/electricity/cards/dots/dots_dynamic/flanders/2026-11.json) | [pdf](https://github.com/renaudallard/be_price_cards/releases/download/electricity-2026-12/d82e7652d94e096ebbee82afe522a0a39b8625386b2ea58a8d28f34506fd8132.pdf) [json](https://github.com/renaudallard/be_price_cards/blob/main/electricity/cards/dots/dots_dynamic/flanders/2026-12.json) | [pdf](https://github.com/renaudallard/be_price_cards/releases/download/electricity-2027-01/e595eb3bfdeba0998da419d32f5667e5f21706496de958546f0291d5d3cd4c76.pdf) [json](https://github.com/renaudallard/be_price_cards/blob/main/electricity/cards/dots/dots_dynamic/flanders/2027-01.json) |
| dots_dynamic_insights | flanders | [pdf](https://github.com/renaudallard/be_price_cards/releases/download/electricity-2026-11/00cfcfc4f82eeac83fbbfd4b63b0cb9ba5303c144650194c1d42d31f348a2970.pdf) [json](https://github.com/renaudallard/be_price_cards/blob/main/electricity/cards/dots/dots_dynamic_insights/flanders/2026-11.json) | [pdf](https://github.com/renaudallard/be_price_cards/releases/download/electricity-2026-12/303286ace1587b72c7b2340001bee98f211480b0f04b8f5998ad9c409155e996.pdf) [json](https://github.com/renaudallard/be_price_cards/blob/main/electricity/cards/dots/dots_dynamic_insights/flanders/2026-12.json) | [pdf](https://github.com/renaudallard/be_price_cards/releases/download/electricity-2027-01/a722b91f7e064e5cc600d053e5a221e317b0151703701969b8b9ce788e4ccbf2.pdf) [json](https://github.com/renaudallard/be_price_cards/blob/main/electricity/cards/dots/dots_dynamic_insights/flanders/2027-01.json) |
