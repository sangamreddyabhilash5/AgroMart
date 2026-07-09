# Agro Mart

Agro Mart is a modern farmer-to-buyer marketplace that helps local farmers sell fresh produce directly to consumers while reducing intermediaries and improving price transparency.

## Overview

The platform provides a seamless experience for both farmers and buyers with features such as product listing, order management, secure authentication, delivery coordination, and multilingual support. It is designed to support transparent trade and strengthen direct farm-to-consumer relationships.

## Key Features

### For Farmers
- Create and manage farm profiles
- List products with pricing and availability
- Manage inventory and orders
- Connect directly with buyers
- Use Aadhaar-based authentication options

### For Buyers
- Browse fresh produce from local farms
- Compare prices and seasonal availability
- Place orders directly with farmers
- Track order status and delivery options
- Discover farm sources with transparency

### Platform Highlights
- Responsive user interface for desktop and mobile
- Secure authentication and user management
- Delivery partner integration
- Multi-language support
- Modern dashboard experience

## Tech Stack

- Frontend: React, TypeScript, Tailwind CSS
- Routing: React Router
- State Management: Zustand, React Query
- UI Components: Radix UI, shadcn/ui
- Backend & Database: Supabase
- Build Tool: Vite

## Prerequisites

Make sure the following are installed on your machine:
- Node.js 18+
- npm or Bun

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd agro-mart
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

The application will be available at http://localhost:5173.

## Environment Variables

Create a .env file in the project root and add the following values:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Project Structure

```text
src/
  components/       # Reusable UI components
  pages/            # Page-level views and routes
  hooks/            # Custom React hooks
  store/            # Zustand state stores
  utils/            # Helper functions and constants
  data/             # Static and sample data
  integrations/     # Third-party service integrations
```

## Available Scripts

```bash
npm run dev       # Start the development server
npm run build     # Create a production build
npm run preview   # Preview the production build locally
npm run lint      # Run ESLint checks
```

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Commit your work
5. Open a pull request

## License

This project is licensed under the MIT License.

## Contact

For questions or support, please reach out through the project repository or maintainers.

