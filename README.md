# Weather API

Backend for a weather application, built during my internship at DiplomatTech.
The frontend is in [weatherApi-frontend-internship](https://github.com/franogugic/weatherApi-frontend-internship).

## Features

- Collects forecasts from the yr.no (MET Norway) API and stores them in a database
- A background worker refreshes the forecast for all locations every two hours
- Retries and timeouts for the moments when the external API fails
- User accounts, favorite locations, unit preferences and a custom dashboard layout
- Admin endpoints for managing locations
- AI chat for weather questions (Google Gemini), with rule-based answers as a fallback

## Tech stack

- **Backend:** ASP.NET Core (.NET 10), Entity Framework Core
- **Databases:** SQL Server for forecasts, PostgreSQL for users
- **Infrastructure:** Docker Compose

## Structure

```
src/
  WeatherAPI.Api             controllers, middleware, configuration
  WeatherAPI.Application     business logic
  WeatherAPI.Domain          entities
  WeatherAPI.Infrastructure  databases, external APIs, background worker
```

## Run

You need Docker.

```bash
cp .env.example .env
docker compose up --build -d
```

The API runs on http://localhost:5001. Database migrations run on startup.

The AI chat needs a Gemini API key in `.env`. Without it, the chat uses the
rule-based answers.

## How it works

Fetching and saving a forecast:

![Fetch forecast flow](./docs/fetchFlow.png)

More diagrams: [reading a forecast](./docs/getFlow.png), [deleting a forecast](./docs/deleteFlow.png)

Weather data: [MET Norway](https://api.met.no/)
