# 🌍 Travel Loop – Travel Itinerary Planning Platform

**Plan smarter. Travel better. Keep every journey organized.**

Travel Loop is a full-stack travel itinerary planning platform designed to help users organize their trips, manage travel budgets, maintain packing checklists, and document their travel experiences in one place.

The platform provides an intuitive and centralized workflow for planning journeys, tracking expenses, managing destinations, and maintaining personal travel journals.

🚀 **Live Demo:** [Add Live Demo Link]

---

## ✨ Features

- 🔐 **Secure Authentication** – User registration, login, and session management.
- 🗺️ **Trip Management** – Create, update, and organize travel itineraries.
- 💰 **Budget Tracking** – Plan travel budgets and monitor expenses.
- 📦 **Packing Checklists** – Maintain organized packing lists for every journey.
- 📖 **Travel Journal** – Document travel experiences, notes, and memories.
- 📊 **Dashboard Analytics** – Get an overview of trips and travel activities.
- 🔍 **Search & Filtering** – Easily find and manage planned trips.
- 📱 **Responsive Design** – Seamless experience across desktop and mobile devices.

---

## 🛠️ Tech Stack

### Frontend
- Next.js
- React.js
- Tailwind CSS

### Backend
- Next.js API Routes
- Prisma ORM

### Database
- PostgreSQL

### Authentication
- Auth.js (NextAuth)

### Deployment
- Vercel

---

## 📸 Screenshots

### Landing Page
![Landing Page](./screenshots/landing-page.png)

### Authentication
![Authentication](./screenshots/auth.png)

### Dashboard
![Dashboard](./screenshots/dashboard.png)

### My Trips
![My Trips](./screenshots/trips.png)

### Trip Planning Workflow
![Trip Planning](./screenshots/planner.png)

---

## 🧠 Core Modules

### 1. Authentication
Provides secure user registration, login, and session management to ensure personalized access.

### 2. Trip Management
Allows users to create, update, organize, and manage their travel itineraries.

### 3. Budget Tracking
Helps users plan travel budgets, record expenses, and monitor spending.

### 4. Packing Lists
Provides checklist management to help travelers organize essential items before their journeys.

### 5. Travel Journal
Allows users to document travel experiences, maintain notes, and preserve trip memories.

### 6. Dashboard
Provides a centralized overview of journeys, trip statistics, and travel activities.

---

## 👥 Team Contributions

Travel Loop was developed collaboratively, with team members contributing across different areas of application development.

### 1. Priyanshu Raj
**Full-Stack Development & Integration**
- Contributed to application development and overall project integration.
- Worked on connecting different application modules.
- Contributed to building the platform's core functionality.

### 2. Pratyush Prakash
**Backend Development**
- Worked on backend development and API implementation.
- Contributed to authentication and database integration.
- Helped establish the application's backend functionality.

### 3. Samiksha Lohia
**Frontend Development**
- Contributed to frontend development and implementation.
- Worked on building the user-facing interface.
- Contributed to the overall frontend experience of the platform.

---

## 💡 Why We Built Travel Loop

Planning a trip often involves switching between multiple applications for itinerary management, budget tracking, packing lists, and travel documentation.

This creates a fragmented experience and makes it difficult to keep everything organized.

Travel Loop was built with the goal of bringing these essential travel planning activities into a single platform.

Our objective was to create a centralized, user-friendly solution that makes organizing and managing journeys easier and more convenient.

---

## 📚 What We Learned

Building Travel Loop provided practical experience in:

- Developing full-stack applications using Next.js and React.
- Database modeling and management using PostgreSQL.
- Working with Prisma ORM for database operations.
- Implementing authentication and session management.
- Building and integrating RESTful API endpoints.
- Managing frontend-backend communication.
- Developing responsive user interfaces.
- Collaborative development using Git and GitHub.
- Deploying production applications using Vercel.

---

## 🚀 Getting Started

Follow these steps to run Travel Loop locally.

### Prerequisites

- Node.js
- npm
- PostgreSQL

### 1. Clone the Repository

```bash
git clone https://github.com/priyanshuraj20/travel-loop.git

cd travel-loop
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and configure the required environment variables.

```env
DATABASE_URL="your_postgresql_database_url"
AUTH_SECRET="your_auth_secret"
```

Add any other environment variables required by your application.

### 4. Run Database Migrations

```bash
npx prisma migrate dev
```

### 5. Start the Development Server

```bash
npm run dev
```

Open your browser and visit:

```text
http://localhost:3000
```

---

## 📁 Project Structure

```text
travel-loop/
│
├── app/
│   ├── api/
│   ├── dashboard/
│   └── ...
│
├── prisma/
│   └── schema.prisma
│
├── public/
│
├── screenshots/
│
├── components/
│
├── lib/
│
├── auth.ts
├── prisma.config.ts
├── package.json
└── README.md
```

*Note: The structure above is illustrative. Update it to match the actual repository structure.*

---

## 🔮 Future Improvements

Potential improvements for Travel Loop include:

- Integration with maps and location services.
- Collaborative trip planning.
- Weather information for destinations.
- AI-powered travel recommendations.
- Real-time expense sharing among travelers.

---

## 🤝 Acknowledgements

Thanks to all team members for their collaboration, contributions, and efforts in building Travel Loop.

---

## 📄 License

This project is developed for educational and collaborative learning purposes.
