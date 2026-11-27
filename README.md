# ONLINE-QUIZ-APPLICATION
A full-stack Online Quiz Application built with React, Tailwind CSS, Node.js, Express, and MongoDB featuring JWT authentication, role-based access control, and a navy, white, and purple UI. Students can filter quizzes across categories, take server-validated timed exams with auto-save, review answers, and track performance analytics, etc
# Online Quiz Application

## Project Overview

The **Online Quiz Application** is a web-based examination and assessment platform designed to simplify the process of conducting online quizzes and managing student performance. It provides an interactive environment where students can register, participate in timed examinations, submit answers, receive automatically evaluated results, and monitor their academic progress.

The application also includes a dedicated administrator dashboard that enables administrators to create and manage quizzes, organize questions, manage student accounts, schedule examinations, and analyze examination results.

The system aims to provide a secure, efficient, user-friendly, and responsive online examination experience.

## Key Features

### Student Module
- User registration and secure login.
- Personalized student dashboard.
- Browse and search available quizzes.
- Filter quizzes by subject and difficulty.
- Participate in timed examinations.
- Navigate between questions.
- Mark questions for review.
- Automatic answer saving.
- Automatic examination submission.
- Instant result generation.
- Review correct and incorrect answers.
- Examination history and performance tracking.
- Downloadable examination results.

### Administrator Module
- Secure administrator authentication.
- Interactive admin dashboard.
- Create, update, and delete quizzes.
- Manage questions and answer options.
- Manage subjects and categories.
- Manage registered students.
- Configure examination duration and marks.
- Enable or disable negative marking.
- Schedule and publish examinations.
- View student examination results.
- Analyze student performance.
- Export examination reports.

### Examination Features
- Multiple-choice questions.
- Multiple-select questions.
- True or False questions.
- Real-time countdown timer.
- Question navigation palette.
- Automatic evaluation and scoring.
- Configurable negative marking.
- Pass or fail calculation.
- Examination performance summary.

### Additional Features
- Global leaderboard and student rankings.
- Randomized questions and answer options.
- Quiz bookmarking.
- Student profile management.
- Examination history.
- Performance analytics.
- Dark mode support.
- Responsive interface for multiple devices.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | HTML5, CSS3, Tailwind CSS |
| Programming Language | JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT, bcrypt |
| Routing | React Router |
| API Communication | Axios |
| Charts | Recharts |
| Form Management | React Hook Form |
| Notifications | React Hot Toast |
| Icons | Lucide React |

## System Architecture

The application follows a client-server architecture.

1. **Frontend:** Provides the user interface for students and administrators.
2. **Backend:** Handles authentication, quiz management, examination processing, and business logic.
3. **Database:** Stores user information, quiz details, questions, examination attempts, and results.
4. **Authentication:** Uses JWT-based authentication and role-based authorization to protect application resources.
5. **Evaluation Engine:** Automatically evaluates submitted answers and calculates examination scores.

## Project Structure

```text
online-quiz-application/
│
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── hooks/
│       ├── context/
│       ├── services/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── server.js
│
├── .gitignore
├── README.md
└── package.json
```

## Installation and Setup

### Prerequisites

Ensure that the following software is installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas account
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd online-quiz-application
```

### 3. Install Dependencies

Install the root and application dependencies according to the project's package configuration.

```bash
npm install
```

If frontend and backend have separate package files:

```bash
cd client
npm install

cd ../server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

Replace the placeholder values with your local configuration. Never upload actual credentials or secret keys to GitHub.

### 5. Start the Backend Server

```bash
cd server
npm run dev
```

### 6. Start the Frontend Server

Open another terminal:

```bash
cd client
npm run dev
```

### 7. Access the Application

Open the frontend development URL displayed in your terminal, usually:

```text
http://localhost:5173
```

The backend typically runs at:

```text
http://localhost:5000
```

*Note: Actual commands and ports may vary depending on the project configuration.*

## Database Collections

The application uses MongoDB to maintain the following collections:

- **Users:** Stores student and administrator information.
- **Categories:** Stores quiz subjects and categories.
- **Quizzes:** Stores examination details and configurations.
- **Questions:** Stores questions, options, marks, and explanations.
- **Attempts:** Maintains student examination attempts and submitted answers.
- **Results:** Stores calculated scores and examination outcomes.

## API Modules

The backend provides RESTful API endpoints for:

- User authentication and authorization.
- Quiz creation and management.
- Question management.
- Examination attempts and submissions.
- Result generation and retrieval.
- Administrator dashboard and analytics.

## Security Features

- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based access control.
- Protected frontend and backend routes.
- Input validation.
- Secure environment variable management.
- Server-side answer evaluation.
- Examination session validation.
- Prevention of unauthorized result modifications.
- API rate limiting.

## Responsive Design

The application is designed to provide a consistent user experience across:

- Desktop computers
- Laptops
- Tablets
- Android smartphones
- iPhones

## Future Enhancements

- AI-powered personalized quiz recommendations.
- Advanced examination analytics.
- Live examination monitoring.
- Question bank import and export.
- Multi-language examination support.
- Email notifications and reminders.
- Certificate generation for successful candidates.
- Advanced anti-cheating mechanisms.

## License

This project is developed for educational and academic purposes. Licensing and redistribution terms can be defined by the project owner.

## Conclusion

The Online Quiz Application provides an integrated platform for conducting digital examinations, managing quizzes, evaluating student performance, and generating examination reports. By combining modern frontend technologies, a scalable backend, secure authentication, and database management, the system offers an efficient solution for online assessment and academic evaluation.
