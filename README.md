# Tanzania Cross-Border Food Trade: Tableau Analysis

An exploratory Tableau analysis of Tanzania's cross-border food trade. It looks at trade partners, top commodities, trade over time and formal vs informal trade.

> Independent learning project completed during the *AI for Educators* course. It is not affiliated with or endorsed by IITM Pravartak or SWAYAM Plus.

## Overview

Cross-border trade is important for food availability in East and Southern Africa, and much of it is informal. This project explores FEWS NET monthly trade records to find the main partner countries and commodities, and to see how trade changes over time.

**Tools:** Tableau (dashboards, interactive filters, Story)

## Dashboard preview
<img width="959" height="569" alt="Tanz Dash" src="https://github.com/user-attachments/assets/ad9f6954-0e8f-4f18-b244-b55915fd83af" />

<img width="938" height="341" alt="image" src="https://github.com/user-attachments/assets/6b4396e1-6ea2-40b0-a62b-fd0de8fcfdf3" />


## Data source

- **Dataset:** Cross-border trade data from the [FEWS NET East and Southern Africa Cross-Border Trade page](https://fews.net/east-and-southern-africa-cross-border-trade), filtered to Tanzania as the reporting country. The data covers about 2005 to 2024.
- **Provider:** Famine Early Warning Systems Network (FEWS NET).
- The raw data is **not included** in this repository. Download it from the link above and follow FEWS NET's data use and attribution policy.

Key fields used: `flow_type`, `source`, `destination`, `product`, `period_date`, `value`, `trade_type`.

> **Note:** All figures are trade **value**, not physical volume.

## Approach

1. Loaded the data in Tableau and checked field types and category labels.
2. Filtered to Tanzania as the reporting country.
3. Built views for export destinations, import sources, top commodities, monthly exports and imports over time, and trade type.
4. Combined them into an interactive dashboard and a Tableau Story.

## Key findings

| Area | Finding |
|---|---|
| Export partners | Burundi is by far the largest destination (about 2.56B in value), followed by Rwanda (about 82M) and Kenya (about 17M). |
| Import sources | Kenya leads (about 19M), followed by Burundi, Rwanda, Brazil and DR Congo. |
| Commodities | Cooking banana (about 1.57B) and banana (about 1.03B) dominate. Maize grain (white), rice (milled) and wheat grain are far lower. |
| Time patterns | Most months show low values, with spikes in August 2015, October to December 2017 and October to December 2019. |
| Trade type | Informal trade makes up almost all recorded value (about 2.6B), against about 100M for formal trade. |

## Takeaways

- Trade is concentrated in a few partners (Burundi for exports, Kenya for imports) and a few commodities, mainly bananas and maize.
- Informal channels carry most of the recorded value, so formal statistics capture only a small part of food flows.
- Dependence on a few partners and products means a disruption could affect regional food availability.

## Limitations

- The analysis uses trade value, not quantity.
- It doesn't yet cover net trade balance by country, informal trade by commodity and border, or links to food insecurity indicators.
- Recorded values depend on FEWS NET's data collection coverage, which may vary by border point and year.

## Possible next steps

- Add a net trade balance chart (exports minus imports) by country.
- Map informal trade by commodity and border point.
- Compare trade fluctuations with food insecurity data.

## Acknowledgements

Data: FEWS NET. Please cite FEWS NET when reusing any results.
