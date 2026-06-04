A web application designed to connect sustainable fashion brands with charities and environmentally conscious consumers. Built with **Next.js**, **TypeScript**, and **PostgreSQL**.

## Project Overview

SustainWear is a full-stack web platform that bridges the gap between sustainable fashion and charitable giving. The application enables:

- **Admin Management**: Oversee platform operations, manage users, and monitor transactions
- **Charity Partners**: Register charitable organizations and manage donation campaigns
- **Consumers**: Browse sustainable fashion products and support charities through their purchases

The platform is built on modern web technologies and follows best practices for performance, security, and user experience.

##  Tech Stack

- **Frontend**: Next.js 14+ with React
- **Language**: TypeScript (97.4% of codebase)
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: Clerk (modern auth management)
- **Media Management**: Cloudinary (image hosting & optimization)
- **Styling**: CSS (2.4% of codebase)
- **Deployment Ready**: Vercel-optimized

## Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v16 or higher)
- npm or yarn
- PostgreSQL database
- Git

## 🚀 Getting Started

### 1. Clone and Install

```bash
cd sustain-wear
npm install
```

### 2. Environment Setup

Create a `.env.local` file in the project root with the following variables:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_ZmFpci1zcGlkZXItNDguY2xlcmsuYWNjb3VudHMuZGV2JA
CLERK_SECRET_KEY=sk_test_Bk52TpBOQj8wsqHOg2Wn0GJYfoPDIRWVeMIE49wzck
DATABASE_URL="postgresql://postgres:SbgkAhSeTdnuywaZWVPjksYlYvEYhxXo@maglev.proxy.rlwy.net:23963/railway"
CLOUDINARY_URL=cloudinary://114267585344294:LH8Yz-fGU5UDsBb5AOgoj6lW-L4@dtxkupktj
```
>  **Important**: Make sure `.env.local` is saved and included in your project root.

### 3. Database Setup

Pull the latest database schema and generate Prisma client:

```bash
npx prisma db pull
npx prisma generate
```

### 4. Run Development Server

```bash
npm run dev
```

The application will start at [http://localhost:3000](http://localhost:3000)

## 📊 Database Management

### Access Prisma Studio

To view and manage your database visually:

```bash
cd sustain-wear
npx prisma studio
```

This opens an interactive database management interface at [http://localhost:5555](http://localhost:5555)

## 👥 User Roles & Access

The application supports multiple user roles with the following test credentials:

### Admin Account
- **Username**: `systemadmin`
- **Password**: `SUSAdmin123!`
- **Access**: Full platform management and administration

### Charity Account
- **Username**: `testcharityuser-mj1xg44u`
- **Password**: `K588FqH^xNuj`
- **Access**: Charity management and donation campaign features

### Consumer Account
- Browse products and support charities through purchases

## 📁 Project Structure

```
sustain-wear/
├── app/              # Next.js App Router pages and layout
├── components/       # Reusable React components
├── lib/              # Utility functions and helpers
├── public/           # Static assets
├── styles/           # Global CSS styling
├── prisma/           # Database schema
├── .env.local        # Environment variables (local)
└── package.json      # Project dependencies
```

##  Key Features

- User authentication and authorization with Clerk
- Role-based access control (Admin, Charity, Consumer)
- Product catalog with sustainable fashion items
- Charity partnership management
- Transaction tracking and reporting
- Image optimization via Cloudinary
- Responsive design for mobile and desktop
- Database-driven content management

##  Available Scripts

```bash
npm run dev       # Start development server
npm run build     # Build for production
npm start         # Start production server
npm run lint      # Run linting
npm run type-check # Check TypeScript types
```

## Development Workflow

### Getting Started with Development

1. **Install dependencies**: `npm install`
2. **Set up environment**: Configure `.env.local` with provided credentials
3. **Initialize database**: `npx prisma db pull && npx prisma generate`
4. **Start development server**: `npm run dev`
5. **Access database studio**: `npx prisma studio` (in separate terminal)
6. **Login with test credentials** to explore features

### Database Introspection

The project uses Prisma's database introspection to pull the existing schema:

```bash
npx prisma db pull   # Updates schema.prisma based on database
npx prisma generate  # Generates Prisma Client
```

**Created**: October 15, 2025  
**Last Updated**: December 17, 2025
