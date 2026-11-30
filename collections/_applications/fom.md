---
layout: home
name: FOM
title: Forest Operations Map (FOM)
order: 4 # confirm order
description: Public review and comment on planned cutblocks and roads
---

The Forest Operations Map (FOM) lets the public find, view and comment on planned forestry operations, such as proposed cutblocks and roads. Forest Stewardship Plan (FSP) holders use it to meet the public review and comment requirements of the Forest and Range Practices Act.

FDS built FOM and continues to support and improve it.

## Who it's for

The public and Forest Stewardship Plan holders.

## Status

In production.

## Why it matters

- **Transparency:** British Columbians can see planned forest operations near them and have their say
- **Efficiency:** licensees publish their maps and collect comments in one place instead of running their own process
- **Clear records:** comments and responses are captured the same way every time

## How to use it

Visit the [Forest Operations Map](https://fom.nrs.gov.bc.ca/public/) to view and comment on planned operations. Watch the [video guide to public commenting](https://www.youtube.com/watch?v=FmwlnJsd5P8) to learn how.

## Technology

- Angular front ends (public and licensee) and a Node.js API
- PostgreSQL with PostGIS for spatial data
- Hosted on the Province's private cloud platform (OpenShift)
- One repository holds the API and both front ends

## More information

- [Forest Operations Map repository](https://github.com/bcgov/nr-fom)
- [Technical documentation](https://github.com/bcgov/nr-fom/blob/main/README.md)
