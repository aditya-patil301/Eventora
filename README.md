
# Eventora – Event Booking & Management System

Eventora is a web-based event booking and management platform built using React and Node.js. It allows users to explore events, book seats, and manage their bookings through an interactive interface.

## Features

### User Features
- User registration and login.
- Browse available events.
- View event details.
- Book seats for events.
- Track booking status.
- Receive email notifications regarding bookings.

### Admin Features
- Admin authentication.
- Create and manage events.
- View user bookings.
- Verify payment details.
- Approve or reject booking requests.
- Send booking status notifications through email.

## Tech Stack

**Frontend**
- React.js
- JavaScript
- HTML
- CSS

**Backend**
- Node.js
- Express.js
- REST APIs

**Database**
- MongoDB

**Tools & Services**
- Git & GitHub
- [Add other services actually used]

## Project Structure

```text
Eventora/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── package.json
│
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Eventora
```

### 2. Setup Frontend

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend folder and configure the required environment variables.

Start the frontend:

```bash
npm run dev
```

### 3. Setup Backend

Open another terminal:

```bash
cd backend
npm install
```

Create a `.env` file in the backend folder and configure the required environment variables.

Start the backend:

```bash
npm run dev
```

Use the start command defined in your backend's package.json if `npm run dev` is not available.

## Environment Variables

Configure the following variables according to your project:

**Backend (.env)**

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

**Frontend (.env)**

```env
VITE_API_URL=http://localhost:5000
```

Note: Variable names may differ depending on your implementation. Never commit actual credentials or secret keys.

## Project Status

Currently being prepared for deployment.

## Author

Aditya Patil
