# Hotel Stay Booking and Availability API

**MuleSoft + Salesforce Agentforce + Snowflake Integration POC**

## Overview
REST API deployed on CloudHub 2.0 enabling a Salesforce Agentforce 
AI agent to autonomously check hotel room availability and create 
reservations — with zero custom Apex code.

## Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/availability` | Check available rooms for given dates |
| POST | `/api/reservations` | Create a new room reservation |

## Tech Stack
- MuleSoft Anypoint Platform (CloudHub 2.0)
- Salesforce Agentforce (Einstein Service Agent)
- Snowflake (Cloud Database)
- DataWeave 2.0
- OpenAPI 3.0

## Setup
1. Clone the repo
2. Copy `application.properties.example` → `application.properties`
3. Fill in your Snowflake credentials
4. Import into Anypoint Studio as a Maven project
5. Deploy to CloudHub 2.0 or run locally on port 8081

## Author
Subhash Nagula — April 2026