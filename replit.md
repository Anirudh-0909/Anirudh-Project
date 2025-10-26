# Expense Tracker Application

## Overview

This is a modern expense tracking application built with React, Express, and PostgreSQL. The application allows users to track their expenses with categories, payment methods, and receipt uploads. It features a dashboard with analytics, expense management, and reporting capabilities. The design follows a "Premium Utility" approach inspired by fintech applications like Revolut and Mint, emphasizing data clarity and functional elegance.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build Tools**
- React 18 with TypeScript for type safety
- Vite as the build tool and development server
- Wouter for client-side routing (lightweight alternative to React Router)
- TanStack Query (React Query) for server state management and caching

**UI Component System**
- shadcn/ui component library with Radix UI primitives
- Tailwind CSS for styling with custom design tokens
- Custom color system supporting light/dark modes via CSS variables
- Recharts library for data visualization (charts and graphs)

**Form Management**
- React Hook Form for form state and validation
- Zod schemas for runtime validation
- @hookform/resolvers for integrating Zod with React Hook Form

**Design System**
- Typography: Inter font family (fallback to system fonts)
- Spacing: Tailwind spacing units (2, 4, 6, 8, 12)
- Component variants using class-variance-authority (CVA)
- Mobile-first responsive design with bottom navigation for mobile devices

### Backend Architecture

**Server Framework**
- Express.js with TypeScript
- ESM modules throughout the application
- Custom middleware for request logging and JSON parsing
- Multer for handling multipart/form-data (receipt uploads)

**API Design**
- RESTful API endpoints under `/api` prefix
- JSON-based request/response format
- File upload support with size limits (5MB) and type validation
- Error handling with appropriate HTTP status codes

**Data Layer**
- In-memory storage implementation (MemStorage class)
- Interface-based storage abstraction (IStorage) for future database migrations
- CRUD operations for expenses
- Analytics operations (monthly totals, category breakdowns)

### Database Schema

**Technology**
- Drizzle ORM configured for PostgreSQL
- Neon Database serverless PostgreSQL
- Type-safe schema definitions with Drizzle-Zod integration

**Expenses Table**
- `id`: UUID primary key (auto-generated)
- `date`: Timestamp for expense date
- `category`: Text enum (Food, Travel, Bills, Shopping, Entertainment, Other)
- `merchant`: Text field for merchant name
- `amount`: Decimal(10,2) for monetary values
- `paymentMethod`: Text enum (UPI, Cash, Card)
- `notes`: Optional text field
- `receiptUrl`: Optional text field for receipt image URL
- `createdAt`: Timestamp (auto-generated)

**Schema Validation**
- Zod schemas derived from Drizzle schema
- Frontend and backend validation using shared schema
- Type inference for TypeScript from database schema

### State Management

**Client State**
- React Hook Form for form state
- Local component state with useState
- URL parameters for filtering and navigation

**Server State**
- TanStack Query for API data fetching and caching
- Optimistic updates for better UX
- Automatic refetching and cache invalidation
- Query keys based on API endpoints

### Routing Architecture

**Client-Side Routing**
- Wouter for lightweight routing
- Route-based code organization
- Pages: Dashboard, Expenses, Add/Edit Expense, Reports, Not Found

**Server-Side Routing**
- Express router with typed route handlers
- API routes: GET/POST/PUT/DELETE for expenses
- Static file serving in production
- Vite middleware in development

### Authentication & Authorization

**Current State**
- No authentication implemented
- Public access to all features
- Session management infrastructure in place (connect-pg-simple)

**Future Considerations**
- User authentication can be added using existing session middleware
- Per-user expense isolation would require adding userId to expenses table

## External Dependencies

### Third-Party Services

**Database**
- Neon Database (@neondatabase/serverless): Serverless PostgreSQL hosting
- Connection via DATABASE_URL environment variable

**Potential Future Integrations**
- Receipt storage service (currently stored as URLs)
- Email notifications
- Export functionality (CSV, PDF)

### Key NPM Packages

**UI & Styling**
- @radix-ui/*: Headless UI components (accordion, dialog, dropdown, etc.)
- tailwindcss: Utility-first CSS framework
- class-variance-authority: Component variant management
- lucide-react: Icon library

**Data & Forms**
- @tanstack/react-query: Server state management
- react-hook-form: Form state and validation
- zod: Schema validation
- drizzle-orm: Database ORM
- drizzle-zod: Zod integration for Drizzle schemas

**Charts & Visualization**
- recharts: React charting library for analytics

**Development Tools**
- vite: Build tool and dev server
- tsx: TypeScript execution for Node.js
- esbuild: JavaScript bundler for production builds
- @replit/*: Replit-specific development tools and plugins

### Configuration Files

**Build Configuration**
- `vite.config.ts`: Vite configuration with React plugin and path aliases
- `tailwind.config.ts`: Tailwind customization with design tokens
- `tsconfig.json`: TypeScript compiler options with path mapping
- `drizzle.config.ts`: Database migration and schema configuration

**Environment Variables**
- `DATABASE_URL`: PostgreSQL connection string (required)
- `NODE_ENV`: Environment mode (development/production)