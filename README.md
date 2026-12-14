# Alive CRM API · Sales CRM for vehicle dealerships (.NET 8)

[![build](https://github.com/tavares51/ApiCrmAlive/actions/workflows/build.yml/badge.svg)](https://github.com/tavares51/ApiCrmAlive/actions/workflows/build.yml)

> **Portfolio case** by [Victor Tavares](https://github.com/tavares51) · Backend developer (C#/.NET & Python) · Available for freelance and remote contracts
> 🇧🇷 [Resumo em português](#-resumo-em-português)

The backend of **Alive CRM**, a real CRM used to run the sales operation of vehicle dealerships. I designed the architecture and led the backend: leads arrive from WhatsApp and marketplaces, sellers work them through a funnel, vehicles are published to Mercado Livre from the stock, and managers follow conversion in real time. It runs in production on Azure App Service, deployed by GitHub Actions.

---

## The problem

Dealerships receive leads from many channels (WhatsApp, marketplaces, website) and lose track of them in spreadsheets and phone chats. Managers cannot see which seller converts, which portal brings real buyers, or why deals are lost.

## The solution

| Area | What the API provides |
| --- | --- |
| **Lead management** | Leads, interactions history, loss reasons, assignment to sellers |
| **WhatsApp integration** | Inbound webhook (`/api/webhooks/whatsapp`) creates leads and interactions automatically; outbound messages through the Evolution API |
| **Vehicle stock** | Vehicles, photos and FIPE brand/model catalog |
| **Marketplace publishing** | Mercado Livre OAuth, publish one or all vehicles, sync status and logs per listing |
| **Sales** | Sales records tied to leads, vehicles and sellers |
| **Analytics** (`/api/analytics`) | KPIs, sales funnel, leads by seller, top sellers, conversion by portal and by seller, monthly sales, vehicles by status |
| **Security** | JWT authentication, BCrypt password hashing, global exception middleware |

## Architecture

```mermaid
flowchart LR
    W[WhatsApp<br/>Evolution API] -->|webhook| API
    FE[CRM web app] -->|JWT| API[ASP.NET Core API<br/>Controllers]
    API --> S[Services<br/>business rules]
    S --> UoW[Unit of Work +<br/>Repositories]
    UoW --> DB[(PostgreSQL)]
    S --> ML[Mercado Livre API]
    S --> ST[(Object storage<br/>vehicle photos)]
    S --> WA[Evolution API<br/>outbound messages]
    GH[GitHub Actions] -->|build & deploy| AZ[Azure App Service]
```

```
ApiCrmAlive/
├── Controllers/    15 controllers: leads, customers, vehicles, sales, marketplace, analytics, webhooks...
├── Services/       business rules, JWT, integrations (Evolution, Mercado Livre), analytics
├── Repositories/   generic repository + Unit of Work over EF Core
├── DTOs/ Mappers/  API contracts
├── Middleware/     centralized error handling
└── Models/         domain entities
```

## Tech stack

C# · .NET 8 · ASP.NET Core Web API · Entity Framework Core · PostgreSQL · JWT · BCrypt · Swagger · Docker Compose (Postgres + MinIO) · GitHub Actions · Azure App Service · Evolution API (WhatsApp) · Mercado Livre API

## Run it locally

```bash
docker compose up --build        # API on http://localhost:5214, Postgres and MinIO included
```

Secrets are read from environment variables or a local `.env` (never committed):

| Variable | Purpose |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | PostgreSQL connection |
| `JwtSettings__Secret` | JWT signing key |
| `Evolution__BaseUrl`, `Evolution__ApiKey`, `Evolution__From` | WhatsApp integration |
| `MercadoLivre__ClientId`, `MercadoLivre__ClientSecret` | Mercado Livre OAuth app |

A Postman collection with the analytics endpoints is included: `ApiCrmAlive-Analytics.postman_collection.json`.

## What this case demonstrates

- Taking a CRM from idea to **production on Azure**, with CI/CD.
- **Integrations that matter to the business**: WhatsApp and Mercado Livre, not just CRUD.
- **Management analytics** built into the backend (funnel and conversion), ready for dashboards.
- A maintainable structure (services, repositories, Unit of Work, DTOs) that a team can grow.

---

## 🇧🇷 Resumo em português

Backend do **Alive CRM**, um CRM real para **concessionárias e lojas de veículos**, em produção no Azure. Fui responsável pela arquitetura e liderança do backend. Os leads chegam pelo WhatsApp (Evolution API) e marketplaces, os vendedores trabalham o funil, os veículos do estoque são publicados no Mercado Livre e a gestão acompanha KPIs, funil e conversão por vendedor e por portal. Feito em .NET 8, EF Core e PostgreSQL, com JWT e deploy contínuo pelo GitHub Actions.

---

## Work with me · Trabalhe comigo

I build CRMs, ERPs, integrations and AI assistants for companies in Brazil and abroad. **Need a system like this for your business?**

📧 [vhstavares@gmail.com](mailto:vhstavares@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/victor-hugo-soares-tavares-642255160/) · 🌐 [V2 Aliança](https://v2alianca.com.br/quem-somos)
