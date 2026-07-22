# Rotaract Club of Rubaga - Digital Fellowship Attendance Management System

A production-ready, professional SaaS platform for managing fellowship attendance, members, events, and announcements for the Rotaract Club of Rubaga.

## Vision

Build a system that feels like **Microsoft 365**, **Notion**, **Stripe Dashboard**, or **GitHub** - professional, intuitive, and scalable.

## Tech Stack

### Frontend
- **React 19** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **React Router DOM** - Routing
- **Framer Motion** - Animations
- **React Hook Form** - Form management
- **Axios** - HTTP client
- **Lucide React** - Icons
- **TanStack Table** - Data tables
- **Recharts** - Charting

### Backend
- **Node.js** - Runtime
- **Express.js** - Framework
- **MySQL** - Database
- **JWT** - Authentication
- **bcrypt** - Password hashing
- **Zod** - Validation

## Project Structure

```
rotaract-attendance-system/
├── client/                    # Frontend (React + Vite)
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   ├── features/          # Feature modules
│   │   ├── layouts/           # Layout components
│   │   ├── pages/             # Page components
│   │   ├── services/          # API services
│   │   ├── hooks/             # Custom hooks
│   │   ├── contexts/          # Context API
│   │   ├── routes/            # Route definitions
│   │   ├── utils/             # Utilities
│   │   ├── assets/            # Static assets
│   │   ├── App.tsx            # Main app component
│   │   └── main.tsx           # Entry point
│   ├── package.json
│   └── vite.config.ts
│
├── server/                    # Backend (Node.js + Express)
│   ├── src/
│   │   ├── controllers/       # Route controllers
│   │   ├── routes/            # API routes
│   │   ├── middleware/        # Custom middleware
│   │   ├── models/            # Data models
│   │   ├── services/          # Business logic
│   │   ├── validators/        # Input validation
│   │   ├── database/          # Database config
│   │   └── app.ts             # Express app
│   ├── package.json
│   └── server.ts              # Entry point
│
├── docs/                      # Documentation
│   ├── API.md                 # API documentation
│   ├── DATABASE.md            # Database schema
│   └── SETUP.md               # Setup instructions
│
└── .env.example               # Environment variables template
```

## Features

### Member Features
- ✅ Login/Logout
- ✅ Attendance Status & History
- ✅ Upcoming Fellowships
- ✅ Announcements
- ✅ Events Calendar
- ✅ Birthday Recognition
- ✅ Profile Management

### Admin Features
- ✅ Manage Members
- ✅ Manage Attendance
- ✅ Manage Fellowships
- ✅ Manage Events
- ✅ Manage Announcements
- ✅ Reports & Export
- ✅ Role Management
- ✅ System Settings

### Visitor Features
- ✅ Register Attendance

## Branding

- **Primary Blue**: #005DAA
- **Dark Blue**: #17458F
- **Gold**: #F7A81B
- **Background**: #F8FAFC
- **Cards**: White
- **Typography**: Poppins (headings), Inter (body)

## Development Phases

1. **Phase 1** ✅ Architecture & Components (Current)
2. **Phase 2** - Login Page
3. **Phase 3** - Authentication
4. **Phase 4** - Member Dashboard
5. **Phase 5** - Admin Dashboard
6. **Phase 6** - Backend
7. **Phase 7** - Database
8. **Phase 8** - API Integration
9. **Phase 9** - Testing & Deployment

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- MySQL 8+

### Installation

```bash
# Clone repository
git clone https://github.com/Imma26-kayo/rotaract-attendance-system.git
cd rotaract-attendance-system

# Install frontend dependencies
cd client
npm install

# Install backend dependencies
cd ../server
npm install
```

### Development

```bash
# Frontend (from client/)
npm run dev

# Backend (from server/)
npm run dev
```

## Code Quality Standards

- ✅ Clean Architecture
- ✅ Reusable Components
- ✅ TypeScript
- ✅ Async/Await
- ✅ Error Handling
- ✅ Environment Variables
- ✅ Accessibility (WCAG)
- ✅ Responsive Design
- ✅ No Horizontal Scrolling

## Accessibility

- Semantic HTML
- Keyboard Navigation
- ARIA Labels
- High Contrast
- Focus Indicators
- Screen Reader Support

## License

Proprietary - Rotaract Club of Rubaga

---

**Status**: Phase 1 - Architecture & Components in progress
