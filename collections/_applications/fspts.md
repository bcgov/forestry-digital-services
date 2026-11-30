---
layout: home
name: FSPTS
title: Forest Stewardship Plan Tracking System (FSPTS)
order: 13 # confirm order
description: Online submission, review and tracking of Forest Stewardship Plans
---

The Forest Stewardship Plan Tracking System (FSPTS) is how Forest Stewardship Plans (FSPs) are submitted, reviewed and tracked under B.C.'s Forest and Range Practices Act. Licensees submit plans online, ministry staff review them and record decisions, and the system manages each plan through its full life: amendments, replacements, extensions and stocking standards.

The modernized FSPTS went live on August 4, 2026. All existing plans and submissions were carried over, and the legacy system was retired the same day.

## What it does

- Licensees submit and manage Forest Stewardship Plans online, as files (XML) or map data (GeoJSON)
- Submitters, reviewers and approvers can track each plan's review and approval status
- Staff review plans, make decisions and manage amendments, replacements, extensions and stocking standards
- Automatic email notices for workflow events, plus a regular summary for district staff
- Uploaded files are scanned for viruses
- Reports in PDF and CSV

## Who it's for

Forest licensees, BC Timber Sales, ministry staff and contractors who prepare, review or approve Forest Stewardship Plans.

## Status

In production since August 4, 2026. Users sign in with IDIR or Business BCeID, and access is managed through Forest Access Management (FAM).

## Why it matters

- **Efficiency:** plans are submitted and tracked online, with clear status at every step, instead of through manual follow-up
- **Faster decisions:** reviewers and approvers work from one record of each plan and its history
- **Value for money and reduced risk:** a legacy application was retired with no loss of data
- **Reliable data:** one source of truth for every plan, amendment and decision

## How to get access

Email [FSPTS.Admin@gov.bc.ca](mailto:FSPTS.Admin@gov.bc.ca) with your name, email address, company, phone number, Business BCeID username, client number(s) and the role you need (Submitter, Reviewer or Approver).

## Technology

- React and TypeScript front end, built with the B.C. Government Carbon Design System
- Java and Spring Boot API
- Works with the existing Ministry of Forests Oracle database, with database changes managed through [MOFDB](mofdb.html)
- Sign-in and access through FAM

## More information

- [Forest Stewardship Plan Tracking System webpage](https://www2.gov.bc.ca/gov/content?id=50254A86F2DF45BAB2F83772B1B1BB58)
- [FSPTS repository](https://github.com/bcgov/nr-fspts)
