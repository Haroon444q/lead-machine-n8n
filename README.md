# lead-machine-n8n
An n8n workflow prototype for location-based business discovery using Google Geocoding and Places APIs. Features configurable search parameters, business listing data processing and a pagination workflow.

# Lead Machine — Location-Based Business Discovery Automation

An n8n workflow prototype that uses the Google Geocoding API and Google Places API to discover businesses based on a search query and geographic location.

The workflow demonstrates API integration, configurable search parameters, location-based search, structured data processing and paginated API requests.

**Status:** Prototype — ongoing improvements

## Overview

Finding businesses in a specific industry and location can involve repetitive manual research. This project explores how workflow automation can organise parts of that process.

The workflow accepts a business search query, a target location and a search radius. It geocodes the location, queries the Google Places API and processes the returned business listings.

## Key Features

- **Configurable searches:** Set the business category or search phrase, location and search radius.
- **Geocoding integration:** Convert a location query into geographic coordinates using the Google Geocoding API.
- **Places API integration:** Retrieve available business listing information through Google Places Text Search.
- **Structured data processing:** Split API responses into individual business records.
- **Pagination workflow:** Use API page tokens and n8n Data Tables to request additional result pages.
- **Output integration:** The current prototype contains a Google Sheets output step, subject to the data-use restrictions described below.

## Workflow Architecture

1. **Manual Trigger** — Start the workflow from n8n.
2. **Search Configuration** — Define the search query, location, radius and intended result limit.
3. **Geocoding** — Resolve the target location into coordinates.
4. **Business Search** — Send a text search request to Google Places API with a geographic location bias.
5. **Result Processing** — Split the returned places into individual records and select available listing fields.
6. **Pagination** — Store and reuse the next-page token to request further pages, with a wait and result-count check.
7. **Output** — The exported prototype includes a Google Sheets append operation.

## Information Requested from the Places API

Depending on availability in the API response, the workflow requests:

| Field | Description |
|---|---|
| Business name | Place display name |
| Address | Formatted business address |
| Phone number | National and international phone numbers |
| Website | Business website URL |
| Rating | Available place rating |
| Price level | Available price category |

Not every business listing contains every field.

## Configuration

The workflow uses the following search parameters:

| Parameter | Purpose |
|---|---|
| `query` | Business category or search phrase |
| `location` | Target city or geographic location |
| `radius` | Geographic search radius |
| `max_items` | Intended result threshold |
| `spreadsheet_ID` | Spreadsheet identifier used by the current output node |
| `sheet_name` | Target worksheet name |

The current result-limit logic checks the number of records with ratings after a page has been processed. It should therefore be treated as an approximate threshold, not a strict maximum.

## Technology Stack

- n8n
- Google Geocoding API
- Google Places API (New)
- HTTP Request nodes
- n8n Data Tables
- Google Sheets integration (present in the prototype; subject to policy review)

## Limitations and Scope

This project currently focuses on business discovery and listing-data processing.

It does **not** currently:
- Extract email addresses.
- Crawl business websites.
- Verify contact information independently.
- Score or qualify leads.
- Use an LLM or AI agent.
- Send automated emails or outreach messages.

These are outside the scope of the current implementation.

## Data Use and API Restrictions

This repository is a technical demonstration, not a production-ready lead-generation service.

Google Maps Platform imposes restrictions on storing, exporting and redistributing Places API content. The current prototype includes a Google Sheets output operation. Review the applicable Google Maps Platform terms before using that operation with live Places data, and replace or remove it unless the intended use is expressly permitted.

Official documentation:
- [Places API policies and attributions](https://developers.google.com/maps/documentation/places/web-service/policies)
- [Google Maps Platform API security best practices](https://developers.google.com/maps/api-security-best-practices)

## Security

- Never commit API keys, OAuth tokens or credentials.
- Configure credentials securely in n8n.
- Do not publish execution data containing real business information.
- Use synthetic example data in screenshots and documentation.
- The workflow export in this repository should contain no personal credential identifiers or live connection details.

## Future Improvements

Potential improvements being explored:

- Refactor the workflow to remove unused nodes and simplify execution paths.
- Improve result-limit handling and pagination reliability.
- Add duplicate detection and more robust error handling.
- Improve data validation and observability.
- Evaluate alternative data providers and compliant output destinations.

---

**Built as an independent project by Mohamed Haroun Ekridih**

Business Informatics Student · Augsburg, Germany
