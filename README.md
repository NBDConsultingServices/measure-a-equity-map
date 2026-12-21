# Measure A Spatial Equity Map (Proof of Concept)

An interactive map comparing the 2026 Los Angeles County Measure A competitive grant awards against the County's park need tiers.

**Live map:** https://nbdconsultingservices.github.io/measure-a-equity-map/

## What the map shows

- All 188 County study areas, colored by park need tier (Very Low to Very High).
- 72 competitive grants awarded in March 2026, about $78.6 million in total, shown as circles sized by dollars.
- Dashed outlines on high and very high need study areas where no award was placed.

Use the layer control in the corner to turn each layer on and off. Click a circle to see the projects and amounts for that place.

## Headline findings

- High and very high need areas received 39 awards worth about $51.6 million, roughly 66 percent of the dollars.
- Even so, 45 of the 72 high and very high need study areas had no award placed in them.

## Data sources

- Park need tiers by study area: LA County Parks Needs Assessment, "Park Need by Study Area" layer (County GIS).
- Awards: 2026 Measure A Competitive Grant Awards list, Regional Park and Open Space District (RPOSD).

Both are public data. The map is a single static page with no backend and no hosting cost.

## Method and limits

- The awards list gives grantee, project and amount, but no addresses or coordinates. Each award is placed at the center of the grantee's city or neighborhood, then matched to the study area containing that point. For large cities such as Los Angeles and Long Beach, the tier is approximate until each project site is located.
- Five awards totaling $6,983,000 could not be placed (two Lower LA River projects, one Southeast LA planning grant, and two with no clear location). They count as not high need in the 66 percent figure, so that figure is conservative.
- The two study areas that did not participate in the assessment are shown but received no awards.
- This is a proof of concept for a single grant cycle. It is not an official County product.

## About

Built by NBD Consulting Services as a demonstration of low-cost spatial equity analysis. Contact: info@nbdmcs.com
