# Week 14 Assignment 14.4 — Submission Status

## Project
Trailhead Gear Hydrogen Storefront

## Repository and deployment
- Repository: https://github.com/ThatoGoodwill/trailhead-storefront
- Pull request: https://github.com/ThatoGoodwill/trailhead-storefront/pull/1
- Implementation branch: assignment-14-4
- Pull request status: Merged into main
- Oxygen preview: https://01m9h8engqz1089frn7kpzkc2n-3ccf0add3069645f04ca.myshopify.dev/

## Implemented work
- Updated analytics consent country to ZA for South African visitors.
- Added image dimensions to key storefront image components to help reduce layout shifts.
- Updated storefront image handling for home, collection and product experiences.
- Merged implementation changes into main.
- Successfully built and deployed the storefront to Shopify Oxygen.
- Verified TypeScript checks and production build.
- Searched dist/client for PRIVATE_STOREFRONT; no matches were found.

## Lighthouse performance results

Mobile Lighthouse scores, using three runs per page.
Values below are the medians of the recorded runs.

| Page | Before | After |
|---|---:|---:|
| Home | 42 | 34 |
| Collections | 51 | 51 |
| Product | 35 | 41 |

The results show mixed performance changes. Further image-delivery and main-thread optimization remains necessary.

## Follow-up work

The following items are not yet verified as complete and will be continued after the initial submission:

- Verify successful execution of Shopify Flow workflow 1.
- Create and test Shopify Flow workflow 2.
- Demonstrate the theme section with theme blocks and a stat block.
- Demonstrate product specifications populated from metafields.
- Update a specification through the Spec Manager app and verify the storefront reflects the change.
- Demonstrate a discount during test checkout.
- Demonstrate Hydrogen cart, customer sign-in and a discounted test order.
- Verify Oxygen deployment preview comments on pull requests.
- Capture demonstration screenshots.
- Rehearse the 10-minute demonstration twice.

## Submission note

This document records the implementation and validation completed for the initial Assignment 14.4 submission. The follow-up items are intentionally listed as outstanding and will be completed in subsequent commits.
