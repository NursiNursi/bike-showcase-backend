# Go Bike CMS

A Headless Content Management System backend for a motorcycle showcase website, built with Golang and PostgreSQL.

## Tech Stack

- **Language:** Go
- **HTTP Framework:** Gin
- **ORM:** GORM
- **Database:** PostgreSQL
- **Database Migration:** golang-migrate
- **Authentication:** JWT
- **Password Hashing:** bcrypt
- **Image Storage:** Cloudinary

## Architecture

The application follows a modular monolith architecture with three primary application layers:

- Handler
- Service
- Repository

## Planned Modules

- [x] Project initialization
- [ ] Admin authentication and authorization
- [ ] Motorcycle management
- [ ] Motorcycle categories
- [ ] Image management
- [ ] Customer reviews
- [ ] Salesperson management
- [ ] Credit simulation
- [ ] Website settings
- [ ] Audit logs

## Getting Started

Requirements:

- Go
- PostgreSQL
- golang-migrate CLI

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/bike-cms.git
cd bike-cms
```

Install dependencies:

```bash
go mod tidy
```

Configure your environment variables using `.env.example`.

Create the PostgreSQL database and execute migrations before starting the application.

Run the application:

```bash
go run ./cmd/api
```

## Project Status

Currently under development.
