<<<<<<< HEAD
# HandyFix - Handyman Service Booking Platform

**A comprehensive digital platform connecting homeowners with verified, skilled local service professionals for home maintenance and emergency repairs.**

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Features](#features)
3. [System Architecture](#system-architecture)
4. [Technology Stack](#technology-stack)
5. [Installation & Setup](#installation--setup)
6. [Project Structure](#project-structure)
7. [Core Modules & Components](#core-modules--components)
8. [Data Models](#data-models)
9. [User Guide](#user-guide)
10. [Development Guide](#development-guide)
11. [API & Component Reference](#api--component-reference)
12. [Deployment](#deployment)
13. [Troubleshooting](#troubleshooting)
14. [Contributing Guidelines](#contributing-guidelines)
15. [Support & Resources](#support--resources)

---

## Project Overview

### About HandyFix

HandyFix is a modern, user-friendly service booking platform that revolutionizes how homeowners find and hire local service professionals. Whether you need an emergency electrical fix at 2 AM or routine plumbing maintenance, HandyFix connects you with verified, highly-rated professionals in your area.

**Project Name:** HandyFix - Handyman Service Booking  
**Version:** 0.1.0  
**Status:** Active Development  
**Target Users:** Homeowners (Customers) and Service Professionals (Providers)

### Business Objectives

- **For Customers:** Provide a seamless, trustworthy platform to find and book verified service providers quickly and conveniently
- **For Providers:** Create income opportunities and business growth tools for skilled service professionals
- **For Company:** Build a scalable marketplace with sustainable revenue through commission on completed services

### Key Problem Statements

1. **Time-consuming provider search:** Customers waste time searching for reliable service providers through multiple channels
2. **Trust & Verification:** Customers lack confidence in provider credentials and quality assurance
3. **Limited service accessibility:** Emergency services are hard to find during after-hours
4. **Provider business constraints:** Individual service professionals lack access to a dedicated customer base

---

## Features

### For Customers

#### Core Booking Features
- **Service Search & Discovery**
  - Browse 6+ service categories (Plumbing, Electrical, Carpentry, AC Repair, Painting, Cleaning)
  - Advanced filtering by service type, location, price range, and rating
  - Real-time provider availability status

- **Provider Selection & Comparison**
  - Detailed provider profiles with experience, ratings, reviews, and specialties
  - Verified badge system indicating background-checked professionals
  - Average pricing transparency
  - Provider location and distance calculation

- **Booking Management**
  - Simple one-click booking for regular services
  - Multiple time slot selection (immediate, today, tomorrow, custom date/time)
  - Service description and special requirements input
  - Real-time booking confirmation

#### Emergency Services
- **24/7 Emergency Support**
  - Dedicated emergency service categories with faster response times
  - Emergency-specific provider filtering (typically < 30 minutes response)
  - Priority dispatch system
  - 6 emergency service types: Plumbing, Electrical, AC, Lockout, Appliance, Security

- **Emergency Request Flow**
  - Quick emergency description entry
  - Location and contact number capture
  - Urgency level selection (Critical, High, Medium, Low)
  - Multiple provider contact options (call/WhatsApp)

#### Communication & Notifications
- **Notification System**
  - Real-time booking notifications
  - Payment status updates
  - Provider arrival notifications
  - Review & feedback requests
  - Service completion updates

- **In-App Messaging**
  - Direct messaging with service providers
  - Message history and chat timestamps
  - Real-time message delivery status

#### Payment & Transactions
- **Payment Options**
  - Cash on Delivery (COD) - currently supported
  - Online payment integration (Coming soon: UPI, Credit/Debit cards)
  - Transparent pricing with no hidden charges
  - Service charge breakdown

#### Rating & Reviews
- **Post-Service Feedback**
  - Star rating system (1-5 stars)
  - Detailed review submission
  - Photo upload support for service documentation
  - Review publication on provider profiles

### For Service Providers

#### Provider Account Management
- **Profile Management**
  - Comprehensive service provider profiles
  - Experience level specification
  - Specialties listing
  - Portfolio and certifications upload
  - Verification badges after approval

- **Availability & Calendar**
  - Flexible service scheduling
  - Time slot management
  - Auto-reject capability for fully booked slots
  - Service area customization

#### Booking & Order Management
- **Incoming Bookings**
  - Real-time booking notifications
  - Booking request acceptance/rejection
  - Customer information and service requirements
  - Direction to customer location (map integration - coming soon)

- **Service Tracking**
  - Service status management (Pending, In Progress, Completed, Cancelled)
  - Service documentation (before/after photos)
  - Service completion time logging
  - Notes and observations recording

#### Financial Management
- **Earnings & Commission**
  - Transparent earnings calculation
  - Commission structure (Service charge only after completion)
  - Payment history and statements
  - Withdrawal management (Coming soon)

#### Rating & Analytics
- **Performance Metrics**
  - Customer ratings and reviews
  - Average rating calculation
  - Completed services count
  - Response rate tracking
  - On-time completion rate

### Platform-Wide Features

#### Security & Trust
- **Verification System**
  - ID proof verification
  - Experience certificates validation
  - Background checks
  - Verified badge display
  - Trust score calculation

- **User Authentication**
  - Secure login/signup
  - Phone number verification (OTP - Coming soon)
  - Email verification
  - Password security standards

#### Analytics & Insights
- **User Dashboard**
  - Booking history
  - Service statistics
  - Spending insights (customers)
  - Earnings insights (providers)

#### Content & Information
- **Static Pages**
  - Home page with service showcase
  - About Us (Company story, mission, vision, values, team, milestones, statistics)
  - Contact Us (Support contact options, business hours, FAQs)
  - Terms of Service (Coming soon)
  - Privacy Policy (Coming soon)

---

## System Architecture

### Architectural Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend Layer (Next.js)                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Pages (Home, Services, Providers, Emergency, Contact)   │  │
│  │  Components (Layout, NotificationBell, RoleBasedLayout)  │  │
│  │  Context (UserContext - Global User State)               │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Services & Business Logic                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  • Service Management                                     │  │
│  │  • Provider Matching Algorithm                            │  │
│  │  • Booking Engine                                         │  │
│  │  • Notification Service                                   │  │
│  │  • Rating & Review System                                 │  │
│  │  • Emergency Dispatch System                              │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                     Data Layer (Future)                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Database: PostgreSQL / Neon (Recommended)               │  │
│  │  User Accounts & Authentication                          │  │
│  │  Service Catalog & Listings                              │  │
│  │  Bookings & Transactions                                 │  │
│  │  Ratings & Reviews                                       │  │
│  │  Provider Verification Data                              │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                 External Services (Coming Soon)                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  • Payment Gateway (Stripe, Razorpay)                    │  │
│  │  • SMS/OTP Service (Twilio, AWS SNS)                     │  │
│  │  • Maps & Location (Google Maps API)                     │  │
│  │  • Email Service (SendGrid, AWS SES)                     │  │
│  │  • Cloud Storage (AWS S3, Google Cloud Storage)          │  │
│  │  • Analytics (Google Analytics, Mixpanel)                │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### User Flows

#### Customer Booking Flow
```
1. Browse Services
   ↓
2. View Service Options & Providers
   ↓
3. Select Provider
   ↓
4. Choose Date/Time
   ↓
5. Enter Location & Requirements
   ↓
6. Review & Confirm Booking
   ↓
7. Receive Confirmation & Notifications
   ↓
8. Provider Arrives & Completes Service
   ↓
9. Rate Provider & Leave Review
```

#### Emergency Services Flow
```
1. Click Emergency Services
   ↓
2. Select Emergency Type
   ↓
3. Describe Emergency
   ↓
4. Enter Location & Contact Info
   ↓
5. Select Urgency Level
   ↓
6. View Available Emergency Providers
   ↓
7. Choose Provider (Call or Request Service)
   ↓
8. Provider Dispatched
   ↓
9. Provider Arrives (Target: < 30 minutes)
   ↓
10. Service Completion & Payment
```

#### Provider Onboarding Flow
```
1. Register as Service Provider
   ↓
2. Submit ID & Verification Documents
   ↓
3. Enter Professional Details & Experience
   ↓
4. Specify Service Categories & Specialties
   ↓
5. Set Service Area & Base Pricing
   ↓
6. Background Check & Verification (Manual)
   ↓
7. Approval & Verified Badge Assignment
   ↓
8. Profile Goes Live
   ↓
9. Start Receiving Booking Requests
```

---

## Technology Stack

### Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | ^18 | UI library for building interactive components |
| **Next.js** | 14 | React framework for SSR, routing, and optimizations |
| **CSS-in-JS** | Inline styles | Component-scoped styling approach |
| **JavaScript ES6+** | Latest | Programming language with modern features |

### Development Tools

| Tool | Version | Purpose |
|------|---------|---------|
| **TypeScript** | ^5 | Static type checking (available, not enforced) |
| **ESLint** | ^8 | Code quality and consistency |
| **Next.js Lint Config** | 14 | Linting configuration for Next.js |
| **Node.js** | LTS | JavaScript runtime |
| **npm** | Latest | Package manager |

### Build & Runtime

- **Build Tool:** Next.js built-in (Webpack)
- **Development Server:** Next.js dev server (`npm run dev`)
- **Production Build:** Next.js static/hybrid export (`npm run build`)
- **Hosting:** Netlify, Vercel (recommended)

### Future Technology Integrations

- **Database:** PostgreSQL via Neon (MCP Integration)
- **Authentication:** Supabase or custom auth
- **Payment Processing:** Stripe, Razorpay
- **Maps & Location:** Google Maps API
- **Cloud Storage:** AWS S3 or Google Cloud Storage
- **Email Service:** SendGrid, AWS SES
- **SMS/OTP:** Twilio, AWS SNS

---

## Installation & Setup

### Prerequisites

- **Node.js** (v16 or higher recommended)
- **npm** (v8 or higher) or **yarn**
- **Git** (for version control)
- Modern browser (Chrome, Firefox, Safari, Edge)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/handyfix.git
cd handyfix
```

### Step 2: Install Dependencies

```bash
npm install
```

This will install all required packages listed in `package.json`:
- `react@^18`
- `react-dom@^18`
- `next@14`
- Development dependencies (TypeScript, ESLint, etc.)

### Step 3: Set Up Environment Variables

Create a `.env.local` file in the project root:

```bash
# Development Environment Variables
NEXT_PUBLIC_APP_NAME=HandyFix
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Coming Soon - Add these when implementing backend
# NEXT_PUBLIC_API_URL=http://localhost:5000
# NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_key_here
# NEXT_PUBLIC_STRIPE_PUBLIC_KEY=your_key_here
```

**Note:** Environment variables prefixed with `NEXT_PUBLIC_` are exposed to the browser. Never expose sensitive keys.

### Step 4: Start Development Server

```bash
npm run dev
```

The application will start at `http://localhost:3000`

**Watch for errors:** Check the terminal output for any compilation errors or missing dependencies.

### Step 5: Build for Production

```bash
npm run build
npm start
```

This creates an optimized production build.

### Step 6: Run Linting

```bash
npm run lint
```

Check code quality and fix issues:

```bash
npm run lint -- --fix
```

---

## Project Structure

```
handyfix/
├── components/
│   ├── Layout.js                 # Main layout wrapper with header/footer
│   ├── NotificationBell.js        # Notification dropdown component
│   └── RoleBasedLayout.js         # Layout with role-based access control
│
├── context/
│   └── UserContext.js             # Global user state management
│
├── pages/
│   ├── _app.js                    # Next.js app wrapper
│   ├── index.js                   # Home/Landing page
│   ├── about.js                   # About Us page
│   ├── contact.js                 # Contact & Support page
│   ├── emergency.js               # Emergency Services page
│   ├── providers.js               # Provider Directory page
│   ├── messages.js                # Messaging/Chat page
│   ├── notifications.js           # Notifications page
│   └── test-notifications.js      # Notification testing utility
│
├── styles/
│   └── globals.css                # Global styles, animations, utilities
│
├── lib/
│   └── [utility files]            # Shared utilities and helpers
│
├── public/
│   └── [static assets]            # Images, icons, favicon
│
├── package.json                   # Dependencies and scripts
├── package-lock.json              # Locked dependency versions
├── next.config.js                 # Next.js configuration (if exists)
├── jsconfig.json                  # JavaScript path aliases
└── README.md                       # This file
```

### Key Directories Explained

#### `/components`
Reusable React components shared across pages:
- **Layout.js**: Main wrapper providing header, navigation, and footer
- **NotificationBell.js**: Notification dropdown with badge and list
- **RoleBasedLayout.js**: Conditional layout based on user role (customer/provider)

#### `/pages`
Next.js pages (each becomes a route):
- Root (`/`) - Home page with service showcase
- `/about` - Company information and team
- `/contact` - Support and FAQ
- `/emergency` - Emergency services booking
- `/providers` - Browse all service providers
- `/messages` - Chat with providers/customers
- `/notifications` - Notification center

#### `/context`
Global state management using React Context API:
- **UserContext.js**: User authentication state, role, preferences

#### `/styles`
Global CSS:
- **globals.css**: Base styles, variables, animations, utility classes

#### `/lib`
Utility functions and helpers:
- Future: API calls, formatters, validators, constants

---

## Core Modules & Components

### 1. Home Page (`pages/index.js`)

**Purpose:** Landing page and primary user entry point

**Key Features:**
- Hero section with animated background particles
- Service category showcase (6 main services)
- Service search and filtering
- Customer testimonials carousel (auto-rotating)
- Call-to-action buttons
- Scroll-triggered animations

**Key Functions:**
- `setSearchQuery()` - Track user's search input
- `setSelectedService()` - Track selected service filter
- `handleServiceSelect()` - Navigate to provider listing

**Data Models:**
```javascript
Services: [
  {
    id: number,
    name: string,
    icon: emoji,
    desc: string,
    color: hex,
    providers: number,
    avgPrice: string,
    urgentAvailable: boolean
  }
]

Testimonials: [
  {
    id: number,
    name: string,
    role: string,
    message: string,
    rating: number,
    image: emoji
  }
]
```

### 2. Provider Directory (`pages/providers.js`)

**Purpose:** Browse and filter service providers

**Key Features:**
- Provider search and filtering
- Sort by rating, price, experience
- Provider profiles with ratings and reviews
- Availability status
- Quick contact options

**Filtering Options:**
- By service type (Plumbing, Electrical, Carpentry, etc.)
- By city/location
- By availability
- Sort: Rating, Price, Experience, Reviews

**Data Models:**
```javascript
Provider: {
  id: number,
  name: string,
  service: string,
  city: string,
  rating: number,
  reviews: number,
  experience: number,
  basePrice: number,
  available: boolean,
  image: emoji,
  specialties: [string]
}
```

### 3. Emergency Services (`pages/emergency.js`)

**Purpose:** 24/7 emergency service booking with priority dispatch

**Key Features:**
- 6 emergency service categories
- Emergency provider availability display
- Quick service request form
- Real-time provider dispatch simulation
- Emergency preparedness tips
- Life-threatening emergency disclaimer

**Emergency Services:**
1. Plumbing Emergency (Response: 15-30 min)
2. Electrical Emergency (Response: 10-25 min)
3. AC Emergency (Response: 20-40 min)
4. Lockout Service (Response: 15-30 min)
5. Appliance Emergency (Response: 30-60 min)
6. Security Emergency (Response: 10-20 min)

**Data Models:**
```javascript
EmergencyService: {
  id: number,
  name: string,
  icon: emoji,
  description: string,
  color: hex,
  responseTime: string,
  available: boolean,
  providers: number
}

EmergencyRequest: {
  serviceType: string,
  description: string,
  location: string,
  contactNumber: string,
  urgencyLevel: enum('critical', 'high', 'medium', 'low'),
  timestamp: datetime
}
```

### 4. About Us (`pages/about.js`)

**Purpose:** Communicate company values, story, and team

**Sections:**
- Hero section with company tagline
- Mission & Vision statements
- Company story and background
- Core values (6 values with icons)
- Team member profiles
- Company milestones timeline
- Key statistics
- Call-to-action buttons

**Data Models:**
```javascript
TeamMember: {
  name: string,
  role: string,
  image: emoji,
  description: string
}

Milestone: {
  year: string,
  title: string,
  description: string
}
```

### 5. Contact Us (`pages/contact.js`)

**Purpose:** Support, inquiry, and feedback

**Sections:**
- Hero section
- Contact information (address, phone, email, hours)
- Contact form (with user type selection)
- FAQs (6 common questions)
- Emergency contact section
- Social media links

**Form Validation:**
- Name (required)
- Email (required, must be valid)
- Phone (required)
- Subject (required, dropdown select)
- Message (required, min 10 chars)
- User type (customer/provider)

**Data Models:**
```javascript
ContactForm: {
  name: string,
  email: string,
  phone: string,
  subject: enum,
  message: string,
  userType: enum('customer', 'provider'),
  timestamp: datetime
}

FAQ: {
  question: string,
  answer: string
}
```

### 6. Layout Component (`components/Layout.js`)

**Purpose:** Consistent header/footer across all pages

**Key Features:**
- Responsive navigation bar
- Logo/brand link
- Navigation menu (Home, Services, Providers, About, Contact)
- Notification bell with badge
- Emergency button
- Login/Sign Up buttons
- Mobile menu toggle
- Role-based display (customer/provider)

**Navigation Menu:**
- Home (`/`)
- Services (service listing)
- Find Providers (`/providers`)
- About (`/about`)
- Contact (`/contact`)

**Data Models:**
```javascript
NavigationItem: {
  label: string,
  href: string,
  icon?: emoji,
  requiresAuth?: boolean,
  visibleFor?: enum('all', 'customer', 'provider')
}
```

### 7. User Context (`context/UserContext.js`)

**Purpose:** Global user state management

**Manages:**
- User authentication status
- User role (customer/provider)
- User profile data
- Login/logout functions
- User preferences

**State Structure:**
```javascript
UserContextState: {
  user: {
    id: string,
    name: string,
    email: string,
    phone: string,
    role: enum('customer', 'provider'),
    avatar?: string,
    verified: boolean
  },
  isAuthenticated: boolean,
  isCustomer: boolean,
  isProvider: boolean,
  login: (credentials) => Promise,
  logout: () => void,
  updateProfile: (data) => Promise
}
```

### 8. Notification System

**Component:** `components/NotificationBell.js`

**Features:**
- Dropdown notification list
- Unread notification count badge
- Mark as read functionality
- Different notification types (booking, payment, review, message)
- Real-time updates (simulated)

**Notification Types:**
```javascript
Notification: {
  id: number,
  type: enum('booking', 'payment', 'review', 'message'),
  title: string,
  message: string,
  time: string,
  read: boolean,
  avatar: emoji,
  actionUrl?: string
}
```

---

## Data Models

### User Models

#### Customer User
```javascript
Customer {
  id: UUID,
  name: string,
  email: string,
  phone: string,
  avatar: URL,
  address: string,
  city: string,
  state: string,
  zipcode: string,
  totalBookings: number,
  averageRating: number,
  verified: boolean,
  createdAt: datetime,
  updatedAt: datetime
}
```

#### Service Provider
```javascript
ServiceProvider {
  id: UUID,
  name: string,
  email: string,
  phone: string,
  avatar: URL,
  serviceType: enum,
  city: string,
  basePrice: number,
  experience: number, // years
  specialties: [string],
  rating: number, // 0-5
  totalReviews: number,
  completedServices: number,
  verified: boolean,
  verificationDetails: {
    idProof: URL,
    certificates: [URL],
    backgroundCheck: boolean,
    verificationDate: datetime
  },
  availability: {
    operatingHours: {day: [startTime, endTime]},
    serviceAreas: [string],
    maxBookingsPerDay: number
  },
  createdAt: datetime,
  updatedAt: datetime
}
```

### Service Models

#### Service
```javascript
Service {
  id: UUID,
  name: string,
  category: string,
  icon: emoji,
  description: string,
  averagePrice: number,
  basePrice: number,
  estimatedDuration: number, // minutes
  isEmergency: boolean,
  providers: [ProviderID],
  totalProviders: number,
  popularity: number, // booking count
  createdAt: datetime
}
```

#### Booking
```javascript
Booking {
  id: UUID,
  bookingId: string, // human-readable ID
  customerId: UUID,
  providerId: UUID,
  serviceId: UUID,
  serviceType: string,
  status: enum('pending', 'accepted', 'in-progress', 'completed', 'cancelled'),
  location: string,
  scheduledDate: date,
  scheduledTime: time,
  serviceDescription: string,
  specialRequirements: string,
  estimatedCost: number,
  actualCost: number,
  paymentMethod: enum('cod', 'online'),
  paymentStatus: enum('pending', 'completed', 'failed'),
  notes: string,
  cancellationReason?: string,
  createdAt: datetime,
  updatedAt: datetime,
  completedAt?: datetime
}
```

### Transaction & Payment Models

#### Payment
```javascript
Payment {
  id: UUID,
  bookingId: UUID,
  customerId: UUID,
  providerId: UUID,
  amount: number,
  currency: string, // INR
  paymentMethod: enum('cod', 'upi', 'card', 'wallet'),
  paymentGateway: enum('stripe', 'razorpay'),
  transactionId: string,
  status: enum('pending', 'success', 'failed'),
  receipt: URL,
  createdAt: datetime,
  updatedAt: datetime
}
```

### Review & Rating Models

#### Review
```javascript
Review {
  id: UUID,
  bookingId: UUID,
  reviewerId: UUID,
  revieweeId: UUID,
  rating: number, // 1-5
  title: string,
  message: string,
  photos: [URL],
  helpfulCount: number,
  status: enum('pending', 'published', 'flagged'),
  createdAt: datetime,
  updatedAt: datetime
}
```

---

## User Guide

### For Customers

#### Booking a Service

1. **Navigate to Services**
   - Click "Services" in navigation or search from home page
   - Browse available service categories

2. **View & Filter Providers**
   - Click on desired service type
   - Filter by price, rating, location, availability
   - Sort by rating or price

3. **Select Provider**
   - View provider profile details
   - Check ratings and reviews
   - Verify "Verified" badge
   - Click "Book Now"

4. **Fill Service Details**
   - Enter your location
   - Select date and time (or "ASAP")
   - Describe service requirements
   - Add special instructions if needed

5. **Confirm Booking**
   - Review service summary
   - Confirm cost
   - Choose payment method (COD available)
   - Click "Confirm Booking"

6. **Track Service**
   - Receive booking confirmation
   - Monitor notification updates
   - Provider will contact for arrival time
   - Service completion and payment

#### Using Emergency Services

1. **Access Emergency Services**
   - Click "Emergency" in navigation or "🚨 Emergency" button
   - Read safety disclaimer

2. **Select Emergency Type**
   - Choose from 6 emergency categories
   - View response time and provider availability
   - Click on emergency type

3. **Provide Details**
   - Describe the emergency
   - Enter your exact location
   - Provide contact number
   - Select urgency level (Critical/High/Medium/Low)

4. **Choose Provider**
   - View available emergency providers
   - Check response times (target < 30 min)
   - Call provider directly OR request service
   - Payment: Service charge + actual repair cost

#### Messaging & Notifications

1. **Enable Notifications**
   - Opt-in to notification badges
   - Check notification bell icon
   - Mark messages as read

2. **Chat with Provider**
   - Access "Messages" section
   - View conversation history
   - Receive real-time updates

3. **Leave Reviews**
   - After service completion
   - Rate provider (1-5 stars)
   - Write detailed review
   - Upload service photos (optional)
   - Reviews help community and provider growth

#### Manage Account

- **Update Profile**
  - Edit address and contact info
  - Change payment method
  - Update communication preferences

- **View Booking History**
  - All past and current bookings
  - Booking status tracking
  - Invoice and receipt download
  - Reorder frequent services

### For Service Providers

#### Getting Started

1. **Register Account**
   - Click "Become a Provider"
   - Fill registration form:
     - Personal details (Name, Email, Phone)
     - Service category and specialties
     - Years of experience
     - Service area (cities/regions)
     - Base pricing

2. **Submit Verification**
   - Upload government ID
   - Upload experience certificates
   - Provide background check consent
   - Verification typically takes 24-48 hours

3. **Complete Profile**
   - Add professional photo
   - Write service description
   - List specialties (max 5)
   - Set service hours and availability
   - Define service area radius

#### Manage Bookings

1. **Receive Requests**
   - Real-time notification for new bookings
   - View customer details and service requirements
   - Accept or decline booking
   - No penalties for declining (you can set max bookings)

2. **Service Delivery**
   - Customer location directions
   - Real-time communication with customer
   - Upload before/after photos
   - Log service duration
   - Note any additional issues found

3. **Complete Service**
   - Mark as complete
   - Customer pays (COD)
   - Confirm payment received
   - Service closed

#### Earnings & Analytics

- **View Dashboard**
  - Weekly/monthly earnings
  - Completed services count
  - Cancellation rate
  - Average response time

- **Financial Tracking**
  - Commission structure: Only on completion
  - Service charge breakdown
  - Earnings history
  - Schedule withdrawals

- **Performance Metrics**
  - Rating (average of all reviews)
  - On-time completion rate
  - Customer response rate
  - Service quality score

---

## Development Guide

### Code Conventions

#### Component Structure

```javascript
// 1. Imports
import React, { useState, useEffect } from 'react'
import Layout from '../components/Layout'

// 2. Component Definition
export default function ComponentName() {
  // 3. State & Hooks
  const [state, setState] = useState(initialValue)
  
  // 4. Effects
  useEffect(() => {
    // Effect logic
  }, [dependencies])
  
  // 5. Helper Functions
  const handleAction = () => {
    // Logic
  }
  
  // 6. Render
  return (
    <Layout>
      {/* JSX Content */}
    </Layout>
  )
}

// 7. Inline Styles (at bottom)
const containerStyle = {
  /* styles */
}
```

#### Styling Approach

**Use Global Classes (preferred):**
```javascript
<div className="card">Content</div>

<button className="btn btn-primary">Click Me</button>

<input className="form-input" />
```

**Inline Styles (component-specific):**
```javascript
const customStyle = {
  backgroundColor: '#007bff',
  padding: '16px',
  borderRadius: '8px',
  boxShadow: '0 4px 12px rgba(0,123,255,0.2)',
  transition: 'all 0.3s ease'
}

<div style={customStyle}>Styled div</div>
```

**Never use:**
- Style attribute with inline CSS (move to classes)
- !important flags (indicates specificity issues)
- Hardcoded hex colors without variables

#### Naming Conventions

```javascript
// Variables & Functions: camelCase
const userName = "John"
const handleSubmit = () => {}
const getUserData = () => {}

// Components: PascalCase
export default function UserProfile() {}
function ServiceCard() {}
const EmergencyBanner = () => {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRIES = 3
const API_TIMEOUT = 5000

// CSS Classes: kebab-case
className="user-profile-card"
className="emergency-notice"
className="service-category-grid"
```

#### State Management

```javascript
// ✅ Good: Clear state names
const [bookings, setBookings] = useState([])
const [isLoading, setIsLoading] = useState(false)
const [selectedProvider, setSelectedProvider] = useState(null)

// ❌ Avoid: Unclear state names
const [data, setData] = useState([])
const [loading, setLoading] = useState(false)
const [x, setX] = useState(null)
```

### Git Workflow

#### Commit Message Format

```
[type]: [scope] - [subject]

[optional body]

[optional footer]
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation change
- `style:` - Code style (no logic change)
- `refactor:` - Code refactoring
- `perf:` - Performance improvement
- `test:` - Test changes
- `chore:` - Build/dependency updates

**Examples:**
```
feat: Add emergency service booking
fix: Correct notification badge count calculation
docs: Update provider onboarding guide
refactor: Simplify provider filtering logic
```

### Adding a New Page

1. **Create page file** in `pages/` directory
2. **Use Layout wrapper:**
   ```javascript
   import Layout from '../components/Layout'
   
   export default function NewPage() {
     return (
       <Layout title="Page Title - HandyFix">
         {/* Page content */}
       </Layout>
     )
   }
   ```
3. **Route automatically created** by Next.js (e.g., `pages/mypage.js` → `/mypage`)
4. **Add navigation link** in `components/Layout.js`
5. **Test routing** with dev server

### Adding a New Component

1. **Create file** in `components/` directory
2. **Export default function:**
   ```javascript
   export default function ComponentName({ prop1, prop2 }) {
     return (
       <div className="component-container">
         {/* Content */}
       </div>
     )
   }
   ```
3. **Add PropTypes** (recommended):
   ```javascript
   import PropTypes from 'prop-types'
   
   ComponentName.propTypes = {
     prop1: PropTypes.string.isRequired,
     prop2: PropTypes.number
   }
   ```
4. **Import and use** in pages/other components

### Working with Global Styles

**File:** `styles/globals.css`

**Adding utility class:**
```css
.service-card-hover {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.service-card-hover:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}
```

**Using in component:**
```javascript
<div className="card service-card-hover">
  {/* Service card content */}
</div>
```

### Performance Optimization

1. **Image Optimization:**
   - Use Next.js Image component (coming soon)
   - Optimize emoji usage
   - Lazy load images

2. **Code Splitting:**
   - Dynamic imports for heavy components
   - Route-based code splitting (automatic in Next.js)

3. **State Management:**
   - Lift state only when needed
   - Use useCallback for memoization
   - Avoid unnecessary re-renders

### Testing

**Manual Testing Checklist:**
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Cross-browser compatibility
- [ ] Form validation and error handling
- [ ] Navigation and routing
- [ ] Notification system
- [ ] Performance (no console errors)

**Browser DevTools:**
- Check Console for errors
- Use Network tab to monitor API calls
- Test responsive design with Device Emulation
- Performance profiling with Lighthouse

---

## API & Component Reference

### Global Styling Classes

**Button Classes:**
- `.btn` - Base button style
- `.btn-primary` - Primary blue action button
- `.btn-secondary` - Secondary gray button
- `.btn-success` - Success green button
- `.btn-danger` - Danger red button
- `.btn-warning` - Warning yellow button
- `.btn-outline` - Outline style button
- `.btn-glass` - Glass morphism effect

**Card & Container:**
- `.card` - Elevated card with shadow
- `.card-premium` - Premium card with gradient
- `.container` - Max-width centered container
- `.glass` - Glass morphism container

**Grid System:**
- `.grid` - Base grid container
- `.grid-2` - 2-column responsive grid
- `.grid-3` - 3-column responsive grid
- `.grid-4` - 4-column responsive grid

**Typography:**
- `.text-center` - Center align text
- `.text-primary` - Primary blue color
- `.text-secondary` - Secondary gray color
- `.text-success` - Success green
- `.text-danger` - Danger red
- `.text-gradient` - Gradient text effect

**Spacing Utilities:**
- `.mb-4` / `.mt-4` - Margin bottom/top 32px
- `.mb-8` / `.mt-8` - Margin bottom/top 64px
- `.py-4` / `.px-4` - Padding y/x 32px
- `.py-8` / `.px-8` - Padding y/x 64px

**Shadow & Effects:**
- `.shadow-soft` - Subtle shadow
- `.shadow-medium` - Medium shadow
- `.shadow-hard` - Strong shadow
- `.shadow-glow` - Blue glow effect
- `.hover-lift` - Lift on hover
- `.hover-glow` - Glow on hover

**Form Elements:**
- `.form-group` - Form field container
- `.form-label` - Form label styling
- `.form-input` - Input/textarea styling

**Animations (CSS-based):**
- `fadeInUp` - Fade in from bottom
- `fadeInLeft` - Fade in from left
- `fadeInRight` - Fade in from right
- `pulse` - Pulse/breathing effect
- `slideIn` - Slide in from top
- `bounce` - Bounce animation
- `shimmer` - Shimmer/loading animation

### Context API Reference

#### UserContext

**Available Methods:**

```javascript
import { useUser } from '../context/UserContext'

// In component:
const { 
  user,           // Current user object or null
  isAuthenticated, // Boolean: is user logged in?
  isCustomer,     // Boolean: is user a customer?
  isProvider,     // Boolean: is user a provider?
  login,          // Function: login(email, password) -> Promise
  logout,         // Function: logout() -> void
  updateProfile   // Function: updateProfile(data) -> Promise
} = useUser()
```

**Usage Example:**

```javascript
export default function ProtectedPage() {
  const { user, isAuthenticated, logout } = useUser()
  
  if (!isAuthenticated) {
    return <div>Please login first</div>
  }
  
  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <button onClick={logout}>Logout</button>
    </div>
  )
}
```

### Component Props Reference

#### Layout Component

```javascript
<Layout 
  title="Page Title"  // Optional: browser tab title (default: "Handyman Service Booking")
  children            // Page content
>
  {/* Page content here */}
</Layout>
```

#### RoleBasedLayout Component

```javascript
<RoleBasedLayout 
  requiredRole="provider"  // 'customer' | 'provider' | 'both'
  fallbackComponent={<AccessDenied />}
>
  {/* Protected content */}
</RoleBasedLayout>
```

---

## Deployment

### Deployment Options

#### Option 1: Vercel (Recommended for Next.js)

1. **Connect Repository**
   - Visit https://vercel.com
   - Click "New Project"
   - Import GitHub repository
   - Select `handyfix` repository

2. **Configure Build Settings**
   - Framework: Next.js
   - Build Command: `npm run build`
   - Output Directory: `.next`

3. **Set Environment Variables**
   - Add production environment variables
   - Same variables as `.env.local`

4. **Deploy**
   - Click "Deploy"
   - Automatic deployment on git push

#### Option 2: Netlify

1. **Connect Repository**
   - Visit https://app.netlify.com
   - Click "New site from Git"
   - Connect GitHub account
   - Select `handyfix` repository

2. **Build Settings**
   - Build command: `npm run build`
   - Publish directory: `.next/out` or `dist`

3. **Environment Variables**
   - Set in Netlify UI
   - Or in `netlify.toml` file

4. **Deploy**
   - Automatic deployment on push

#### Option 3: Traditional VPS (DigitalOcean, AWS EC2, etc.)

1. **Server Setup**
   ```bash
   # SSH into server
   ssh root@your_server_ip
   
   # Install Node.js
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   
   # Install PM2 (process manager)
   npm install -g pm2
   ```

2. **Deploy Application**
   ```bash
   # Clone repository
   git clone https://github.com/yourusername/handyfix.git
   cd handyfix
   
   # Install dependencies
   npm install
   
   # Build
   npm run build
   
   # Start with PM2
   pm2 start npm --name "handyfix" -- start
   pm2 save
   ```

3. **Setup Nginx Reverse Proxy**
   ```nginx
   server {
       listen 80;
       server_name yourdomain.com;
       
       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

4. **Setup SSL Certificate (Let's Encrypt)**
   ```bash
   sudo apt-get install certbot python3-certbot-nginx
   sudo certbot certonly --nginx -d yourdomain.com
   ```

### Pre-Deployment Checklist

- [ ] All code is committed and pushed
- [ ] No console errors in local testing
- [ ] Environment variables are configured
- [ ] Build completes successfully: `npm run build`
- [ ] No linting errors: `npm run lint`
- [ ] All links and navigation work
- [ ] Forms validate correctly
- [ ] Responsive design tested on mobile
- [ ] Performance acceptable (Lighthouse score > 80)
- [ ] SEO meta tags present (title, description)

### Post-Deployment Verification

1. **Verify Deployment**
   - Visit deployed URL
   - Check browser console for errors
   - Verify all pages load

2. **Test Core Features**
   - Service browsing
   - Provider search
   - Booking flow
   - Emergency services
   - Notifications
   - Responsive design

3. **Monitor Performance**
   - Check Lighthouse score
   - Monitor Core Web Vitals
   - Set up error logging (Sentry coming soon)

4. **Set Up Analytics** (Coming Soon)
   - Google Analytics
   - User behavior tracking
   - Conversion funnel monitoring

---

## Troubleshooting

### Common Issues & Solutions

#### 1. **Dev Server Won't Start**

**Error:** `Port 3000 is already in use`

**Solution:**
```bash
# Option 1: Use different port
npm run dev -- -p 3001

# Option 2: Kill process on port 3000
# macOS/Linux:
lsof -ti:3000 | xargs kill -9

# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

#### 2. **Module Not Found Errors**

**Error:** `Cannot find module 'xxx'`

**Solution:**
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Or specific package
npm install missing-package-name
```

#### 3. **Build Fails**

**Error:** `next build` fails with errors

**Solution:**
```bash
# Clear Next.js cache
rm -rf .next

# Rebuild
npm run build

# Check for TypeScript errors (if using TS)
npx tsc --noEmit
```

#### 4. **Styling Not Applied**

**Problem:** CSS classes not working

**Solution:**
- Ensure `globals.css` is imported in `pages/_app.js`
- Check class name spelling (case-sensitive)
- Verify CSS is in global scope or component-scoped
- Clear browser cache and hard refresh (Ctrl+Shift+R)

#### 5. **Animations Not Working**

**Problem:** CSS animations not running

**Possible Causes:**
- Browser has "Reduce Motion" enabled (check OS settings)
- CSS not loaded (check Network tab)
- Animation duration too short

**Solution:**
```javascript
// Check if animations are respected
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

if (!prefersReducedMotion) {
  // Apply animations
}
```

#### 6. **Context API Not Providing Data**

**Problem:** `useUser()` returns undefined

**Solution:**
- Ensure `UserContext` is properly initialized in `_app.js`
- Component must be child of context provider
- Check if `useUser()` is imported from correct path
- Verify context is exported as default

#### 7. **Images/Emojis Not Displaying**

**Problem:** Emoji icons showing as squares

**Solution:**
- Ensure browser supports emoji (most modern browsers do)
- Check font-family includes emoji support
- Use `Noto Color Emoji` font as fallback
- Verify UTF-8 encoding on HTML

#### 8. **Mobile Layout Issues**

**Problem:** Mobile view looks broken

**Solution:**
- Check viewport meta tag in `<Head>`:
  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  ```
- Test with browser DevTools (F12)
- Check media queries in `globals.css`
- Ensure parent containers have proper padding

### Debug Mode

**Enable Verbose Logging:**
```javascript
// In development, add to top of page:
if (process.env.NODE_ENV === 'development') {
  console.log('Debug Mode: ON')
  console.log('Current User:', useUser())
}
```

**Browser DevTools Tips:**
- Use `console.log()` for debugging
- Use DevTools React extension
- Check Network tab for failed requests
- Use Performance tab for optimization
- Use Lighthouse for audits

### Performance Troubleshooting

**Page Loads Slowly:**
1. Check Network tab (which requests are slow?)
2. Use Lighthouse audit
3. Disable browser extensions
4. Clear cache and hard reload
5. Check for heavy images/scripts

**High Memory Usage:**
1. Check for memory leaks in useEffect
2. Add cleanup function: `return () => { cleanup }`
3. Avoid large state objects
4. Use useCallback for expensive functions

---

## Contributing Guidelines

### How to Contribute

1. **Fork Repository**
   ```bash
   git clone https://github.com/yourusername/handyfix.git
   cd handyfix
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**
   - Follow code conventions (see Development Guide)
   - Write clean, readable code
   - Add comments for complex logic
   - Test thoroughly

4. **Commit Changes**
   ```bash
   git commit -m "feat: Brief description of changes"
   ```

5. **Push and Create Pull Request**
   ```bash
   git push origin feature/your-feature-name
   ```
   - Create PR with clear description
   - Reference any related issues

### Code Review Checklist

Before submitting PR, ensure:
- [ ] Code follows project conventions
- [ ] No console errors or warnings
- [ ] All features tested
- [ ] CSS classes used instead of inline styles (where possible)
- [ ] No hardcoded values (use variables)
- [ ] Comments added for complex logic
- [ ] Mobile-responsive tested
- [ ] No breaking changes to existing features
- [ ] Commit messages are clear

### Reporting Issues

**Bug Report Template:**
```markdown
## Bug Description
Clear description of what's broken

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- Browser: Chrome 120
- OS: macOS 14
- Node version: 18.0
```

**Feature Request Template:**
```markdown
## Feature Description
What should be added

## Problem Statement
Why is this needed

## Proposed Solution
How should it work

## Additional Context
Any relevant information
```

---

## Support & Resources

### Documentation

- **Official Next.js Docs:** https://nextjs.org/docs
- **React Documentation:** https://react.dev
- **CSS Reference:** https://developer.mozilla.org/en-US/docs/Web/CSS
- **JavaScript Guide:** https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide

### Getting Help

1. **Check Existing Issues**
   - GitHub Issues section
   - Stack Overflow
   - GitHub Discussions

2. **Ask Questions**
   - Create Discussion post
   - Join community chat (Discord)
   - Email support team

3. **Report Bugs**
   - GitHub Issues with clear reproduction steps
   - Include error messages and console logs
   - Specify environment details

### Community

- **GitHub Discussions:** Discussion board for questions
- **Discord Community:** Real-time chat with developers
- **Email:** support@handyfix.com
- **Twitter:** @HandyFixApp

### Learning Resources

**Next.js Learning:**
- Next.js Tutorials: https://nextjs.org/learn
- Next.js Examples: https://github.com/vercel/next.js/tree/canary/examples

**React Learning:**
- React Official Tutorial: https://react.dev/learn
- React Patterns: https://reactpatterns.com

**CSS & Styling:**
- CSS Tricks: https://css-tricks.com
- MDN Web Docs: https://developer.mozilla.org

### Company Contact

- **Website:** https://handyfix.com
- **Email:** support@handyfix.com
- **Phone:** +91 12345 67890
- **Address:** 123 Business Park, Andheri East, Mumbai 400069

---

## Project Statistics

### Current State (v0.1.0)
- **Total Pages:** 9
- **Reusable Components:** 3
- **Global CSS Classes:** 50+
- **Context Stores:** 1
- **Services Listed:** 6+ categories
- **Emergency Services:** 6 types
- **Supported Cities:** Multiple (Mumbai, Delhi, Bangalore, Pune, Ahmedabad)
- **Estimated Providers:** 500+ (mock data)
- **Response Time (Emergency):** < 30 minutes

### Roadmap

#### Phase 1 (Current - Q1 2024)
- ✅ UI/UX Design
- ✅ Core pages and components
- ⏳ Backend API integration
- ⏳ Database setup (PostgreSQL/Neon)

#### Phase 2 (Q2 2024)
- User authentication system
- Real booking engine
- Payment integration (Stripe/Razorpay)
- Notification system (real-time)
- Map integration (Google Maps)

#### Phase 3 (Q3 2024)
- Mobile app (React Native)
- SMS/OTP verification
- Email notifications
- Analytics dashboard
- Admin panel

#### Phase 4 (Q4 2024)
- AI-powered provider matching
- Price surge pricing during emergencies
- Subscription plans
- Partner API
- International expansion

---

## Version History

### v0.1.0 (Current)
- Initial project setup
- Core pages created (Home, About, Contact, Emergency, Providers)
- Navigation and layout system
- Notification bell component
- Global styling framework
- Context API for user state
- Mock data for services and providers
- Responsive design implementation

### Coming Next
- v0.2.0: Backend API integration
- v0.3.0: Authentication system
- v0.4.0: Payment processing
- v0.5.0: Real-time notifications

---

## License & Legal

### License
This project is licensed under the MIT License - see LICENSE file for details.

### Terms of Service
For detailed terms, see `/terms` page (Coming soon)

### Privacy Policy
For privacy details, see `/privacy` page (Coming soon)

---

## Frequently Asked Questions (Developer)

**Q: How do I add a new service category?**
A: Edit the `services` array in `pages/index.js` and `pages/emergency.js`. Add new service object with all required properties.

**Q: Can I use a different CSS-in-JS library?**
A: The project uses inline styles by convention. If you need CSS-in-JS, consider styled-components or Emotion, but maintain consistency.

**Q: How do I add authentication?**
A: Implement a `useAuth` hook in context, integrate with Supabase or Firebase, and wrap pages with auth check.

**Q: Is TypeScript supported?**
A: TypeScript is available but not enforced. You can add types gradually.

**Q: How do I deploy to production?**
A: See Deployment section above. Vercel is recommended for Next.js projects.

**Q: Can I modify the color scheme?**
A: Color codes are in `globals.css` and inline styles. Update all instances or create CSS variables.

---

## Acknowledgments

### Technologies Used
- React & Next.js team for excellent framework
- Vercel for deployment platform
- Open source community for inspiration and tools

### Contributors
- Initial project setup and development
- Community feedback and contributions welcome

---

**Last Updated:** December 2024  
**Maintainer:** HandyFix Development Team  
**Next Review:** Q2 2024

---

**Ready to contribute?** Start with the [Contributing Guidelines](#contributing-guidelines)  
**Questions?** Check [Support & Resources](#support--resources)  
**Found a bug?** [Report it](https://github.com/yourusername/handyfix/issues)
=======
# Fix-It-Local
This Project is all about Fixing your Daily life problems like Plumbing, Electricity, and many more. Which will be fixed by our Local Individual Peoples.
>>>>>>> 3a6d511c86e765c3e1f6515a578a10706f2aa202
