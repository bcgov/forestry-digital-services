---
layout: home
name: SILVA
title: Silva
description: Silviculture and reforestation tracking that replaces RESULTS
order: 17 # confirm order
---

FDS is replacing the Reporting Silviculture Updates and Land Status Tracking System (RESULTS) with a new application called Silva, the Latin word for forest.

In B.C., the right to harvest timber on Crown land comes with the obligation to reforest. Silva tracks how those obligations are met. It records silviculture activities, land base investments and forest conditions, including planting, stocking standards, natural disturbances and wildfire risk mitigation. Its data also informs land use decisions.

## Why RESULTS is being replaced

RESULTS has high maintenance costs, does not work with modern browsers, relies on manual workarounds and has a difficult interface and access process.

## Status

- Rewrote the codebase, reducing system dependencies
- Launched read-only access to Silva: users can view forest openings, activities, milestones and attachments, and use a dashboard with a map viewer
- Moved Silva to the Province's common login service
- Retiring legacy RESULTS components as Silva takes over, starting with the RESULTS Exam module in December 2026

During the phased rollout, users switch between Silva and RESULTS. RESULTS will be retired once Silva is fully operational.

## Why it matters

- **Value for money:** retires a costly legacy system
- **Efficiency:** fewer manual workarounds for licensees and staff
- **Reliable data:** accurate reforestation and wildfire risk mitigation records that support land use decisions and public reporting

## Technology

- React and TypeScript front end, Carbon Design System
- Java 17 and Spring Boot REST API
- Access through Forest Access Management (FAM)

## More information

- [Silva website](https://www.gov.bc.ca/silva)
- [Silviculture reporting](https://www2.gov.bc.ca/gov/content/industry/forestry/managing-our-forest-resources/silviculture/silviculture-reporting-results)
- [Silva GitHub wiki](https://github.com/bcgov/nr-silva/wiki)
