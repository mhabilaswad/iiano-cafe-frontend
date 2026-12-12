# iiano-cafe - Frontend

## Overview

iiano-cafe is a web-based cafe table reservation application developed using Next.js. It allows customers to make table reservations online, track their reservation status, and manage their bookings through a personal account.

The application also provides an administrative interface for managing cafe tables and processing customer reservations. It communicates with a separate backend service through REST APIs.

## Key Features

### Customer Features

- **Public Homepage:** Access basic cafe and reservation information without logging in.
- **User Authentication:** Register and log in to access reservation services.
- **Online Table Reservation:** Submit table reservations through the web interface.
- **My Reservations:** View personal reservation records and their current status:
  - Pending
  - Confirmed
  - Completed
  - Cancelled

### Admin Features

- **Admin Dashboard:** Access administrative functions through an authenticated account.
- **Table Management:** Add, remove, and view table details.
- **Reservation Management:** Review and update customer reservation requests.
- **Reservation Status Control:** Change reservation statuses to Confirmed, Completed, or Cancelled.

## Technology Stack

- **Next.js:** React framework for frontend development.
- **Tailwind CSS:** Responsive interface styling.
- **REST API:** Communication with the backend service.
- **JWT Authentication:** Token-based authentication and access control.
- **Fetch API:** HTTP requests and server data retrieval.
- **Framer Motion:** User interface animations.
- **React Icons:** Interface icons.

## System Architecture

The application uses a separate frontend and backend architecture:

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js | User interface and client-side interactions |
| Backend | Express.js, TypeScript | Application logic and API services |
| Authentication | JWT | User authentication and protected access |
| Communication | REST API | Data exchange between frontend and backend |

## Project Structure

```text
iiano-cafe-frontend/
│
├── public/
├── src/
│   ├── app/
│   ├── components/
│   ├── ...
│   └── ...
├── package.json
├── next.config.js
└── README.md
```

*Note: Update the folder structure to reflect the actual repository.*

## Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- Running iiano-cafe backend service

### Installation

Clone the repository:

```bash
git clone https://github.com/sadinal04/iiano-cafe-frontend.git
cd iiano-cafe-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

## Backend Integration

The frontend communicates with a backend service built using Express.js and TypeScript.

**Backend Repository:**  
https://github.com/sadinal04/iiano-cafe-backend

The backend is expected to run at:

```text
http://localhost:5000
```

Ensure that the backend service is running and the API configuration points to the correct server address.

## Presentation

**Project Presentation:**  
https://youtu.be/jx4rYvp1l7w

## Development Team

- **Aulia Vika Rahman**
- **Sadinal Mufti**
- **Muhammad Habil Aswad**

## Project Context

Developed as a university project involving frontend development, REST API integration, user authentication, and reservation management.
