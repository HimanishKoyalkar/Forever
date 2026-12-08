# Forever — E-commerce application

A full-stack clothing store project built with React, Node.js, Express and MongoDB. The application includes a customer storefront, an administrative interface and a backend API.

## Architecture

```mermaid
flowchart LR
    A[Customer storefront - React] --> C[Express API]
    B[Admin interface - React] --> C
    C --> D[(MongoDB)]
    C --> E[Cloudinary]
    C --> F[Payment providers]
```

## Project structure

| Directory | Purpose |
| --- | --- |
| `frontend/` | Customer-facing React application |
| `admin/` | Administrative React application |
| `backend/` | Express API and database integration |

## Features

- User authentication, product browsing and cart management
- Order management and administrative product management
- Payment integrations with Stripe and Razorpay
- Image handling through Cloudinary

## Technology stack

React, Vite, Node.js, Express, MongoDB, Mongoose, JWT, Cloudinary, Stripe and Razorpay.

## Local development

Install a compatible Node.js version and npm. Clone the repository:

```bash
git clone https://github.com/HimanishKoyalkar/Forever.git
cd Forever
```

Install dependencies in each application directory. Use separate terminals for the backend and both React applications.

| Directory | Install | Development command |
| --- | --- | --- |
| `backend` | `npm install` | `npm run server` |
| `frontend` | `npm install` | `npm run dev` |
| `admin` | `npm install` | `npm run dev` |

Configure local environment variables for MongoDB, authentication, Cloudinary, payments and API endpoints as required by the source code. Use dedicated development credentials and payment sandbox accounts. Never commit `.env` files or real secrets.

The commands above match the package scripts. A full end-to-end local run has not been verified in this documentation update.

## Security and deployment

Administrative access is intended only for authorized operators. No shared admin credentials are provided. Previously published credentials should be treated as compromised and rotated before deployment is used again. Removing them from this README does not remove them from Git history.

## Potential extension

A future data engineering extension could ingest product and order events into a warehouse for revenue reporting, inventory analysis and data quality validation. This is a proposed enhancement, not an implemented pipeline.
