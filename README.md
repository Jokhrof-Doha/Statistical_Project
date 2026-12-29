# WASH vulnerability in Bangladesh: first study

A district-level assessment of water, sanitation and hygiene (WASH) conditions in Bangladesh using MICS 2019, completed in December 2025. It led to my B.S. project, [District-level WASH vulnerability in Bangladesh](https://github.com/Jokhrof-Doha/wash-districts-bangladesh), which uses a revised set of indicators. Please cite that one.

## What it does

- Builds eight weighted district indicators: improved water, improved sanitation, handwashing, clean floor, clean walls, crowding, private washing space and child diarrhoea
- Groups the districts with hierarchical, K-means and fuzzy C-means clustering
- Chooses the number of clusters with the Gap statistic and NbClust, which both point to two

## Files

| File | Contents |
| :-- | :-- |
| [`Final_report.pdf`](Final_report.pdf) | Written report |
| [`final_analysis.Rmd`](final_analysis.Rmd) | R Markdown analysis |
| [`final.xlsx`](final.xlsx) | District indicators and cluster assignments for all 64 districts |

The MICS microdata are not included. They are available on request from [UNICEF MICS](https://mics.unicef.org/surveys).
