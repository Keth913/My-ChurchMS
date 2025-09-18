# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ChurchMS (FaithSeeker) is a full-stack church management system with:
- **Backend**: Laravel 12 API with MySQL database
- **Frontend**: Next.js 15 with React 19, Tailwind CSS, and SWR for data fetching
- **Architecture**: RESTful API with Laravel Sanctum authentication

## Development Commands

### Backend (Laravel)
```bash
cd backend

# Setup
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed       # or migrate:fresh --seed if errors

# Development
php artisan serve                 # Start development server (port 8000)
php artisan migrate              # Run migrations
php artisan migrate:fresh --seed # Reset database with fresh data

# Testing
./vendor/bin/pest               # Run tests with Pest
php artisan test                # Alternative test command

# Code Quality
./vendor/bin/pint               # Laravel Pint code formatting

# Queue Management
php artisan queue:listen --tries=1  # Run background jobs
```

### Frontend (Next.js)
```bash
cd frontend

# Setup
npm install
cp .env.example .env

# Development
npm run dev                     # Start development server (port 3000)
npm run build                   # Build for production
npm start                       # Start production server
npm run lint                    # ESLint checking
```

### Full Stack Development
The backend includes a convenient dev script for concurrent development:
```bash
cd backend
composer run dev                # Runs server, queue, and npm dev concurrently
```

## Architecture & Key Components

### Authentication System
- **Laravel Sanctum** for API authentication
- **Role-based access control** with system roles (Admin, Owner, Regular)
- User verification via email required
- Default test users available (see README.md for credentials)

### Database Schema
- **Users**: Core user authentication and profiles
- **Churches**: Church entities with subscription-based access
- **Subscriptions**: Plans and transactions for church services
- **Roles & Permissions**: Granular access control within churches
- **Services & Scheduling**: Sacrament services with appointment booking

### Key Models & Relationships
- `User` → `UserProfile` → `SystemRole`
- `User` → `Church` (owner relationship)
- `Church` → `ChurchSubscription` → `SubscriptionPlan`
- `User` ↔ `Church` (many-to-many via `UserChurchRole`)

### Frontend Structure
- **App Router** with grouped routes:
  - `(admin)/*`: System administrator pages
  - `(auth)/*`: Authentication flows
  - `(church)/*`: Church management interface
- **Component Architecture**: Reusable components with Tailwind CSS
- **Data Fetching**: SWR for API state management
- **Styling**: Tailwind CSS with custom configuration

### API Architecture
- RESTful API endpoints in `backend/routes/api.php`
- Middleware-protected routes using `auth:sanctum`
- Controllers follow Laravel conventions in `app/Http/Controllers/`
- Resource-based API responses

## Key Development Patterns

### Backend Patterns
- **Eloquent Models** with proper relationships and fillable fields
- **Form Request validation** for API endpoints
- **Resource Controllers** following REST conventions
- **Database migrations** with proper foreign key constraints
- **Seeders** for development data (users, churches, plans)

### Frontend Patterns
- **Client-side routing** with Next.js App Router
- **Server/Client component separation**
- **Custom hooks** for API integration
- **Responsive design** with mobile-first approach
- **Loading states** and error handling

## Database Seeding & Test Data

The system includes comprehensive seeders creating:
- System roles and permissions
- Test users with different access levels
- Sample churches and subscription plans
- Default admin account: admin@example.com / 123123123

## Special Considerations

### Scheduled Commands
- `UnpublishExpiredChurches`: Automatically manages church subscription status
- `UpdateSubscriptionsCommand`: Handles subscription renewals and billing

### Church Status Management
- Churches have status: Pending, Active, Rejected
- Subscription-based church access control
- Owner document verification system

### Multi-tenancy
- Churches operate as separate entities
- Role-based access within each church
- System-wide admin oversight capabilities