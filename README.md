# RentalCar — Full-Stack Car Rental System

A car rental management system with a **.NET 9 Web API** backend and a **Next.js + TypeScript** frontend. It covers the full rental flow: car inventory, customers, bookings, availability checks and cost calculation, secured with JWT authentication.

## Features

- **Authentication:** register / login with ASP.NET Core Identity and JWT bearer tokens
- **Cars:** CRUD, filter by brand, list available cars, check availability and daily rate per car
- **Customers:** CRUD, lookup by email, search
- **Rentals:** create, update, delete and complete rentals; list active and overdue rentals; filter by date range; check a car's availability for given dates; calculate rental cost
- API documentation with Swagger

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | ASP.NET Core 9 Web API, Entity Framework Core, SQL Server, ASP.NET Core Identity, JWT, Swagger |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, Axios |

## Architecture

```
backend/
  API/Controllers/   # Car, Customer, Rental endpoints
  Controllers/       # Auth endpoints
  Services/          # Business logic
  Repositories/      # Data access
  Models/  Data/     # Entities and DbContext
frontend/
  src/app/           # Home, cars, login and register pages
```

## Selected Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/car/available` | Available cars |
| GET | `/api/car/{id}/daily-rate` | Daily rate of a car |
| GET | `/api/rental/active` | Active rentals |
| GET | `/api/rental/overdue` | Overdue rentals |
| GET | `/api/rental/calculate-cost` | Rental cost for a date range |
| POST | `/api/rental/{id}/complete` | Complete a rental |

## Getting Started

**Backend**

```bash
cd backend
# Set ConnectionStrings:DefaultConnection and JwtSettings in appsettings.json
dotnet ef database update
dotnet run
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```
