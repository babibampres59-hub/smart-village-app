# Smart Village Web Application

## Overview

This is a full-stack web application for village administration services (Smart Village) built with modern web technologies. The application provides a comprehensive admin panel for village officials to manage residents, announcements, budgets, community empowerment activities, and various citizen services. It also includes REST API endpoints to serve data to mobile applications.

The system follows a monolithic architecture with a clear separation between frontend (React), backend (Express), and database layers, designed to digitize and streamline village administrative processes.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React with TypeScript**: Modern component-based architecture using functional components and hooks
- **UI Framework**: Shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation schemas
- **Authentication**: Context-based auth provider with session management

### Backend Architecture
- **Express.js**: RESTful API server with TypeScript
- **Authentication**: Passport.js with local strategy and express-session
- **File Handling**: Multer middleware for photo uploads
- **API Structure**: Modular route handlers with separate admin and public endpoints
- **Error Handling**: Centralized error middleware with structured error responses

### Database Layer
- **PostgreSQL**: Primary database using Neon serverless
- **ORM**: Drizzle ORM with type-safe queries and migrations
- **Schema Design**: Comprehensive village administration schema with 8 core entities:
  - Users (admin accounts)
  - Residents (population data)
  - Announcements (village notices)
  - APBDes Reports (budget reports)
  - Empowerment Activities (community programs)
  - Letters (document requests)
  - Suggestions (citizen feedback)
  - Reports (citizen complaints)
  - Questions (citizen inquiries)

### Authentication & Authorization
- **Session-based authentication**: Using connect-pg-simple for PostgreSQL session storage
- **Password hashing**: Secure password storage using Node.js crypto scrypt
- **Protected routes**: Frontend route protection with authentication context
- **Admin-only access**: All management features restricted to authenticated admin users

### API Design
- **Dual API structure**: 
  - `/api/admin/*` - Protected admin endpoints for web dashboard
  - `/api/*` - Public endpoints for mobile app integration
- **RESTful conventions**: Standard HTTP methods and status codes
- **JSON responses**: Consistent data format for all endpoints
- **File upload support**: Multipart form data handling for photos

### Development & Build Process
- **Vite**: Modern build tool with hot module replacement
- **TypeScript**: Full type safety across frontend, backend, and shared schemas
- **ESBuild**: Fast production builds for server code
- **Path aliases**: Clean import paths with TypeScript path mapping
- **Development tools**: Runtime error overlays and Replit integration

## External Dependencies

### Core Framework Dependencies
- **@neondatabase/serverless**: PostgreSQL serverless driver for Neon database
- **drizzle-orm & drizzle-kit**: Type-safe ORM with migration management
- **express & passport**: Web server and authentication middleware
- **react & @tanstack/react-query**: Frontend framework with server state management

### UI Component Library
- **@radix-ui/react-***: Comprehensive set of accessible UI primitives
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority & clsx**: Dynamic CSS class management
- **lucide-react**: Modern icon library

### Form & Validation
- **react-hook-form**: Performant form library
- **@hookform/resolvers**: React Hook Form integration with validation schemas
- **zod**: TypeScript-first schema validation library

### Development Tools
- **vite & @vitejs/plugin-react**: Build tool with React support
- **typescript**: Static type checking
- **@replit/vite-plugin-***: Replit development environment integration

### Database & Session Management
- **connect-pg-simple**: PostgreSQL session store for express-session
- **ws**: WebSocket library for Neon serverless WebSocket connections

### File Upload & Utilities
- **multer**: Multipart form data handling for file uploads
- **date-fns**: Date manipulation and formatting utilities
- **wouter**: Lightweight React router