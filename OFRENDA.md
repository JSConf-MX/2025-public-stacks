<div align="center">

# 🎟️ Ofrenda

### JSConf MX 2025 Ticketing & Event Management Platform

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io/)
[![Stripe](https://img.shields.io/badge/Stripe-Payment-635BFF?style=for-the-badge&logo=stripe)](https://stripe.com/)

_A comprehensive event management and ticketing platform built for JSConf MX 2025_

[Features](#-features) • [Getting Started](#-getting-started) • [Tech Stack](#️-tech-stack) • [Documentation](#-documentation)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Getting Started](#-getting-started)
- [Project Structure](#️-project-structure)
- [Tech Stack](#️-tech-stack)
- [Database Management](#️-database-management)
- [Development Workflow](#-development-workflow)
- [Testing & Debugging](#-testing--debugging)
- [Deployment](#-deployment)
- [Contributing](#-contributing)

---

## 🌟 Overview

**Ofrenda** is a full-featured ticketing and event management system designed specifically for **JSConf MX 2025**. It handles everything from ticket sales and attendee onboarding to day-of-event check-ins, agenda management, and comprehensive data reporting.

### Key Highlights

- 🎫 **Multiple Ticket Types**: Personal, Group, Gift, and Virtual tickets
- 💳 **Secure Payments**: Stripe integration with webhook processing
- 📊 **Advanced Reporting**: CSV exports with privacy compliance
- 📱 **QR Code System**: Generation and scanning for event check-ins
- 🔐 **Role-Based Access**: Admin dashboard with granular permissions
- 📧 **Automated Emails**: AWS SES integration for notifications

---

## ✨ Features

### 🎫 Ticket Purchase System

<table>
<tr>
<td width="50%">

#### 👤 Personal Tickets

- Complete purchase with full attendee information
- Instant QR code delivery via email
- Direct event access

</td>
<td width="50%">

#### 👥 Group Tickets

- Purchase multiple tickets at once
- Individual onboarding links per attendee
- Centralized group management

</td>
</tr>
<tr>
<td width="50%">

#### 🎁 Gift Tickets

- Send tickets as gifts to others
- Recipients complete their information
- Personalized gift notifications

</td>
<td width="50%">

#### 💻 Virtual Tickets

- Online attendance option
- Randomized streaming access links for security
- Streaming link delivery via email
- Separate virtual attendee tracking

</td>
</tr>
</table>

### 🔐 Admin Dashboard

#### 📊 Analytics & Reporting

- Real-time ticket sales overview with breakdown by type
- Courtesy ticket tracking and management
- Registration summaries (Day 1 & Day 2)
- Comprehensive database statistics
- **CSV Export System** with 10 different reports:
  - 👥 Physical Users
  - 💻 Virtual Users
  - 🛒 Orders
  - 🎟️ Tickets
  - 📋 Registration Sheets
  - 🔐 Admin Users
  - 📅 Conference Agenda
  - 🎫 Discount Codes
  - 🍽️ Dietary & Accessibility Data
  - ✅ Shared Data Users (Privacy Compliant)

#### 👨‍💼 User Management

- Admin account creation with email verification
- Two-tier permission system:
  - **READER**: View-only access
  - **WRITER**: Full administrative access
- Enable/disable user accounts
- Permission audit trails

#### 🎟️ Ticket Management

- Create courtesy tickets for sponsors, speakers, and guests
- Generate and manage discount codes
- View detailed ticket information with user profiles
- Track ticket types: Early Bird, Student, Phase 1, Phase 2
- Dynamic ticket sales control (enable/disable ticket types)

#### 📅 Event Agenda

- Dynamic schedule management for 2-day event
- Multi-stage support (Stage A & Stage B)
- Speaker information and session details
- Public CORS-enabled API for agenda access
- Real-time updates and modifications

#### 📱 Registration & Scanning

- QR code scanner for event check-in
- Day-by-day registration tracking (Day 1 & Day 2)
- Live attendee status updates
- Support for both days independently
- Toggle day-specific registration on/off
- Registration list view per day

#### 📧 Email Management

- Bulk email system for attendee communications
- Individual email delivery (privacy-focused)
- Recipient filtering: All/Physical/Virtual attendees
- Pre-configured bilingual event information emails
- Email tracking with sent/failed counts
- WRITER permission required for sending

### 💳 Payment Integration

- **Stripe Checkout** for secure payment processing
- Webhook-based order fulfillment
- Support for multiple ticket types and pricing
- Automated email confirmations with QR codes
- Payment intent tracking and reconciliation

### 🔒 Authentication & Security

- NextAuth v5 with Credentials provider
- Email verification system with token management
- Password reset functionality
- Protected admin routes with middleware
- bcrypt password hashing (industry standard)
- Session-based authentication

### 📧 Email System

- AWS SES integration for reliable delivery
- Personalized email templates:
  - QR code delivery (Personal tickets)
  - Onboarding links (Gift & Group tickets)
  - Admin account confirmations
  - Password reset emails
  - Bulk email management (Admin)
- HTML email templates with inline styles
- **Bulk Email Management** (Admin-only):
  - Individual email delivery (privacy-focused)
  - Recipient selection (All/Physical/Virtual attendees)
  - Bilingual content (Spanish/English)
  - Event information and after-party details
  - Email tracking with success/failure metrics
  - Permission-based access (WRITER users only)

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (see `.nvmrc` for exact version)
- **pnpm** package manager
- **PostgreSQL** database (v14 or higher recommended)
- **Stripe CLI** (for local webhook testing)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd ofrenda-2025

# Install dependencies
pnpm install
```

### Environment Setup

Create a `.env` file in the root directory:

```env
# Database
POSTGRES_URL="postgresql://user:password@localhost:5432/ofrenda"

# NextAuth
AUTH_SECRET="your-auth-secret-here"

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_PUBLISHABLE_KEY="pk_test_..."
STRIPE_WEBHOOK_SIGNING_SECRET="whsec_..."

# Application
HOST_URL="http://localhost:3000"

# AWS SES (Email)
AWS_SES_REGION="us-east-1"
AWS_SES_ACCESS_KEY_ID="your-access-key"
AWS_SES_SECRET_ACCESS_KEY="your-secret-key"
```

### Database Setup

```bash
# Generate Prisma Client
npx prisma generate

# Push schema to database
npx prisma db push

# (Optional) Seed database
npx prisma db seed
```

### Running the Application

```bash
# Development mode with Turbopack
pnpm dev

# Production build
pnpm build

# Start production server
pnpm start
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

---

## 🗂️ Project Structure

```
ofrenda-2025/
├── app/
│   ├── admin/                    # Protected admin dashboard
│   │   ├── dashboard/            # Analytics and overview
│   │   ├── users/                # User management
│   │   ├── tickets/              # Courtesy tickets & discounts
│   │   ├── agenda/               # Event schedule CRUD
│   │   ├── registration/         # QR scanner for check-in
│   │   ├── reporting/            # CSV export system
│   │   │   ├── api/export/       # Export API routes
│   │   │   └── components/       # Reporting UI components
│   │   ├── emails/               # Bulk email management
│   │   │   └── components/       # Email form components
│   │   ├── components/           # Shared admin components
│   │   ├── hooks/                # Custom React hooks
│   │   └── types/                # TypeScript type definitions
│   ├── auth/                     # Authentication flows
│   │   ├── login/
│   │   ├── signup/
│   │   ├── forgot-password/
│   │   └── confirm/
│   ├── tickets/                  # Public ticket purchase flows
│   │   ├── [ticketType]/         # Dynamic ticket type routes
│   │   └── onboarding/           # Post-purchase onboarding
│   ├── api/                      # API routes
│   │   ├── webhook/              # Stripe webhook handler
│   │   ├── agenda/               # Public agenda API
│   │   └── registration/         # Registration endpoints
│   ├── lib/                      # Shared utilities
│   │   ├── actions/              # Server Actions
│   │   │   ├── admin/            # Admin-specific actions
│   │   │   │   └── bulk-email-actions.ts  # Bulk email sending
│   │   │   └── tickets.ts        # Ticket purchase actions
│   │   ├── singletons/           # Shared instances
│   │   │   ├── prismaClient.ts
│   │   │   ├── stripe.ts
│   │   │   └── nodemailer.ts
│   │   ├── utils/                # Utility functions
│   │   │   └── csvExport.ts      # CSV generation utilities
│   │   └── definitions.ts        # Zod schemas
│   └── ui/                       # Reusable UI components
│       ├── Field.tsx
│       ├── SubmitBtn.tsx
│       └── Switch.tsx
├── prisma/
│   └── schema.prisma             # Database schema
├── public/                       # Static assets
│   └── images/
├── auth.ts                       # NextAuth configuration
├── auth.config.ts                # NextAuth auth config
├── middleware.ts                 # Route protection
├── next.config.ts                # Next.js configuration
├── tailwind.config.ts            # Tailwind CSS config
├── commitlint.config.ts          # Commit linting rules
└── .husky/                       # Git hooks
```

---

## 🛠️ Tech Stack

### Frontend

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 3
- **UI Components**: Custom components with Tailwind
- **State Management**: React Server Components + SWR
- **Forms**: Next.js Server Actions
- **Validation**: Zod

### Backend

- **Runtime**: Node.js
- **API**: Next.js API Routes + Server Actions
- **Database**: PostgreSQL
- **ORM**: Prisma 6
- **Authentication**: NextAuth v5 (Beta)
- **Payments**: Stripe SDK

### Infrastructure

- **Email**: Nodemailer + AWS SES
- **QR Codes**: qrcode (generation) + @yudiel/react-qr-scanner (scanning)
- **Package Manager**: pnpm
- **Deployment**: Vercel (recommended)

### Developer Tools

- **Linting**: ESLint + eslint-plugin-perfectionist
- **Formatting**: Prettier
- **Git Hooks**: Husky
- **Commit Linting**: Commitlint (Conventional Commits)
- **Type Checking**: TypeScript strict mode

---

## 🗄️ Database Management

### Common Prisma Commands

```bash
# Generate Prisma Client
npx prisma generate

# Push schema changes to database (dev)
npx prisma db push

# Create and apply migrations (production)
npx prisma migrate dev --name description-of-changes

# Open Prisma Studio (GUI)
npx prisma studio

# Reset database (⚠️ destructive)
npx prisma migrate reset

# View migration status
npx prisma migrate status
```

### Database Schema

The application uses a relational data model:

```
Order (1) ──→ (many) User ──→ (1) Ticket ──→ (1) RegistrationSheet
                                                           │
                                                           └→ QR Code ID
```

**Key Models:**

- `User` - Attendee information
- `Order` - Purchase records
- `Ticket` - Individual tickets with payment info
- `RegistrationSheet` - Check-in status (Day 1 & Day 2)
- `AdminUser` - Dashboard access
- `Agenda` - Conference schedule
- `TicketsDiscountCode` - Promotional codes

---

## 🔧 Development Workflow

### Code Quality

```bash
# Run linter
pnpm lint

# Run linter with auto-fix
pnpm lint --fix

# Type check
npx tsc --noEmit
```

### Git Conventions

This project uses **Conventional Commits**:

```bash
feat: add dietary restriction export
fix: resolve QR code scanning issue
docs: update README with new features
style: format code with prettier
refactor: optimize CSV generation
test: add unit tests for exports
chore: update dependencies
```

Valid commit types:

- `feat` - New features
- `fix` - Bug fixes
- `docs` - Documentation updates
- `style` - Code style changes (formatting)
- `refactor` - Code refactoring
- `test` - Testing updates
- `chore` - Maintenance tasks
- `perf` - Performance improvements
- `ci` - CI/CD changes
- `revert` - Revert commits

Commits are validated via **Husky** pre-commit hooks.

### Import Sorting

ESLint enforces natural alphabetical sorting of imports via `eslint-plugin-perfectionist`:

```typescript
// ✅ Correct order
import { NextResponse } from "next/server";

import { prisma } from "@/app/lib/singletons/prismaClient";
import { convertToCSV, createCSVResponse } from "@/app/lib/utils/csvExport";

// ❌ Incorrect order
import { prisma } from "@/app/lib/singletons/prismaClient";
import { NextResponse } from "next/server";
```

---

## 🧪 Testing & Debugging

### Local Stripe Webhook Testing

```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe

# Login to Stripe
stripe login

# Forward webhooks to local server
stripe listen --forward-to localhost:3000/api/webhook

# Test webhook events
stripe trigger checkout.session.completed
```

### Database Inspection

```bash
# Open Prisma Studio
npx prisma studio
# Navigate to http://localhost:5555
```

### QR Code Testing

QR codes encode the `RegistrationSheet.id`. To test:

1. Navigate to `/admin/registration`
2. Use the built-in QR scanner
3. Scan a generated QR code from an email or generate one in Prisma Studio

### Debug Logging

```typescript
// Webhook debugging
console.log("[META-DATA]", checkoutSessionCompleted.metadata);
console.log("[USER]", user);
console.log("[TICKET]", ticket);
```

---

## 🚀 Deployment

### Vercel Deployment (Recommended)

```bash
# Install Vercel CLI
pnpm install -g vercel

# Deploy
vercel

# Production deployment
vercel --prod
```

### Environment Variables

Ensure all environment variables are set in your deployment platform:

- Database connection string
- NextAuth secret
- Stripe keys (production keys for prod deployment)
- AWS SES credentials
- Host URL (your production domain)

### Post-Deployment Checklist

- [ ] Database migrations applied
- [ ] Environment variables configured
- [ ] Stripe webhook endpoint updated
- [ ] Email sending tested
- [ ] Admin accounts created
- [ ] QR code generation verified
- [ ] CSV exports functional

---

## 📊 CSV Reporting System

The reporting system provides comprehensive data exports in CSV format with Excel compatibility:

### Available Reports

1. **Physical Users** - All attendees with physical tickets
2. **Virtual Users** - Remote attendees
3. **Orders** - Complete purchase history
4. **Tickets** - Detailed ticket information
5. **Registration Sheets** - Check-in records
6. **Admin Users** - Dashboard user list
7. **Conference Agenda** - Event schedule
8. **Discount Codes** - Promotional codes
9. **Dietary & Accessibility** - Users with special requirements
10. **Shared Data Users** - Privacy-compliant data exports

### Features

- UTF-8 BOM encoding for Excel compatibility
- Timestamped filenames
- Related data inclusion (tickets include user info, etc.)
- Privacy filtering (only exports consented data where applicable)
- One-click CSV downloads

---

## 📅 Event Information

### JSConf MX 2025

- 📆 **Dates**: October 30-31, 2025
- 📍 **Location**: Jardín Americana, Guadalajara, Jalisco
- 🌐 **Website**: [jsconf.mx](https://jsconf.mx)
- 🎤 **Stages**: 2 concurrent tracks (Stage A & Stage B)
- 🎫 **Expected Attendees**: 500+

---

## 🤝 Contributing

### Development Guidelines

1. Follow the established code architecture
2. Use TypeScript strict mode
3. Write meaningful commit messages (Conventional Commits)
4. Test changes locally before pushing
5. Update documentation when adding features

### Pull Request Process

1. Create a feature branch from `main`
2. Make your changes with descriptive commits
3. Run linting and type checking
4. Push to your branch
5. Create a pull request with description

---

## 📄 License

**Private** - JSConf MX 2025

This is proprietary software developed for JSConf MX. All rights reserved.

---

## 🙏 Acknowledgments

Built with ❤️ for the JavaScript community in Mexico by the JSConf MX team.

Special thanks to all contributors, sponsors, and the amazing JavaScript community that makes events like JSConf MX possible.

---

<div align="center">

### 🎉 Ready to bring JSConf MX 2025 to life!

[![JavaScript](https://img.shields.io/badge/JavaScript-Community-F7DF1E?style=for-the-badge&logo=javascript)](https://jsconf.mx)
[![Mexico](https://img.shields.io/badge/Made%20in-Mexico-006847?style=for-the-badge)](https://jsconf.mx)

[Back to Top ↑](#-ofrenda)

</div>
