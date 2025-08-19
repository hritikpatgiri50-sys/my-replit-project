# AdVideoGen - AI-Powered Video Generation Platform

## Overview

AdVideoGen is a full-stack web application that transforms webinar/course posters into professional explainer and advertisement videos optimized for social media platforms (Facebook, Instagram, TikTok, LinkedIn, and YouTube). The application uses AI-powered OCR for text extraction, OpenAI for content summarization and script generation, and KIE AI for video production with customizable styles, ratios, and voice options.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The frontend is built using React with TypeScript, utilizing a modern component-based architecture:

- **UI Framework**: React with TypeScript for type safety and developer experience
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design system
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation for type-safe form management
- **Build Tool**: Vite for fast development and optimized production builds

The application follows a step-based workflow with components for each stage: upload, extraction, generation, and export. The UI is responsive and uses Radix UI primitives for accessibility.

### Backend Architecture
The backend is an Express.js server with TypeScript:

- **Runtime**: Node.js with ESM modules
- **Framework**: Express.js for REST API endpoints
- **File Handling**: Multer for multipart file uploads with disk storage
- **Development**: Vite integration for seamless full-stack development experience
- **Error Handling**: Centralized error middleware with proper HTTP status codes

The API follows RESTful conventions with endpoints organized around resources (projects, uploads, processing).

### Data Storage Solutions
The application uses PostgreSQL with Drizzle ORM:

- **Database**: PostgreSQL for relational data storage
- **ORM**: Drizzle ORM for type-safe database operations
- **Migrations**: Drizzle Kit for schema management and migrations
- **Schema Design**: Normalized schema with separate tables for projects, webinar details, uploaded files, extracted content, generated scripts, video configurations, and generated videos
- **Connection**: Neon Database serverless PostgreSQL for cloud deployment

### Database Schema Structure
- **Projects**: Core project entity with status tracking
- **Webinar Details**: Webinar-specific information and metadata
- **Uploaded Files**: File storage tracking with type categorization
- **Extracted Content**: OCR results and AI-generated summaries
- **Generated Scripts**: Multiple script variations with selection tracking
- **Video Config**: User preferences for video generation
- **Generated Videos**: Final video outputs with platform-specific variants

### AI Processing Pipeline
The application integrates multiple AI services:

- **OCR Processing**: Tesseract.js for client-side text extraction from uploaded posters
- **Content Analysis**: OpenAI GPT-4o for content summarization and script generation
- **Video Generation**: KIE AI API for video production with customizable parameters
- **Voice Synthesis**: Integrated voice generation for narration
- **Background Music**: Automatic music selection and integration

### File Management
Files are handled through a structured upload system:

- **Storage**: Local disk storage with organized directory structure
- **Types**: Support for posters (PDF/JPG/PNG), instructor photos, logos, and brand assets
- **Processing**: Automatic file type validation and size limits
- **Serving**: Static file serving through Express middleware

### Authentication and Security
Currently implements basic security measures:

- **File Validation**: MIME type and extension checking for uploads
- **Input Sanitization**: Zod schema validation for all API inputs
- **CORS**: Configured for cross-origin requests
- **Error Handling**: Sanitized error responses to prevent information leakage

## External Dependencies

### AI and Processing Services
- **OpenAI API**: For content summarization and script generation using GPT-4o model
- **KIE AI API**: Video generation service for creating final video outputs
- **Tesseract.js**: Client-side OCR processing for text extraction from images

### Database and Storage
- **Neon Database**: Serverless PostgreSQL hosting
- **Drizzle ORM**: Type-safe database operations and schema management

### Frontend Libraries
- **React Query (@tanstack/react-query)**: Server state management and caching
- **React Hook Form**: Form handling and validation
- **Zod**: Runtime type validation and schema definition
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **shadcn/ui**: Pre-built component library

### Backend Libraries
- **Express.js**: Web application framework
- **Multer**: File upload handling
- **Axios**: HTTP client for external API requests
- **connect-pg-simple**: PostgreSQL session store

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Static type checking
- **ESBuild**: JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind CSS integration