# Overview

CertifyChain is a blockchain-based certificate verification system that allows universities to issue tamper-proof digital certificates and enables employers to instantly verify their authenticity. The application simulates blockchain functionality to provide secure certificate storage, cryptographic hashing, and verification capabilities through an intuitive web interface.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React + TypeScript**: Modern React application with TypeScript for type safety
- **Vite**: Fast build tool and development server for optimized frontend development
- **Wouter**: Lightweight client-side routing for navigation between university dashboard, employer verification, and home pages
- **TanStack Query**: Robust data fetching and caching for API communication
- **shadcn/ui + Radix UI**: Comprehensive component library built on Radix primitives for consistent, accessible UI components
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens for styling

## Backend Architecture
- **Express.js**: RESTful API server handling certificate issuance and verification endpoints
- **In-Memory Storage**: Simple storage implementation for development/demo purposes using Maps for certificates and verification requests
- **Multer**: File upload middleware supporting PDF, PNG, and JPG certificate documents
- **Simulated Blockchain**: Cryptographic hashing and transaction simulation to mimic blockchain certificate storage

## Data Management
- **Drizzle ORM**: Type-safe database toolkit configured for PostgreSQL with schema definitions
- **PostgreSQL Schema**: Well-defined database structure for certificates and verification requests with proper relationships
- **Zod Validation**: Runtime type checking and form validation using schema-based validation

## Security & Cryptography
- **SHA-256 Hashing**: Certificate content hashing for integrity verification
- **Transaction Simulation**: Blockchain-style transaction hashes and block numbers for authenticity tracking
- **File Validation**: Strict file type checking and size limits for uploaded documents

## API Design
- **RESTful Endpoints**: Clean API structure with separate routes for certificate operations and verification
- **Error Handling**: Comprehensive error handling with proper HTTP status codes and user-friendly messages
- **Request Logging**: Detailed API request logging with performance metrics

# External Dependencies

## Database
- **Neon Database**: Serverless PostgreSQL database for production deployment
- **Drizzle Kit**: Database migration and schema management tools

## UI Components
- **Radix UI**: Headless component library providing accessible primitives for complex UI components
- **Lucide React**: Consistent icon library for user interface elements
- **React Hook Form**: Form state management with validation integration

## Development Tools
- **Replit Integration**: Specialized plugins for Replit development environment including error overlays and cartographer
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind CSS integration

## Utility Libraries
- **date-fns**: Date manipulation and formatting utilities
- **crypto-js**: Client-side cryptographic operations for certificate hashing
- **clsx + tailwind-merge**: Dynamic CSS class name management
- **nanoid**: Unique identifier generation for certificates and requests