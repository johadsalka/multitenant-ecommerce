# Multi-Tenant E-Commerce Platform

A full-stack multi-tenant e-commerce platform built with **Next.js, Payload CMS, MongoDB, and Stripe Connect**. The project aims to provide independent sellers with their own storefronts and tools to manage products and accept online payments.

> **Project status:** Under active development.

## Features

- **Multi-Tenant Architecture:** Supports multiple sellers and independent storefronts.
- **Seller Registration:** Seller account creation and tenant association.
- **Stripe Connect Integration:** Connected account creation and Stripe-hosted seller onboarding.
- **Product Management:** Product and catalog management through Payload CMS.
- **Content Management:** Centralized administration using Payload CMS.
- **Database:** MongoDB integration for application data.
- **Checkout:** Stripe Checkout integration for customer payments.
- **Modern UI:** Built with Next.js and Tailwind CSS.

## Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 15 | Full-stack React framework |
| React 19 | User interface |
| TypeScript | Type safety |
| Payload CMS 3 | Content management and administration |
| MongoDB | Database |
| Stripe Connect | Seller onboarding and payment infrastructure |
| tRPC 11 | Type-safe API communication |
| Tailwind CSS 4 | Styling |
| Bun | Package management and runtime |

## Getting Started

### Prerequisites

- Node.js
- Bun
- MongoDB
- Stripe account for Connect integration

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/multitenant-ecommerce.git
cd multitenant-ecommerce
```

### 2. Install dependencies

```bash
bun install
```

### 3. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

Configure the required values in `.env`, including:

- MongoDB connection string
- Payload secret
- Application URL and root domain
- Stripe secret key
- Stripe webhook secret
- Blob storage token, if using Vercel Blob

**Never commit your `.env` file or expose API keys and secrets.**

### 4. Start MongoDB

Make sure your local MongoDB instance is running and your database connection string is configured correctly.

### 5. Run the development server

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) to access the application.

Open [http://localhost:3000/admin](http://localhost:3000/admin) to access the Payload CMS administration panel.

## Available Scripts

| Command | Description |
|---|---|
| `bun run dev` | Start development server |
| `bun run build` | Build the application |
| `bun run start` | Start production server |
| `bun run lint` | Run linting |
| `bun run generate:types` | Generate Payload TypeScript types |
| `bun run db:fresh` | Run database reset workflow |
| `bun run db:seed` | Seed the database |

> Use database reset and seed commands carefully, as they may modify existing data.

## Project Structure

```text
├── public/
├── media/
├── src/
│   ├── app/
│   ├── collections/
│   ├── modules/
│   ├── lib/
│   ├── trpc/
│   ├── payload.config.ts
│   └── seed.ts
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Development Notes

This project is being developed incrementally. Features, integrations, and deployment configurations may evolve as development continues.

Stripe integrations should initially be tested using Stripe Test Mode. Live payment processing requires the appropriate Stripe account activation and configuration.

## License

No open-source license has been assigned to this project yet.