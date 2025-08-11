# FoodMood – Food Discovery Platform

A production-ready, resume-showcase project: **Next.js** frontend + **Go (Gin)** backend + **PostgreSQL**, with **Docker** dev environment, **Jenkinsfile** & **GitHub Actions** CI, and **Terraform** IaC scaffold for AWS.

## Features
- Restaurant discovery with filters: cuisine, halal/veg/vegan, mood, spice level, rating, search query
- JWT auth (register/login) with bcrypt
- Reviews per restaurant (basic create/list)
- Typed Next.js (TypeScript) + Tailwind UI
- Postgres DB via Docker Compose + SQL migrations
- CI/CD: GitHub Actions workflow + Jenkinsfile
- Terraform scaffold targeting AWS (VPC + EC2 + security groups as a starting point)

## Quick Start (Docker Compose)
```bash
# 1) Copy envs
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local

# 2) Start stack
docker compose up --build

# 3) Backend API: http://localhost:8080
#    Frontend:    http://localhost:3000
```

### Local Dev (without Docker)
- **Backend**
  ```bash
  cd backend
  cp .env.example .env
  go mod tidy
  go run .
  ```
- **Frontend**
  ```bash
  cd frontend
  npm install
  npm run dev
  ```

## REST API (sample)
- `POST /api/auth/register` {email, password}
- `POST /api/auth/login` {email, password} -> {token}
- `GET /api/restaurants` (query params: q, cuisine, halal, vegetarian, vegan, mood, spice_min, rating_min)
- `GET /api/restaurants/:id`
- `GET /api/restaurants/:id/reviews`
- `POST /api/restaurants/:id/reviews` (Authorization: Bearer <token>)

## Project Structure
```
food-mood/
├── backend/           # Go + Gin API
├── frontend/          # Next.js + Tailwind
├── infra/terraform/   # AWS IaC scaffold
├── Jenkinsfile
├── docker-compose.yml
└── .github/workflows/ci.yml
```

## CI/CD
- **GitHub Actions** builds backend & frontend on push to `main`.
- **Jenkinsfile** demonstrates declarative pipeline: build & test + Docker image.

## Terraform (AWS Scaffold)
Inside `infra/terraform`, update variables in `terraform.tfvars` and apply:
```bash
cd infra/terraform
terraform init
terraform plan
terraform apply
```

> Note: The Terraform here creates a VPC, security groups, and a single EC2 instance as a starting point. Extend it for ECS/RDS if desired.

## License
MIT
