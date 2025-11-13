# ExecutiveAI Pro - Replit Project Documentation

## Overview

ExecutiveAI Pro (Nexus Intelligence) is a full-stack SaaS Business Management Platform designed to offer comprehensive business management tools. It features a robust form builder with custom branding, an executive dashboard for real-time analytics, and integrations with essential business services. The project aims to provide a premium user experience with a dark-themed UI and advanced features like biometric authentication and a Notion-style workspace.

## User Preferences

- I want iterative development.
- Ask before making major changes.
- I prefer detailed explanations.
- Do not make changes to the folder `Z`.
- Do not make changes to the file `Y`.

## System Architecture

The application is built with a modern full-stack architecture.

### UI/UX Decisions
The platform features a premium dark UI with glassmorphism design elements and Nexus Intelligence branding. It utilizes Radix UI, Shadcn/ui, and Tailwind CSS for a consistent and customizable user interface. The application is designed to be a Progressive Web App (PWA) with installable features and push notifications.

### Technical Implementations
- **Frontend:** React 18 with TypeScript, Vite 5.4, Zustand for state management, React Query (TanStack) for data fetching, and Wouter for routing.
- **Backend:** Express.js with TypeScript, running on Node.js 22.
- **Database:** A dual-database approach using local PostgreSQL (Replit-managed) for core app settings, user credentials, and integration configurations, and Supabase (remote) for forms, submissions, workspace data, products, and dashboard data. Drizzle ORM is used for database interactions.
- **Authentication:** Implemented with JWT, sessions, and Biometric (WebAuthn) for secure access.
- **Deployment:** Configured for VM mode on Replit to maintain in-memory job queues, background automation tasks, and persistent WebSocket connections.
- **Vite Configuration:** Host `0.0.0.0`, port `5000`, HMR enabled, and `allowedHosts: ['all']` for Replit proxy compatibility.
- **Express Configuration:** CORS enabled, rate limiting on auth endpoints, smart compression, Cloudflare-optimized cache control, and a 10MB body parser limit.
- **Background Jobs:** Utilizes a queue manager (BullMQ-style) for limit monitoring, automation management (e.g., form sync), and automatic alerting.

### Feature Specifications
- **Form Builder:** Drag-and-drop interface supporting scoring, custom logos, and design configurations.
- **Executive Dashboard:** Displays real-time metrics and analytics.
- **Workspace:** Notion-style editor with support for databases and Kanban boards.
- **File Management:** Upload capabilities with OCR integration via N8N.
- **PWA:** Installable application with push notifications.

## External Dependencies

- **PostgreSQL:** Local database provided by Replit.
- **Supabase:** Remote backend-as-a-service for various data storage (forms, workspace, products).
- **Pluggy:** Integration for banking services (200+ Brazilian banks).
- **Google Calendar:** Auto-sync integration.
- **Evolution API:** For WhatsApp integration and automatic labeling.
- **N8N:** Automation platform, used for OCR and other workflows.
- **Redis:** (Optional) For caching.
- **Sentry:** (Optional) For error monitoring.
- **Resend:** (Optional) For email services.
- **Cloudflare:** (Optional) For optimized caching and security.
- **Better Stack:** (Optional) For monitoring.