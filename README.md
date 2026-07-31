# Exoplanet Orbital Period Analysis

## Question
Among all cataloged exoplanets, which one has an orbital period closest to Earth's (365.25 days), and what does the broader distribution of orbital periods look like?

## Data Source
Open Exoplanet Catalogue — a public, community-maintained dataset of confirmed and candidate exoplanets, including orbital period, mass, radius, and host star properties.

## Method
- Imported and cleaned the catalogue in R, handling missing/malformed orbital period values
- Calculated the absolute difference between each planet's orbital period and Earth's year to rank planets by similarity
- Debugged data type and encoding issues during import (RStudio on Windows)
- Built a themed R Markdown Beamer presentation to walk through the approach and result

## What I Found
- **Kepler-1536 b** was identified as the exoplanet with the closest orbital period match to Earth's year
- Orbital periods across the catalogue span an enormous range (from sub-day "hot Jupiter" orbits to multi-year periods), making Earth-like periods relatively rare in the dataset
- Presented as a Beamer slide deck (Madrid/seahorse theme) for the course's first hypothesis/data presentation assignment

## Files
- `exoplanet_analysis.Rmd` — R Markdown source
- `exoplanet_analysis.pdf` — Rendered Beamer presentation
- `data/` — Open Exoplanet Catalogue data (or link to source)

## Tools
R, RStudio, R Markdown (Beamer), data cleaning
